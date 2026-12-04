# Flow → Contact 项目进度记录

整理日期：2026-12-01。

本文记录项目讨论中已经确认的接口、评估协议、数据方案和待验证事项。论文事实、项目现状和项目决策分别表述。相关工作引用沿用 `flow-contact-review.md` 的 R 编号。

## 0. 当前结论摘要

项目研究的核心接口是：给定物体当前状态和目标 Flow，预测物体表面候选点的接触分数。Contact 模型只输出接触分数，不输出推动方向、力度、距离或机器人 action。

接触分数本身没有唯一的物理真值。项目采用统一的固定接触探针检验候选点的实际效果。探针由接近、低速法向推进、固定物理时间和撤回组成，模型输出保持为点级分数。

单步 Flow 表示一个局部接触原语的参考运动区间。它不等于数据集的一帧，也不等于仿真器的一个物理子步。Flow 的时间窗口应与接触探针的物理时间对齐。

RHP 从主 baseline 中移除。当前 PushT 接口中的 RHP 是三维物体点云模型在二维环境中的工程适配，输入单个短时目标位姿，输出接触点、方向和推动距离。它可以保留为可视化原型，不能作为本项目的主要二维 Flow → Contact baseline。

## 1. Contact 的研究定义

### 1.1 项目接口

当前研究接口写为

$$
(s_t, R_t) \longrightarrow A_t,
\qquad A_t\in[0,1]^N,
$$

其中 `s_t` 是当前物体几何和状态，`R_t` 是目标 Flow，`A_t` 是当前物体边界采样点上的接触分数。

Contact 分数回答“哪些初始材料点值得尝试接触”。推动方向、推进距离、持续时间、接触保持和换点由固定控制器或后续接触计划处理。

### 1.2 接触点漂移

推动过程中，物体运动、滑动和有限工具几何都会使实际接触位置发生变化。候选点的语义固定为**初始接触点**。实际接触点的后续移动作为执行结果记录，不重新覆盖初始标签。

每个 rollout 应记录实际接触点在物体当前边界上的位置，并计算它相对于初始材料点的边界弧长漂移。需要报告接触建立误差、接触保持比例、平均漂移、最大漂移和接触跳转。

如果研究目标转向持续接触区域、接触持续时间或换点阶段，输出接口需要扩展为接触区间或接触计划。这属于后续问题。

## 2. 固定接触探针

### 2.1 推荐动作定义

设候选材料点的世界坐标为 $x_i$，外法向为 $n_i$，推动器半径为 $r$。固定探针采用以下流程：

```text
移动到 x_i - (r + δ)n_i
→ 建立接触
→ 沿初始内法向 -n_i 低速推进
→ 持续固定物理时间
→ 停止并撤回
```

所有候选点和所有模型共享相同的接近距离、推进速度、物理时间、撤回规则和碰撞检查规则。推动过程中不根据新接触点重新选择候选点，也不更新主评估中的推进方向。

### 2.2 力和速度的选择

当前 `gym-pusht` 使用推动器目标位置和 PD 控制，推动器是运动学 body。接触力和冲量由物理碰撞产生，不能直接作为恒定控制输入。因此第一阶段固定目标轨迹的速度和持续时间，并记录实际推动器轨迹和碰撞冲量。

如果未来改为动态推动器或力控制环境，再把固定力作为探针参数。当前环境不把碰撞冲量直接称为恒定推进力。

### 2.3 探针时间的选择

单步探针需要满足以下条件：

- 推动过程中主要保持一个接触模式。
- 不需要重新选择接触点。
- 物体产生可测的位姿变化。
- 接触漂移没有覆盖大面积边界。

时间过短会使物体运动接近数值噪声，时间过长会混入滑动、脱离、换点和多接触阶段。项目选择满足局部接触原语假设的最大时间窗口，而不是追求最短时间。

具体探针时间、推进速度和允许漂移需要通过小规模参数扫描确定。主实验锁定一组参数，另选一组参数做敏感性分析。

### 2.4 探针结果

对每个候选点 $i$ 执行固定探针，记录

$$
J_i = D\left(X_i^{\mathrm{exec}}, X^{\mathrm{ref}}\right),
$$

其中 $J_i$ 是实际 Flow 与参考 Flow 的误差。候选点的物理有效性由 $J_i$、接触建立、接触保持和安全执行共同决定。

## 3. Flow 的时间粒度

### 3.1 单步 Flow 的含义

单步 Flow 表示一个探针物理时间内的局部参考运动：

$$
\Delta t_{\mathrm{flow}} = \tau_{\mathrm{probe}}.
$$

它不要求等于数据集视频帧间隔，也不要求等于单个物理子步。材料点轨迹可以在这个区间内保存多个采样点，但 Contact 标签对应整个局部接触窗口。

### 3.2 Flow 生成要求

Flow 生成需要满足以下要求：

- 使用固定的物理时间基准和控制周期。
- 目标平移和旋转增量处于单个接触原语可实现的范围。
- 参考 Flow 保持刚体一致。
- 在接触模式变化、需要换点或需要多接触的位置进行分段。
- 对于没有候选接触能够实现的窗口，记录 `reference_infeasible`。

