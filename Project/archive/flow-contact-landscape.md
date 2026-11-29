# Flow → Contact：工作版图、社区资源与数据集构建

整理日期：2026-11-26。

范围：围绕本项目“给定物体期望运动，预测同一组材料点的接触分数”这一问题，整理五类相关工作的定义、当前完成度，以及可用的仿真器、bench 与数据。本文不是逐篇论文笔记；没有运行作者代码或复现实验。文中的 **「论文事实」**、**「项目现状」**、**「建议／分析」** 分开表述；参考编号对应文末来源表。

检索说明：2026 年的工作多为预印本，除标注“已核对原文/摘要”外，只核对了 arXiv 摘要或作者项目页；部分工作的代码、数据和实验设置尚未独立验证。

---

## 1. 结论摘要

1. **精确同构的问题在机器人操作里没有看到完全对应的公开工作。** 本项目的接口是同一组材料点、同一时间轴上的
   $$
   X\in\mathbb R^{N\times T\times d}\longmapsto A\in[0,1]^{N\times T},
   $$
   而现有工作大多只做“单步目标运动 → 单张接触热图”，或“整段人体运动 → 人体接触场”，或“语言/图像 → 接触区域”。
2. **最接近的三条线**：机器人里的单步运动条件接触（ManiFoundation、Receding-Horizon Pushing、HACMan、Where to Touch）；人体/动画里的整段运动到接触场（ContactFormer、BimArt、Surface Keypoint）；接触作为动作接口（CALAMARI、A0、ContactFlow、OmniContact）。
3. **社区有大量可渲染、可查询接触的仿真器与接触丰富 bench，但没有专门评测 flow→contact 的标准 benchmark。** PushT（gym-pusht / ManiSkill PushT）仍是本项目最合适的起点。
4. **数据集设计可以消除“只记录示范接触”带来的可避免选择偏差，但不能把多值逆问题变成函数。** 同一个 flow 可能由多个 contact 实现，同一个 contact 也可能产生多个 flow；正确目标是学习接触分布/排序，而不是唯一 contact 标签。
5. **如果只用示范回放构造数据，每条示范只给出一个 $(c,F)$ 观测，未记录同一 $F$ 下的其他可行 $c$，因此无法解决“默认 flow 只能对应所选 contact”的问题；必须引入反事实 rollout（同一状态、多个 contact、记录结果）才能把关系展开成多对多。**

---

## 2. 问题定义谱系

### 2.1 本项目的接口

完整序列版本：

$$
X\in\mathbb R^{N\times T\times d}
\longmapsto
A\in[0,1]^{N\times T}.
$$

- $X_{i,t}$ 是物体上同一个材料点 $i$ 在时刻 $t$ 的位置；点的身份跨时间保持一致。
- $A_{i,t}$ 是同一个点、同一时刻的接触分数；它表达“给定运动下各区域的接触偏好”，不是接触力、机器人动作或唯一正确接触点。
- 接触分数由独立控制器转化为可执行操作；预测质量与控制器能力应分别评价。

闭环版本是本项目的候选设计，不是某篇论文的原式：

$$
a_t=\pi_\theta\bigl(X_t^{\mathrm{obs}},X_{t+1:t+H}^{\mathrm{ref}},z_t\bigr),
\qquad a_t\in[0,1]^N.
$$

其中 $H$ 是向前看的参考长度，$z_t$ 是可选状态；每次只输出当前接触分数，执行后重新观测。

### 2.2 五类相关工作

| 类别 | 代表工作 | 条件输入 | 接触相关输出 | 学习信号 | 与本项目的关系 |
|---|---|---|---|---|---|
| **A. 运动条件接触合成** | ManiFoundation [R1]、Receding-Horizon Pushing [R2]、HACMan [R3]、HACMan++ [R4]、Where to Touch [R5] | 逐点目标运动 / 单步位姿变换 / 目标位移 | 逐点接触热图、接触概率、Q 值、接触位置 | 标注、仿真、RL | **最接近**，但多为单步或原语级 |
| **B. 目标位姿/力 → 接触** | V-MAO [R6]、UniContact [R7] | 关节目标位姿 / 目标 wrench | 多臂接触点分布 / 接触点 + 力 | CVAE、优化 | 接触逆问题，不含时序 flow |
| **C. 感知/语言 → 接触可供性** | Where2Act [R8]、VAT-Mart [R9]、CALAMARI [R10]、RoboPCA [R11]、A0 [R12]、AFUN [R13]、VRB [R14]、Robo-ABC [R15] | 图像/点云/语言/任务 | 逐点可操作性、接触 mask、接触点 + 姿态、接触后轨迹 | 仿真交互、人类视频、示范 | 回答“哪里能碰”，不回答“为这段运动该碰哪” |
| **D. 物体运动序列 → 人体接触场** | ContactFormer [R16]、BimArt [R17]、Surface Keypoint [R18]、HOI-Diff [R19] | 物体/人体运动序列、几何 | 逐帧逐点接触语义/距离场/位移场 | 人体数据、几何标签 | **时序结构最接近**，但不是机器人执行 |
| **E. 观测 → Flow + Contact 联合** | SurgFlow [R20] | 点云历史 | 未来位移 + 接触分数 | 手术视频 | 同点同时刻，但条件是观测而非参考 flow |
| **F. 接触作为动作/接口** | CALAMARI [R10]、ContactFlow [R21]、OmniContact [R22]、ContactMimic [R23]、ForceFlow [R24] | 接触 mask / 接触信号 / 力 | 控制动作或策略 | 示范、RL | 执行侧参照，不是预测侧 |

表中的“接近”不表示这些工作都解决同一个 $N\times T\times d\to N\times T$ 问题。尤其不能混淆以下接触语义：

| 输出语义 | 代表工作 | 它回答的问题 |
|---|---|---|
| 接触发生概率 / 热图 | ManiFoundation、Receding-Horizon Pushing、CALAMARI | 哪里发生过或哪里适合接触 |
| 动作价值 $Q$ | HACMan、HACMan++ | 从这里执行这个原语，长期回报如何 |
| 接触距离场 / 位移场 | BimArt、Surface Keypoint、SurgFlow | 表面点与手/工具/接触源的几何关系 |
| 二值 mask / 区域 | CALAMARI、RoboPCA | 当前图像里哪块区域应对准接触 |
| 接触力 / wrench | UniContact、ForceFlow | 接触应施加多大的力/力矩 |
| 接触点 + 接触后轨迹 | A0、AFUN | 先碰哪里，碰后往哪走 |

### 2.3 三个容易混淆的边界

