# Flow → Contact 数据构建落地方案（PushT）

整理日期：2026-11-26。

性质：**实施建议**，不是已执行结果。本文给出从公开数据到 `(state, X_ref) → A` 训练视图的最小落地路径、验收标准、风险门和代码骨架。问题定义、相关工作与“倒置因果”分析见 `flow-contact-review.md` §1、§7.3–§7.5。

---

## 0. 目标与边界

### 0.1 要构建什么

最终训练视图只有一张宽表：

$$
(\text{state 的几何},\ \text{reference 的 flow})\longrightarrow A\in[0,1]^{N\times H}.
$$

底层用五张逻辑表组织：`episode`、`state`、`reference`、`rollout`、`label`。其中：

- `state` / `reference` / `label` 是模型直接使用的三张；
- `rollout` 用于构造 `A_eff`、反事实一致性评测和失败分析；
- `episode` 用于分组、划分、物理元数据和复现。

### 0.2 数据来源

| 来源 | 用途 | 是否直接可用 |
|---|---|---|
| LeRobot PushT（`lerobot/pusht`） | 206 条示范、图像、2D state/action | 只能作原料；缺物体位姿、接触、点轨迹 |
| gym-pusht | 回放、接触回调、反事实仿真 | 是工具，不是数据集 |
| ManiSkill PushT | 规模化/3D 扩展、GPU 接触查询 | 可选；任务参数与 2D 版不同 |
| MIT Push / OmniPush | 真实推动接触统计、sim-to-real 校准 | 只作校准，不作训练集 |
| LeRobot ALOHA 插入 | 3D 扩展的原始示范 | 后续；不能默认机器人状态是物体位姿 |

### 0.3 非目标

- 本文不声称“206 条示范已回放成功”；`project.md` 的这条陈述仍未独立复现。
- 本文不把仿真碰撞接触当成“最优接触”；它只是“发生过的接触”。
- 本文不解决三维多接触协同；先把二维单推动器打通。

---

## 1. 先决条件：回放门（最大风险）

LeRobot PushT 的数据卡已核对：

- 206 episodes、25,650 frames、10 fps；
- `observation.image` 96×96×3；
- `observation.state` 2 维（`motor_0/motor_1`）；
- `action` 2 维；
- `next.reward`、`next.done`、`next.success`；
- **没有物体位姿、接触信息、材料点轨迹**。

因此，回放的第一步不是“读 action”，而是**恢复每个 episode 的初始物体位姿**。有三条路，按优先级：

### 路径 A：seed 对齐（最快）

1. 查 LeRobot PushT 的生成脚本/配置，确认是否用 `env.reset(seed=episode_index)` 或固定 seed 列表。
2. 对前 5–10 个 episode，执行 `env.reset(seed=episode_index)`，比较：
   - 首帧图像与数据集的 `observation.image[0]`；
   - `observation.state[0]` 的 agent 位置；
   - 若一致，继续回放，比较最终 coverage / success 与 `next.success`。
3. 若 5–10 个 episode 中 ≥8 个对齐，认为 seed 路径可用。

### 路径 B：首帧位姿估计（seed 不可用）

1. 从首帧图像分割 T 块（颜色/轮廓），估计 2D 位姿 `(x, y, θ)`。
2. 用 `env.reset(options={"reset_to_state": [agent_x, agent_y, block_x, block_y, block_angle]})` 设置状态。
3. 回放 action，比较 coverage/success；若误差大，用后续几帧做小范围位姿搜索。
4. 风险：96×96 图像分辨率低，T 块位姿估计误差可能较大；只适合作为兜底。

### 路径 C：自采示范（回放不可行时的 fallback）

1. 用 gym-pusht 自己生成 200–500 条示范：脚本策略 + 随机扰动 + 少量 RL/规划。
2. 保留 LeRobot PushT 作为外部验证/对照，不强行逐帧复现。
3. 优点：状态、接触、action 全可控；缺点：不再是“LeRobot 示范”，论文中要明确说明数据来源。

