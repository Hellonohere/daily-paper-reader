---
title: "DiffusionDrive: Truncated Diffusion Model for End-to-End Autonomous Driving"
title_zh: DiffusionDrive：用于端到端自动驾驶的截断扩散模型
authors: "Liao, Bencheng, Chen, Shaoyu, Yin, Haoran, Jiang, Bo, Wang, Cheng, Yan, Sixu, Zhang, Xinbang, Li, Xiangyu, Zhang, Ying, Zhang, Qian, Wang, Xinggang"
date: 2025-06-01
pdf: "https://openaccess.thecvf.com/content/CVPR2025/papers/Liao_DiffusionDrive_Truncated_Diffusion_Model_for_End-to-End_Autonomous_Driving_CVPR_2025_paper.pdf"
tags: ["query:e2e-ad-core"]
score: 10.0
evidence: 以多模态锚点和截断扩散生成端到端驾驶轨迹
tldr: 扩散策略可以表示多种合理的驾驶动作，但从纯噪声开始反复去噪，难以满足动态交通中的实时规划要求。DiffusionDrive用多模态轨迹锚点定义初始高斯分布，再以截断的扩散过程学习生成不同的驾驶动作。所给摘要未列出具体延迟或评测成绩，但该设计缩短了用于轨迹生成的去噪过程，为在端到端系统中兼顾驾驶行为多样性与实时推理提供了直接方案。
source: CVPR-2025-Accepted
selection_source: topic_research
id: cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper
canonical_id: "work:bf555b8b05a7a617b60eedd4"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 1650, \"height\": 673}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 1649, \"height\": 673}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 327, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 327, \"height\": 654}]"
motivation: 常规扩散策略需要多步去噪，难以在开放且动态的交通场景中实时生成多种合理的驾驶动作。
method: 在多模态轨迹锚点周围构建初始高斯分布，并截断扩散调度，学习由锚点附近的噪声生成驾驶动作。
result: 截断调度减少轨迹生成所需的去噪步骤；所给摘要未报告具体推理时延或驾驶基准成绩。
conclusion: 利用轨迹先验缩短扩散采样，为将多模态扩散策略用于实时端到端驾驶规划提供了可行设计。
---

## 摘要
近年来，扩散模型已成为机器人策略学习中一种强大的生成技术，能够对多模态动作分布进行建模。利用其能力实现端到端自动驾驶，是一个颇具前景的方向。然而，机器人扩散策略中大量的去噪步骤，以及交通场景更具动态性和开放性的特点，都给实时生成多样化驾驶动作带来了巨大挑战。为应对这些挑战，我们提出一种新型截断扩散策略，该策略引入先验多模态锚点并截断扩散日程，使模型能够学习从锚定高斯分布到多模态驾驶动作分布的去噪过程。此外，我们设计了一种高效的级联扩散解码器，以增强模型与条件场景上下文的交互。所提出的模型 DiffusionDrive 相较于标准扩散策略，将去噪步骤减少了 10 倍，仅用 2 步即可实现更优的多样性与质量。在面向规划的 NAVSIM 数据集上，采用对齐的 ResNet-34 主干网络时，DiffusionDrive 在不借助额外技巧的情况下取得 88.1 PDMS，创下新纪录；同时，其在 NVIDIA 4090 上以 45 FPS 的实时速度运行。具有挑战性的场景定性结果进一步证实，DiffusionDrive 能够稳健地生成多样且合理的驾驶动作。

## Abstract
Recently, the diffusion model has emerged as a powerful generative technique for robotic policy learning, capable of modeling multi-mode action distributions. Leveraging its capability for end-to-end autonomous driving is a promising direction. However, the numerous denoising steps in the robotic diffusion policy and the more dynamic, open-world nature of traffic scenes pose substantial challenges for generating diverse driving actions at a real-time speed. To address these challenges, we propose a novel truncated diffusion policy that incorporates prior multi-mode anchors and truncates the diffusion schedule, enabling the model to learn denoising from anchored Gaussian distribution to the multi-mode driving action distribution. Additionally, we design an efficient cascade diffusion decoder for enhanced interaction with conditional scene context. The proposed model, DiffusionDrive, demonstrates 10x reduction in denoising steps compared to vanilla diffusion policy, delivering superior diversity and quality in just 2 steps. On the planning-oriented NAVSIM dataset, with the aligned ResNet-34 backbone, DiffusionDrive achieves 88.1 PDMS without bells and whistles, setting a new record, while running at a real-time speed of 45 FPS on an NVIDIA 4090. Qualitative results on challenging scenarios further confirm that DiffusionDrive can robustly generate diverse plausible driving actions.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究问题**：端到端自动驾驶规划需要从传感器输入直接产生未来轨迹。常见单轨迹回归方法难以表达驾驶决策的多种可能性；扩散策略虽能生成多模态动作，但从纯高斯噪声开始迭代去噪，通常需要较多步骤，推理成本高，而且在复杂交通场景中不同噪声可能收敛到相似轨迹，出现模式塌缩。
- **研究动机**：人类驾驶并非从完全随机的行为起步，而是围绕常见驾驶模式作出选择并根据场景调整。论文据此将轨迹先验引入扩散规划：先围绕多模态轨迹锚点构造初始分布，再从该分布进行较短的去噪。
- **整体含义**：DiffusionDrive 试图把扩散模型的多模态生成能力与轨迹先验结合，在保留多样化规划能力的同时减少采样步骤，使扩散规划更适合实时端到端驾驶。