Flow 不需要被任意细化到每个物理帧。过粗的 Flow 会混合多个接触阶段，过细的 Flow 会导致运动信号过弱和标签受采样频率支配。

### 3.3 后续时序扩展

第一阶段采用单个局部 Flow 窗口预测当前接触分数。后续可以比较

$$
(s_t, \Delta X_t^{\mathrm{ref}}) \rightarrow A_t
$$

和

$$
(s_t, X_{t:t+H}^{\mathrm{ref}}) \rightarrow A_t.
$$

第二种接口增加未来 Flow 上下文，但仍然只输出当前接触分数。接触持续时间、换点和多接触计划属于更进一步的输出扩展。

## 4. 评估协议

### 4.1 Contact 层主指标

固定接触探针为所有模型提供相同的后续动作。Contact 层主要评价模型能否把低 $J_i$ 的候选点排在前面。

主指标包括：

- `NDCG@K`，评价多个有效接触的排序。
- `Normalized Regret@1`，评价 top-1 与候选集合最优接触之间的差距。
- top-1 探针成功率。
- 探针后的 Flow tracking error。
- 接触建立成功率。
- `Effective-contact Recall@K`。

接触漂移、接触保持比例、接触跳转和冲量作为诊断指标单独报告。暂时不把这些因素压成一个总分。

### 4.2 标签语义

`A_demo` 表示示范中实际发生过的接触，适合评价示范模仿。

`A_eff` 表示在固定探针和当前物理条件下，候选点实现目标 Flow 的有效程度，适合评价目标条件接触选择。

如果一个参考 Flow 在单个探针下不可实现，记录不可行标记，不把所有候选点直接作为负样本。

### 4.3 完整 PushT 评估

完整任务重复执行固定探针，并在每次执行后重新观测和重规划。需要报告任务成功率、最终覆盖率、整段 Flow 误差、重规划次数、接触切换次数和恢复率。

完整 PushT 结果用于验证 Contact 排序能否转化为任务收益。Contact 层结果和固定控制器能力需要分别报告。

## 5. Baseline 决策

### 5.1 RHP 的项目定位

当前 RHP 适配器使用二维嵌入调用三维 RHP 网络。它接收当前点云和一个短时相对位姿，输出接触点、方向和距离。它可以继续用于 PushT 可视化和工程接口检查，但不进入主要 baseline 表。

### 5.2 Baseline 筛选原则

本项目的 Contact baseline 优先使用已有二维系统或解析模型。baseline 的运行不依赖我们重新训练一个新的神经网络。

如果某项工作需要将三维模型重新改写、重新构造二维数据并重新训练，项目将其记录为方法适配或复现实验，不把它作为主要 baseline。三维工作只有在已有代码或模型能够通过确定性接口映射到 PushT，且无需重新训练时，才进入 baseline 候选。

### 5.3 二维优先候选

**Contact Optimization with Learning from Demonstration [R61]** 是当前最适合作为平面接触优化参照的工作。它显式优化接触位置、黏着、滑动、分离和接触面切换。可以在 PushT 动力学下对候选接触运行优化，并将负目标 Flow 误差转换为接触分数。该方法需要物理参数和优化配置，但不需要训练新的接触预测网络。

**Feedback Control of the Pusher-Slider System [R62]** 提供二维混合接触动力学和反馈控制参照。它使用摩擦锥、黏着/滑动/分离模式和模型预测控制，在已知物理参数下跟踪目标轨迹。它的原始任务不是 Contact 热图预测，因此适合作为物理可行性参照或候选接触 oracle，不作为直接的 Contact 分数 baseline。若要得到候选排序，需要枚举初始接触点、运行有限时域预测并将目标 Flow 误差转换成分数。

**Learning Contact Locations for Pushing and Orienting Unknown Objects** 是二维推动和接触位置学习的直接历史参照。它学习接触位置对平移和旋转效果的评分，但原始条件不完全等同于目标 Flow。已核验论文 PDF、作者 GitHub 账号及仓库搜索，没有发现这篇工作的官方代码、checkpoint 或训练数据发布。因此将其从 baseline 候选中移除，仅保留为二维相关工作参照。

MIT Push / OmniPush 是真实平面推动数据资源，可用于接触统计、摩擦校准和 sim-to-real 诊断。它本身不作为 Contact baseline。[R30]

### 5.4 三维候选的筛选结果

**ManiFoundation [R1]** 的输入输出结构最接近“目标运动 → 接触热图”，但将其改成二维 PushT 并重新训练属于项目自己的方法适配，不属于当前 baseline。它可以作为方法设计参考。

**HACMan [R3]** 的目标 Flow → 逐点 Q 值结构具有参考价值，但原始任务是 6D 非抓取操作，依赖三维点云和强化学习训练。二维重新训练后的版本作为方法适配记录。

**Where to Touch, How to Contact [R5]** 使用目标位移、接触位置和低层接触 MPC，结构上与项目相关，但高层策略需要三维仿真中的 PPO 训练，当前作为分层控制参考。