### 回放门的验收标准

- 至少 90% 的 episode 能回放且最终 coverage/success 与数据集标签一致（允许小误差）；
- 若低于 90%，切换到路径 B 或 C，不继续在错误状态上构造标签。

**没有通过回放门，不要进入材料点和标签构造。**

---

## 2. 环境锁定

### 2.1 固定版本与参数

在 `meta/env.json` 记录：

```json
{
  "gym_pusht_commit": "<commit>",
  "python": "3.x",
  "pymunk": "x.y",
  "dt": 0.01,
  "control_hz": 10,
  "sim_freq": 100,
  "max_episode_steps": 300,
  "success_threshold": 0.95,
  "goal_pose": [256, 256, 0.7853981633974483],
  "agent_radius": 15,
  "block_mass": 1.0,
  "block_friction": 1.0,
  "agent_friction": 1.0
}
```

具体数值以实际源码为准；不要凭记忆写。

### 2.2 观测与动作语义

已核对 `gym_pusht/envs/pusht.py`：

- `obs_type="state"`：5 维 `[agent_x, agent_y, block_x, block_y, block_angle]`；
- `obs_type="environment_state_agent_pos"`：16 维 `environment_state`（8 个 T 块关键点）+ 2 维 `agent_pos`；
- `action`：2 维，范围 `[0, 512]`，表示 agent 的目标位置；
- PD 控制：`k_p=100`、`k_v=20`，每个控制步推进 `int(1/(dt*control_hz))` 个物理子步；
- `self.agent` 是 kinematic body；`self.block` 是 dynamic body；`self._block_shapes` 是两个 `pymunk.Poly`；
- `get_keypoints(self._block_shapes)` 返回 `(8,2)` 关键点；
- 碰撞回调：`space.add_collision_handler(0,0)` + `post_solve = self._handle_collision`；
- `reset(options={"reset_to_state": [...]})` 可设置 `agent.position`、`block.position`、`block.angle`，但**不设置速度**，且 docstring 警告设置后的状态与传入值不完全相同。

### 2.3 必须核对的三个点

1. LeRobot `action` 与 gym-pusht `action` 的坐标/顺序是否一致（0–512 vs 像素坐标）；
2. `reset_to_state` 后实际 `X_t` 与目标状态的误差；
3. 碰撞回调能否拿到 `contact_point_set.points`、法向、`total_impulse`，以及 shape 类型。

---

## 3. 目录与存储格式

```
data/
  raw/
    lerobot_pusht/            # 原始数据（只读）
  meta/
    env.json                  # 环境版本与参数
    episodes.json             # 206 条 episode 的元数据
    splits.json               # train/val/test/OOD
  build/
    00_lock_env.py
    01_replay_demos.py
    02_material_points.py
    03_reference_flow.py
    04_demo_labels.py
    05_contact_bank.py
    06_effect_labels.py
    07_validate.py
    08_export_view.py
  processed/
    states.h5
    references.h5
    rollouts.h5
    labels.h5
    training_view.parquet
```

推荐 HDF5/Zarr 存数组，Parquet 存表格视图。每个 HDF5 文件的根属性写入 `env.json` 的哈希，防止版本混用。

---

## 4. 阶段 0：回放与状态表

### 4.1 脚本职责

`01_replay_demos.py`：

1. 读 LeRobot episode 的 `action`、`observation.state`、`next.success`；
2. 通过回放门确定的初始化方式 reset；
3. 每步 `env.step(action)`，记录：
   - `t`、`agent_pose`、`block_pose`；
   - `X_t`（N×2 材料点，由 `q_i` 和位姿变换得到）；
   - `n_contacts`、接触事件（点、法向、冲量、shape 类型）；
   - `coverage`、`is_success`；
