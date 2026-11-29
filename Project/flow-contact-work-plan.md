# Flow → Contact 接下来工作计划

整理日期：2026-11-26。

性质：**执行计划**，不是已完成结果。范围限定在 PushT 二维单推动器，目标是 6–8 周内完成“数据 → 基线 → 反事实 → 评测 → 写作”的最小闭环。三维/ALOHA、跨执行器、真实机器人都放在 P2，不作为第一阶段目标。

配套文档：

- 问题、相关工作、Sim-to-Real：`flow-contact-review.md`
- 数据构建细节：`flow-contact-data-plan.md`
- 28 篇一句话索引：`related-work.md`

---

## 0. 目标与原则

### 0.1 最终目标

完成一个可复现的 PushT flow→contact 最小闭环：

$$
(\text{当前几何/状态},\ \text{参考 flow})\longrightarrow A\in[0,1]^N,
$$

并回答两个问题：

1. 显式接触表示是否比 `Flow → Action` 或 Diffusion Policy 更有解释力/更好迁移？
2. 示范接触是否只是众多可行接触之一？反事实标签是否改变接触选择？

### 0.2 五条原则

1. **先过数据门，再训练模型。** 回放/标签不可信时，模型结果没有解释力。
2. **先 B/C，后 A/D。** 单步闭环先打通，再做多步前瞻和滚动执行。
3. **接触预测与任务成功率分开报告。** 不把控制器能力算成接触模型的收益。
4. **不把示范接触当最优接触。** `A_demo`、`A_eff`、`A_opt` 分开。
5. **不提前扩 3D。** 二维单推动器没打通前，不做 ALOHA/多接触。

---

## 1. 工作流与优先级

| 工作流 | 内容 | 优先级 | 依赖 |
|---|---|---|---|
| **W0 决策与准备** | 环境锁定、回放门、数据来源决策 | P0 | 无 |
| **W1 数据** | 回放、材料点、参考 flow、示范标签 | P0 | W0 |
| **W1.5 演示基线** | 固定控制器、B/C 基线 | P0 | W1 |
| **W2 反事实** | reset 验证、接触 bank、效果标签 | P1 | W1 |
| **W3 评测** | top-k 一致性、闭环、失败分析 | P0/P1 | W1.5/W2 |
| **W4 写作与开源** | 图表、论文草稿、代码整理 | P1 | W3 |
| **W5 扩展** | ManiSkill 规模化、3D/ALOHA、真实校准 | P2 | W3 |

---

## 2. 任务清单

### W0：决策与准备（第 1 周）

| ID | 任务 | 产出 | 验收 | 估计 |
|---|---|---|---|---|
| T0.1 | 锁定 gym-pusht commit、Python/Pymunk 版本、`dt`/`control_hz`/`sim_freq`/goal/质量/摩擦/半径 | `meta/env.json` | 能从零复现一个 reset+step | 0.5 天 |
| T0.2 | 回放门：对前 5–10 个 LeRobot episode 测试 `env.reset(seed=episode_index)` 是否与首帧/`observation.state` 对齐 | `reports/replay_gate.md` | 记录对齐/不对齐数量与误差 | 1 天 |
| T0.3 | 回放门决策：seed 对齐 / 首帧位姿估计 / 自采示范 | `reports/replay_decision.md` | 明确选哪条路及理由 | 0.5 天 |
| T0.4 | 单 episode 端到端：reset → step → 记录 `block_pose`、接触事件、coverage | 一个可跑的脚本/笔记本 | 与数据集 `next.success` 对比 | 1 天 |

**Go/No-Go（M0）**：≥90% 测试 episode 能对齐；否则走路径 B/C，不进入 W1 的 206 条全量回放。

### W1：数据（第 1–2 周）