- **ManiFoundation** 是最直接的“目标运动 → 接触热图”，但输出是单个热图（加力/接触后运动图），不是 $N\times T$ 序列；训练是 CVAE + MSE/KL，不是 Flow Matching [R1]。
- **Receding-Horizon Pushing** 最接近本项目的闭环接口：点云 + 单步目标位姿变换 → 逐点接触概率 + 推动方向/距离；但条件是单步变换，且额外预测执行参数 [R2]。
- **HACMan** 的 goal flow 是当前点到目标位姿对应点的位移，输出是逐点 Q 值，不是接触概率；Q 值混合了“接触效果”和“动作选择” [R3]。
- **CALAMARI** 把接触本身作为动作表示：语言 + RGB 历史 → 2D 接触 patch → MPPI 控制器维持接触；没有 object motion/flow 条件 [R10]。
- **A0** 是“任务 → 物体中心接触点 + 接触后轨迹”，层次化扩散，预训练用了约 100 万接触点；接近“where + how”，但不是 flow 条件 [R12]。
- **UniContact** 是“目标 wrench → 接触点 + 接触力”，不是“目标运动轨迹 → 接触序列”；更接近接触力综合/优化 [R7]。
- **BimArt / Surface Keypoint / ContactFormer** 的输入输出形式最像 $N\times T$，但对象是人体/双手，接触语义分别是位移场、距离场、身体部位类别，不能直接当成 PushT 的 $[0,1]$ 分数 [R16–R18]。
- **SurgFlow** 同点同时刻联合生成 flow 和 contact，但学习的是 $p(X,A\mid \mathrm{observations})$，不是 $p(A\mid X^{\mathrm{ref}})$ [R20]。
- **ForceFlow** 是接触力驱动的 flow-matching 策略，预测力而不是接触点；属于执行侧，不是 flow→contact [R24]。

---

## 3. 各条线做到什么程度

### 3.1 机器人：运动条件接触预测

**论文事实：**

- **ManiFoundation**：输入物体与机器人点云、逐点目标运动、物理属性和可选接触区域掩码；CVAE 生成接触热图及力/接触后运动图，再用摩擦、碰撞和关节约束优化机器人姿态。作者报告仿真/真实平均约 90% 成功率；但接触热图后还有姿态/力优化，不能只归功于热图 [R1]。
- **Receding-Horizon Pushing**：输入规范化点云和单步目标位姿变换；PointNet 多头输出每点接触概率、推动方向、推动距离；在 ManiSkill3 中随机推动采数，加权 BCE + 方向/距离 MSE；部署时检查未来可行性，只执行第一步。真实 60 次实验成功 40 次，失败多归因感知 [R2]。
- **HACMan**：goal flow 是当前点到目标位姿对应点的位移；actor 为每点输出连续运动参数，critic 输出 Q 值；改造 TD3 的混合离散—连续 RL；真实约 50% 成功率 [R3]。
- **Where to Touch, How to Contact**：输入物体规范坐标系中的关键点、到目标的逐点位移、逐点环境间隙；高层 PPO 选择接触位置和物体子目标，低层 ComFree-MPC 执行；已验证 sim-to-real，但依赖位姿估计、标定和底层参数调节 [R5]。
- **V-MAO**：面向多臂操作关节物体，用 CVAE 学习每个刚性部件上的接触点分布，条件包含已选臂的动作和物体几何；MuJoCo 中自动采数；Sawyer >80%、Panda >70% 成功率 [R6]。
- **UniContact**：给定目标 wrench，预测可行接触点与接触力；先在点云上分割可行接触区域，再按机器人描述、目标 wrench、物体点云和区域集预测接触点，最后用摩擦/稳定性约束优化并求逆解；构建了跨七种机械臂的百万级接触数据 [R7]。

**分析：** 这条线已经回答了“给定一个目标运动/位姿变换，哪里可以接触”。但：

- 条件多是**单步目标**，不是完整 $T$ 步参考轨迹；
- 输出多是**单张热图/概率**，不是逐时刻 $N\times T$；
- 接触语义各异，$Q$ 值、概率、力不能直接互换；
- 真实系统普遍需要下游优化器/控制器，接触层贡献与控制器贡献没有分开报告。

### 3.2 人体/动画：整段运动到接触场

**论文事实：**

- **ContactFormer**：输入下采样人体网格顶点位置序列；输出每帧每顶点的接触语义分布（含 void 类）；GNN-CVAE + 时间 Transformer，类别交叉熵 + KL；数据来自 PROXD，用场景 SDF 生成标签 [R16]。
- **BimArt**：输入物体逐帧几何/关节状态、全局运动、尺度；输出左右手各自的物体表面最近手部位移场；Transformer 条件 DDPM；ARCTIC 数据，接触目标由网格几何计算 [R17]。
- **Surface Keypoint**：Stage II 接收物体关键点轨迹、几何 BPS 和指令，生成时空接触距离场；先训练接触时间自编码器，再在潜空间用 rectified flow / Flow Matching 训练条件速度场；监督来自人体—物体运动序列和几何构造 [R18]。
- **HOI-Diff**：文本驱动生成人体/物体运动，其中 APDM 预测接触点/区域来条件化和修正运动 [R19]。
- **SurgFlow**：以当前/历史点云为条件，在同一物体查询点、同一未来时间上联合输出三维位移和 $[0,1]$ 接触分数；从立体手术视频离线提取监督；条件 Flow Matching 带权速度回归 [R20]。

**分析：** 这是目前**时序结构最接近**本项目的一类：输入是运动序列，输出是逐帧逐点接触表示。但：

- 对象是人体/双手/手术工具，不是机器人推动器；
- 接触表示是距离场、位移场或身体部位类别，不是单一 $[0,1]$ 接触分数；
- 没有机器人闭环执行证据；
- 训练目标是几何/运动合理性，不是“接触能否实现目标运动”。

### 3.3 接触可供性与接触作为接口

**论文事实：**

- **Where2Act / VAT-Mart**：从图像或点云预测逐点可操作性，为候选接触点生成夹爪姿态并评估成功率；在 SAPIEN + PartNet-Mobility 上训练，标准协议是 5 类训练、未见实例/类别测试 [R8,R9]。
- **CALAMARI**：语言 + RGB 历史 → 2D 接触 patch；去投影到点云后用 MPPI 生成维持接触、避免穿透的轨迹；作者报告零样本 sim-to-real，在可变弹性/几何/颜色物体上有效；局限是 2D 二值接触区域，难处理三维插入和不连续接触 [R10]。
- **RoboPCA**：RGB-D + 指令 → 接触区域 + 接触姿态；用 Human2Afford 从人类示范恢复场景级 3D 信息和末端朝向；扩散框架 [R11]。
- **A0**：层次化扩散，高层预测物体中心接触点和接触后轨迹，低层转成机器人动作；预训练约 100 万接触点（Pixmo-One-Point），再在标注轨迹上微调；在 Kinova/Franka 的四类任务上评估 [R12]。
- **AFUN**：RGB-D + 语言 → 任务条件功能 mask（where）+ 3D 接触后运动曲线（how）；汇总机器人、人类、仿真和真实扫描数据；报告接触点命中率和分割提升 [R13]。
- **VRB / Robo-ABC**：从人类视频提取手—物体接触点和接触后手腕轨迹，学习接触热图或通过语义对应迁移到新物体；Robo-ABC 报告跨类别抓取 85.7% 真实成功率 [R14,R15]。
- **ContactFlow**：用三维接触位置、接触位移和置信度作为视频世界模型的动作条件，投影到图像空间预测交互结果，并闭环验证 [R21]。
- **OmniContact**：用“稀疏关键身体轨迹 + 二值接触信号”构成 Contact Flow，作为人形机器人规划与执行的共享接口；在 Unitree G1 上做搬箱、推箱等任务 [R22]。
- **ContactMimic**：联合关键点目标和身体部位接触指令，通过接触奖励、接触标签和几何增强训练人形机器人 [R23]。
- **ForceFlow**：视觉 + 力/力矩输入的 flow-matching 策略，预测力信号并做接触力调节；不是接触点预测 [R24]。

