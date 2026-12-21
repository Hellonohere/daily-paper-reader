---
title: Navigation-Guided Sparse Scene Representation for End-to-End Autonomous Driving
title_zh: 导航引导的端到端自动驾驶稀疏场景表示
authors: "Peidong Li, Dixiao Cui"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/47cf6de08432fb54ffd6b44fc1260413-Paper-Conference.pdf"
tags: ["query:e2e-ad-core"]
score: 10.0
evidence: 仅用十六个导航引导词元形成面向规划的稀疏场景表示
tldr: 端到端驾驶常依赖带标注的目标与地图子任务，既增加人工成本，也限制数据扩展和实时部署。SSR用仅十六个导航引导词元提取与驾驶意图相关的场景信息，并通过时序模块对齐预测与实际未来场景。所给摘要报告该设计不再需要人工指定的感知监督子任务，但未列出基准成绩。它为研究如何用极少词元支撑规划提供了直接案例。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-vv76fcyffn
canonical_id: "work:532d12a8b5ab616c862def01"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/47cf6de08432fb54ffd6b44fc1260413-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/47cf6de08432fb54ffd6b44fc1260413-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2000, \"height\": 600}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 911, \"height\": 349}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 911, \"height\": 347}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 1586, \"height\": 683}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 1886, \"height\": 402}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-006.webp\", \"caption\": \"\", \"page\": 10, \"index\": 6, \"width\": 390, \"height\": 780}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-007.webp\", \"caption\": \"\", \"page\": 10, \"index\": 7, \"width\": 390, \"height\": 780}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-008.webp\", \"caption\": \"\", \"page\": 10, \"index\": 8, \"width\": 390, \"height\": 780}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-009.webp\", \"caption\": \"\", \"page\": 10, \"index\": 9, \"width\": 390, \"height\": 780}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-010.webp\", \"caption\": \"\", \"page\": 10, \"index\": 10, \"width\": 390, \"height\": 780}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-011.webp\", \"caption\": \"\", \"page\": 10, \"index\": 11, \"width\": 390, \"height\": 780}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-012.webp\", \"caption\": \"\", \"page\": 10, \"index\": 12, \"width\": 2933, \"height\": 800}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-013.webp\", \"caption\": \"\", \"page\": 15, \"index\": 13, \"width\": 2933, \"height\": 800}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-014.webp\", \"caption\": \"\", \"page\": 15, \"index\": 14, \"width\": 2933, \"height\": 800}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-015.webp\", \"caption\": \"\", \"page\": 15, \"index\": 15, \"width\": 2933, \"height\": 800}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-016.webp\", \"caption\": \"\", \"page\": 16, \"index\": 16, \"width\": 2933, \"height\": 800}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-017.webp\", \"caption\": \"\", \"page\": 16, \"index\": 17, \"width\": 2933, \"height\": 800}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-vv76fcyffn/fig-018.webp\", \"caption\": \"\", \"page\": 16, \"index\": 18, \"width\": 938, \"height\": 557}]"
motivation: 显式目标和地图感知子任务依赖昂贵标注，同时限制实时部署效率与训练数据扩展。
method: 以十六个导航引导词元提取规划所需的场景信息，并在时序上对齐预测与实际未来场景。
result: 该设计无需人工指定的监督感知子任务，并将场景表示压缩为十六个导航引导词元。
conclusion: 导航意图可用于选择规划所需的稀疏场景信息，是研究低开销端到端架构的直接案例。
---

## 摘要
端到端自动驾驶（E2EAD）方法通常依赖有监督感知任务来提取显式场景信息（例如物体、地图）。这种依赖需要昂贵的标注，并限制了实时应用中的部署能力和数据规模扩展性。本文提出一种新型框架 SSR，仅利用 16 个导航引导 token 作为稀疏场景表示，高效提取对 E2EAD 至关重要的场景信息。我们的方法无需人工设计的有监督子任务，使计算资源能够集中于与导航意图直接相关的关键要素。此外，我们还提出一种时序增强模块，通过自监督将预测的未来场景与实际未来场景对齐。在 nuScenes 上，与 UniAD 相比，SSR 的 L2 误差相对降低 27.2%，碰撞率降低 51.6%，推理速度提升 10.9 倍，训练速度提升 13 倍。此外，在 CARLA 的 Town05 Long 基准测试中，SSR 的驾驶得分比 VAD-Base 高出 48.6 分。该框架标志着实时自动驾驶系统取得了重大进展，并为未来的可扩展部署开辟了道路。代码见 https://github.com/PeidongLi/SSR。