| ID | 任务 | 产出 | 验收 | 估计 |
|---|---|---|---|---|
| T1.1 | 206 条 episode 回放（或自采 200–500 条） | `states.h5` | 每条有 `block_pose`、`X_t`、接触事件、coverage | 2–3 天 |
| T1.2 | 材料点采样 `N=64`（含 8 顶点）与法向 | `points.h5` | 8 顶点与 `get_keypoints` 一致（<1e-6） | 1 天 |
| T1.3 | 参考 flow `X_ref`（SE(2) 插值，`H=16`） | `references.h5` | `X_ref` 与 `X_exec` 分表；可行性标记 | 1 天 |
| T1.4 | 示范接触标签 `A_demo`（高斯软标签，按控制步聚合） | `labels.h5` | 接触点在边界 2–3 px；无接触为 0 | 1 天 |
| T1.5 | 数据校验：形状、NaN、点身份、时间对齐、split 不泄漏 | `reports/data_validation.md` | 全部检查通过 | 1 天 |

**Go/No-Go（M1）**：材料点、参考 flow、示范标签三项校验通过；否则先修数据，不训练模型。

### W1.5：演示基线与固定控制器（第 2 周）

| ID | 任务 | 产出 | 验收 | 估计 |
|---|---|---|---|---|
| T2.1 | 固定控制器接口：输入接触分数/候选点，输出接近+短推+换点 | `controller.py` | 同一控制器可接随机/几何启发式/学习模型 | 1 天 |
| T2.2 | B 基线：`(s_t, X_{t+1}^{ref}) → a_t` | `baseline_b.py` + 结果 | 闭环能跑完，成功率有基线值 | 2 天 |
| T2.3 | C 基线：`(s_t, X_{t+1:t+H}^{ref}) → a_t` | `baseline_c.py` + 结果 | 与 B 同控制器、同预算 | 2 天 |
| T2.4 | 对照：随机/几何启发式/示范热图 | `reports/baseline_results.md` | 四个系统同控制器对比 | 1 天 |

**Go/No-Go（M2）**：B 能稳定跑通；C 至少不劣于 B；否则先查控制器/标签，不急着做反事实。

### W2：反事实接触 bank（第 3 周）

| ID | 任务 | 产出 | 验收 | 估计 |
|---|---|---|---|---|
| T3.1 | 验证 `reset_to_state`：reset 后 `block_pose`/`X_t` 与目标误差 | `reports/reset_check.md` | 误差 <1e-3；否则写 `set_state` | 1 天 |
| T3.2 | 接触原语 `(i,u,d,\tau)` 与 action 序列设计 | `primitives.py` | 能在环境中稳定执行接近+推动 | 1 天 |
| T3.3 | 反事实 bank：20–50 状态 × 30–50 接触 × 5 方向 | `rollouts.h5` | 3k–12.5k rollout，含失败/无接触 | 2–3 天 |
| T3.4 | 多值性统计：每个参考的可行接触数、误差方差、示范排名 | `reports/multivalued_stats.md` | 有分布图与结论 | 1 天 |
| T3.5 | `A_eff` 效果标签（跟踪误差软标签，多正例） | `labels.h5` | 同一参考多个正例；失败保留 | 1 天 |

**Go/No-Go（M3）**：若“每个参考平均多个可行接触，示范不总是第一”，继续 W3 的效果监督；若可行接触很少，转向标签噪声/控制器分析，不扩大反事实。

### W3：评测与失败分析（第 4 周）

| ID | 任务 | 产出 | 验收 | 估计 |
|---|---|---|---|---|
| T4.1 | top-k 反事实一致性评测 | `reports/topk_consistency.md` | 模型 top-k 中可行接触比例 | 1 天 |
| T4.2 | 闭环评测：成功率、覆盖率、换点次数、恢复率 | `reports/closed_loop.md` | 多初始状态、多 seed | 2 天 |
| T4.3 | 失败分析：接触点错/方向错/控制器错/参考不可行 | `reports/failure_analysis.md` | 按模块归因 | 1 天 |
| T4.4 | 论文图表：链路图、数据统计、基线对比、失败案例 | `figures/` | 可直接进草稿 | 2 天 |

