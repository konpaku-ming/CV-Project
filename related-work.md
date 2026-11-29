## 相关工作

专题综述（合并版）：[Flow → Contact：问题、相关工作、Sim-to-Real 与数据构建](Project/flow-contact-review.md)（2026-11-26，含三种 Flow、五类问题定义、A–D 路线、sim-to-real、社区资源与“倒置因果”分析；来源表 R1–R66）。

数据构建落地方案：[Flow → Contact 数据构建落地方案（PushT）](Project/flow-contact-data-plan.md)（2026-11-26，含回放门、材料点/参考 flow/接触标签/反事实 bank、验收标准与代码骨架）。

工作计划：[Flow → Contact 接下来工作计划](Project/flow-contact-work-plan.md)（2026-11-26，含 6–8 周任务、里程碑/Go-No-Go、近两周日程与风险）。

1. [ManiFoundation Model for General\-Purpose Robotic Manipulation of Contact Synthesis with Arbitrary Objects and Robots](https://arxiv.org/abs/2405.06964)：研究问题：如何将期望的物体运动转化为适用于不同物体和机器人的接触方案。方法：以物体与机器人点云、逐点目标运动和物理属性为条件，通过条件变分自编码器生成接触热图及接触力等信息，再结合摩擦、碰撞和关节约束优化机器人姿态。

2. [Where to Touch, How to Contact: A Hierarchical RL\-MPC Framework for Geometry\-Aware Sim\-to\-Real Manipulation](https://arxiv.org/abs/2601.10930)：研究问题：如何在长时程非抓取操作中兼顾物体几何、接触选择与接触动力学。方法：高层强化学习策略根据规范化几何、目标点位移和间隙信息预测接触位置与物体子目标，底层接触隐式模型预测控制处理黏着、滑动和分离，实现闭环执行。

3. [Receding\-Horizon Pushing with Composable Object\-Centric Policies](https://arxiv.org/abs/2609.23439)：研究问题：如何对不同形状物体完成长时程推动，同时满足推动稳定性、机器人可达性和后续动作可行性。方法：根据物体点云和目标位姿变换预测逐点接触概率、推动方向与距离，结合稳定性检查、物体路径规划和机器人可行性筛选，在滚动时域内执行并反馈重规划。

4. [HACMan: Learning Hybrid Actor\-Critic Maps for 6D Non\-Prehensile Manipulation](https://arxiv.org/abs/2305.03942)：研究问题：如何通过非抓取接触将未见物体调整到指定六自由度位姿。方法：将动作分解为离散的物体表面接触点和连续的末端运动，根据带目标运动信息的点云预测逐点动作与价值图，选择接触点后通过接近与交互控制执行。

5. [Learning Contact Locations for Pushing and Orienting Unknown Objects](https://users.cs.utah.edu/~thermans/papers/hermans-ichr2013.pdf)：研究问题：如何为未知物体选择适合稳定平移或旋转的推动接触位置。方法：通过真实推动试验收集局部与整体形状特征及运动效果，学习接触位置的稳定性和旋转效果评分，再结合反馈控制完成先旋转、后平移的操作。

6. [Where2Act: From Pixels to Actions for Articulated 3D Objects](https://arxiv.org/abs/2101.02692)：研究问题：如何从视觉观测判断关节物体的哪些位置可以交互，以及应采用何种推动或拉动方向。方法：从图像或局部点云预测逐点可操作性，为候选接触点生成多个夹爪姿态，并评估动作成功率，利用仿真交互数据学习短程操作原语。

7. [VAT\-Mart: Learning Visual Action Trajectory Proposals for Manipulating 3D ARTiculated Objects](https://arxiv.org/abs/2106.14440)：研究问题：如何选择接触位置和连续交互轨迹，使关节物体达到指定运动幅度。方法：以点云、交互类型和关节运动目标为条件，联合预测逐点可操作性、轨迹分布和成功评分，并通过强化学习探索与感知好奇心机制收集训练数据。

8. [Affordances from Human Videos as a Versatile Representation for Robotics](https://arxiv.org/abs/2304.08488)：研究问题：如何从没有机器人动作标注的人类视频中提取可迁移的操作先验。方法：检测手与物体的接触位置，跟踪接触后的手腕运动，并映射到参考画面，学习预测接触热图和手腕轨迹，用于机器人探索、模仿学习与动作参数化。

9. [General Flow as Foundation Affordance for Scalable Robot Learning](https://arxiv.org/abs/2401.11439)：研究问题：如何从人类视频学习能够跨物体与机器人迁移的操作表示。方法：预测语言条件下的三维物体点轨迹，将夹爪附近的预测运动通过刚体拟合转化为控制目标，结合阻抗控制和重复预测执行；真实机器人实验需要预先设置初始交互或抓取状态。

10. [Flow as the Cross\-Domain Manipulation Interface](https://arxiv.org/abs/2407.15208)：研究问题：如何连接无动作标注的人类视频与具有动作标注的仿真机器人数据。方法：从初始图像和语言生成物体运动流，再通过仿真训练的运动流条件扩散策略输出机器人动作，利用在线点跟踪与时间对齐确定尚未完成的运动。

11. [FlowBot3D: Learning 3D Articulation Flow to Manipulate Articulated Objects](https://arxiv.org/abs/2205.04382)：研究问题：如何操作未见过的关节物体，并泛化到新的物体类别。方法：从点云预测物体表面各点的关节运动方向，以三维运动场指导接触选择和末端运动，并结合解析规划与反馈执行。

12. [FlowBot\+\+: Learning Generalized Articulated Objects Manipulation via Articulation Projection](https://arxiv.org/abs/2306.12893)：研究问题：如何减少仅依赖局部运动流进行关节操作时的累积误差与非预期运动。方法：联合预测关节运动流和指向关节轴的投影向量，推断关节几何参数，生成更平滑的末端位置与姿态轨迹。

13. [Track2Act: Predicting Point Tracks from Internet Videos enables Generalizable Robot Manipulation](https://arxiv.org/abs/2405.01527)：研究问题：如何利用互联网视频学习面向未见物体和场景的目标条件机器人操作。方法：根据当前图像与目标图像预测二维点轨迹，估计物体刚体变换并构造执行计划，再利用机器人数据学习残差动作进行闭环修正。

14. [Any\-point Trajectory Modeling for Policy Learning](https://arxiv.org/abs/2401.00025)：研究问题：如何利用无动作标注视频减少机器人策略学习所需的动作示范。方法：先通过任意查询点的未来轨迹预测进行视觉预训练，再使用少量动作标注数据训练轨迹引导的机器人策略。

15. [Learning to Act from Actionless Videos through Dense Correspondences](https://arxiv.org/abs/2310.08576)：研究问题：如何将无动作标注视频中的任务知识转化为机器人可执行控制。方法：生成任务相关的未来视频，通过帧间稠密对应关系和几何信息估计物体刚体运动，再利用逆运动学与运动规划生成动作。

16. [Turning Video Models into Generalist Robot Policies](https://arxiv.org/abs/2605.27817)：研究问题：如何将视频模型生成的未来视觉状态转化为不同机器人能够执行的操作策略。方法：将视频规划器与机器人形态相关的雅可比逆动力学模块结合，把视觉运动转为动作，并利用实际执行反馈持续修正。

17. [ToonCrafter: Generative Cartoon Interpolation](https://arxiv.org/abs/2405.17933)：研究问题：如何根据两张卡通关键帧生成自然连贯的中间动画。方法：利用预训练视频扩散模型的运动先验，通过卡通领域适配、双参考帧解码和可选草图条件生成中间帧；其训练目标不包含物体刚体运动或机器人接触可行性约束。

18. [Flow as Flow: Modeling Robot Velocity Fields as Probability Velocity Fields for Flow\-Based Object Manipulation](https://arxiv.org/abs/2606.23090)：研究问题：如何高效生成从当前状态到目标状态的连续机器人运动轨迹。方法：将图像空间中的机器人速度场与流匹配的概率速度场关联，在起始图像、目标图像和历史信息条件下积分生成轨迹，主要研究固定相机下的二维末端运动流。

19. [ContactFlow: A video action conditioning that transfers across embodiments](https://arxiv.org/abs/2607.26579)：研究问题：如何为视频世界模型构建能够跨机器人形态迁移的动作条件。方法：使用三维接触位置、接触位移与置信度描述动作，将其投影到图像空间以预测交互结果，并通过提出动作、预测结果、验证与执行形成闭环。

20. [ContactGen: Generative Contact Modeling for Grasp Generation](https://arxiv.org/abs/2310.03740)：研究问题：如何生成多样且几何合理的人手抓取姿态，并充分描述手与物体之间的接触关系。方法：联合建模接触位置、接触手部区域和接触方向，通过序列式条件变分自编码器生成接触表示，再优化得到满足接触约束的手部姿态。

21. [DualAfford: Learning Collaborative Visual Affordance for Dual\-gripper Manipulation](https://arxiv.org/abs/2207.01971)：研究问题：如何为双夹爪协同操作选择相互配合的接触位置与姿态。方法：将双夹爪动作建模为条件预测过程，先提出一个夹爪的动作，再据此预测另一个夹爪的协同动作，降低联合搜索复杂度。

22. [ContactMimic: Humanoid Object Interaction via Contact Control](https://arxiv.org/abs/2607.08742)：研究问题：如何让人形机器人模仿物体交互时形成正确接触，而不只是匹配人体关键点轨迹。方法：联合使用关键点目标和身体部位接触指令，通过接触奖励、接触标签与几何增强，使策略能够显式控制接触和非接触状态。

23. [One Demonstration, Many Objects: Generalizing Manipulation via Local Contact Geometry](https://arxiv.org/abs/2609.01938)：研究问题：如何从单个人类示范学习灵巧操作，并迁移到具有相似局部接触结构的不同物体。方法：利用持续接触奖励学习操作行为，以腕部深度观测表达局部接触几何，再结合 RGB 提供的语义与整体信息指导策略。

24. [Feedback Control of the Pusher\-Slider System: A Story of Hybrid and Underactuated Contact Dynamics](https://arxiv.org/abs/1611.08268)：研究问题：如何在黏着与滑动接触模式切换的情况下，对欠驱动平面推动系统进行稳定反馈控制。方法：建立混合接触动力学和模型预测控制问题，通过有限的候选接触模式序列降低在线求解复杂度，实现轨迹跟踪与反馈重规划。

25. [Contact Optimization with Learning from Demonstration: Application in Long\-term Non\-prehensile Planar Manipulation](https://arxiv.org/abs/2305.11835)：研究问题：如何在长时程平面非抓取操作中联合优化接触位置、接触模式和接触面切换。方法：显式建模黏着、滑动与分离，将示范作为优化初值或软约束，并使用分层、热启动的微分动态规划求解操作轨迹。

26. [Fast Contact\-Implicit Model\-Predictive Control](https://arxiv.org/abs/2107.05616)：研究问题：如何在无需完全预先指定接触时序的情况下，实时控制包含接触建立和解除的系统。方法：采用基于时变线性互补动力学的双层优化结构，在滚动时域内联合调整控制动作与接触模式，以适应扰动。

27. [In\-Hand Manipulation via Motion Cones](https://arxiv.org/abs/1810.00219)：研究问题：在抓持、推动、摩擦与外力约束下，物体能够实现哪些局部运动。方法：利用运动锥刻画接触条件允许的物体运动集合，并据此进行可行性判断和手内操作规划。

28. [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137)：研究问题：如何从示范中学习具有多模态动作分布、连续控制能力和稳定执行表现的视觉运动策略。方法：以观测为条件，通过去噪扩散生成动作序列，在滚动时域内执行部分动作后重新规划，并在包括 Push\-T 在内的操作任务上验证。