**分析：** 这条线证明了“接触可以作为独立中间表示”，也提供了大量接触标签构造方法（人手接触、仿真交互、几何距离）。但它回答的主要是“哪里可以/适合交互”，而不是“为这段特定运动该选哪个接触”。CALAMARI 和 A0 最接近“接触作为接口”，但条件仍是语言/任务，不是 flow。

### 3.4 评估现状

**论文事实：**

- **EgoContact**：22.5K 个人类第一视角接触事件，每个事件包含接触前观测、语义意图、像素级接触位置；任务是给定接触前图像和意图，预测未来接触点。摘要报告现有方法经常连目标物体都定位不准；把该数据当 memory bank 后，抓取成功率从 14.2% 提到 31.2%（仿真）、16% 到 58%（真实）[R25]。
- **ContactBench 1.0**：8 类接触技能 → 36 个参考任务，40+ 可 3D 打印资产，每件有匹配仿真模型；纯视觉策略难以感知/响应接触，视觉-触觉策略也没有显著提升 [R26]。
- **AffordSim**：从自然语言指令预测开放词汇 3D 可供性，映射到物体表面，采样抓取并用运动规划检查；50 个任务、5 种本体、500+ 物体；轨迹采集达到人工标注基线的 93%（可供性关键任务）和 89%（困难组合任务），零样本真实 Franka FR3 平均 24%；代码/数据可用性未确认 [R27]。
- **RoboAfford**：819K 图像、1.9M QA，涵盖物体可供性识别、预测和空间可供性定位；是 VLM 可供性 bench，不是物理接触 bench [R28]。
- **OnTimeBench**：MuJoCo + RoboSuite，14 个动态任务，观测、场景运动和动作执行共享物理时钟；用于评测策略在自身推理延迟下的表现 [R29]。

**分析：** 目前没有一个 bench 同时满足：

1. 输入是物体点轨迹/参考 flow；
2. 输出是同一组点的逐时刻接触分数；
3. 有反事实接触标签或可验证的接触效果；
4. 在固定控制器下评测闭环任务表现。

EgoContact 最接近“接触点预测 bench”，但它是 2D 像素、人类手、单帧预测；ContactBench 最接近“接触丰富策略 bench”，但没有逐点接触标签。这个空白正是本项目可以填充的部分，但需要自己构造数据和评测协议。

### 3.5 成熟度评估

| 维度 | 现状 | 代表工作 | 缺口 |
|---|---|---|---|
| 空间定位 | 逐点热图/区域已经可用 | ManiFoundation、Where2Act、CALAMARI | 工具半径、采样密度、接触定位误差常被忽略 |
| 时间建模 | HOI 有整段序列；机器人多为单步 | BimArt、Surface Keypoint、RHP | 机器人 $N\times T$ 接触预测很少 |
| 接触语义 | 概率、Q 值、距离场、mask、力并存 | 见 §2.2 | 无法横向比较，缺少统一标签定义 |
| 监督来源 | 人手接触、仿真碰撞、RL 回报、wrench 优化 | VRB、RHP、HACMan、UniContact | “发生过的接触”≠“最优接触”；反事实标签稀缺 |
| 执行闭环 | 模块化系统已有验证 | CALAMARI、RHP、Where to Touch | 接触层贡献与控制器贡献很少分开报告 |
| 跨物体/本体 | 早期 | Robo-ABC、UniContact、ContactFlow | 缺少“同一 flow→contact 模型换执行器”的标准评测 |
| 评测 | 任务成功率为主 | Diffusion Policy 等 | 接触预测质量、排序、校准报告不足 |

---

## 4. 社区资源：仿真器、bench 与数据

### 4.1 可直接用的仿真器

| 资源 | 类型/渲染 | 接触相关能力 | 对本项目的适用性 |
|---|---|---|---|
| **gym-pusht** [R38] | 2D Pymunk，俯视渲染 | 精确物体位姿、碰撞回调、离散物理步 | **最直接**：官方 PushT，适合构造 `flow_exec`/接触标签；轻量、可复现 |
| **ManiSkill3 + PushT** [R39,R40] | 3D SAPIEN/PhysX，GPU 并行，RGB-D/点云 | `get_pairwise_contact_forces`、`get_net_contact_forces/impulses`、`get_contacts`；`PushT-v1` 用 panda_stick，100 步，90% 覆盖率成功 | 适合扩到 3D/多物体/大规模采数；比 gym-pusht 重 |
| **MIT Push / OmniPush** [R30] | 真实平面推动数据 | >100 万次推动、11 种物体、4 种表面；记录 tip/object pose、力/力矩、渲染图；OmniPush 扩到 250 物体 + RGB-D | **最值得关注的真实推动数据**：可做接触统计、sim-to-real、摩擦/质量辨识；但不是 T 块任务 |
| **PushWorld** [R31] | 2D 网格，简化物理 | 200+ 推动谜题，PDDL + Gym；工具、可移动障碍 | 适合规划/长时换点研究，不是连续接触动力学 |
| **Where2Act / PartNet-Mobility / SAPIEN** [R8,R41] | 3D SAPIEN，RGB/点云 | 逐点 push/pull 可操作性，15 类关节物体 | 可供性 bench 的标准测试台；任务是关节物体，不是平面推动 |
| **RoboSuite / MuJoCo** [R42] | 3D MuJoCo | 接触力/接触点可查询；Push、PegInsert 等任务 | 通用接触丰富仿真；PushT 需自己搭 |
| **Isaac Lab / Genesis / MuJoCo Playground / MJX** [R43–R45] | GPU 并行 3D | 接触丰富、可大规模采数 | 适合规模化/RL/域随机化；生态和接触标签接口各不同 |
| **RLBench / CoppeliaSim、panda-gym、LIBERO、BEHAVIOR-1K/OmniGibson** [R46–R49] | 3D 可视化仿真 | 标准操作任务、接触查询 | 作为对照/扩展；不是 flow→contact 专用 |
| **DexLab** [R32] | 多引擎接触实验平台 | MuJoCo/Genesis/PhysX/Drake 接触一致性诊断 | 如果关心“仿真接触是否可信”，值得看；仅仿真 |

### 4.2 推动/接触任务 bench

| 资源 | 内容 | 与 flow→contact 的关系 |
|---|---|---|
| **PushT（gym-pusht / ManiSkill）** [R38,R40] | 2D Pymunk 与 3D SAPIEN 两个版本；T 块推动到目标区域 | 项目基础任务；2D 版适合精确标签，3D 版适合规模化和 3D 扩展 |
| **MIT Push / OmniPush** [R30] | 真实平面推动，百万级 pushes | 接触统计、摩擦/质量辨识、sim-to-real 校准 |
| **PushWorld** [R31] | 网格推动谜题，工具和可移动障碍 | 长时规划、换点、工具使用；不是连续接触 |
| **Where2Act / PartNet-Mobility** [R8,R41] | 关节物体逐点 push/pull 可供性 | 可供性/接触点预测的标准 bench；不是平面推动 |
| **ContactBench 1.0** [R26] | 8 类接触技能、36 任务、40+ 可打印资产 | 接触丰富策略评测；不是逐点接触标签 |
| **OnTimeBench** [R29] | 14 个动态任务，共享物理时钟 | 执行延迟下的接触时机；可借鉴其评测设计 |
| **DexLab** [R32] | 接触求解器诊断 | 仿真物理可信度；不是任务 bench |