ContactFormer、BimArt 和 Surface Keypoint 主要处理人体或双手的时空接触场。它们适合参考时间建模和接触场表示，不能直接作为 PushT Contact baseline。

### 5.5 研究模型训练数据

重新训练的模型属于项目方法，不属于 baseline。若后续实现目标运动条件 Contact 模型，PushT 训练数据由两部分构成：

1. LeRobot PushT action replay，用于生成物体位姿、材料点轨迹和 `A_demo`。原始数据缺少物体位姿和接触信息，回放门需要先通过。
2. `gym-pusht` 反事实 contact bank，用于生成候选点、推进原语、实际 Flow、Flow 误差和 `A_eff`。

训练视图可以写为

$$
(P_t, N_t, X^{\mathrm{ref}}) \rightarrow A_{\mathrm{demo}}
$$

或

$$
(P_t, N_t, X^{\mathrm{ref}}) \rightarrow A_{\mathrm{eff}}.
$$

同一状态、参考 Flow 和所有派生 rollout 必须放在同一数据划分中，避免窗口和反事实样本泄漏。

### 5.6 其他相关工作参照

HACMan、ManiFoundation 和 Where to Touch 可以继续用于方法设计比较。它们的输入输出结构和训练信号要分别记录，不能将重新训练后的二维适配结果称为原论文 baseline。

## 6. 当前待验证事项

- 回放门能否可靠恢复 LeRobot PushT 的物体状态和接触事件。
- 固定探针的速度、物理时间和推进距离。
- 单个探针窗口内允许的接触漂移范围。
- 目标 Flow 的平移和旋转增量上限。
- 不同边界采样密度和推动器半径对接触定位误差的影响。
- 单接触可行窗口与需要换点或多接触窗口的比例。
- `A_demo` 与 `A_eff` 的有效接触集合是否存在明显差异。

## 7. 下一步执行顺序

1. 锁定 PushT 环境版本、控制周期和物理参数。
2. 选取少量状态，扫描探针速度、持续时间和推进距离。
3. 统计接触保持、接触漂移和局部 Flow 误差，确定主探针。
4. 生成单探针 contact bank，并标记不可行参考 Flow。
5. 实现固定探针控制器和 Contact 层评估脚本。
6. 再训练 `A_demo` 和 `A_eff` 两种目标下的二维目标运动条件模型。
7. 最后接入完整 PushT 闭环，报告任务层结果。

## 8. 二维接触位置工作接入调查

### 8.1 工作定位

`Learning Contact Locations for Pushing and Orienting Unknown Objects` 是二维推动和旋转中的接触位置学习工作。仓库现有摘要记录它通过真实推动试验收集局部和整体形状特征以及运动效果，学习接触位置对稳定平移和旋转的评分，再结合反馈控制完成先旋转、后平移的操作。[related-work.md](/home/ming/2026_Fall/CV/related-work.md:11)