## 2. 架构范式与方法论

- **技术路线归类**：
  - 属于**端到端自动驾驶中的扩散式轨迹规划器**，核心创新是**截断扩散策略**与**级联扩散解码器**。
  - NAVSIM 主实验采用 Transfuser 风格的传感器融合与 BEV 场景特征，规划器通过场景特征及感知查询与轨迹交互；因此可描述为 **BEV/查询条件化的扩散规划**。
  - 它不是 VLA/VLM 快慢双系统、世界模型、强化学习或偏好对齐后训练方法，也不是以稀疏场景表示本身为核心的架构。
- **核心数据流**：
  1. 摄像头与 LiDAR 输入感知模块，得到 BEV 特征，以及可用的 agent/map 等结构化查询。
  2. 从多模态轨迹锚点附近采样一组带噪轨迹，作为扩散规划的初始候选。
  3. 扩散解码器通过空间交叉注意力读取 BEV/PV 特征，并与 agent/map 查询交互。
  4. 解码器结合扩散时间步信息，预测轨迹修正量及置信度；经级联层和 DDIM 更新逐步去噪。
  5. 输出候选轨迹及其分数，选择最高置信度轨迹作为最终规划结果。
- **截断扩散的关键细节**：
  - 训练时通过 K-Means 从训练轨迹中聚类得到锚点 \(a_k\)，对锚点只施加较小幅度的噪声，构造锚定高斯分布。模型学习从这些带噪锚点重建真实轨迹，并对候选轨迹作分类打分。
  - 损失由轨迹重建损失（L1）和二分类交叉熵组成；距真实轨迹最近的锚点对应正样本，其余为负样本。
  - NAVSIM 设置使用 **20 个训练锚点**，训练噪声调度截断至完整调度的 **50/1000**；推理采用 **2 步去噪**。推理候选数量可调整，不必固定等于训练锚点数。
- **解码器设计**：
  - 使用基于轨迹位置的稀疏可变形空间交叉注意力，从 BEV/PV 特征抽取环境信息；
  - 与感知模块提供的 agent/map 查询进行交互；
  - 通过时间步调制编码去噪阶段，并以级联解码层逐步修正轨迹。不同推理去噪步之间共享解码器参数。

## 3. 实验设计

- **NAVSIM**：
  - 使用面向规划的 **NAVSIM navtest** 评测，训练数据为 navtrain。
  - 评测基于非反应式仿真，并报告 PDMS 及其组成指标：无责任碰撞（NC）、可行驶区域合规（DAC）、碰撞时间（TTC）、舒适性（Comf.）和自车进度（EP）。
  - 论文将该评测称为闭环指标；但需注意，NAVSIM 的非反应式仿真并不等同于交通参与者会对自车动作作出响应的真实交互式闭环测试。
  - 主要对比包括 UniAD、PARA-Drive、LTF、Transfuser、DRAMA、VADv2，以及 Hydra-MDP 系列。
- **nuScenes**：
  - 在 SparseDrive 框架上实现 DiffusionDrive，采用 **开环**规划指标，报告不同未来时刻的轨迹 L2 误差、碰撞率及 FPS。
  - 对比 ST-P3、UniAD、OccNet、VAD、SparseDrive 等方法。
- **实验类型**：除跨数据集对比外，还包括从 Transfuser 到扩散规划器的路线比较、解码器模块消融、去噪步数、级联层数及推理采样数量的消融，以及 NAVSIM 挑战场景的定性可视化。

## 4. 资源与算力

- **训练**：NAVSIM 主实验使用 **8 张 NVIDIA 4090**，总 batch size 为 **512**，从头训练 **100 个 epoch**，使用 AdamW，学习率为 \(6\times10^{-4}\)。
- **推理**：
  - NAVSIM 上 DiffusionDrive 在 NVIDIA 4090 上报告 **45 FPS**。
  - 论文表格给出的规划模块每步去噪时间约 **3.8 ms**，推理使用 2 步，规划模块总计约 **7.6 ms**；该数值是论文报告的模块耗时，不应直接视作完整车载系统端到端时延。
  - nuScenes 上报告 **8.2 FPS**，其评测实现和推理配方与 NAVSIM 主实验不同。