### 4.3 接触/可供性数据与索引

| 资源 | 内容 | 用途 |
|---|---|---|
| **EgoContact** [R25] | 22.5K 人类第一视角接触事件；接触前图 + 意图 → 像素接触点 | 最接近“接触点预测 benchmark”；可借鉴任务定义和评测 |
| **AffordSim** [R27] | 50 任务、5 本体、500+ 物体的可供性数据生成器 | 数据生成思路；代码/数据可用性待确认 |
| **RoboAfford** [R28] | 819K 图像、1.9M QA 的 2D 可供性 bench | VLM 可供性预训练/评测；不是物理接触 |
| **3D AffordanceNet / OpenAD / SceneFun3D** [R33–R35] | 3D 可供性分割、开放词汇可供性、场景功能理解 | 表示学习/预训练；不提供机器人接触执行 |
| **RoboTrack** [R36] | 真实机器人操作点跟踪 bench + 15M 仿真轨迹 | 从真实视频提取 $X$ 的工具/bench |
| **人手接触数据（GRAB、ContactDB 等）** [R51] | 手—物体接触、姿态、网格 | 接触先验预训练；与机器人工具接触有域差 |
| **Awesome-Affordance-Learning** [R37] | 社区维护的可供性论文/数据索引 | 持续跟踪新工作 |

### 4.4 PushT 选型建议

以下是项目建议，不是论文结论：

1. **基础实验继续用 gym-pusht**：2D、精确状态、碰撞回调、轻量，最适合验证标签构造、控制器接口和 B/C 路线。
2. **规模化和 3D 扩展用 ManiSkill PushT**：GPU 并行、点云观测、接触力/冲量 API，适合生成反事实接触 bank；但要注意其 T 块物理参数和成功判定与 2D 版不同，不能直接混用数据。
3. **真实接触统计用 MIT Push/OmniPush**：不直接训练 T 块模型，但可以用来校准摩擦、接触位置、推动效果分布；如果要做真实二维推动，这是最相关的公开数据。
4. **评测协议借鉴 EgoContact/ContactBench/OnTimeBench**：分别报告接触点定位、接触丰富策略表现、执行延迟下的表现，不要只报一个端到端成功率。

---

## 5. 与现有两份综述的增量

现有 `flow-contact-sim2real-review.md` 和 `flow-contact-related-work.md` 已覆盖 ManiFoundation、RHP、HACMan、Where to Touch、Where2Act、VAT-Mart、VRB、General Flow、Im2Flow2Act、FlowBot3D、ContactFormer、BimArt、Surface Keypoint、SurgFlow、Diffusion Policy 等。本文新增或补强的部分：

| 工作 | 新增内容 | 对本项目的意义 |
|---|---|---|
| CALAMARI [R10] | 接触本身作为动作表示；语言 + RGB → 接触 patch → MPPI | “接触层 + 独立控制器”的早期完整范例 |
| A0 [R12] | 接触点 + 接触后轨迹的层次化接口；百万接触点预训练 | “where + how”接口的最新参照 |
| AFUN [R13] | 功能 mask + 3D 接触后运动曲线 | 接触点与后续运动的联合表示 |
| UniContact [R7] | 目标 wrench → 接触点 + 力；跨七种机械臂 | 接触合成的统一建模；跨本体接触数据 |
| V-MAO [R6] | 多臂关节物体的接触点分布 | 多接触协同的早期参照 |
| Robo-ABC [R15] | 人类视频接触点 → 语义对应迁移 | 跨类别接触先验；接触标签从人手来 |
| HACMan++ [R4] | 原语类型 + 接触位置 + 连续参数的离散—连续动作 | 接触点与动作原语联合选择 |
| EgoContact [R25] | 接触点预测 bench；现有方法仍很弱 | 评测协议和“接触点很难”的证据 |
| ContactBench [R26] | 接触丰富策略 bench；视觉策略难以感知接触 | 接触感知仍是瓶颈 |
| AffordSim [R27] | 任务条件可供性数据生成 | 数据生成思路 |
| PushWorld [R31] | 网格推动规划 bench | 长时换点/工具使用 |
| MIT Push/OmniPush [R30] | 真实平面推动百万级数据 | 接触统计和 sim-to-real |

---

## 6. flow-contact 数据集构建

### 6.1 设计目标

数据集要支持三种不同的监督，不能混成一个标签：

1. **示范接触监督**：示范中哪里发生过接触（`A_demo`）。它回答“人/专家怎么做”，不回答“什么接触能实现目标 flow”。
2. **效果监督**：给定参考 flow，哪些接触能实现它（`A_eff`）。它需要反事实 rollout 或前向模型。
3. **排序/最优监督**：在多个可行接触中，哪个代价更低、更稳（`A_opt`）。它需要代价函数和候选搜索。

项目现状：`project.md` 声称已回放恢复 206 条示范并提取碰撞信息，但工作区没有对应代码、数据产物或评测日志；本文不把这一陈述视为已独立复现的结果。下面给出的是**建议的数据设计**，不是已完成的数据集。

### 6.2 数据单元

建议把数据集组织成五张表，而不是一个 `(flow, contact)` 对。

这里的“表”是**逻辑 schema**，不是仿真器或原始数据集直接提供的五张表：`episode`/`state` 主要由原始日志抽取和派生，`reference` 由任务目标构造，`rollout` 由示范回放或反事实执行生成，`label` 由计算得到。实际存储可以是一个 HDF5 的五个 group、五个 Parquet 文件或一个关系数据库，不要求物理上拆成五个文件。

**五张表不是五个网络输入。** 模型的训练视图只需要：

$$
(\text{state 的几何},\ \text{reference 的 flow})\longrightarrow \text{label 的 }A.
$$

`episode` 和 `rollout` 是数据治理、标签生成和评测的支撑表，不直接喂给网络。如果只做示范监督，可以压成一张 `(state_id, ref_id, i, t, A_demo)` 表；`rollout` 只有在构造 `A_eff`、反事实一致性评测和失败分析时才需要。五张表的价值是让“目标 flow、执行结果、接触标签、物理条件”彼此可追溯，而不是增加模型输入。

#### `episode`

| 字段 | 含义 |
|---|---|
| `episode_id` | 唯一标识 |
| `object_asset` | 物体网格/形状 ID |
| `initial_pose`, `goal_pose` | 初始与目标位姿 |
| `physics_params` | 摩擦、质量、阻尼、工具半径等 |
| `sim_version`, `seed` | 仿真版本与随机种子 |
| `split` | train/val/test/OOD |

#### `state`

| 字段 | 含义 |
|---|---|
| `state_id`, `episode_id`, `t` | 状态标识 |
| `X_t` | $N\times d$ 材料点位置 |
| `normals` | $N\times d$ 法向 |
| `pusher_pose` | 推动器位姿 |
| `contact_state` | 当前接触状态（无接触/黏着/滑动） |

#### `reference`