4. 与数据集 `next.success` 对比，记录 `replay_ok`；
5. 写入 `states.h5`。

### 4.2 接触记录钩子

在环境子类或 monkey-patch 中替换 `_handle_collision`：

```python
def _handle_collision(self, arbiter, space, data):
    # 只记录 block-agent 接触；shape 类型/对象需按实际环境过滤
    for p in arbiter.contact_point_set.points:
        self.contact_log.append({
            "point_a": tuple(p.point_a),
            "point_b": tuple(p.point_b),
            "normal": tuple(p.normal),
            "distance": float(p.distance),
            "impulse": tuple(arbiter.total_impulse),
            "shapes": [id(s) for s in arbiter.shapes],
        })
```

注意：

- `post_solve` 在每个物理子步后调用；一个控制步内可能多次触发，需要按控制步聚合；
- `total_impulse` 是时间积分量，不要当成瞬时接触力；
- 只保留 block–agent 接触，过滤墙/地面。

### 4.3 `states.h5` 结构

```
states/
  episode_000/
    t            (T,) int
    agent_pose   (T,3) float32
    block_pose   (T,3) float32
    X            (T,N,2) float32
    normals      (T,N,2) float32
    n_contacts   (T,) int
    contact_log  variable-length / 另存表
    coverage     (T,) float32
    success      (T,) bool
```

---

## 5. 阶段 1：材料点

### 5.1 采样

- 物体坐标系下采样 T 块边界：两条矩形边的外轮廓，按弧长均匀采样；
- 必须包含 8 个顶点；
- 建议 `N=64` 起步（顶点 8 + 边 56），后续可加内点/角点加密；
- 保存 `q_i`（N×2）和 `n_i^0`（N×2，物体坐标系法向）。

### 5.2 轨迹

对每个时刻：

$$
\mathbf{x}_i(t)=R(\theta_t)\mathbf{q}_i+\mathbf{b}_t,
\qquad
\mathbf{n}_i(t)=R(\theta_t)\mathbf{n}_i^0.
$$

### 5.3 验收

- 8 个顶点与 `get_keypoints` 完全一致（误差 < 1e-6）；
- 所有 `q_i` 在 T 块边界上；
- `x_i(t)` 与仿真渲染/关键点对齐；
- 点身份跨时间不变。

---

## 6. 阶段 2：参考 flow

### 6.1 构造

对每个状态 `s_t`：

1. 取当前位姿 `(b_t, θ_t)` 和目标位姿 `goal_pose`；
2. 在 SE(2) 上插值 `H` 步；建议 minimum-jerk 或 constant-speed profile；
3. 对每个插值位姿生成 `X_ref[h] = R(θ_ref[h]) q + b_ref[h]`；
4. 保存 `reference` 表。

### 6.2 可行性

- 用无碰撞/运动学检查标记 `feasible`；
- 插值本身不保证物理可行；不可行参考保留，但单独标记；
- 训练时可以用 `feasible=True` 的子集，评测时分别报告。

### 6.3 两种参考

- `rigid_interp`：由当前位姿到目标位姿构造；主要用于部署式查询；
- `demo_future`：示范未来 H 步；主要用于示范监督对照。

两者必须分开存，不能混成一个 `X_ref`。

---

## 7. 阶段 3：示范接触标签

### 7.1 标签

对每个控制步 `t`：

1. 取该步内所有 block–agent 接触点；
2. 找到最近的边界材料点 `i*`；
3. 以工具半径/采样间距为尺度，构造高斯软标签：

$$
A^{\mathrm{demo}}_{i,t}
=
\max_{c\in \mathcal C_t}
\exp\left(
-\frac{\|x_i(t)-p_c\|^2}{2\sigma^2}
\right),
$$

其中 $\mathcal C_t$ 是该控制步的接触点集合，$\sigma$ 建议取 `agent_radius/2` 到 `agent_radius`；
4. 无接触时 $A=0$；
5. 保留无接触/换点阶段，不要只留接触帧。