- **未报告信息**：论文未明确给出训练总耗时、显存峰值、完整感知—规划系统延迟、车载硬件上的帧率，或不同硬件平台的运行结果。

## 5. 实验数量与充分性

- **大致覆盖范围**：
  - 2 个数据集：NAVSIM 与 nuScenes；
  - NAVSIM 主结果对比、规划模块路线对比、定性案例；
  - 多项消融：空间注意力与 agent/map 交互、级联机制、去噪步数、级联阶段数、采样候选数；
  - nuScenes 开环指标对比。
- **充分性评价**：
  - 论文较系统地验证了方法的规划表现、效率与模块设计，尤其是 NAVSIM 上的消融和与 Transfuser 的路线对照，有助于说明收益不仅来自更换主干网络。
  - 公平性方面，NAVSIM 主结果尽量采用相同 ResNet-34 主干和相近设置；但不同方法的训练监督、后处理和实现细节并不完全相同。论文特别指出 Hydra-MDP 的某一变体使用了额外规则评分监督与置信度后处理，因此与其比较不能简单视为完全同条件。
  - 评测广度仍有限：数据集只有两个，nuScenes 是开环评测；没有 Bench2Drive/CARLA 等交互式闭环压力测试，也没有实际车辆部署验证。

## 6. 主要结论与发现

- 在 NAVSIM 上，DiffusionDrive 以 ResNet-34 达到 **88.1 PDMS**，并报告 45 FPS；相较 Transfuser 的 84.0 PDMS 提升 **4.1 分**。
- 相比 vanilla diffusion policy（Transfuser DP），推理去噪步数从 **20 步降至 2 步**，同时提升规划质量和轨迹多样性。论文给出的多样性指标显示，DiffusionDrive 的模式多样性得分为 **74%**。
- 相比 VADv2 使用的 8192 个轨迹锚点，主实验只使用 20 个锚点；论文据此强调，扩散生成能在较少先验锚点基础上进一步产生连续、多样的轨迹，而非仅从大规模固定词表中挑选。
- nuScenes 开环评测中，DiffusionDrive 的平均 L2 误差为 **0.57 m**，平均碰撞率为 **0.08%**，优于表中 VAD 和 SparseDrive 的相应结果；但其 FPS 为 8.2，低于 SparseDrive 的 9.0。

## 7. 相对优势与亮点

- **兼顾效率与多模态规划**：锚点先验让采样从更合理的轨迹区域开始，避免从纯噪声生成所需的大量迭代；NAVSIM 中仅需两步去噪。
- **相较单轨迹回归更能表达行为选择**：候选轨迹可覆盖直行、变道、避让等不同决策，定性结果展示了高分轨迹及其他合理备选轨迹。
- **相较固定大词表更灵活**：锚点负责提供先验分布，而扩散模型可在锚点附近生成连续轨迹；推理时采样数量还能动态调整。
- **规划指标提升较全面**：NAVSIM 上不仅 PDMS 提升，NC、DAC、TTC 和 EP 等子指标也整体较强。相较 Hydra-MDP-V8192-W-EP，表中 DiffusionDrive 的 PDMS 高 **1.6 分**、EP 高 **3.5 分**；后者使用额外监督及后处理，因此两者设置存在差异。
- **可迁移到不同感知框架**：主实验基于 Transfuser 风格输入，nuScenes 实现则建立在 SparseDrive 上，说明该规划思路并非只能绑定单一感知架构。

## 8. 不足与局限

- **锚点先验可能带来覆盖偏差**：锚点由训练集轨迹聚类得到，效果依赖训练数据中的行为分布。罕见、训练中不足或分布外的驾驶模式是否能被充分覆盖，论文没有系统验证。
- **多样性不等同于安全性**：候选轨迹多样、可视化合理，并不自动保证每条轨迹都安全或可执行。最终评估主要依赖数据集规划指标，缺少大规模交互式闭环及真实道路测试。
- **对闭环泛化的证据有限**：NAVSIM 使用非反应式仿真；nuScenes 使用开环指标。交通参与者对自车行为的反应、长期误差累积和策略交互效果尚未充分检验。
- **延迟结论需结合部署场景理解**：45 FPS 是 NVIDIA 4090 上的报告结果；未提供车载计算平台、完整传感器链路延迟、最坏时延或安全冗余计算开销，不能直接推断其可在量产车载硬件上满足实时要求。
- **对训练数据和标注依赖仍在**：方法从人工示范轨迹中学习，轨迹分布和标注质量会影响锚点及生成策略；对演示偏差、长尾场景和错误示范的处理未展开。
- **基准结论有范围限制**：NAVSIM 结果突出，但尚不能据此断言在所有数据集、传感器配置和驾驶场景中都优于主流方法。论文也未报告大规模随机种子重复实验或统计显著性分析。

（完）