| 字段 | 含义 |
|---|---|
| `ref_id`, `state_id` | 参考流标识 |
| `H` | 前瞻步数 |
| `X_ref` | $N\times H\times d$ 参考位置 |
| `construction` | `rigid_interp` / `demo_future` / `tracker` / `planner` |
| `feasible` | 是否物理可行（由仿真/规划检查） |

#### `rollout`

| 字段 | 含义 |
|---|---|
| `rollout_id`, `state_id` | rollout 标识 |
| `contact` | 接触原语 $c=(i,u,d,\tau)$：点、方向、距离、时长 |
| `physics_params` | 本次 rollout 的物理参数 |
| `X_exec` | $N\times H\times d$ 实际产生的物体运动 |
| `contact_events` | 接触点、法向、冲量、接触模式 |
| `outcome` | 跟踪误差、成功率、代价、是否不安全 |
| `source` | `demo` / `sim_counterfactual` / `real` |

#### `label`

| 字段 | 含义 |
|---|---|
| `label_id`, `state_id`, `ref_id`, `i`, `t` | 标签位置 |
| `score` | $[0,1]$ 接触分数 |
| `label_type` | `demo_contact` / `counterfactual_success` / `model_based` |
| `margin` | 与阈值的距离或排序边距 |

关键点：**`reference` 与 `rollout` 分开存**。参考 flow 是由任务目标构造的，不是 rollout 实际产生的那条 flow；否则就会把“执行结果”当成“目标”。

#### 公开数据集的可用边界

现有公开数据集大多只覆盖“原始观测/示范”层；本项目需要的“参考 flow + 同一材料点逐时刻接触标签 + 反事实结果”层通常不直接提供。

| 公开数据 | 直接提供 | 还缺什么 | 能否直接用 |
|---|---|---|---|
| **LeRobot PushT**（`lerobot/pusht`） | 图像、机器人状态、action、episode 索引 | 材料点轨迹、接触标签、参考 flow、反事实结果 | 只能作为示范原料；需在固定版本仿真中回放，才能得到物体位姿和碰撞事件 |
| **ManiSkill PushT** [R40] | 仿真状态/action、GPU 接触查询 | 材料点采样、`X_ref`、逐点标签、反事实 bank | 可在仿真中派生，但不是现成数据集 |
| **MIT Push / OmniPush** [R30] | 真实物体/推动器位姿、力/力矩、图像 | T 块任务、目标 flow、逐点接触分数、反事实 | 适合接触统计和 sim-to-real 校准，不是本项目训练集 |
| **ALOHA 插入示范**（`lerobot/aloha_sim_insertion_human`） | 机器人状态、图像、action | 物体点轨迹、接触标签、参考 flow | 3D 扩展的原始示范；需大量处理，且不能默认机器人状态是物体位姿 |
| **GRAB / ContactDB** [R51] | 人手—物体接触、姿态、网格 | 机器人推动、物体 flow、执行结果 | 只能做接触先验预训练，域差明显 |
| **EgoContact** [R25] | 2D 像素接触点、意图 | 3D 物体点、机器人 action、参考 flow | 可借鉴评测，不是训练数据 |
| **Where2Act / PartNet-Mobility** [R8,R41] | 仿真交互、逐点可操作性 | PushT 任务、flow 条件、逐时刻标签 | 可供性预训练/对照，不是同任务数据 |
| **ContactBench** [R26] | 接触丰富任务与可打印资产 | 逐点接触标签、参考 flow | 评测/资产参考，不是训练集 |

结论：

- **原始层可以直接用**：LeRobot PushT、ManiSkill PushT、MIT Push/OmniPush 等可以作为示范、状态、接触事件和真实统计的来源。
- **参考层不能直接用**：`X_ref` 必须由任务目标构造，公开数据不会提供“每个状态对应的目标 flow”。
- **标签层不能直接用**：逐点逐时刻接触分数、`A_eff` 和反事实结果都要从回放/仿真/实验中派生；公开数据最多提供“发生过的接触”或力/力矩。
- **反事实层基本没有**：没有公开数据集会为同一个 `(state, X_ref)` 提供多个备选 contact 的执行结果；这正是上一轮“单一 contact 默认”问题的根源，只能自己采。

因此，如果目标只是“示范接触模仿”基线，公开数据加上固定版本仿真回放可以构造出可用数据集；如果目标是“接触是否有效、示范 contact 是否只是众多可行解之一”，公开数据不够，必须补反事实 rollout。

### 6.3 采集流程

#### 阶段 0：示范回放与核验

- 固定环境 revision、物理步长、控制频率、初始化和 action 语义。
- 回放 206 条示范，记录物体位姿、材料点轨迹、碰撞点/法向/冲量。
- 核验：位姿误差、接触时间对齐、法向方向、无接触阶段是否保留。
- 产物：`flow_exec`、`A_demo`、示范接触事件。

#### 阶段 1：构造参考 flow

- 从初始位姿到目标位姿做 SE(2)/SE(3) 插值，采样材料点，得到 `X_ref`。
- 同时保留示范未来轨迹作为另一种参考（`demo_future`），但单独标记。
- 用仿真/规划检查参考是否物理可行；不可行的参考单独标记，不删除，用于研究“不可实现参考”下的行为。
- 注意：插值本身不保证物理可行；位置与旋转应先插值，再生成点轨迹。

#### 阶段 2：反事实接触 bank

这是解决“单一 contact 默认”的核心步骤。

- 在每个选定的 `state`，采样 $K$ 个接触点：均匀表面点 + 角点/边缘 + 示范接触点 + 随机点。
- 每个点采样 $M$ 个方向：内法向 ± 角度范围；$L$ 个距离/时长。
- 在仿真中执行，记录所有结果，包括失败、无接触、滑动、翻转。
- 对物理参数做网格/随机化：摩擦、质量、阻尼、工具半径。
- 产物：同一 `state` 下多个 `(contact, X_exec, outcome)`，形成多对多关系。

#### 阶段 3：真实校准子集

- 在真实平面推动系统上执行一个小型接触 bank（例如 100–300 次），记录位姿、接触事件、工具轨迹。
- 用于校准仿真接触统计，不要求覆盖全部接触空间。
- 如果真实接触不可直接观测，用视觉/力/运动残差估计，并明确标注估计方式。

#### 阶段 4：标签构造

- **示范标签**：碰撞点投到边界，按距离构造软标签；无接触时为零；接触区域宽度结合工具尺寸、采样密度和定位误差。
- **效果标签**：对每个 `(state, X_ref)`，计算每个 rollout 的跟踪误差 $D(X_{\mathrm{exec}},X_{\mathrm{ref}})$；低于阈值的接触为正，按误差构造软分数：
  $$
  y=\exp\left(-\frac{D(X_{\mathrm{exec}},X_{\mathrm{ref}})^2}{2\sigma^2}\right).
  $$
- **排序标签**：同一 `(state, X_ref)` 下，按代价对接触排序；可用 pairwise ranking loss。
- **多正例**：同一参考 flow 下所有可行接触都保留为正，不做“唯一正确点”的硬标签。
- **失败样本**：保留失败/不可达/不安全样本，作为负例或低分样本。

#### 阶段 5：划分与防泄漏

