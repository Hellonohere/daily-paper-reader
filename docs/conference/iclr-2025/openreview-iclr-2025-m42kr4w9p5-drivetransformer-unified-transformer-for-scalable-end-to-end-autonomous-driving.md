---
title: "DriveTransformer: Unified Transformer for Scalable End-to-End Autonomous Driving"
title_zh: DriveTransformer：面向可扩展端到端自动驾驶的统一 Transformer
authors: "Xiaosong Jia, Junqi You, Zhiyuan Zhang, Junchi Yan"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/a7afc9957f1190223763b6ea93218f98-Paper-Conference.pdf"
tags: ["query:e2e-ad-core"]
score: 10.0
evidence: 以统一变换器替代感知、预测与规划的串行组织
tldr: 串行组织感知、预测与规划容易累积误差，也限制规划反向影响感知等任务协同；稠密鸟瞰表示还会增加远距感知与长时序融合的开销。DriveTransformer提出统一变换器，不再把这些任务锁定在人工设定的执行顺序中。论文将更简化、可扩展的架构作为主要贡献，所给摘要未列出评测数值。该设计为比较串行管线与统一架构提供了直接参照。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-m42kr4w9p5
canonical_id: "work:d26b04dd4be30bbc06dcd637"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/a7afc9957f1190223763b6ea93218f98-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/a7afc9957f1190223763b6ea93218f98-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 1200, \"height\": 448}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 602, \"height\": 374}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 726, \"height\": 640}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 500, \"height\": 256}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 500, \"height\": 256}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 986, \"height\": 544}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 988, \"height\": 554}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 998, \"height\": 550}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 984, \"height\": 554}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 980, \"height\": 548}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 988, \"height\": 552}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 500, \"height\": 256}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 280, \"height\": 502}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 280, \"height\": 502}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 280, \"height\": 502}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 2006, \"height\": 1848}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 936, \"height\": 644}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-018.webp\", \"caption\": \"\", \"page\": 9, \"index\": 18, \"width\": 990, \"height\": 603}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-019.webp\", \"caption\": \"\", \"page\": 9, \"index\": 19, \"width\": 978, \"height\": 610}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-m42kr4w9p5/fig-020.webp\", \"caption\": \"\", \"page\": 10, \"index\": 20, \"width\": 2428, \"height\": 1120}]"
motivation: 串行感知、预测与规划易累积误差，稠密鸟瞰表示则增加长距离与长时序建模成本。
method: 使用统一变换器组织端到端驾驶任务，降低对人工任务排序及稠密场景表示的依赖。
result: 论文提出更简化的统一驾驶架构，但所给摘要未列出基准成绩或计算开销的量化对比。
conclusion: 该工作直接回应统一感知、预测与规划的需求，可作为比较串行与统一架构的核心论文。
---

## 摘要
端到端自动驾驶（E2E-AD）已成为自动驾驶领域的发展趋势，为系统设计提供了一种数据驱动、可扩展的方法。然而，现有 E2E-AD 方法通常采用感知—预测—规划的顺序式范式，容易造成误差累积和训练不稳定。任务的人工排序也限制了系统利用任务间协同效应的能力（例如，规划感知以及基于博弈论的交互式预测与规划）。此外，现有方法采用的稠密 BEV 表征给远距离感知和长期时序融合带来了计算方面的挑战。为应对这些挑战，我们提出 DriveTransformer，这是一种便于扩展的简化 E2E-AD 框架，具有三个关键特性：任务并行（智能体、地图和规划查询在每个模块中直接相互交互）、稀疏表征（任务查询直接与原始传感器特征交互）以及流式处理（任务查询作为历史信息存储并传递）。由此，该框架由三种统一操作构成：任务自注意力、传感器交叉注意力和时序交叉注意力，显著降低了系统复杂度，并提升了训练稳定性。DriveTransformer 在仿真闭环基准 Bench2Drive 和真实世界开环基准 nuScenes 上均取得了当前最先进的性能，同时具有较高的 FPS。