**Go/No-Go（M4）**：有“接触预测 + 反事实一致性 + 闭环”三组结果；否则不写“方法有效”的结论。

### W4：写作与开源（第 5–6 周）

| ID | 任务 | 产出 | 验收 | 估计 |
|---|---|---|---|---|
| T5.1 | 论文提纲：问题、相关工作、方法、数据、实验、限制 | `outline.md` | 每节有主张与证据 | 1 天 |
| T5.2 | 草稿：先写方法与数据，再写实验 | `draft.md` | 三层声明分开 | 3–4 天 |
| T5.3 | 代码/数据整理：脚本、README、版本、许可 | `repo/` | 他人能按 README 复现 | 2 天 |
| T5.4 | 内部评审：对照 `flow-contact-review.md` 检查过度声明 | 评审记录 | 不出现“首次/最优”等未证实表述 | 1 天 |

### W5：扩展（P2，视结果决定）

| ID | 任务 | 触发条件 | 产出 |
|---|---|---|---|
| T6.1 | ManiSkill PushT 规模化/3D | 2D 结果稳定且有正面信号 | 3D 数据/基线 |
| T6.2 | ALOHA/三维成组接触 | 2D 结论清楚，且有合作资源 | 任务定义与预实验 |
| T6.3 | 真实二维推动校准 | 有硬件与标定条件 | 小样本真实 rollout |
| T6.4 | 跨执行器迁移 | 固定模型 + 换工具/控制器 | 迁移成本报告 |

---

## 3. 里程碑与 Go/No-Go

| 里程碑 | 时间 | 通过标准 | 不通过时 |
|---|---|---|---|
| **M0 回放门** | 第 1 周末 | ≥90% 测试 episode 对齐；单 episode 端到端可跑 | 切路径 B/C；不自欺 |
| **M1 数据门** | 第 2 周中 | 材料点/参考 flow/示范标签校验通过 | 先修数据，不训练 |
| **M2 基线门** | 第 2 周末 | B 稳定；C 不劣于 B；同控制器对照完整 | 查控制器/标签 |
| **M3 多值门** | 第 3 周末 | 有可复现的多值性统计；`A_eff` 可用 | 转向标签/控制器分析 |
| **M4 结果门** | 第 4 周末 | 接触预测 + 反事实一致性 + 闭环三组结果 | 不写“方法有效” |
| **M5 草稿门** | 第 6 周末 | 草稿 + 图表 + 代码可复现 | 延期，不硬投稿 |

---

## 4. 近两周日程（建议）

### 第 1 周

| 天 | 工作 |
|---|---|
| 周一 | T0.1 环境锁定；读 `gym_pusht/envs/pusht.py`；记录 state/action/contact/reset 语义 |
| 周二 | T0.2 seed 对齐测试（episode 0–9）；记录首帧/`observation.state` 误差 |
| 周三 | T0.3 决策；T0.4 单 episode 端到端回放 |
| 周四 | T1.2 材料点采样；与 `get_keypoints` 对齐 |
| 周五 | T1.3 参考 flow；可视化一个状态的 `X_t`/`X_ref` |
| 周末 | 写 `reports/replay_gate.md`，决定是否进入 206 条全量 |

### 第 2 周

| 天 | 工作 |
|---|---|
| 周一–周二 | T1.1 全量回放/自采；T1.4 `A_demo` |
| 周三 | T1.5 数据校验；修 NaN/对齐/split |
| 周四 | T2.1 固定控制器接口 |
| 周五 | T2.2 B 基线首轮 |
| 周末 | T2.3 C 基线；写 `baseline_results.md` |

---

## 5. 资源与分工

### 5.1 计算与存储