- 按完整 episode/初始状态划分，不按窗口随机划分。
- 同一状态派生的所有反事实 rollout、同一参考的所有候选接触放在同一划分。
- OOD 划分按物理参数、工具半径、物体形状、参考 flow 来源分别构造，不要混成一个“OOD 平均”。
- 记录每个划分的覆盖统计：每个参考有多少可行接触、每个接触的结果方差。

#### 阶段 6：元数据与版本

- 仿真器版本、commit、物理步长、控制频率、随机种子。
- 数据采集策略 $\pi(c|s)$ 或采样分布；如果非均匀，记录 propensity。
- 接触标签的聚合区间（视频帧/控制步/物理子步）。
- 所有派生数据的生成脚本和参数。

### 6.4 规模估算

以 PushT 为例（建议值，不是实验结果）：

| 规模 | 状态数 | 接触/状态 | 方向/接触 | 时长/方向 | rollout 数 | 用途 |
|---|---|---|---|---|---|---|
| 最小可行 | 50 | 50 | 5 | 1 | 12,500 | 验证接口、标签、控制器 |
| 中等 | 500 | 100 | 8 | 3 | 1,200,000 | 训练接触选择器/前向模型 |
| 真实校准 | 20 | 10 | 5 | 1 | 1,000 | sim-to-real 接触统计 |

2D Pymunk 单次 rollout 很快，但 Python 循环仍是瓶颈；ManiSkill3 的 GPU 并行更适合百万级。真实数据只做校准，不追求覆盖。

### 6.5 评价协议

建议分开报告四类指标：

| 层次 | 指标 | 说明 |
|---|---|---|
| 接触预测 | precision@k、可行接触召回、校准误差、排序相关性 | 与反事实成功标签比较，不只看示范热图 |
| 反事实一致性 | 模型 top-k 中是否包含仿真验证可行的接触 | 直接检验“模型是否学到了可实现的接触”，而不是复现示范 |
| 闭环任务 | 成功率、覆盖率、跟踪误差、换点次数、恢复率 | 固定控制器，多初始状态、多随机种子 |
| 迁移成本 | 真实交互数、标定/调参时间、控制器改动 | 支撑“低成本迁移”主张 |

其中**反事实一致性**是本文建议新增的关键指标：对留出的 `(state, X_ref)`，用仿真执行模型推荐的 top-k 接触，报告其中可行接触的比例。它比“接触热图与示范的 IoU”更能说明模型是否真的在做 flow→contact。

如果采用短段预测、滚动执行，预测时域与执行时域的解耦可参考 Diffusion Policy [R50]；但它是动作块，不是接触块，替换输出后仍需重新定义标签、控制器接口和无接触/换点阶段。

---

## 7. “倒置因果”与“单一 contact 默认”

### 7.1 形式化

设：

- $s$：状态（物体几何、位姿、推动器状态、物理参数）；
- $c$：接触原语，至少包含接触点、方向、距离/时长；只给点不给动作是不完整的；
- $F$：执行后产生的物体运动（材料点轨迹）；
- $F^{\mathrm{ref}}$：由任务目标构造的参考运动；
- $\pi(c\mid s)$：数据采集策略；
- $P_\theta(F\mid s,c)$：物理/仿真前向分布，$\theta$ 包含摩擦、质量等。

数据采集产生：

$$
c\sim\pi(c\mid s),\qquad F\sim P_\theta(F\mid s,c),\qquad
\mathcal D=\{(s_i,c_i,F_i)\}_{i=1}^{n}.
$$

训练 flow→contact 的判别模型，实际上是在估计：

$$
q(c\mid s,F)\approx P(c\mid s,F)
\propto P_\theta(F\mid s,c)\,\pi(c\mid s).
$$

这就是贝叶斯反演。**从 $P(F\mid c)$ 的样本学习 $P(c\mid F)$ 本身不是因果错误**；真正的问题是：

1. **支撑集窄**：$\pi(c\mid s)$ 只覆盖示范/专家选择的接触，模型在未覆盖区域没有依据；
2. **多值性**：$P(F\mid c)$ 不是函数，$P(c\mid F)$ 也不是；同一个 $F$ 可能对应多个 $c$，同一个 $c$ 可能产生多个 $F$；
3. **未观测混杂**：$\theta$ 同时影响 $c$ 的选择和 $F$，如果不记录/不随机化，$P(c\mid F)$ 不可识别；
4. **标签语义错位**：示范中“发生过接触”被当成“实现该 flow 所需要的接触”。

用户所说的“默认 flow 只能对应我们选择的那个 contact”，本质上是把 $\mathcal D$ 中的 $(c_i,F_i)$ 当成一一对应，忽略了 $P(c\mid F)$ 的集合值性质，以及 $\pi$ 的选择偏差。

### 7.2 这不是严格的“因果倒置”，而是逆问题 + 选择偏差

更准确的说法：

- **逆问题**：我们观察的是 $c\to F$，想查询的是 $F^{\mathrm{ref}}\to c$；这是反演，不是把因果方向弄反。
- **选择偏差**：数据只包含 $\pi$ 选中的 $c$，所以估计的是“在示范策略下，给定 $F$ 时 $c$ 的分布”，不是“所有可行 $c$ 的分布”。
- **多值性**：即使没有选择偏差，$P(c\mid F)$ 仍是分布/集合，不应坍缩成单点。

把这三件事分开，才能判断数据集能解决什么、不能解决什么。

### 7.3 数据集能解决的部分

| 问题 | 数据设计手段 | 效果 |
|---|---|---|
| 支撑集窄 / 选择偏差 | 在同一状态采样多个接触（均匀表面、角点、随机、示范），执行并记录；记录采样分布 $\pi$ | 把一对一展开成多对多；可用逆倾向加权校正到目标分布 |
| 未观测混杂 | 记录并随机化摩擦、质量、阻尼、工具半径；按参数分层 | 在随机化范围内可识别；超出范围仍需声明 |
| 标签语义错位 | 分开存 `F_ref` 与 `F_exec`；标签区分 `A_demo`/`A_eff`/`A_opt` | 不再把“发生过的接触”当成“目标接触” |
| 单标签坍缩 | 多正例/软标签/排序标签；保留失败样本 | 模型可以输出多个可行接触，而不是唯一答案 |
| 目标泄漏 | 参考 flow 由任务目标构造，不由 rollout 产生 | 避免“用执行结果当目标” |
| 覆盖不足 | 主动采样/覆盖驱动采集；报告每个参考的可行接触数 | 可以量化支撑集，而不是假装覆盖完整 |

最关键的一条：**数据集必须写成多对多表**。

$$
(s,F^{\mathrm{ref}},c)\longrightarrow y
$$

同一个 $(s,F^{\mathrm{ref}})$ 有多行不同 $c$，同一个 $(s,c)$ 也可以有多行不同 $F^{\mathrm{exec}}$ 或不同 $\theta$。只存 `(F, c)` 一行一个样本，无论训练技巧多好，都无法恢复被数据采集策略抹掉的备选接触。

### 7.4 数据集不能解决的部分