它的接触输出更接近“给定操作类型下的接触效果评分”，论文直接使用形状特征和推动任务类型，而不是逐点目标 Flow。论文实验记录了 PR2、Kinect、六个家庭物体、163 次直线推动样本和 341 次旋转推动样本。论文文本没有提供训练数据、模型权重或代码下载入口。[论文 PDF](https://users.cs.utah.edu/~thermans/papers/hermans-ichr2013.pdf)

### 8.2 当前 PushT 代码已经具备的部分

- `PushTContactEnv` 能提供推动器和物体状态、轨迹以及 block–agent 碰撞点、法向、冲量和距离。[pusht_rhp_adapter.py](/home/ming/2026_Fall/CV/pusht_rhp_adapter.py:512)
- `tee_boundary_local()` 能生成 PushT T 形块的局部边界采样点和边界法向。[pusht_rhp_adapter.py](/home/ming/2026_Fall/CV/pusht_rhp_adapter.py:61)
- `transform_boundary()` 和 `pose_from_env()` 能把局部候选点变换到世界坐标，并读取当前物体位姿。[pusht_rhp_adapter.py](/home/ming/2026_Fall/CV/pusht_rhp_adapter.py:81)
- `PusherTransitPlanner` 能规划推动器到候选接近位置的无碰撞路径。
- `state_history` 和 `contact_events` 可以支持接触位置误差、接触保持和推动效果评估。

### 8.3 需要新增的接口

**候选点特征接口**

当前边界采样主要提供位置和法向。接入该工作还需要确认并实现论文所需的局部形状、整体形状、候选点弧长坐标、边缘或角点标记等特征。T 形块的角点法向不连续，需要规定角点采样和法向处理。

**操作目标接口**

论文摘要描述了稳定平移和旋转评分，以及先旋转后平移的反馈流程。当前 PushT 的 `ShortFlowPlanner` 直接生成一个混合 SE(2) 短目标。若要忠实接入，需要增加操作模式和阶段接口：

```text
TRANSLATE
ROTATE
ROTATE_THEN_TRANSLATE
```

或者将目标 Flow 转换为目标 twist，并明确平移评分、旋转评分和混合目标的组合规则。这个组合规则不能直接从论文摘要推断。

**Contact score backend**

当前适配器的预测接口绑定 RHP 的 `contact_point`、`orientation` 和 `push_distance`。需要新增只返回候选点分数的通用接口：

```text
current geometry + operation target
→ scores[N]
```

候选点选择、可达性过滤和固定接触探针应由下游模块完成。当前 `PlanarFlowGeometryBackend` 可以提供接口结构参考，但它是解析 Flow 启发式，不是该论文的实现。[pusht_rhp_adapter.py](/home/ming/2026_Fall/CV/pusht_rhp_adapter.py:853)

**固定接触探针接口**

选出候选点后，需要用统一的初始法向低速推动、固定物理时间和撤回规则执行。当前 `ContactAwareExecutor` 使用预测的方向和推动距离，不能直接作为 score-only 方法的执行器。需要将其拆成“分数选择”和“固定探针执行”两个接口。[pusht_rhp_visualize.py](/home/ming/2026_Fall/CV/pusht_rhp_visualize.py:197)

**接触点身份接口**

当前碰撞事件记录世界坐标接触点，但没有对应的材料点索引或边界弧长。需要把每个碰撞点投影到物体当前边界，记录最近候选点、弧长位置和漂移量，才能评价论文中的接触位置评分。

**效果评估接口**

需要从 `state_history` 和物体位姿恢复材料点 Flow，计算候选接触后的平移误差、旋转误差、目标 Flow 误差、接触建立和接触保持。论文的平移/旋转评分需要映射到项目的统一 `NDCG@K`、`Normalized Regret@1` 和局部探针成功率。

### 8.4 当前接入判断

论文 PDF 可访问，但论文方法、训练数据、模型权重和代码没有形成可复用的开源实现。作者 GitHub 的 `AffLearning` 仓库包含感知、跟踪、清理规划和 Pioneer 控制组件，没有发现本文的形状特征回归器或推动训练数据。[AffLearning](https://github.com/trhermans/AffLearning)

因此这项工作不进入 baseline 表。其二维接触评分、固定推动时间和反馈控制流程仍可作为相关工作分析对象。若以后要复现，所需的形状特征、SVR 回归器、PR2/Kinect 数据和推动控制器都需要自行重建。

## 9. Contact Optimization with Learning from Demonstration 接入调查

### 9.1 论文方法

该工作研究长时程平面非抓取操作，将推动任务写成带混合接触模式的最优控制问题。状态包括滑块位姿、推动器位置和速度，控制量是推动器加速度。每个接触面包含黏着、向上滑动、向下滑动和分离模式，分离模式允许切换接触面。[R61]

论文使用 DDP 求解轨迹优化，并提出三种示范使用方式：

- DS-DDP 将最接近目标的示范作为初始轨迹。
- DP-DDP 在代价函数中加入示范状态、接触面切换、推动器速度和加速度的软约束。
- WS-DDP 使用 DP-DDP 的结果初始化另一次 DDP，允许最终轨迹偏离示范并继续优化。

主方法是 DP-DDP 加 WS-DDP。论文在 100 个随机目标上报告离线规划成功率 85%，成功条件是位置误差小于 1 cm、角度误差小于 5°。这些结果评价的是目标位姿规划，不是接触分数预测。论文还在 PyBullet 和 Franka 实验中验证了有限数量的面切换任务。[扩展论文](https://arxiv.org/abs/2212.12814)

### 9.2 与 PushT 的差异

原论文针对带四个接触面的矩形滑块和圆形推动器。PushT 是带八条边和多个角点的 T 形多边形，当前环境使用 Pymunk、运动学推动器和位置目标 action。原论文的加速度控制、准静态极限面、摩擦锥和面切换模型不能直接复用。

原论文使用三条人工示范作为优化先验，示范包含 0、1 和 2 次面切换。PushT 适配需要重新定义示范轨迹的状态、控制量、接触面索引和切换时刻。

### 9.3 作为完整 PushT baseline 的工作项

1. **动力学模型**。为 T 形多边形实现每条边的局部接触坐标、摩擦锥、黏着/滑动模式、分离条件和面切换条件。角点需要单独处理。
2. **状态和动作适配**。将论文的物体位姿、推动器位置/速度和加速度控制映射到 `gym-pusht` 的状态和目标位置 action。需要决定使用解析动力学 rollout，或将优化轨迹转换成 Pymunk action。
3. **物理参数**。确定推动器半径、物体质量、推动器—物体摩擦、物体—桌面摩擦和支撑阻力，并验证解析模型与 Pymunk rollout 的误差。
4. **目标代价**。将终端位姿误差扩展为 PushT 的目标 Flow 或终端位姿代价，并保留控制平滑、速度、加速度和接触切换代价。
5. **示范轨迹**。构造 0、1 和 2 次接触切换的 PushT 推动示范，记录物体位姿、推动器状态、速度、加速度、接触面和切换时刻。示范用于优化初始化和软约束，不训练接触预测网络。
6. **优化器**。实现 DDP/反馈增益、DS-DDP、DP-DDP 和 WS-DDP，或使用等价的开源最优控制库重建这些接口。需要记录优化时间、收敛率和失败原因。
7. **执行器**。将 DDP 的推动器轨迹转换为 PushT action，并加入接近、脱离、反馈重生成和接触事件记录。
8. **完整任务评估**。在相同初始状态和目标集合上报告成功率、最终位姿误差、Flow tracking error、接触切换次数、优化时间和 rollout 失败率。

### 9.4 作为 Contact 层 baseline 的额外包装

论文原方法输出完整的推动轨迹和接触面切换计划，不输出当前项目定义的点级接触分数。若要把它用于 Contact 层排序，需要对每个候选初始接触点分别运行有限时域优化：

```text
候选初始接触点 i
→ DDP / 混合动力学优化
→ 目标 Flow 误差 J_i
→ score_i = -J_i
```

这会把它变成计算昂贵的候选接触 oracle。候选点数量、初始接触模式、示范选择和优化迭代次数都必须固定，否则分数比较会混入求解预算差异。

因此它更适合作为完整 PushT 的 physics-optimization baseline。若只评估 Contact 排序，必须明确报告它使用了动力学模型、示范轨迹和在线优化，并将结果与纯接触评分模型分开。

### 9.5 当前接入判断

该工作不需要训练神经网络，但需要重建混合动力学、示范先验、DDP 优化和执行器映射。对当前 PushT T 形任务而言，主要工作量集中在多边形接触几何、Pymunk 动作映射和模型参数校准。

它可以作为 P1 的完整流程物理优化参照。它暂时不适合作为第一版 Contact score baseline，除非先完成候选点枚举和固定优化预算的评分包装。

## 10. Feedback Control of the Pusher-Slider System 接口适配

### 10.1 论文控制器接口

该工作研究单点摩擦推动器控制平面滑块。滑块状态是二维位置和方向，接触点位置使用滑块局部坐标表示。推动器控制输入是接触坐标系中的速度

$$
u=[v_n,v_t]^{\mathsf T},
$$

其中 $v_n$ 是法向速度，$v_t$ 是切向速度。控制器使用准静态极限面和 motion cone 判断 sticking、sliding up 和 sliding down 三种接触模式，并在有限预测时域内比较三种 Family of Modes 方案，执行最优方案的第一步控制。[R62]

论文假设低速、单点接触和已知摩擦参数。原始实验使用平面滑块、金属杆推动器、Vicon 位姿反馈和 ABB IRB 120。论文目标是轨迹跟踪和目标位置跟踪，不输出物体表面 Contact score。[R62]

### 10.2 两边接口对照

| 接口层 | `gym-pusht` 当前接口 | Pusher-Slider 论文接口 | 适配工作 |
|---|---|---|---|
| 物体状态 | `[agent_x, agent_y, block_x, block_y, block_angle]`，像素坐标 | 滑块位姿、局部接触位置和相对运动 | 读取 `block.position`、`block.angle`，计算局部接触坐标 |
| 推动器状态 | 运动学圆，位置和速度可读 | 单点推动器的接触坐标速度 | 用圆形推动器中心和接触法向构造有效接触点 |
| 动作 | 世界坐标目标位置 `[x,y]` | 接触坐标系速度 `[v_n,v_t]` | 世界坐标速度积分成目标位置，再调用 `env.step` |
| 物体几何 | T 形两个 Pymunk polygon，8 个关键点 | 平面滑块和单个接触面 | 为 T 的每条边建立 active face 和局部坐标 |
| 动力学 | Pymunk 离散步、运动学推动器、PD 控制 | 准静态极限面和 motion cone | 标定摩擦/支撑参数，验证解析模型与 Pymunk rollout |
| 接触模式 | 碰撞回调和接触点事件 | sticking、sliding up、sliding down | 根据相对法向/切向速度实现模式判定 |
| 目标 | `goal_pose` 和 coverage | 直线参考轨迹或目标位置 | 构造目标位姿到局部参考轨迹的转换 |
| 控制频率 | 默认 `control_hz=10`，`dt=0.01` | 论文 MPC 离散步长约 `0.03 s` | 锁定控制频率并统一 MPC 步长 |
| 反馈 | 环境状态和碰撞记录 | 滑块位姿反馈和接触状态 | 建立每个控制周期的观测、求解、执行循环 |

### 10.3 可以直接复用的 PushT 部分

- `PushTContactEnv` 已经能够读取物体位姿、推动器位置/速度和碰撞事件。[pusht_rhp_adapter.py](/home/ming/2026_Fall/CV/pusht_rhp_adapter.py:512)
- `tee_boundary_local()`、`transform_boundary()` 可以提供 T 形边界点、法向和局部到世界的变换。[pusht_rhp_adapter.py](/home/ming/2026_Fall/CV/pusht_rhp_adapter.py:61)
- `tee_outline_local()`、`tee_boundary_faces()` 和 `tee_center_of_gravity_local()` 已按 `PushTEnv.add_tee(scale=30, length=4)` 的尺寸和 COG 约定实现。`active_tee_face()` 能返回边索引、端点、长度、弧长、切向、法向以及世界/局部坐标下的接触信息。[pusht_rhp_adapter.py](/home/ming/2026_Fall/CV/pusht_rhp_adapter.py:34)
- 现有 contact callback 可以支持模式判定和接触保持统计。
- `PusherTransitPlanner` 可以作为接触前的无碰撞接近规划器。

### 10.4 必须新增的适配模块

**1. 物体几何和 active face 模块**

基础几何接口已经完成。它为 T 形的每条边计算单位切向、外法向、边界区间和局部接触坐标。接触点接近角点时，active edge 使用确定性规则选择，法向改为角点到 gym 定义的 T 形 COG 的连线。论文的 motion cone 是按当前接触面定义的，后续仍需将这个接口接入模式判定。

**2. 圆形推动器到有效点接触的转换**

论文使用点推动器，PushT 使用半径 15 像素的圆形推动器。需要根据物体边界和圆形推动器的最近点计算有效接触位置、法向和切向，并在控制器中加入半径偏移。这个转换会影响摩擦锥和接触模式，必须单独验证。

**3. 世界坐标 action 到局部速度的转换**

控制器输出 $[v_n,v_t]$ 后，适配器需要：

1. 用当前接触面坐标变换到世界速度。
2. 按控制周期积分得到推动器目标位置。
3. 将目标位置送入 `env.step`。
4. 读取实际推动器速度，记录 PD 跟踪误差。

初版应锁定 `control_hz`、`dt`、`k_p` 和 `k_v`，不要同时改变控制器和动力学模型。

**4. PushT 动力学参数标定**

论文模型需要推动器—物体摩擦、物体—桌面摩擦、质量、几何尺度和极限面参数。Pymunk 的 friction、damping 和运动学 body 语义不能直接等同于论文参数。需要用固定方向和固定速度的短推动拟合物体平移/旋转响应，并记录解析模型和 Pymunk 的误差。

**5. Motion cone 和模式判定**

实现论文的 motion cone 边界，使用相对接触速度判断：

```text
inside motion cone  → sticking
above upper bound   → sliding up
below lower bound   → sliding down
```

接触丢失需要由 PushT 的碰撞事件和几何距离额外判断。论文原方法忽略 separation，PushT baseline 需要添加脱离和重新接触状态。

**6. MPC / Family of Modes 求解器**

实现有限时域二次代价、线性化动力学和三种 mode schedule：

```text
sliding up → sticking
sliding down → sticking
sticking throughout
```

每个控制周期求解三组候选，选取代价最低方案的第一步速度。需要记录求解时间、不可行 QP、mode 选择和预测代价。

**7. 目标 Flow 和参考轨迹模块**

论文主要跟踪直线和目标位置。项目需要将 `goal_pose` 或局部参考 Flow 转换为有限时域参考轨迹，并明确角度误差、位置误差和 Flow tracking error 的权重。第一版建议先验证纯平移和单一旋转目标，再扩展到混合 SE(2) 目标。

**8. 接触前后状态机**

论文控制器默认已经处于接触状态。PushT 需要在控制器外增加：

```text
TRANSIT → CONTACT_ACQUIRE → MODE_MPC → SEPARATE/RECONTACT
```

接触获取失败、意外碰撞和接触脱离都需要停止当前 MPC 解并重新初始化。

### 10.5 第一版 baseline 的边界

第一版 baseline 建议定义为：

```text
已知物体状态和物理参数
→ Pusher-Slider motion-cone MPC
→ PushT 目标轨迹跟踪
```

它是完整 PushT 的 physics-control baseline。它不直接输出 Contact score，也不作为 Contact 层的候选点排序模型。

如果后续需要将它用于 Contact 层，可以固定候选初始边界点，对每个点运行相同 MPC 预算，并用预测或实际 Flow 误差构造分数。这个包装需要单独报告候选枚举和优化成本。

### 10.5.1 固定 Contact → Action 后的 action 适配边界

Contact 模型之间的公平评测使用统一的 Contact → Action 执行器。这个执行器负责将选中的边界点转换为接近路径、初始内法向、固定速度、固定物理时间和 gym 的目标位置 action。所有 Contact 方法共享同一份实现，因此 action 转换不再是模型之间的比较变量。

Feedback Pusher-Slider 控制器的输出是局部接触速度 $[v_n,v_t]$，它不经过统一的 Contact → Action 执行器。若将 Feedback 控制器作为完整 PushT baseline 运行，仍需实现它自己的局部速度到 gym 目标位置 action 的转换，并单独报告该控制器的完整任务结果。

因此两种评测接口分别记录：

```text
Contact 层比较
Contact score → 统一固定探针 → gym action

Physics-control baseline
Feedback MPC velocity → 专用 action adapter → gym action
```

若将 Feedback 控制器包装成 Contact 候选排序器，还需要对每个候选初始接触点运行相同 MPC 预算，并把目标 Flow 误差转换为 score。该结果属于 physics oracle，不能直接与只输出 Contact 分数的模型混用。

### 10.6 适配验收顺序

1. 无接触时禁止 MPC 直接执行，验证接触获取和撤回。
2. 固定 T 形的一条边，验证 motion cone 模式判定。
3. 纯平移目标，比较解析模型和 Pymunk 的短时轨迹。
4. 加入滑动修正，验证单次扰动恢复。
5. 加入目标位姿跟踪，报告位置/角度误差和求解时间。
6. 最后处理 T 形边切换、接触脱离和完整 PushT 任务。

## 11. Feedback baseline 启动配置与当前实现

### 11.1 已确定配置

- `cvxpy` 和 `osqp` 加入运行依赖。
- 像素到米的转换固定为 `1 pixel = 0.002 m`。
- 主配置保留 `gym-pusht` 默认 `control_hz=10`、`dt=0.01`、`k_p=100`、`k_v=20` 和 `damping=0`。
- PushT 使用 `world_size=1024` 的无墙空间，目标中心同步到 `[512,512]`。
- 物体几何和角点法向使用前文实现的 gym 对齐接口。

### 11.2 已实现模块

- `PushTFeedbackEnv` 提供无墙、1024 像素工作空间。
- `PusherSliderModel` 实现极限面近似、motion cone 和三种接触模式动力学。
- `FamilyOfModesMPC` 实现三种 mode schedule 的有限时域 QP。
- `feedback_pusht_baseline.py` 实现接触获取、MPC 执行和基础 episode 统计。

### 11.3 当前验证状态

模型级 QP smoke test 已通过，三种 Family of Modes 可以在 OSQP/Clarabel 上求解。完整 PushT rollout 仍需完成物理参数校准、接触丢失后的重接触策略和目标轨迹调参，当前 episode 脚本的运行结果不能作为 baseline 性能结果。

### 11.4 当前 baseline 的 Flow 与 Action 语义

当前 Feedback baseline 已改为滚动短目标输入。每次从当前物体位姿和最终 `env.goal_pose` 通过与 RHP-pushT-gym 默认配置相同的 `ShortFlowPlanner` 生成最多 30 像素平移、10° 旋转的短时目标，再将这个短目标转换为 MPC 的质心参考轨迹。当前实现生成的是短时 SE(2) 位姿参考，不是材料点形式的 `N×T×2` `flow_ref`。[feedback_pusht_baseline.py](/home/ming/2026_Fall/CV/feedback_pusht_baseline.py:753)

仓库中的 RHP 集成由两部分组成：`ShortFlowPlanner` 生成短目标，RHP predictor 根据当前点云和短目标预测接触。Feedback baseline 当前直接复用 `ShortFlowPlanner`，没有调用 RHP predictor，因为 RHP predictor 的输出是接触点、方向和距离，并不生成短目标位姿。

baseline 现在也支持 `--flow-planner bitstar`。该模式复用 RHP 仓库中的 `BITStar2DPlanner` 生成物体路径和短目标，并将其地图边界扩展到 1024 像素无墙空间。默认 `linear` 模式仍使用 `ShortFlowPlanner`。

当前 Contact → Action 链路如下：

```text
目标位姿
→ 选择初始接触边
→ PusherTransitPlanner 规划接近路径
→ 接触事件确认
→ motion-cone MPC 输出 [v_n, v_t]
→ 预测下一时刻接触位置和圆形推动器中心
→ 转换为 PushT 目标位置 action
→ env.step() 由 PD 推动器执行
```

`choose_initial_contact()` 根据当前质心到目标的平移方向选择初始边，`predicted_pusher_target()` 将局部速度积分一个 MPC 周期并加入推动器半径偏移，最后传给 `env.step()`。[feedback_pusht_baseline.py](/home/ming/2026_Fall/CV/feedback_pusht_baseline.py:524)

每次短推动结束后，脚本使用短目标位姿构造临时目标区域，计算短步 coverage，并保存 `short_coverages`、`short_coverage_last` 和 `short_coverage_mean`。最终任务 coverage 仍然使用全局 `env.goal_pose`。

当前脚本是短时目标位姿条件的 physics-control baseline。它没有输出独立 Contact 分数，也没有使用材料点 Flow。Contact → Action 仍由 Feedback MPC 的局部速度和预测接触点转换完成。

### 11.5 接触点切换转移路径修复

2026-12-03 的运行暴露出一个 Contact → Action 适配问题。推动器前往新接触点时，转移规划器使用推动器半径加安全裕量检查碰撞，而原始接触前目标点只使用推动器半径加 6 像素的偏移。T 形内凹边的边中点沿法向移动后，还可能接近相邻矩形，因此目标点会落入膨胀碰撞区域。

当前实现做了三项修正：

1. 接触前目标点的外侧距离与转移规划器的安全裕量统一。
2. 沿 active face 采样多个候选接触位置，选择能够避开整个 T 形几何的候选点。
3. 每个短 Flow 按接触事件数量记录本次新接触，避免复用前一个短 Flow 的旧碰撞事件。

这类错误发生在推动器转移和接触建立阶段。BIT* 负责生成物体短目标，Feedback MPC 负责已经建立接触后的局部推动，两者均不直接执行这段转移路径。

验证命令如下：

```bash
python -m py_compile feedback_pusht_baseline.py pusht_rhp_adapter.py
python feedback_pusht_baseline.py \
  --flow-planner bitstar \
  --rhp-root third_party/Receding-Horizon-Pushing \
  --episodes 1 --seed 0 --max-steps 200 --max-replans 30
```

修正后 seed 0 可以执行满 200 个 MPC 步和 10 个短 Flow，状态为 `short_max_steps`，不再出现 `transit_failed`。全局 `success` 仍为 false，因为当前 200 步预算结束时物体尚未到达最终目标。线性短 Flow 和另一个 BIT* seed 的短 rollout 也通过了同一转移路径检查。

### 11.6 Feedback baseline 可视化和视频导出

`feedback_pusht_baseline.py` 现在支持 `--render` 和 `--video PATH`。可视化画面使用 1024 像素工作空间，叠加最终目标、当前短 Flow 目标、推动器转移路径、预测接触点、实际接触点、推动器目标位置、接触事件和 coverage。窗口支持 `Space` 暂停或继续，`Esc` 停止当前 rollout。

此前的 20 步预算 rollout 已导出到 `outputs/feedback_pusht_bitstar_seed0.mp4`。修正 body pose 选点并使用 40 步短 Flow 预算后的版本位于 `outputs/feedback_pusht_bitstar_seed0_corrected.mp4`，包含 2518 帧，帧率为 10 FPS，分辨率为 1024×1024。

### 11.7 选点和短步预算诊断

2026-12-03 的长 rollout 暴露出两个因素：原实现用当前 COG 位置和目标 body pose 计算接触方向，导致 body frame 和 COG frame 混用；每个短 Flow 固定只执行 20 个 MPC action，目标尚未完成时就进入下一个短目标。

当前已将接触方向计算统一到 body pose，并把单个短 Flow 的预算参数化为 `--steps-per-flow`，默认值为 40。Feedback 接口仍然使用 30 像素和 10° 的短目标，短目标达到局部位姿容差或 PushT coverage 阈值时提前结束。

修正后 seed 0 使用 40 步短 Flow 预算时，在 30 次重规划和 1200 个 MPC action 后到达约 `[454.6,472.4]` 的 body pose，最终 coverage 为 `0.324`。原先 20 步预算下的同一设置约为 `[428.9,407.7]`。这说明短步预算和 body pose 接入错误都会显著影响结果。

当前仍有一个模型适用性限制。Feedback 的准静态 motion-cone 模型假设接触模式稳定，PushT 的 T 形内凹边、接触面切换和 gym 的位置 PD 执行会产生模型未显式建模的误差。后续应分别做固定 active face 的纯平移测试和完整 T 形切换测试，将 action adapter 误差与模型误差分开报告。

### 11.8 基于目标 SE(2) Flow 的接触选择器

当前 baseline 已将固定平移方向选边替换为两阶段接触选择：

```text
8 条边 × 每边 5 个候选点
→ motion-cone 短时解析评分
→ 保留前 3 个候选
→ 完整 Family-of-Modes MPC 评分
→ 推动器转移路径可行性检查
→ 选择最终接触点
```

快速评分遍历三种接触模式和有限的法向、切向速度组合，比较候选接触在短时内对目标平移和旋转的 SE(2) 误差。完整评分调用 Feedback MPC 的 QP，最终选择的候选会复用其已经验证的 transit path。

实现位于 `fast_contact_se2_score()` 和 `select_contact_approach_for_flow()`。可视化状态栏现在显示选中的 face、快速评分和完整 MPC 评分。

2026-12-04 又修正了 shortlist 的边多样性问题。原实现按候选点排序后直接取前 3 个，5 个采样点可能全部来自同一条边，导致其他边没有进入完整 MPC 评估。当前 shortlist 先按不同 face 去重，再对前 3 条候选边做完整评分。纯水平目标的回归检查现在选择具有相反水平外法向的侧边，纯竖直目标选择相反竖直外法向的边。

同日进一步发现，按 motion-cone 快速评分取不同 face 仍可能排除目标平移法向最匹配的边。当前 shortlist 会强制加入内法向与目标平移方向最一致的候选，再补充快速评分最优的其他 face，最后统一进行完整 Feedback MPC 评分。replan 10 的目标位移主要向下时，修正前选择 face 4，修正后选择内法向指向右下的 face 5，短步 coverage 从约 `0.29` 提升到约 `0.64`。

### 11.9 接触点诊断标记修复

视频中的红色初始接触点原先保存为世界坐标。物体移动和旋转后，该标记保持在旧位置，造成接触点脱离物体的视觉假象。当前实现保存 body-fixed 接触坐标，并在每帧按当前物体姿态重投影。同时显示模型预测接触点和实际 Pymunk 接触点之间的误差。

replan 10–13 的诊断显示模型接触误差约为 0.7–2.1 像素，初始接触点相对物体的漂移可达到 20 像素以上。当前低短 Flow coverage 主要表现为物体位姿跟踪误差，接触保持本身仍然有效。相关显示实现位于 `FeedbackVisualizer.capture()` 和 `predicted_contact_and_pusher_target()`。