## Abstract
End-to-End Autonomous Driving (E2EAD) methods typically rely on supervised perception tasks to extract explicit scene information (e.g., objects, maps). This reliance necessitates expensive annotations and constrains deployment and data scalability in real-time applications. In this paper, we introduce SSR, a novel framework that utilizes only 16 navigation-guided tokens as Sparse Scene Representation, efficiently extracting crucial scene information for E2EAD. Our method eliminates the need for human-designed supervised sub-tasks, allowing computational resources to concentrate on essential elements directly related to navigation intent. We further introduce a temporal enhancement module, aligning predicted future scenes with actual future scenes through self-supervision. SSR achieves a 27.2\% relative reduction in L2 error and a 51.6\% decrease in collision rate to UniAD in nuScenes, with a 10.9× faster inference speed and 13× faster training time. Moreover, SSR outperforms VAD-Base with a 48.6-point improvement on driving score in CARLA's Town05 Long benchmark. This framework represents a significant leap in real-time autonomous driving systems and paves the way for future scalable deployment. Code is available at https://github.com/PeidongLi/SSR.

---

## 论文详细总结（自动生成）

# 导航引导的端到端自动驾驶稀疏场景表示（SSR）

**作者：** Peidong Li、Dixiao Cui｜**会议：** ICLR 2025｜[论文](https://proceedings.iclr.cc/paper_files/paper/2025/file/47cf6de08432fb54ffd6b44fc1260413-Paper-Conference.pdf) · [代码](https://github.com/PeidongLi/SSR)

## 1. 核心问题与研究动机

- **端到端规划是否必须先显式识别场景中的目标、地图和占用信息？** UniAD、VAD 等方法虽然联合训练感知与规划，但仍保留多个独立监督的感知任务。这不仅需要额外标注，也增加了训练和推理开销。
- SSR 将问题从“如何完整描述场景”改为“**给定导航意图，规划器需要保留哪些场景信息？**”其做法是先用导航命令调节鸟瞰图（BEV）特征，再将其压缩为 16 个场景 token，由轨迹监督和未来特征预测共同训练。
- 论文验证的是**不需要显式感知任务及其标注，也能学到对规划有用的表示**，而不是自动驾驶不再需要感知，也不是整个系统无需监督。轨迹规划仍采用模仿学习。

## 2. 架构范式与方法论

**技术归类：视觉 BEV／Query-based 端到端规划，采用“密集 BEV 编码、稀疏场景表示、查询式轨迹解码”的混合架构。** 它不是从图像编码开始就端到端稀疏的架构，也不属于扩散规划器、VLA/VLM 快慢双系统或强化学习后训练路线。其未来特征预测器具有动作条件化潜在动态建模的特点，但只用于训练，不是在推理时模拟多种未来并搜索轨迹的世界模型规划器。

1. **多视角图像 → 密集 BEV。** 图像骨干提取各相机特征，BEVFormer 式编码器融合当前多视角信息与上一帧 BEV。nuScenes 配置中，密集 BEV 网格大小为 `100 × 100`。
2. **导航命令 + 密集 BEV → 16 个场景 token。** 场景词元学习器（Scenes TokenLearner，STL）先通过 SE 模块将左转、右转、直行等命令注入 BEV 特征。随后，每个 token 学习一张空间注意力图，对导航感知的 BEV 特征加权并做全局平均池化，最后用自注意力整合 token 间信息，得到 `16 × 256` 的表示。token 不对应预先指定的车辆、车道线或占用类别。
3. **场景 token → 规划轨迹。** 按导航命令和未来时刻组织航点查询，查询通过交叉注意力读取 16 个场景 token，再由 MLP 回归轨迹点，并按当前命令选取输出。这里的“多模态”是**不同导航命令对应的轨迹分支**，不是在相同命令下生成多个带概率的候选轨迹。
4. **训练时用未来 BEV 增强表示。** 未来特征预测器（FFP）通过运动感知层归一化将预测轨迹注入当前 token，经自注意力得到未来 token，再利用由当前 BEV 生成的空间权重将其重建成稠密 BEV。由于相邻帧的 token 可能关注不同区域，模型不逐一对齐 token，而是用真实下一帧编码得到的 BEV 特征作为重建目标。总损失为 **L1 轨迹模仿损失 + L2 BEV 重建损失**，两项等权；FFP 不参与推理。

## 3. 实验设计：数据集、基准与对比方法

| 评测类型 | 数据集与基准 | 主要指标 | 代表性基线 |
|---|---|---|---|
| **真实数据开环** | **nuScenes**；从历史观测预测未来 3 秒轨迹，间隔 0.5 秒，报告 1、2、3 秒结果 | 轨迹 L2 位移误差、预测轨迹碰撞率（CR）、推理 FPS | UniAD、VAD-Tiny/Base、PARA-Drive、GenAD、LAW、UAD、SparseDrive、BEV-Planner 等 |
| **仿真闭环** | **CARLA Town05 Long**；训练数据由 Roach 在 Town01/03/04/06 以 2 Hz 采集，共约 18.9 万帧，训练城镇与测试城镇不重合 | 驾驶得分（DS）、路线完成率（RC）、违规得分（IS）；DS 为 RC 与 IS 的乘积 | 摄像头方法 TCP、VAD-Base、Roach、ST-P3 等，以及使用摄像头和 LiDAR 的 ThinkTwice、DriveAdapter、Transfuser |

- **开环口径有区别。** 论文同时报告 VAD 风格的 `AVG` 和 UniAD 风格的 `MAX`。以 L2 为例，前者累计平均截至该时刻的各帧误差，后者取对应时刻的误差。论文的 `MAX` 碰撞率纳入行人，而其指出 UniAD 原始占用评价排除了行人，因此即使同列 `MAX`，也不宜视为完全同口径。表 1 的比较不在规划模块使用自车状态输入。
- **闭环不是直接复用开环模型。** CARLA 配置更换了图像骨干，导航输入加入目标点，并采用 TCP 规划头。它验证了 SSR 设计在另一套闭环配置中的有效性，而不是证明 nuScenes 模型可直接迁移。论文未报告 NAVSIM、Bench2Drive 或真实道路闭环测试。

## 4. 资源与算力

| 项目 | 论文报告 |
|---|---|
| **nuScenes 训练** | 8 张 NVIDIA RTX 3090；每卡 batch size 1；训练 12 个 epoch，约 **11 小时**；ResNet-50，输入 `640 × 360` |
| **CARLA 训练** | 4 张 RTX 3090；每卡 batch size 32；训练 60 个 epoch；ResNet-34，输入 `900 × 256`；未报告总训练耗时 |
| **SSR 推理** | RTX 3090、batch size 1，**19.6 FPS**，折合约 **51 ms/帧** |
| **推理耗时分布** | 图像骨干与密集 BEV 编码占 **90.7%**，STL 占 **7.8%**，规划解码器占 **1.5%** |

论文报告训练耗时约为 UniAD 的 **1/13**，推理 FPS 约为其 **10.9 倍**。但表中 UniAD 的 1.8 FPS 来自 A100，而 SSR 的结果来自 RTX 3090，两者骨干也不同，因而这是**所报告系统配置之间的速度比较**，不能单独归因于 16 个 token。车载硬件表现、峰值显存和尾延迟未报告。

## 5. 实验数量与证据充分性

- **实验覆盖：** 有 **2 套主基准**和 **6 类定量消融或补充实验**：模块组合、token 数量、导航引导、辅助感知分支、感知预训练、错误导航命令。另有延迟拆解、注意力可视化及失败案例，未见独立的多城镇闭环压力测试。
- **消融能解释哪些设计起作用。** 直接用密集 BEV 规划时，平均开环碰撞率为 **0.43%**；加入 STL 后降至 **0.20%**，再加入 FFP 后降至 **0.15%**。三者平均 L2 误差为 **0.76、0.75、0.75 m**，说明这里的主要改善体现在碰撞指标，而不是平均位移误差。**8 个 token** 的平均 L2 最低（**0.69 m**），**16 个 token** 在测试配置中平均碰撞率最低。
- **公平性与充分性：** 双开环口径、无感知分支对比和独立测试城镇增强了证据；但不同基线的骨干、输入分辨率、输入模态、硬件与碰撞定义并不完全统一。辅助感知分支只按 12 个 epoch 联合训练，论文也承认可能训练不足。主要结果未给出多随机种子方差或置信区间，闭环测试也没有逐一隔离 STL 和 FFP 的贡献。因此，证据足以支持 SSR 在**所测基准**中的有效性，但不足以证明监督感知在其他架构或场景中普遍无益。

## 6. 主要结论与发现

- **nuScenes 开环：** 在论文默认 `MAX` 口径下，SSR 的平均 L2 为 **0.75 m**、平均碰撞率为 **0.15%**；UniAD 表中对应为 **1.03 m、0.31%**，按报告值分别相对降低 **27.2%** 和 **51.6%**。`AVG` 口径下，SSR 为 **0.39 m、0.06%**，其中碰撞率与表中 UAD 持平。
- **CARLA 闭环：** SSR 的 **DS / RC / IS 为 78.9 / 95.5% / 0.83**。驾驶得分比 VAD-Base 的 30.3 高 **48.6 分**；按表 2，较 TCP 的 57.2 高 **21.7 分**，正文所称 31.7 分与表格不一致。
- **导航命令不仅选轨迹，也改变场景编码。** 同一画面切换左转、直行或右转命令，token 的高激活位置随之变化。可视化还显示，不同 token 倾向覆盖不同 BEV 区域，整体更强调车辆前方。这说明导航输入确实影响了模型读取的信息，但不能据此认定 token 已具备确定的目标或风险语义。

## 7. 相对优势与亮点

- **减少标注负担。** 相比 UniAD、VAD 和 SparseDrive 等依赖显式感知监督的方法，SSR 不需要为规划训练增加检测、地图或占用标注，也不依赖数百个任务专用查询；与同样不使用辅助感知任务的 LAW 相比，SSR 在表中 `AVG` 口径下取得更低的轨迹误差和碰撞率，推理速度基本相当。
- **低成本增强时序表示。** FFP 用相邻帧特征提供训练信号，消融显示它进一步降低了开环碰撞率，而推理时无需运行该分支。稀疏规划解码器本身仅占约 **1.5%** 的推理耗时。
- **闭环优势不只体现在路线完成。** SSR 在 Town05 Long 上的路线完成率与 ThinkTwice 相同（**95.5%**），但违规得分更高（**0.83 对 0.69**），因而驾驶得分更高。这比单纯报告开环轨迹更接近实际驾驶表现，但只是单一仿真基准内的证据，并不等同于跨域泛化或安全保证。

## 8. 不足与局限

- **开环与真实闭环仍有距离。** nuScenes 的短时轨迹误差和碰撞检查不能度量车辆执行动作后引起的交互变化或长期误差累积；闭环仅覆盖 CARLA Town05 Long，缺少真实道路、跨地区和多类长尾场景验证。
- **导航依赖和偏差风险。** 简单的左转、右转、直行命令难以准确描述变道等动作。附录中，统一输入右转或随机命令时，平均开环碰撞率由 **0.15%** 升至 **0.53%** 或 **0.31%**，而平均 L2 只升至 **0.80 m** 或 **0.78 m**。这说明平均位移误差可能掩盖错误指令带来的风险；论文还展示了历史特征零初始化导致的首帧失败。
- **稀疏化没有消除前端瓶颈。** SSR 仍需构建密集 BEV，图像骨干与 BEV 编码占据九成以上推理耗时。桌面 GPU 上测得的吞吐量不能直接说明车端满足时延和功耗约束，尤其是尚未计入完整传感器到控制链路的成本。
- **弱化了感知标注依赖，而非消除了数据依赖。** 训练仍需要专家轨迹、导航信号及可用于时序学习的连续观测。未来特征匹配只利用已观测到的后续场景，不能验证未执行动作的反事实结果；论文也未用数据规模实验验证减少感知标注后能获得多大的扩展收益。
- **潜在表示能否保留罕见风险仍待验证。** 16 个 token 是本实验中对精度与碰撞率的折中，并非普适最优。缺少显式目标或地图输出也使得注意力可视化难以回答一个工程问题：模型是否稳定保留了对安全关键但低频、弱显著的场景线索？

（完）