1. **物理关系本身的多值性。** 即使有无穷多数据，$P(c\mid F)$ 仍是分布/集合；模型必须输出分布或排序，控制器必须能处理多个候选。把目标设成“唯一 contact”在问题定义上就是错的。
2. **未随机化/未测量的混杂。** 如果某个物理参数既没记录也没随机化，它对 $c$ 和 $F$ 的影响无法分离；数据集不能凭空识别。
3. **仿真的因果有效性。** 反事实 rollout 给出的是“在该仿真器和该动作定义下”的效果，不是真实世界因果规律；sim-to-real 仍需真实校准。
4. **最优性需要目标函数。** “哪个接触最好”取决于跟踪误差、能耗、安全性、换点成本等；数据本身不定义最优，必须显式给出代价。
5. **高维接触空间的覆盖。** 接触点 × 方向 × 距离 × 时长 × 力是高维组合；穷举不可行，只能结构化采样并报告覆盖。
6. **多接触联合可行性。** 三维/ALOHA 中多个独立高分点不一定构成可行抓取；逐点分数不能替代多接触协同、摩擦和稳定性检查。

### 7.5 对数据格式的硬性要求

如果要把“单一 contact 默认”降到最低，数据格式至少要满足：

1. **`reference` 表独立**：`F_ref` 由任务目标/规划器构造，不是 `F_exec` 的别名。
2. **`rollout` 表多行**：同一 `state` 下多个接触、多个方向、多个时长、多个物理参数。
3. **`contact` 是原语**：至少 $(i,u,d,\tau)$，最好加力/速度；只存点无法区分“同一点不同推法”。
4. **`outcome` 完整**：成功、失败、无接触、滑动、翻转、不可达都要保留。
5. **`propensity` 可追溯**：记录采样分布，支持逆倾向加权或重采样。
6. **`label_type` 明确**：示范接触、反事实效果、模型估计、最优排序不能混用。
7. **`split` 按状态/回合**：反事实兄弟样本放在同一划分，避免泄漏。

### 7.6 在 PushT 上的最小可行实验

建议先做一个“能否展开多对多”的最小实验，而不是直接训练大模型：

1. **选 20–50 个状态**（覆盖不同物体位姿、目标、接触阶段）。
2. **每个状态构造 1 个参考 flow**（从当前位姿到目标位姿的刚体插值），并检查可行性。
3. **每个状态采样 30–50 个接触点 × 5 个方向 × 1 个时长**，在 gym-pusht 中执行，记录 $F_{\mathrm{exec}}$、接触事件、跟踪误差。
4. **统计**：
   - 每个参考 flow 有多少个可行接触（多值性）；
   - 每个接触的跟踪误差方差（$P(F\mid c)$ 的宽度）；
   - 示范接触在可行接触中的排名（示范是否只是众多可行解之一）。
5. **训练一个小型选择器**，输入 $(s,F^{\mathrm{ref}})$，输出逐点分数；用反事实可行接触做多正例标签。
6. **评测**：top-k 反事实一致性 + 固定控制器闭环成功率；与“只用示范接触”的基线对比。

如果统计显示：每个参考平均有多个可行接触，且示范接触的排名不总是第一，那么“单一 contact 默认”就是可实证的问题，反事实数据 design 是必要的；如果可行接触很少、示范接触几乎总是最优，那么项目可以把重点放在标签噪声和控制器上，而不是反事实展开。

### 7.7 结论

- **只用示范回放的数据集**：每条示范只给出一个 $(F,c)$ 观测，未记录同一 $F$ 下的其他可行 $c$，因此无法解决“默认 flow 只对应所选 contact”；它只能学“示范者怎么做”。
- **反事实 rollout 数据集**：可以把 $(s,F^{\mathrm{ref}},c,y)$ 展开成多对多，消除可避免的选择偏差，让 $P(c\mid F^{\mathrm{ref}})$ 在覆盖范围内可识别；但它不能把多值关系变成函数，也不能替代真实世界的因果验证。
- **正确的目标**：不是“预测唯一 contact”，而是“输出可行接触的分布/排序，并让控制器在多个候选之间选择、执行、反馈”。数据集、模型和评测都应围绕这个目标设计。

---

## 8. 研究定位建议

以下是项目分析，不是论文结论：

1. **不要以“首次用接触作为中间表示”或“首次从运动预测接触”作为创新点。** ManiFoundation、RHP、HACMan、Where to Touch、CALAMARI、A0、UniContact 已经覆盖了这些组件。
2. **可主张的差异**：
   - 序列级、同一组材料点、同一时间轴的接触预测（$N\times T$）；
   - 接触层与固定控制器分离，并分别评测；
   - 反事实数据设计，把“示范接触”和“效果接触”分开；
   - 在 PushT 上给出可复现的“多对多”统计与反事实一致性指标。
3. **建议的实验顺序**：
   - 先做 §7.6 的最小反事实统计，确认多值性是否显著；
   - 再做 B（单步）和 C（H 步前瞻）两条接口，固定控制器对比；
   - 然后比较示范标签、反事实标签、物理筛选 + 学习残差；
   - 最后再考虑 D（短段预测、滚动执行）和 3D/ALOHA。
4. **风险**：
   - 反事实 rollout 的组合爆炸和仿真偏差；
   - 接触标签的定位误差可能主导结果；
   - 真实系统接触不可直接观测，需要力/视觉/运动残差估计；
   - 多接触协同（3D/ALOHA）不是逐点分数能解决的。

---

## 9. 原始来源