### 7.2 验收

- 接触点落在 T 块边界 2–3 px 内；
- 法向朝外；
- 接触时间与 `n_contacts>0` 对齐；
- 同一接触在相邻控制步的标签连续，不出现单帧尖峰。

---

## 8. 阶段 4：反事实接触 bank

这是把“单一 contact 默认”展开成多对多的关键。

### 8.1 状态选择

- 从 206 条示范中选 20–50 个状态；
- 覆盖：不同位姿、不同目标方向、不同接触阶段（无接触/刚接触/滑动/换点）；
- 每个状态保存 `state_id` 和原始 `X_t`。

### 8.2 状态重置

```python
env.reset(options={"reset_to_state": [
    agent_x, agent_y, block_x, block_y, block_angle
]})
env.agent.velocity = (0, 0)
env.block.velocity = (0, 0)
env.block.angular_velocity = 0
env.space.step(env.dt)
```

必须验证：

- reset 后 `block_pose` 与目标误差 < 1e-3；
- `X_t` 与原始状态一致；
- 若 `reset_to_state` 的 docstring 警告导致偏差，改为直接设置 body 属性并写一个 `set_state` 包装。

### 8.3 接触原语

定义：

$$
c=(i,u,d,\tau),
$$

- `i`：材料点索引；
- `u`：推动方向，取内法向 $-\mathbf{n}_i$ 或在其 ± 角度范围内采样；
- `d`：推动距离；
- `τ`：保持步数。

动作序列（agent 目标位置）：

```python
p_contact = X_t[i]
p_approach = p_contact - u * (agent_radius + eps)
p_push = p_contact + u * d
actions = [p_approach] * t_approach + [p_push] * tau
```

注意：

- action 是 agent 的目标位置，不是速度；PD 控制会平滑跟踪；
- 需要把目标位置裁剪到 `[0, 512]` 和工作空间；
- `t_approach` 要足够长，让 agent 到达接触点附近再推。

### 8.4 执行与记录

每个 rollout：

1. reset 到状态；
2. 执行 action 序列 `H` 步；
3. 记录 `X_exec`、接触事件、coverage、success、跟踪误差；
4. 保存 `rollout` 行：`state_id`、`contact`、`X_exec`、`outcome`、`source="sim_counterfactual"`。

### 8.5 采样规模

| 阶段 | 状态 | 接触/状态 | 方向/接触 | 时长/方向 | rollout 数 |
|---|---|---|---|---|---|
| 最小 | 20 | 30 | 5 | 1 | 3,000 |
| 中等 | 50 | 50 | 5 | 1 | 12,500 |
| 扩展 | 500 | 100 | 8 | 3 | 1,200,000 |

先做 3,000–12,500，确认多值性和接口，再扩展。

### 8.6 物理参数

第一版固定摩擦/质量；第二版对摩擦、质量、工具半径做网格/随机化，并记录 `physics_params`。不要在没有记录的情况下随机化。

---

## 9. 阶段 5：效果标签与划分

### 9.1 `A_eff`

对每个 `(state, X_ref)`：

$$
D_r = D(X^{\mathrm{exec}}_r, X^{\mathrm{ref}}),
\qquad
y_r = \exp\left(-\frac{D_r^2}{2\sigma^2}\right).
$$

- 低于阈值的 contact 为正例；
- 同一参考下所有可行 contact 都保留为正例（多正例）；
- 失败/不可达/不安全样本保留为负例或低分；
- 记录 `label_type="counterfactual_success"`。

### 9.2 `A_opt`

同一 `(state, X_ref)` 下按代价排序，构造 pairwise 标签；代价至少包含：

$$
J = D(X^{\mathrm{exec}},X^{\mathrm{ref}})
+ \lambda_{\mathrm{switch}} C_{\mathrm{switch}}
+ \lambda_{\mathrm{unsafe}} C_{\mathrm{unsafe}}.
$$

