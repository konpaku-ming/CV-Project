# 课题1：从物体运动到接触：面向跨本体操作的接触可供性学习 



## 课题简介

本课题研究如何把物体的期望运动转化为可执行的接触方式：先描述物体应如何运动（flow），再预测物体表面的接触偏好，最后由独立控制器完成接近、推进、换点与反馈。

核心问题是：**给定物体期望实现的一段运动，能否从操作示范中学到合适的接触区域，并由独立控制器将它实现？**

基础实验以 PushT 为主，利用仿真中的准确状态和碰撞记录聚焦于 `flow → contact`。目标是检验显式接触表示是否有助于学习、解释与迁移，并通过对照实验分析它何时有效、何时失效。

## 方法链路

![flow\-contact\-overview\.jpg](assets/flow-contact-overview.jpg)

整体链路：**视觉观测与目标 → 期望物体 flow → 接触可供性 → 动作与反馈**。

- **输入：期望运动**。一组跨帧对应的物体点轨迹 `X ∈ ℝ^(N×T×d)`。`N` 为采样点数，`T` 为未来步数；PushT 中 `d=2`，三维任务中 `d=3`。点的身份在时间上保持一致。

- **输出：接触偏好**。模型在同一组点上预测接触分数 `A ∈ [0,1]^(N×T)`。分数表达给定运动下各区域的接触偏好；控制器从中选择可接近的高分区域。

- **执行：独立控制器**。控制器负责接近、沿内法向短距离推进、更新状态和 flow，并在需要时换点。网络不直接输出机器人动作。

接触标签代表示范中发生过的接触，不表示该位置是唯一或全局最优解。允许无接触和换点阶段；最终效果需要通过物理执行检验。

## 基础实验：PushT

主要训练数据来自 [LeRobot PushT 数据集](https://huggingface.co/datasets/lerobot/pusht)，环境可参考 [gym\-pusht](https://github.com/huggingface/gym-pusht)。当前已按原始初始化规则和 action 回放恢复 206 条示范，并从仿真状态生成物体点轨迹、从碰撞回调获取接触点、法向和冲量。训练与测试应按完整 episode 划分，避免相邻窗口泄漏。

建议分四步实施：

1. 核验示范回放和接触标签质量。

2. 训练 flow 条件下的接触分布模型，可比较时空注意力、点采样和接触软标签等设置。

3. 将预测接入独立控制器，完成候选接触选择与闭环推进。

4. 与视觉 Diffusion Policy 及 `flow → action` 对照，分析任务表现、接触切换和失败案例。

测试时，根据当前位姿和目标位姿构造短时刚体运动参考，再生成点轨迹；执行后重新规划，不读取测试示范的未来真值。位置与旋转应先插值，再生成点轨迹。插值本身不保证参考运动物理可行。

## 物理演示说明

![contact\-physics\-demo\.jpg](assets/contact-physics-demo.jpg)

图中蓝线为实际质心轨迹，橙色标记来自碰撞记录。它展示接触位置会影响物体运动，是脚本控制下的物理仿真演示，**不是学习策略评测**。

## 评价与对照

基础对照应分别回答接触层的贡献和整体任务表现：

|方法|输入与输出|比较目的|
|---|---|---|
|Diffusion Policy|图像、机器人状态 → action|与标准视觉操作策略比较整体任务表现|
|Flow → Action|当前几何、期望 flow、执行所需状态 → action|与接触方法使用相同 flow 信息，检验接触层的额外贡献|
|Flow → Contact → Action|当前几何、期望 flow → 接触分数 → 独立控制器|检验显式接触表示，并单独报告控制器设计与开销|

建议报告环境成功判定、最终覆盖率、归一化点轨迹误差、多个测试初始状态和失败案例；同时检查标签质量、接触切换、模型容量、训练预算、控制频率及额外观测。仿真真值和目标 flow 属于额外信息，比较时应明确记录。

## 可选进阶方向

![aloha\-3d\-extension\.jpg](assets/aloha-3d-extension.jpg)

- **3D flow 与成组接触（ALOHA）**：研究抓取、搬运、对齐和插入阶段。多个独立高分点未必构成可行抓取；需要考虑多接触协同、摩擦、稳定性和阶段切换。

- **替换执行器**：固定 flow→contact 模型，换用其他执行器及其控制器，并记录成功率、额外数据和适配成本，以验证实际迁移。

- **在线点跟踪与闭环修正**：用跟踪到的点更新当前状态、比较实际与参考运动并重新计算接触；跟踪器不负责规划未来或控制。

- **更多数据与可变点数**：比较训练 episode 数和采样点数对表现的影响，并探索跨任务或跨本体共享监督。

## 参考资源

- [Diffusion Policy 项目页](https://diffusion-policy.cs.columbia.edu/) · [官方代码](https://github.com/real-stanford/diffusion_policy)

- [Im2Flow2Act](https://im-flow-act.github.io/) · [General Flow](https://general-flow.github.io/)

- [TAPNext\+\+](https://tap-next-plus-plus.github.io/)

- [gym\-aloha](https://github.com/huggingface/gym-aloha) · [ALOHA 插入示范数据](https://huggingface.co/datasets/lerobot/aloha_sim_insertion_human)

ALOHA 数据使用前应检查数据集版本的 `meta/info.json`，不要默认将机器人状态视为物体位姿；实验应记录数据集 revision，并按 episode 划分训练和测试。