## Abstract
End-to-end autonomous driving (E2E-AD) has emerged as a trend in the field of autonomous driving, promising a data-driven, scalable approach to system design. However, existing E2E-AD methods usually adopt the sequential paradigm of perception-prediction-planning, which leads to cumulative errors and training instability. The manual ordering of tasks also limits the system’s ability to leverage synergies between tasks (for example, planning-aware perception and game-theoretic interactive prediction and planning). Moreover, the dense BEV representation adopted by existing methods brings computational challenges for long-range perception and long-term temporal fusion.  To address these challenges, we present DriveTransformer, a simplified E2E-AD framework for the ease of scaling up, characterized  by three key features: Task Parallelism (All agent, map, and planning queries direct interact with each other at each block), Sparse Representation (Task queries direct interact with raw sensor features), and Streaming Processing (Task queries are stored and passed as history information). As a result, the new framework is composed of three unified operations: task self-attention, sensor cross-attention, temporal cross-attention, which significantly reduces the complexity of system and leads to better training stability. DriveTransformer achieves state-of-the-art performance in both simulated closed-loop benchmark Bench2Drive and real world open-loop benchmark nuScenes with high FPS.

---

## 论文详细总结（自动生成）

# DriveTransformer：面向可扩展端到端自动驾驶的统一 Transformer