### 9.3 划分

- 按完整 episode/初始状态划分；
- 同一状态派生的所有反事实 rollout 放在同一划分；
- OOD 按摩擦、质量、工具半径、物体形状、参考来源分别构造；
- 记录每个划分的覆盖统计。

---

## 10. 阶段 6：最小实验与决策

### 10.1 先统计，不先训练

在 20–50 个状态、3,000–12,500 个 rollout 上统计：

1. 每个参考 flow 有多少个可行 contact；
2. 每个 contact 的跟踪误差方差；
3. 示范 contact 在可行 contact 中的排名；
4. 无接触/失败/翻转比例。

### 10.2 决策规则

- 若“每个参考平均有多个可行 contact，且示范 contact 不总是第一”：说明“单一 contact 默认”是可实证问题，继续做反事实标签和选择器；
- 若“可行 contact 很少，示范 contact 几乎总是最优”：把重点转向标签噪声、控制器和参考可行性，不必大规模反事实展开。

### 10.3 最小模型

- 输入：`X_t`（N×2）+ `X_ref`（N×H×2）+ 可选法向/agent 位姿；
- 输出：`A`（N）；
- 结构：PointNet/MLP + 时间编码；先不做大模型；
- 损失：多正例 BCE / soft label MSE / pairwise ranking；
- 评测：top-k 反事实一致性 + 固定控制器闭环成功率。

---

## 11. 验收清单

### 11.1 数据

- [ ] 环境版本、物理参数、seed 已写入 `meta/env.json`；
- [ ] 回放门通过（≥90% episode 对齐）；
- [ ] `X_t` 的 8 个顶点与 `get_keypoints` 一致；
- [ ] 接触点落在边界 2–3 px 内，法向朝外；
- [ ] `X_ref` 与 `X_exec` 分表，无目标泄漏；
- [ ] 反事实 reset 后状态误差 < 1e-3；
- [ ] 同一 `(state, X_ref)` 有多个 contact 行；
- [ ] 训练/测试按 episode/状态划分，兄弟样本同侧；
- [ ] 无 NaN、形状一致、元数据完整。

### 11.2 模型与评测

- [ ] 报告 `A_demo` 基线；
- [ ] 报告 `A_eff` 反事实标签；
- [ ] 报告 top-k 反事实一致性；
- [ ] 报告固定控制器闭环成功率；
- [ ] 报告失败案例（接触点错/方向错/控制器错/参考不可行）。

---

## 12. 时间表与风险

### 12.1 时间表（一人，建议）

| 周 | 工作 | 产出 |
|---|---|---|
| 第 1 周 | 环境锁定、回放门、单 episode 端到端 | `env.json`、`states.h5` 雏形、回放报告 |
| 第 2 周 | 材料点、参考 flow、示范标签 | `references.h5`、`labels.h5`（`A_demo`） |
| 第 3 周 | 反事实 bank、reset 验证、效果标签 | `rollouts.h5`、`A_eff`、多值性统计 |
| 第 4 周 | 最小选择器、top-k 一致性、闭环评测 | 基线结果、决策报告 |

若回放门失败，路径 B/C 额外增加 1–2 周。

### 12.2 风险与缓解

| 风险 | 影响 | 缓解 |
|---|---|---|
| LeRobot 缺物体位姿，回放失败 | 无法复现示范 | seed 对齐 → 首帧位姿估计 → 自采示范 |
| `reset_to_state` 与传入值不一致 | 反事实状态偏移 | 直接设置 body 属性；写 `set_state` 并验证 |
| 碰撞回调只有计数，没有点/法向 | 标签无法构造 | 替换 `_handle_collision`，记录 `contact_point_set` |
| LeRobot action 与 gym-pusht 语义不一致 | 回放发散 | 单 episode 对齐测试；检查坐标/缩放/顺序 |
| 反事实组合爆炸 | 计算/存储过大 | 先 3k–12.5k；按状态分层采样 |
| 仿真接触与真实接触有域差 | 迁移失败 | MIT Push/OmniPush 校准；真实小样本验证 |
| 96×96 图像位姿估计误差 | 初始化不准 | 只用 state 做训练；图像仅作辅助/验证 |