| 编号 | 论文/资源与入口 | 核对位置/备注 |
|---|---|---|
| R1 | ManiFoundation，arXiv:2405.06964；`https://arxiv.org/abs/2405.06964` | 摘要、IROS 2024 项目页；接触生成/优化流程 |
| R2 | Receding-Horizon Pushing，arXiv:2609.23439；`https://arxiv.org/abs/2609.23439` | 摘要与既有专题核对；单步位姿变换、逐点接触概率、闭环 |
| R3 | HACMan，arXiv:2305.03942；`https://arxiv.org/abs/2305.03942` | 既有专题核对；goal flow、逐点 Q 值、TD3 |
| R4 | HACMan++，arXiv:2407.08585；`https://arxiv.org/abs/2407.08585` | 摘要；原语类型 + 接触位置 + 连续参数 |
| R5 | Where to Touch, How to Contact，arXiv:2601.10930；`https://arxiv.org/abs/2601.10930` | 既有专题核对；高层 PPO + 低层 ComFree-MPC |
| R6 | V-MAO，arXiv:2111.03987；`https://arxiv.org/abs/2111.03987` | 摘要；多臂接触点 CVAE、MuJoCo |
| R7 | UniContact，OpenReview `Cf8HBieRzL`；`https://openreview.net/forum?id=Cf8HBieRzL` | 摘要/补充材料；目标 wrench → 接触点 + 力；未确认正式发表 |
| R8 | Where2Act，arXiv:2101.02692；`https://arxiv.org/abs/2101.02692` | 既有专题核对；逐点可操作性、SAPIEN |
| R9 | VAT-Mart，arXiv:2106.14440；`https://arxiv.org/abs/2106.14440` | 既有专题核对；接触点 + 轨迹 + 成功评分 |
| R10 | CALAMARI，CoRL 2023，PMLR 229；`https://proceedings.mlr.press/v229/wi23a.html` | 摘要/项目页；语言 + RGB → 接触 patch → MPPI |
| R11 | RoboPCA，arXiv:2603.07691；`https://arxiv.org/abs/2603.07691` | 摘要；RGB-D + 指令 → 接触区域 + 姿态 |
| R12 | A0，项目页 `https://a-embodied.github.io/A0/` | 项目页；接触点 + 接触后轨迹、百万接触点预训练 |
| R13 | AFUN，arXiv:2606.02551；`https://arxiv.org/abs/2606.02551` | 摘要；功能 mask + 3D 接触后运动曲线 |
| R14 | VRB，arXiv:2304.08488；`https://arxiv.org/abs/2304.08488` | 既有专题核对；人类视频接触热图 + 手腕轨迹 |
| R15 | Robo-ABC，ECCV 2024，arXiv:2401.07487；`https://arxiv.org/abs/2401.07487` | 摘要；人类视频接触点 + 语义对应迁移 |
| R16 | ContactFormer / Scene Synthesis from Human Motion，arXiv:2301.01424；`https://arxiv.org/abs/2301.01424` | 既有专题核对；逐帧逐顶点接触语义 |
| R17 | BimArt，CVPR 2025，arXiv:2412.05066；`https://arxiv.org/abs/2412.05066` | 既有专题核对；双手接触位移场、DDPM |
| R18 | Surface Keypoint Representation，arXiv:2608.03158；`https://arxiv.org/abs/2608.03158` | 既有专题核对；关键点轨迹 → 接触距离场、FM |
| R19 | HOI-Diff，arXiv:2312.06553；`https://arxiv.org/abs/2312.06553` | 摘要；文本驱动 HOI，APDM 预测接触 |
| R20 | SurgFlow，arXiv:2609.33237；`https://arxiv.org/abs/2609.33237` | 既有专题核对；同点同时刻 Flow/Contact 联合生成 |
| R21 | ContactFlow，arXiv:2607.26579；`https://arxiv.org/abs/2607.26579` | 既有专题核对；3D 接触位置/位移/置信度作为动作条件 |
| R22 | OmniContact，arXiv:2606.26201；`https://arxiv.org/abs/2606.26201` | 摘要；Contact Flow = 关键身体轨迹 + 二值接触信号 |
| R23 | ContactMimic，arXiv:2607.08742；`https://arxiv.org/abs/2607.08742` | 既有专题核对；关键点 + 接触指令 |
| R24 | ForceFlow，arXiv:2605.11048；`https://arxiv.org/abs/2605.11048` | 摘要；力/力矩 + flow-matching 策略 |
| R25 | EgoContact，arXiv:2610.39167；`https://arxiv.org/abs/2610.39167` | 摘要；22.5K 接触事件、接触点预测 bench |
| R26 | ContactBench 1.0，arXiv:2610.24512；`https://arxiv.org/abs/2610.24512` | 摘要；8 技能/36 任务/40+ 资产；将开源 |
| R27 | AffordSim，arXiv:2604.11674；`https://arxiv.org/abs/2604.11674` | 摘要；50 任务/5 本体/500+ 物体；代码可用性未确认 |
| R28 | RoboAfford，ACM MM 2025；`https://github.com/tyb197/RoboAfford` | 数据集/bench；819K 图像、1.9M QA |
| R29 | OnTimeBench，`https://huggingface.co/datasets/JiaqiYin/OnTimeBench` | FoveaWAM 配套；14 动态任务、共享物理时钟 |
| R30 | MIT Push Dataset / OmniPush，`https://mcube.mit.edu/push-dataset/index.html` | 数据页；百万级真实平面推动、力/力矩、位姿 |
| R31 | PushWorld，arXiv:2301.10289；`https://arxiv.org/abs/2301.10289` | 摘要；200+ 推动谜题、PDDL + Gym |
| R32 | DexLab，`https://github.com/huangkiki/Dexlab` | 仓库；多引擎接触一致性诊断，仅仿真 |
| R33 | 3D AffordanceNet，arXiv:2103.16397；`https://arxiv.org/abs/2103.16397` | 3D 可供性数据集 |
| R34 | OpenAD，arXiv:2303.02401；`https://arxiv.org/abs/2303.02401` | 开放词汇 3D 可供性检测 |
| R35 | SceneFun3D，CVPR 2024；`https://openaccess.thecvf.com/content/CVPR2024/papers/Delitzas_SceneFun3D_Fine-Grained_Functionality_and_Affordance_Understanding_in_3D_Scenes_CVPR_2024_paper.pdf` | 3D 场景功能/可供性 |
| R36 | RoboTrack，`https://huggingface.co/blog/allenai/robotrack` | 真实操作点跟踪 bench + 仿真轨迹 |
| R37 | Awesome-Affordance-Learning，`https://github.com/hq-King/Awesome-Affordance-Learning` | 社区索引 |
| R38 | gym-pusht，`https://github.com/huggingface/gym-pusht` | 2D Pymunk PushT；碰撞回调 |
| R39 | ManiSkill3，RSS 2025，arXiv:2410.00425；`https://arxiv.org/abs/2410.00425` | GPU 并行、SAPIEN/PhysX、接触 API |
| R40 | ManiSkill PushT，`https://maniskill.readthedocs.io/en/latest/api/mani_skill/envs/tasks/tabletop/push_t/index.html` | `PushT-v1`、panda_stick、90% 覆盖率成功 |
| R41 | SAPIEN / PartNet-Mobility，`https://sapien.ucsd.edu/` | 关节物体仿真与数据集 |
| R42 | RoboSuite，`https://robosuite.ai/` | MuJoCo 操作仿真 |
| R43 | Isaac Lab，`https://isaac-sim.github.io/IsaacLab/` | GPU 并行仿真 |
| R44 | Genesis，`https://genesis-embodied-ai.github.io/` | GPU 并行仿真 |
| R45 | MuJoCo Playground，`https://playground.mujoco.org/` | MJX/MuJoCo 基准 |
| R46 | RLBench，`https://github.com/stepjam/RLBench` | CoppeliaSim 操作 bench |
| R47 | panda-gym，`https://github.com/qgallouedec/panda-gym` | PyBullet 操作任务 |
| R48 | LIBERO，`https://libero-project.github.io/` | 长时操作 bench |
| R49 | BEHAVIOR-1K / OmniGibson，`https://behavior.stanford.edu/` | 家务操作 bench |
| R50 | Diffusion Policy，arXiv:2303.04137；`https://arxiv.org/abs/2303.04137` | 分块闭环执行参照 |
| R51 | 人手接触数据，GRAB `https://grab.is.tue.mpg.de/`，ContactDB `https://contactdb.cc.gatech.edu/` | 接触先验预训练；与机器人工具接触有域差 |

---

## 10. 待核对与未验证

- 2026 年预印本（R11、R12、R13、R19、R20、R21、R22、R24、R25、R26、R27、R29 等）只核对了摘要/项目页，未核对完整方法、数据和实验设置。
- R7 UniContact 为 OpenReview 投稿，正式发表状态未确认。
- R12 A0 的项目页未给出完整 arXiv 编号和会议信息；引用前需核对。
- R25 EgoContact、R26 ContactBench、R27 AffordSim 的部分数字来自摘要或二手页面，复现前需核对原文。
- R30 MIT Push/OmniPush 的字段、规模和许可需在下载前核对数据页。
- 项目 `project.md` 声称的“206 条示范回放 + 碰撞信息提取”仍未独立复现；本文不把它当作已完成的数据集。
- 本文建议的数据表结构、规模估算和实验顺序是设计建议，不是已运行的结果。