- 2D Pymunk 单次 rollout 很快，但 Python 循环是瓶颈；用多进程/向量化。
- 3k–12.5k rollout、`N=64`、`H=16`：数组量约 0.1–0.5 GB；206 episode 全量状态约 2–3 GB。
- 若扩到 1.2M rollout，预计 10 GB 级；先用小规模验证接口。

### 5.2 单人分工建议

- **数据/仿真**：环境锁定、回放、接触 bank、reset 验证。
- **模型/评测**：B/C 基线、选择器、top-k 一致性、闭环。
- **写作/整理**：数据卡、图表、README、限制声明。
- 若只有一人，按 W0→W1→W1.5→W2→W3→W4 顺序串行；不要并行开 3D。

---

## 6. 风险与缓解

| 风险 | 影响 | 缓解 |
|---|---|---|
| LeRobot 缺物体位姿，回放失败 | 无法复现示范 | seed 对齐 → 首帧位姿估计 → 自采示范 |
| `reset_to_state` 与传入值不一致 | 反事实状态偏移 | 直接设置 body 属性；写 `set_state` 并验证 |
| 碰撞回调只有计数 | 标签无法构造 | 替换 `_handle_collision`，记录 contact points/normals/impulse |
| LeRobot action 与 gym-pusht 语义不一致 | 回放发散 | 单 episode 对齐；检查坐标/缩放/顺序 |
| 反事实组合爆炸 | 计算/存储过大 | 先 3k–12.5k；分层采样；按需扩展 |
| 接触定位误差主导 | 模型结果不可解释 | 报告工具半径/采样密度/接触标签宽度敏感性 |
| 仿真接触与真实有域差 | 迁移失败 | MIT Push/OmniPush 校准；真实小样本 |
| 范围蔓延到 3D/ALOHA | 2D 没打通 | P2 必须等 M3/M4 通过 |

---

## 7. 交付物

### 7.1 数据

- `meta/env.json`：环境版本与参数；
- `states.h5`：状态、`X_t`、接触事件；
- `references.h5`：`X_ref`、构造方式、可行性；
- `rollouts.h5`：反事实接触与结果；
- `labels.h5`：`A_demo`、`A_eff`、`A_opt`；
- `training_view.parquet`：`(state_id, ref_id, i, t, A)`。

### 7.2 报告

- `reports/replay_gate.md`：回放门结果与决策；
- `reports/data_validation.md`：数据校验；
- `reports/multivalued_stats.md`：多值性统计；
- `reports/baseline_results.md`：B/C/随机/几何对照；
- `reports/topk_consistency.md`：反事实一致性；
- `reports/closed_loop.md`：闭环结果；
- `reports/failure_analysis.md`：失败归因。

### 7.3 论文/代码

- 论文提纲与草稿；
- 图表：链路图、数据统计、基线对比、失败案例；
- 可复现代码与 README；
- 限制与未验证事项清单。

---

## 8. 不做什么

- 不在回放门通过前训练接触模型；
- 不在 2D 基线稳定前开 ALOHA/3D；
- 不把示范接触当成“最优接触”；
- 不把 `flow_exec`、`flow_ref`、`flow_pred` 混用；
- 不声称“206 条示范已回放”，除非附代码、数据和日志；
- 不用最终成功率单独证明接触层有效；
- 不把“输出完整序列”说成“闭环”，也不把“滚动执行”直接称为 MPC。

---

## 9. 文档索引

| 文档 | 作用 |
|---|---|
| `flow-contact-review.md` | 问题定义、相关工作、Sim-to-Real、资源、A–D 路线、因果分析 |
| `flow-contact-data-plan.md` | 数据表结构、采集流程、验收标准、代码骨架 |
| `flow-contact-work-plan.md` | 本文；接下来 6–8 周的任务、里程碑、风险 |
| `related-work.md` | 28 篇论文一句话索引 |
| `project.md` | 课题定义与基础实验 |
| `proposal-pre.md` | 开题汇报稿 |