**作者：** Xiaosong Jia、Junqi You、Zhiyuan Zhang、Junchi Yan｜**会议：** ICLR 2025  
[论文 PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/a7afc9957f1190223763b6ea93218f98-Paper-Conference.pdf) · [代码仓库](https://github.com/Thinklab-SJTU/DriveTransformer/)

## 1. 核心问题与研究动机

- **串行任务容易传播误差。** 传统端到端驾驶系统常按“感知 → 预测 → 规划”组织。训练早期，尚不可靠的检测、跟踪结果会干扰下游学习，因而一些方法需要先训练感知，再联合优化。固定的任务顺序也限制了反向信息流，例如让规划意图引导感知关注与当前决策相关的目标。
- **稠密鸟瞰图（BEV）带来空间和时间开销。** 扩大感知范围通常意味着处理更多网格；缓存历史 BEV 又增加时序融合成本，而上一帧已经提炼出的目标、地图和规划查询未得到充分复用。
- **论文的核心主张：任务不必串行，也不必彼此隔离。** DriveTransformer 让各任务直接读取图像与历史特征，同时用注意力学习任务间关系。论文检验的是：这种组织方式能否在保留显式中间任务的同时，简化训练并改善闭环驾驶。

## 2. 架构范式与方法论

**技术归类：基于查询（Query-based）、不构建稠密 BEV 的稀疏端到端驾驶架构，采用并行多任务解码与流式记忆。** 它不是扩散规划器、VLA/VLM 快慢双系统、世界模型或强化学习后训练方案。这里的“稀疏”指场景状态和历史以有限数量的任务 token 表示，并不意味着图像特征或所有注意力运算都是稀疏的。

- **输入与查询初始化。** 多视角图像经骨干网络得到图像 token。模型利用相机内外参，在每个图像位置对应的三维射线上采样深度点，生成 3D 位置编码。任务侧使用三类查询：**Agent** 查询负责检测与运动预测，**Map** 查询负责在线建图，单个 **Ego** 查询负责规划。前两类的语义向量可学习、初始空间参考均匀分布；Ego 查询由 CAN bus 自车状态编码初始化。
- **每个 Transformer 块重复三种信息交换。**
  1. **传感器交叉注意力（SCA）**：任务查询直接读取带 3D 位置编码的多视角图像特征，跳过稠密 BEV 构建。
  2. **时序交叉注意力（TCA）**：当前查询读取同类历史查询。每帧最后一层的输出进入 FIFO 队列，Agent 和 Map 各保留置信度最高的 Top-K；历史位置先转换到当前自车坐标系，动态目标再用由预测速度和时间差调节的归一化进行运动补偿，并加入相对时间编码。
  3. **任务自注意力（TSA）**：Agent、Map、Ego 查询在同层双向交换信息，再经前馈网络更新。这里的“并行”指**不预设感知、预测、规划之间的上下游依赖**，并非三个注意力操作同时执行。
- **任务头与逐层细化。** 检测和运动预测共享同一 Agent 查询，不依赖显式跟踪；运动轨迹在目标局部坐标系中训练，从而避免检测框误差直接进入预测损失，推理时再依据检测结果转换坐标。建图让折线上的各点用不同位置编码读取图像，再用轻量 PointNet 聚合。规划头输出直行、停车、左转、急左转、右转、急右转六类候选轨迹；训练只回归真值模式，推理选择置信度最高的模式。各块根据当前预测更新查询位置编码，**训练时逐层施加监督，推理时只使用最后一层输出**。

## 3. 实验设计与对比基线

| 评测 | 数据与协议 | 主要基线 |
|---|---|---|
| **Bench2Drive 闭环** | CARLA Leaderboard 2.0；使用官方基础训练集 1,000 个片段，主结果在官方 220 条路线评估。报告驾驶分数、成功率、效率、舒适度和分场景能力，也报告开环轨迹 L2。 | UniAD、VAD、AD-MLP、TCP、ThinkTwice、DriveAdapter；论文标记了使用专家特征蒸馏的方法。 |
| **nuScenes 开环** | 真实世界记录数据；按 VAD 协议报告 1/2/3 秒轨迹 L2 和碰撞率，区分是否使用额外自车状态。附录还比较检测、运动预测和建图。 | UniAD、VAD、BEVPlanner、ParaDrive、AD-MLP 等；附录加入 SparseAD、SparseDrive。 |
| **消融与扰动评测** | 闭环消融主要使用从官方路线选出的 **Dev10**，开环消融使用 Bench2Drive 官方 50 个验证片段。扰动包括双相机失效、外参错误、运动模糊和高斯噪声。 | DriveTransformer-Base 的不同变体；扰动实验对比 VAD-Base。 |

## 4. 资源与算力

- **训练：** 附录报告 Bench2Drive 使用 **8 张 A800**、训练 **30 个 epoch**，主设置采用 ResNet-50、AdamW 和余弦学习率调度。论文**未明确报告完整训练的墙钟时间或总 GPU 小时**。
- **模型规模与显存：** Small / Base / Large 分别为 **47.41M / 178.05M / 646.33M** 参数。论文报告在 A800 80GB 上填满显存时，对应训练批量为 **48 / 28 / 12**；同文报告 UniAD 和 VAD 分别为 1 和 4。这是显存容量对比，不等同于训练吞吐或总训练成本对比。
- **推理：** CARLA 主表在 A6000 上报告 Large 平均推理步耗时 **211.7 ms**，约 **4.7 Hz**；同表 VAD 为 278.3 ms、UniAD-Base 为 663.4 ms、TCP 为 83 ms。规模表另报 Small / Base / Large 的平均模型耗时为 **93.8 / 139.6 / 221.6 ms**。这些数字的统计口径不完全相同，也不能直接视为实车端到端控制延迟。
- **评测开销：** 作者称 Large 在 220 条路线上的完整评测使用 8 张 A800 约需 **2–3 天**；这是评测耗时，不是训练耗时。

## 5. 实验数量与证据充分性

- **实验覆盖较广。** 按主题可归纳为 **约 8 类**：两套主基准、任务架构与训练策略消融、任务头消融、模型扩展研究、四类传感器扰动、中间任务与同期架构对比，以及 UniAD 单阶段与两阶段训练对照。
- **主对比设计较清楚。** Bench2Drive 使用官方 220 条路线做主比较，没有用 Dev10 替代；nuScenes 区分额外自车状态，Bench2Drive 标明专家蒸馏，有助于识别输入和训练信号的差异。
- **消融适合验证方向，不宜过度解读小差异。** Dev10 仅有 10 条路线，成功率每变化一条路线就相差 10 个百分点。附录给出了 Base 的三次随机种子结果，但没有对所有关键变体报告方差或置信区间。跨论文比较的骨干、输入、蒸馏和延迟测量方式也未完全统一，不能把全部差距都归因于架构。

## 6. 主要结论与发现

| 结论 | 论文证据 |
|---|---|
| **闭环成功率提升，但不是所有指标领先。** | Bench2Drive 上 Large 的驾驶分数为 **63.46**、成功率为 **35.01%**，高于 UniAD-Base 的 **45.81 / 16.36%** 和 VAD 的 **42.35 / 15.00%**。其成功率在主表中最高，但 DriveAdapter 的驾驶分数更高（**64.22**）。 |
| **开环规划兼顾轨迹误差和碰撞率。** | nuScenes 不使用额外自车状态时，平均 L2 / 碰撞率为 **0.40 m / 0.11%**；使用时为 **0.33 m / 0.07%**。后者不是所有单项最优：AD-MLP 的 L2 为 **0.29 m**，附录中也有同期稀疏方法达到 **0.06%** 碰撞率。 |
| **单阶段联合训练可行，但中间层监督很重要。** | Dev10 上直接联合训练与先预训练感知的驾驶分数分别为 **60.45 / 60.22**；移除中间层监督降至 **51.67**。单阶段训练不依赖单独的感知预训练，并不意味着可省略多任务或逐层监督。 |
| **三种注意力都有贡献，传感器输入最关键。** | Dev10 完整模型为 **60.45** 分；去除 SCA、TSA、TCA 后分别为 **8.41、52.37、56.22**。任务交互带来的增益支持保留跨任务连接，但没有单独验证究竟哪些交互方向贡献最大。 |
| **任务头设计和解码器扩展有效。** | 局部坐标预测将 minADE 从 **2.68** 降至 **1.34**；点级地图位置编码使 mAP 从 **14.55** 升至 **20.25**；多模式规划使驾驶分数从 **49.19** 升至 **60.45**。Small → Base → Large 的 Dev10 分数为 **45.04 → 60.45 → 68.22**；在论文所试配置中，扩大解码器比单独扩大图像骨干更有利于规划。 |

## 7. 相对优势与亮点

- **兼顾任务协同和训练稳定性。** 相比 UniAD 式串行架构，每项任务都能直接访问图像和历史，不必等上游模块先学好；相比 ParaDrive 式切断任务连接，仍可让规划查询利用目标和地图信息。附录中，nuScenes 检测 NDS 达 **59.3**，高于 UniAD 的 **49.8** 和 ParaDrive 的 **48.0**，表明规划改进并非以牺牲报告中的中间任务指标为代价。
- **多模式规划减轻轨迹平均。** 六类候选允许模型分别表达停车、直行和转向，而不必用一条回归轨迹折中。Bench2Drive 五类驾驶能力平均分为 **38.60%**，合流、超车和交通标志场景表现突出，但紧急制动和让行并非最优。
- **受测传感器扰动下更稳健。** 例如外参错误使 DriveTransformer 的闭环驾驶分数下降 **5.94%**，VAD-Base 则下降 **28.04%**；四类扰动下，DriveTransformer 的驾驶分数和检测 NDS 相对降幅均更小。这说明它在所测扰动下更稳健，但不是实车安全证明或跨域泛化证明。
- **在相近任务范围下提供有竞争力的效率。** Large 比主表中的 UniAD、VAD 延迟低；Small 的报告耗时低于 100 ms。其效率优势主要来自省去稠密 BEV 并复用历史查询，而非在所有基线和模型规格上都最快。

## 8. 不足与局限

- **仿真闭环与实车闭环仍有缺口。** CARLA 能验证系统如何应对自身动作带来的后续状态变化，但不能替代真实交通中的交互验证；nuScenes 的开环碰撞率也不等同于实车事故率。两套基准提供互补证据，而非对同一种部署能力的重复验证。
- **实时性和驾驶品质有取舍。** Large 仍有约 **6.46 亿参数**，主表推理超过 **200 ms**，且未报告实车硬件上的尾延迟、功耗或完整控制链路耗时。其 Bench2Drive 舒适度为 **20.78**，低于 VAD 的 **46.01**，说明成功率提升并不自动带来更平顺的驾驶。
- **依赖多任务标注，数据扩展性尚未充分检验。** 联合训练需要检测、运动预测、地图和规划监督。论文主要扩大模型深度和宽度，没有系统检验低标注条件、训练数据量增长或跨城市迁移。固定六类规划和最高置信度选轨也可能欠覆盖长尾行为；开环 L2 还可能受到自车状态与数据分布偏差影响。
- **稀疏记忆和并行耦合带来工程代价。** 历史窗口约为 Bench2Drive 的 **1 秒**、nuScenes 的 **2 秒**，不足以证明更长时域的收益；Top-K 也可能丢弃低置信度但决策相关的目标。作者指出，多任务共享表征和联合更新虽减少了人为级联，却增加了故障归因、独立调试和模块维护的难度。

（完）