---

## 13. 代码骨架

### 13.1 环境包装与接触记录

```python
class ContactRecordingPusht(gym.Wrapper):
    def __init__(self, env):
        super().__init__(env)
        self.contact_log = []
        self._install_handler()

    def _install_handler(self):
        space = self.env.unwrapped.space
        handler = space.add_collision_handler(0, 0)
        handler.post_solve = self._on_post_solve

    def _on_post_solve(self, arbiter, space, data):
        for p in arbiter.contact_point_set.points:
            self.contact_log.append({
                "point_a": tuple(p.point_a),
                "point_b": tuple(p.point_b),
                "normal": tuple(p.normal),
                "distance": float(p.distance),
                "impulse": tuple(arbiter.total_impulse),
            })

    def step(self, action):
        self.contact_log = []
        obs, reward, terminated, truncated, info = self.env.step(action)
        info["contact_log"] = list(self.contact_log)
        return obs, reward, terminated, truncated, info
```

### 13.2 材料点

```python
def transform_points(q, normals, pose):
    x, y, theta = pose
    c, s = np.cos(theta), np.sin(theta)
    R = np.array([[c, -s], [s, c]])
    return q @ R.T + np.array([x, y]), normals @ R.T
```

### 13.3 参考 flow

```python
def reference_flow(q, start_pose, goal_pose, H, profile="minjerk"):
    poses = interpolate_se2(start_pose, goal_pose, H, profile)
    return np.stack([transform_points(q, None, p)[0] for p in poses], axis=0)
```

### 13.4 接触 bank

```python
def run_contact(env, state, q, i, u, d, tau, approach_steps=10):
    env.reset(options={"reset_to_state": state})
    zero_velocities(env)
    x = transform_points(q, None, state[2:])[0]
    p_contact = x[i]
    p_approach = p_contact - u * (env.agent_radius + 1.0)
    p_push = p_contact + u * d
    actions = [p_approach] * approach_steps + [p_push] * tau
    traj = []
    for a in actions:
        obs, reward, terminated, truncated, info = env.step(a)
        traj.append(info["block_pose"])
        if terminated or truncated:
            break
    return np.array(traj), info
```

以上是骨架；具体属性名（`space`、`agent_radius`、`unwrapped`）以实际 gym-pusht 版本为准。

---

## 14. 来源

- LeRobot PushT 数据集：`https://huggingface.co/datasets/lerobot/pusht`（206 episodes、25,650 frames、10 fps；字段已核对）。
- gym-pusht 源码：`https://github.com/huggingface/gym-pusht`（`gym_pusht/envs/pusht.py`；state/action/contact/reset 语义已核对）。
- ManiSkill PushT：`https://maniskill.readthedocs.io/en/latest/api/mani_skill/envs/tasks/tabletop/push_t/index.html`。
- MIT Push / OmniPush：`https://mcube.mit.edu/push-dataset/index.html`。
- 数据 schema 与因果分析：`flow-contact-review.md` §7.3–§7.5。
- 合并后的专题综述：`flow-contact-review.md`。
- 工作计划：`flow-contact-work-plan.md`。

---

## 15. 未验证事项

- LeRobot PushT 是否能用 `episode_index` 直接对齐 seed，尚未验证；
- `reset_to_state` 的实际误差，尚未测量；
- Pymunk 接触点/法向/冲量在当前 gym-pusht 版本中的字段名，需以源码为准；
- 反事实 bank 的可行接触比例、示范接触排名，尚未统计；
- 206 条示范的回放仍未独立复现。
