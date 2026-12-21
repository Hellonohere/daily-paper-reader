# E2E-AD-Core · 入门导读

<div class="dpr-topic-result-actions"><button type="button" class="arxiv-tool-btn" data-topic-copy="docs/20251221-20261220-starter-e2e-ad-core/papers.md">复制完整清单</button> <a class="arxiv-tool-btn" href="docs/20251221-20261220-starter-e2e-ad-core/papers.md" download data-no-router>下载 Markdown 清单</a></div>

- **研究方向**：端到端自动驾驶核心架构与规划范式（BEV/Query-based、Sparse 稀疏架构、Diffusion 扩散规划器）及其优劣与闭环评测（nuScenes / NAVSIM / Bench2Drive）
- **覆盖范围**：arXiv 2025-12-21 ~ 2026-12-20；顶会近 24 个月（2024-12-21 ~ 2026-12-20）
- **精选论文**：共 20 篇（精读 20 篇 · 速读 0 篇）

> 说明：导读基于窗口内精选论文的标题、摘要与速览整理，不代表完整领域史，关键结论请结合原文核验。

## 方向概览

端到端自动驾驶的核心问题，是如何从多传感器观测与导航意图中学习能够支撑安全、可行且符合路线要求的驾驶决策。架构层面，研究正从稠密鸟瞰图（BEV）与串行感知—预测—规划管线，向稀疏查询、任务并行和统一时序建模拓展；规划层面，则从单轨迹回归转向多模态候选生成、扩散去噪与学习式选择。当前的关键挑战是兼顾场景信息完整性、轨迹多样性、物理可行性与实时计算，并通过交互式闭环、分布偏移和部署扰动评测，判断模型改进能否转化为稳定的驾驶行为。

**核心代表论文：**

- [Planning-Oriented End-to-End Autonomous Driving: Architectures, Evaluation, and Emerging Paradigms](/20251221-20261220-starter-e2e-ad-core/2608.20111v1-planning-oriented-end-to-end-autonomous-driving-architectures-evaluation-and-emerging-paradigms)（`Arxiv2608` · 10.0分） — 面向规划的端到端自动驾驶：架构、评估与新兴范式
- [DriveTransformer: Unified Transformer for Scalable End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-m42kr4w9p5-drivetransformer-unified-transformer-for-scalable-end-to-end-autonomous-driving)（`ICLR25` · 10.0分） — DriveTransformer：面向可扩展端到端自动驾驶的统一 Transformer
- [Navigation-Guided Sparse Scene Representation for End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-vv76fcyffn-navigation-guided-sparse-scene-representation-for-end-to-end-autonomous-driving)（`ICLR25` · 10.0分） — 导航引导的端到端自动驾驶稀疏场景表示
- [DiffusionDrive: Truncated Diffusion Model for End-to-End Autonomous Driving](/conference/cvpr-2025/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving)（`CVPR25` · 10.0分） — DiffusionDrive：用于端到端自动驾驶的截断扩散模型
- [What Matters for Scalable and Robust Learning in End-to-End Driving Planners?](/20251221-20261220-starter-e2e-ad-core/2603.15185v1-what-matters-for-scalable-and-robust-learning-in-end-to-end-driving-planners)（`Arxiv2603` · 10.0分） — 对于端到端驾驶规划器中的可扩展且鲁棒的学习而言，什么最重要？
- [Fail2Drive: Benchmarking Closed-Loop Driving Generalization](/20251221-20261220-starter-e2e-ad-core/2604.08535v1-fail2drive-benchmarking-closed-loop-driving-generalization)（`Arxiv2604` · 10.0分） — Fail2Drive：闭环驾驶泛化基准测试

## 1. 一、架构范式：从串行感知—预测—规划到统一任务建模

端到端并不意味着取消所有中间表征，更重要的是中间表征如何服务于最终规划，以及不同任务能否围绕驾驶目标共同优化。传统串行架构具有明确的任务分工，便于分别监督与诊断，但固定的信息传递顺序可能累积误差，也限制规划需求反向影响感知和预测。DriveTransformer让交通参与者、地图和规划查询在每个网络块中直接交互，以任务自注意力、传感器交叉注意力和时序交叉注意力取代人工规定的任务执行顺序。UniTeD进一步将统一建模扩展到生成过程，在共享空间中联合去噪感知与规划变量，使两个任务能够相互修正。两者分别代表判别式任务并行与生成式联合建模；后者还需要处理历史帧与当前帧之间的噪声水平差异，以及训练和推理阶段的分布偏移。评价统一架构时，应区分任务交互方式、表征形式和监督信号，避免将多项设计同时改变后的收益简单归因于端到端程度更高。

**相关论文：**

- [Planning-Oriented End-to-End Autonomous Driving: Architectures, Evaluation, and Emerging Paradigms](/20251221-20261220-starter-e2e-ad-core/2608.20111v1-planning-oriented-end-to-end-autonomous-driving-architectures-evaluation-and-emerging-paradigms)（`Arxiv2608` · 10.0分） — 面向规划的端到端自动驾驶：架构、评估与新兴范式
- [DriveTransformer: Unified Transformer for Scalable End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-m42kr4w9p5-drivetransformer-unified-transformer-for-scalable-end-to-end-autonomous-driving)（`ICLR25` · 10.0分） — DriveTransformer：面向可扩展端到端自动驾驶的统一 Transformer
- [UniTeD: Unified Temporal Diffusion for Joint Perception and Planning in Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2606.25736v1-united-unified-temporal-diffusion-for-joint-perception-and-planning-in-autonomous-driving)（`Arxiv2606` · 10.0分） — UniTeD：面向自动驾驶联合感知与规划的统一时序扩散

## 2. 二、场景表征：稠密 BEV、稀疏任务查询与导航引导词元

稠密 BEV 以规则空间网格组织场景信息，便于表达空间关系，但扩大感知范围、提高分辨率和融合长时序历史都会增加计算负担。稀疏架构通过减少参与计算的场景单元提高效率，却需要回答哪些信息值得保留。DriveTransformer采用具有任务语义的稀疏查询，直接访问传感器特征并缓存历史查询，在减少稠密表征开销的同时保留明确的任务结构。SSR则仅使用16个导航引导词元提取驾驶相关信息，取消人工设计的感知监督子任务，并利用未来场景对齐进行时序自监督；其在nuScenes上相对UniAD报告了27.2%的L2误差降幅和51.6%的碰撞率降幅。与之形成对照的是，BevAD从闭环表现重新审视高分辨率感知、轨迹解耦和生成式规划的组合，在Bench2Drive上取得72.7%的成功率。这些工作提示，稀疏化并非天然优于稠密表征：研究重点应是给定计算预算下的信息保留能力，尤其要检验导航相关性较弱却影响安全的场景要素是否被遗漏。

**相关论文：**

- [DriveTransformer: Unified Transformer for Scalable End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-m42kr4w9p5-drivetransformer-unified-transformer-for-scalable-end-to-end-autonomous-driving)（`ICLR25` · 10.0分） — DriveTransformer：面向可扩展端到端自动驾驶的统一 Transformer
- [Navigation-Guided Sparse Scene Representation for End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-vv76fcyffn-navigation-guided-sparse-scene-representation-for-end-to-end-autonomous-driving)（`ICLR25` · 10.0分） — 导航引导的端到端自动驾驶稀疏场景表示
- [What Matters for Scalable and Robust Learning in End-to-End Driving Planners?](/20251221-20261220-starter-e2e-ad-core/2603.15185v1-what-matters-for-scalable-and-robust-learning-in-end-to-end-driving-planners)（`Arxiv2603` · 10.0分） — 对于端到端驾驶规划器中的可扩展且鲁棒的学习而言，什么最重要？

## 3. 三、规划输出：从航点回归到多模态扩散与候选选择

同一交通场景可能允许减速让行、继续通行等不同决策，单轨迹回归容易将多种合理行为压缩为折中结果。扩散规划通过学习条件轨迹分布保留多个行为模式，但需要控制去噪成本，并解决候选生成与最终执行之间的选择问题。DiffusionDrive以多模态轨迹锚点构造初始高斯分布，通过截断扩散将去噪压缩至2步，在采用ResNet-34骨干网络的NAVSIM评测中取得88.1 PDMS，并在NVIDIA 4090上达到45 FPS。DiffE2E采用扩散、回归和分类协同解码，由扩散表达轨迹多样性，显式分支精细建模速度等关键控制变量。CdDrive则同时保留固定词表候选与场景自适应扩散候选，避免复杂场景覆盖不足与简单场景过度修正。另一条路线是直接对动力学可达的自车轨迹查询学习代价，将规划转化为具有显式代价接口的候选优化问题。比较这些方法时，应分别考察候选覆盖率、评分选择能力和实际执行质量，而不能把生成更多轨迹等同于获得更好的决策。

**相关论文：**

- [DiffusionDrive: Truncated Diffusion Model for End-to-End Autonomous Driving](/conference/cvpr-2025/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving)（`CVPR25` · 10.0分） — DiffusionDrive：用于端到端自动驾驶的截断扩散模型
- [DiffE2E: Rethinking End-to-End Driving with a Hybrid Diffusion-Regression-Classification Policy](/conference/neurips-2025/openreview-neurips-2025-wjnqespkqe-diffe2e-rethinking-end-to-end-driving-with-a-hybrid-diffusion-regression-classification-policy)（`NeurIPS25` · 10.0分） — DiffE2E：基于混合扩散—回归—分类策略，重新思考端到端自动驾驶
- [A Unified Candidate Set with Scene-Adaptive Refinement via Diffusion for End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2602.03112v2-a-unified-candidate-set-with-scene-adaptive-refinement-via-diffusion-for-end-to-end-autonomous-driving)（`Arxiv2602` · 10.0分） — 通过扩散实现端到端自动驾驶的统一候选集与场景自适应细化
- [Beyond Waypoint Regression: Query-Based Cost Learning over Reachable Ego Futures for End-to-End Driving](/20251221-20261220-starter-e2e-ad-core/2610.08123v1-beyond-waypoint-regression-query-based-cost-learning-over-reachable-ego-futures-for-end-to-end-driving)（`Arxiv2610` · 10.0分） — 超越航点回归：面向端到端驾驶的可达自车未来轨迹查询式代价学习

## 4. 四、扩散规划进阶：物理可行性、结构化生成与轨迹编辑

多模态轨迹在统计上合理，并不保证其曲率连续、满足车辆运动学约束或始终位于可行驶区域。FeaXDrive将无噪轨迹作为扩散全过程的建模对象，通过曲率约束训练、逆扩散中的可行驶区域引导和可行性感知强化学习，分别干预学习、采样与后训练阶段。HAD采用由粗到细的分层扩散，并以保留运动学结构的候选扩展替代容易产生不真实轨迹的扰动方式。D³-MoE从行为与物理两个维度解耦规划：一方面分离驾驶风格生成与选择，另一方面分别建模纵向和横向运动，再重组为统一轨迹。ReflectDrive-2则将连续轨迹生成问题转化为离散标记的并行掩码解码，使模型能够在初稿上局部重写轨迹。这些方法分别强调约束注入、生成结构、运动分解与局部修订，适用于不同的错误来源；比较时除综合规划得分外，还应关注约束违例、轨迹连续性、候选选择方式与额外推理开销。

**相关论文：**

- [FeaXDrive: Feasibility-aware Trajectory-Centric Diffusion Planning for End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2604.12656v2-feaxdrive-feasibility-aware-trajectory-centric-diffusion-planning-for-end-to-end-autonomous-driving)（`Arxiv2604` · 10.0分） — FeaXDrive：面向端到端自动驾驶的可行性感知轨迹中心扩散规划
- [HAD: Combining Hierarchical Diffusion with Metric-Decoupled RL for End-to-End Driving](/20251221-20261220-starter-e2e-ad-core/2604.03581v1-had-combining-hierarchical-diffusion-with-metric-decoupled-rl-for-end-to-end-driving)（`Arxiv2604` · 10.0分） — HAD：融合分层扩散与指标解耦强化学习的端到端自动驾驶框架
- [D&#36;^3&#36;-MoE:Dual Disentangled Diffusion Mixture-of-Experts for Style-Controllable End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2606.04884v1-d3-moedual-disentangled-diffusion-mixture-of-experts-for-style-controllable-end-to-end-autonomous-driving)（`Arxiv2606` · 10.0分） — D&#36;^3&#36;-MoE：面向风格可控端到端自动驾驶的双重解耦扩散混合专家模型
- [ReflectDrive-2: Reinforcement-Learning-Aligned Self-Editing for Discrete Diffusion Driving](/20251221-20261220-starter-e2e-ad-core/2605.04647v2-reflectdrive-2-reinforcement-learning-aligned-self-editing-for-discrete-diffusion-driving)（`Arxiv2605` · 10.0分） — ReflectDrive-2：面向离散扩散驾驶的强化学习对齐自编辑

## 5. 五、从模仿学习到闭环强化微调：纠正分布偏移

模仿学习主要拟合专家访问过的状态，而闭环执行中的微小偏差会改变后续观测，使规划器逐渐进入训练分布之外。扩散规划器的迭代去噪和滚动执行进一步增加了奖励归因难度。PlannerRFT通过双分支优化同时调整轨迹分布与去噪探索方向，在不改变原始推理流程的情况下提高奖励反馈的利用效率；HAD将多个驾驶目标的优化信号解耦，缓解单一耦合奖励难以区分不同驾驶目标的问题。PlanNudge采取更轻量的路线，冻结预训练规划器，仅学习对速度和曲率的二维修正，在nuPlan的六种设置中以约六分之一的环境交互步数和不到五分之一的模型计算量达到或超过所比较强化微调方法的最终得分。HDP则将扩散损失、轨迹表征、数据规模和强化后训练纳入大规模研究，并开展覆盖6类城市驾驶场景、200公里的实车测试。选择后训练方案时，首先应判断失败来自候选分布缺失、候选选择错误，还是已有计划的局部偏差；轻量纠偏的效率优势并不意味着它能够替代对缺失行为模式的重新学习。

**相关论文：**

- [PlannerRFT: Reinforcing Diffusion Planners through Closed-Loop and Sample-Efficient Fine-Tuning](/20251221-20261220-starter-e2e-ad-core/2601.12901v1-plannerrft-reinforcing-diffusion-planners-through-closed-loop-and-sample-efficient-fine-tuning)（`Arxiv2601` · 10.0分） — PlannerRFT：通过闭环与样本高效微调强化扩散规划器
- [HAD: Combining Hierarchical Diffusion with Metric-Decoupled RL for End-to-End Driving](/20251221-20261220-starter-e2e-ad-core/2604.03581v1-had-combining-hierarchical-diffusion-with-metric-decoupled-rl-for-end-to-end-driving)（`Arxiv2604` · 10.0分） — HAD：融合分层扩散与指标解耦强化学习的端到端自动驾驶框架
- [Your Diffusion-Based Driving Planner Only Needs a Nudge](/20251221-20261220-starter-e2e-ad-core/2611.29123v1-your-diffusion-based-driving-planner-only-needs-a-nudge)（`Arxiv2611` · 10.0分） — 你的扩散式驾驶规划器只需轻轻推一把
- [Unleashing the Potential of Diffusion Models for End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2602.22801v2-unleashing-the-potential-of-diffusion-models-for-end-to-end-autonomous-driving)（`Arxiv2602` · 10.0分） — 释放扩散模型在端到端自动驾驶中的潜力

## 6. 六、评测体系：从开环轨迹匹配到闭环泛化与部署鲁棒性

不同评测协议回答的问题并不相同。nuScenes开环评测适合比较预测轨迹与专家轨迹的偏差及相关碰撞指标，但无法充分检验策略改变自身后续观测后的恢复能力。NAVSIM通过真实驾驶日志上的非反应式评测，以PDMS、EPDMS等指标考察规划质量，其结果不应直接等同于交互式闭环表现。基于CARLA的Bench2Drive允许驾驶行为影响后续状态，更适合观察误差累积、交互决策与任务完成情况。DriveTransformer同时报告nuScenes和Bench2Drive表现，为跨协议检验架构提供了实例；BevAD则直接研究开环有效的设计能否带来闭环收益。标准闭环成绩仍不足以说明泛化能力：Fail2Drive利用200条配对路线和17类新场景隔离分布变化的影响，报告所评模型的成功率平均下降22.8%；Bench2Drive-Robust进一步引入丢帧、局部观测缺失、自车状态误差和推理延迟，检验系统级扰动在反馈回路中的累积后果。可靠的架构比较应对齐传感器、训练数据、计算预算和评测协议，并同时报告常规表现、分布偏移下的性能降幅与实时执行条件。

**相关论文：**

- [Planning-Oriented End-to-End Autonomous Driving: Architectures, Evaluation, and Emerging Paradigms](/20251221-20261220-starter-e2e-ad-core/2608.20111v1-planning-oriented-end-to-end-autonomous-driving-architectures-evaluation-and-emerging-paradigms)（`Arxiv2608` · 10.0分） — 面向规划的端到端自动驾驶：架构、评估与新兴范式
- [DriveTransformer: Unified Transformer for Scalable End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-m42kr4w9p5-drivetransformer-unified-transformer-for-scalable-end-to-end-autonomous-driving)（`ICLR25` · 10.0分） — DriveTransformer：面向可扩展端到端自动驾驶的统一 Transformer
- [DiffusionDrive: Truncated Diffusion Model for End-to-End Autonomous Driving](/conference/cvpr-2025/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving)（`CVPR25` · 10.0分） — DiffusionDrive：用于端到端自动驾驶的截断扩散模型
- [What Matters for Scalable and Robust Learning in End-to-End Driving Planners?](/20251221-20261220-starter-e2e-ad-core/2603.15185v1-what-matters-for-scalable-and-robust-learning-in-end-to-end-driving-planners)（`Arxiv2603` · 10.0分） — 对于端到端驾驶规划器中的可扩展且鲁棒的学习而言，什么最重要？
- [Fail2Drive: Benchmarking Closed-Loop Driving Generalization](/20251221-20261220-starter-e2e-ad-core/2604.08535v1-fail2drive-benchmarking-closed-loop-driving-generalization)（`Arxiv2604` · 10.0分） — Fail2Drive：闭环驾驶泛化基准测试
- [Bench2Drive-Robust: Benchmarking Closed-Loop Autonomous Driving under Deployment Perturbations](/20251221-20261220-starter-e2e-ad-core/2605.18059v1-bench2drive-robust-benchmarking-closed-loop-autonomous-driving-under-deployment-perturbations)（`Arxiv2605` · 10.0分） — Bench2Drive-Robust：面向部署扰动的闭环自动驾驶基准测试

## 建议阅读路线

按「入门 → 进阶 → 专题」由浅入深编排，点击标题可直接进入站内精读/速读页。

### 第一阶段 · 入门必读

1. [Planning-Oriented End-to-End Autonomous Driving: Architectures, Evaluation, and Emerging Paradigms](/20251221-20261220-starter-e2e-ad-core/2608.20111v1-planning-oriented-end-to-end-autonomous-driving-architectures-evaluation-and-emerging-paradigms)（面向规划的端到端自动驾驶：架构、评估与新兴范式）
   - **推荐理由**：先建立整个方向的知识地图，理解端到端驾驶如何从直接控制回归演进到面向规划的结构化系统。重点掌握输入表征、规划输出、监督信号和评测协议四个分析维度。
   - **信息与链接**：`Arxiv2608` · 2026-08-20 · 评分 10.0 · [原文](https://arxiv.org/pdf/2608.20111v1)

2. [DriveTransformer: Unified Transformer for Scalable End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-m42kr4w9p5-drivetransformer-unified-transformer-for-scalable-end-to-end-autonomous-driving)（DriveTransformer：面向可扩展端到端自动驾驶的统一 Transformer）
   - **推荐理由**：以DriveTransformer理解串行任务管线的局限，以及任务并行、稀疏查询和流式时序处理如何组成统一架构。建议重点梳理三类注意力操作分别承担的信息交互功能。
   - **信息与链接**：`ICLR25` · 2025 · 评分 10.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a7afc9957f1190223763b6ea93218f98-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=M42KR4W9P5)

3. [Navigation-Guided Sparse Scene Representation for End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-vv76fcyffn-navigation-guided-sparse-scene-representation-for-end-to-end-autonomous-driving)（导航引导的端到端自动驾驶稀疏场景表示）
   - **推荐理由**：在理解任务查询后，进一步考察SSR为何能够仅用16个导航引导词元表示驾驶场景。通过对照两种稀疏架构，区分减少计算单元与减少显式感知监督这两个不同目标。
   - **信息与链接**：`ICLR25` · 2025 · 评分 10.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/47cf6de08432fb54ffd6b44fc1260413-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=Vv76fCYffN)

4. [DiffusionDrive: Truncated Diffusion Model for End-to-End Autonomous Driving](/conference/cvpr-2025/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving)（DiffusionDrive：用于端到端自动驾驶的截断扩散模型）
   - **推荐理由**：将阅读重心从场景编码转向规划解码，借助DiffusionDrive理解多模态锚点、条件去噪和截断扩散。重点把握扩散规划如何在轨迹多样性与实时推理之间取得平衡。
   - **信息与链接**：`CVPR25` · 2025 · 评分 10.0 · [原文](https://openaccess.thecvf.com/content/CVPR2025/html/Liao_DiffusionDrive_Truncated_Diffusion_Model_for_End-to-End_Autonomous_Driving_CVPR_2025_paper.html)

5. [What Matters for Scalable and Robust Learning in End-to-End Driving Planners?](/20251221-20261220-starter-e2e-ad-core/2603.15185v1-what-matters-for-scalable-and-robust-learning-in-end-to-end-driving-planners)（对于端到端驾驶规划器中的可扩展且鲁棒的学习而言，什么最重要？）
   - **推荐理由**：在接触不同架构后，利用BevAD重新审视高分辨率表征、轨迹解耦与生成式规划是否真正改善闭环驾驶。由此建立以受控实验和闭环表现判断架构价值的习惯。
   - **信息与链接**：`Arxiv2603` · 2026-03-16 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2603.15185v1)

### 第二阶段 · 进阶精读

6. [DiffE2E: Rethinking End-to-End Driving with a Hybrid Diffusion-Regression-Classification Policy](/conference/neurips-2025/openreview-neurips-2025-wjnqespkqe-diffe2e-rethinking-end-to-end-driving-with-a-hybrid-diffusion-regression-classification-policy)（DiffE2E：基于混合扩散—回归—分类策略，重新思考端到端自动驾驶）
   - **推荐理由**：从纯扩散规划过渡到混合动作表示，理解DiffE2E如何分配扩散、回归与分类分支的职责。关注轨迹分布表达与速度等关键控制变量的精确建模为何具有互补性。
   - **信息与链接**：`NeurIPS25` · 2025 · 评分 10.0 · [官方论文集](https://papers.neurips.cc/paper_files/paper/2025/hash/61162d94822d468ee6e92803340f2040-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=WJnqeSPkQe)

7. [A Unified Candidate Set with Scene-Adaptive Refinement via Diffusion for End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2602.03112v2-a-unified-candidate-set-with-scene-adaptive-refinement-via-diffusion-for-end-to-end-autonomous-driving)（通过扩散实现端到端自动驾驶的统一候选集与场景自适应细化）
   - **推荐理由**：通过CdDrive理解候选生成和候选选择之间的关系，分析固定轨迹词表与场景自适应扩散各自的适用范围。重点思考为什么细化所有候选反而可能损害常规场景表现。
   - **信息与链接**：`Arxiv2602` · 2026-02-03 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2602.03112v2)

8. [Beyond Waypoint Regression: Query-Based Cost Learning over Reachable Ego Futures for End-to-End Driving](/20251221-20261220-starter-e2e-ad-core/2610.08123v1-beyond-waypoint-regression-query-based-cost-learning-over-reachable-ego-futures-for-end-to-end-driving)（超越航点回归：面向端到端驾驶的可达自车未来轨迹查询式代价学习）
   - **推荐理由**：引入区别于直接轨迹生成的代价学习路线，理解如何对动力学可达的自车未来进行查询和评分。借此比较回归、生成与显式代价优化在可解释性和约束适配方面的差异。
   - **信息与链接**：`Arxiv2610` · 2026-10-06 · 评分 10.0 · [原文](https://arxiv.org/pdf/2610.08123v1)

9. [UniTeD: Unified Temporal Diffusion for Joint Perception and Planning in Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2606.25736v1-united-unified-temporal-diffusion-for-joint-perception-and-planning-in-autonomous-driving)（UniTeD：面向自动驾驶联合感知与规划的统一时序扩散）
   - **推荐理由**：将此前分别学习的统一架构与扩散规划结合起来，理解UniTeD如何通过共享生成空间实现感知和规划的双向修正。重点关注时序扩散中的噪声水平匹配与锚点刷新问题。
   - **信息与链接**：`Arxiv2606` · 2026-06-24 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2606.25736v1) / [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/4857.pdf) / [原文](https://eccv.ecva.net/virtual/2026/poster/4186)

10. [FeaXDrive: Feasibility-aware Trajectory-Centric Diffusion Planning for End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2604.12656v2-feaxdrive-feasibility-aware-trajectory-centric-diffusion-planning-for-end-to-end-autonomous-driving)（FeaXDrive：面向端到端自动驾驶的可行性感知轨迹中心扩散规划）
   - **推荐理由**：从能够生成轨迹进一步深入到能否执行轨迹，理解FeaXDrive如何将几何、运动学和道路约束引入扩散过程。区分训练约束、采样引导和后训练各自解决的问题。
   - **信息与链接**：`Arxiv2604` · 2026-04-14 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2604.12656v2)

### 第三阶段 · 专题拓展

11. [HAD: Combining Hierarchical Diffusion with Metric-Decoupled RL for End-to-End Driving](/20251221-20261220-starter-e2e-ad-core/2604.03581v1-had-combining-hierarchical-diffusion-with-metric-decoupled-rl-for-end-to-end-driving)（HAD：融合分层扩散与指标解耦强化学习的端到端自动驾驶框架）
   - **推荐理由**：研究HAD如何联合改进候选生成结构与强化学习目标，理解分层扩散、结构保持扰动和指标解耦优化之间的联系。适合进一步探索多目标驾驶决策与奖励设计。
   - **信息与链接**：`Arxiv2604` · 2026-04-04 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2604.03581v1) / [PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/594.pdf) / [原文](https://eccv.ecva.net/virtual/2026/poster/3249)

12. [PlannerRFT: Reinforcing Diffusion Planners through Closed-Loop and Sample-Efficient Fine-Tuning](/20251221-20261220-starter-e2e-ad-core/2601.12901v1-plannerrft-reinforcing-diffusion-planners-through-closed-loop-and-sample-efficient-fine-tuning)（PlannerRFT：通过闭环与样本高效微调强化扩散规划器）
   - **推荐理由**：系统进入扩散规划器的闭环强化微调问题，理解PlannerRFT为何需要同时优化轨迹分布和去噪探索。关注奖励信息利用效率与并行仿真吞吐量对训练成本的影响。
   - **信息与链接**：`Arxiv2601` · 2026-01-19 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2601.12901v1)

13. [Your Diffusion-Based Driving Planner Only Needs a Nudge](/20251221-20261220-starter-e2e-ad-core/2611.29123v1-your-diffusion-based-driving-planner-only-needs-a-nudge)（你的扩散式驾驶规划器只需轻轻推一把）
   - **推荐理由**：与直接微调扩散规划器的路线对照，分析冻结主模型、仅学习速度与曲率修正的可行性。重点判断哪些闭环失败可以通过轻量纠偏解决，哪些需要改变原始轨迹分布。
   - **信息与链接**：`Arxiv2611` · 2026-11-22 · 评分 10.0 · [原文](https://arxiv.org/pdf/2611.29123v1)

14. [Fail2Drive: Benchmarking Closed-Loop Driving Generalization](/20251221-20261220-starter-e2e-ad-core/2604.08535v1-fail2drive-benchmarking-closed-loop-driving-generalization)（Fail2Drive：闭环驾驶泛化基准测试）
   - **推荐理由**：在掌握主要方法后，通过Fail2Drive学习如何设计能够隔离分布偏移影响的配对闭环实验。重点理解标准场景成功率、场景记忆与真正泛化能力之间的区别。
   - **信息与链接**：`Arxiv2604` · 2026-04-09 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2604.08535v1)

15. [Bench2Drive-Robust: Benchmarking Closed-Loop Autonomous Driving under Deployment Perturbations](/20251221-20261220-starter-e2e-ad-core/2605.18059v1-bench2drive-robust-benchmarking-closed-loop-autonomous-driving-under-deployment-perturbations)（Bench2Drive-Robust：面向部署扰动的闭环自动驾驶基准测试）
   - **推荐理由**：最后将架构、规划和闭环评测放回实际部署条件，考察传感器故障、自车状态误差和计算延迟如何影响控制稳定性。可据此设计兼顾规划质量、推理效率与系统鲁棒性的研究实验。
   - **信息与链接**：`Arxiv2605` · 2026-05-18 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2605.18059v1)

---

## 完整论文目录

> 缺失会议库存：eccv 2025、emnlp 2026

### 精读区（20 篇）

1. [DiffE2E: Rethinking End-to-End Driving with a Hybrid Diffusion-Regression-Classification Policy](/conference/neurips-2025/openreview-neurips-2025-wjnqespkqe-diffe2e-rethinking-end-to-end-driving-with-a-hybrid-diffusion-regression-classification-policy)（`NeurIPS25` · 10.0分）
   - DiffE2E：基于混合扩散—回归—分类策略，重新思考端到端自动驾驶
   - 端到端驾驶中联合训练扩散、回归与分类混合策略
2. [DriveTransformer: Unified Transformer for Scalable End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-m42kr4w9p5-drivetransformer-unified-transformer-for-scalable-end-to-end-autonomous-driving)（`ICLR25` · 10.0分）
   - DriveTransformer：面向可扩展端到端自动驾驶的统一 Transformer
   - 以统一变换器替代感知、预测与规划的串行组织
3. [DiffusionDrive: Truncated Diffusion Model for End-to-End Autonomous Driving](/conference/cvpr-2025/cvpr-2025-liao-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving-cvpr-2025-paper-diffusiondrive-truncated-diffusion-model-for-end-to-end-autonomous-driving)（`CVPR25` · 10.0分）
   - DiffusionDrive：用于端到端自动驾驶的截断扩散模型
   - 以多模态锚点和截断扩散生成端到端驾驶轨迹
4. [Navigation-Guided Sparse Scene Representation for End-to-End Autonomous Driving](/conference/iclr-2025/openreview-iclr-2025-vv76fcyffn-navigation-guided-sparse-scene-representation-for-end-to-end-autonomous-driving)（`ICLR25` · 10.0分）
   - 导航引导的端到端自动驾驶稀疏场景表示
   - 仅用十六个导航引导词元形成面向规划的稀疏场景表示
5. [SimLingo: Vision-Only Closed-Loop Autonomous Driving with Language-Action Alignment](/conference/cvpr-2025/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment)（`CVPR25` · 10.0分）
   - SimLingo：基于语言—动作对齐的纯视觉闭环自动驾驶
   - 在Bench2Drive中闭环评测对齐语言与动作的纯视觉驾驶模型
6. [Your Diffusion-Based Driving Planner Only Needs a Nudge](/20251221-20261220-starter-e2e-ad-core/2611.29123v1-your-diffusion-based-driving-planner-only-needs-a-nudge)（`Arxiv2611` · 10.0分）
   - 你的扩散式驾驶规划器只需轻轻推一把
   - 以学习式轨迹微调改善多模态扩散规划的闭环表现
7. [Beyond Waypoint Regression: Query-Based Cost Learning over Reachable Ego Futures for End-to-End Driving](/20251221-20261220-starter-e2e-ad-core/2610.08123v1-beyond-waypoint-regression-query-based-cost-learning-over-reachable-ego-futures-for-end-to-end-driving)（`Arxiv2610` · 10.0分）
   - 超越航点回归：面向端到端驾驶的可达自车未来轨迹查询式代价学习
   - 以可达自车轨迹查询和紧凑场景令牌替代稠密鸟瞰代价格网
8. [Planning-Oriented End-to-End Autonomous Driving: Architectures, Evaluation, and Emerging Paradigms](/20251221-20261220-starter-e2e-ad-core/2608.20111v1-planning-oriented-end-to-end-autonomous-driving-architectures-evaluation-and-emerging-paradigms)（`Arxiv2608` · 10.0分）
   - 面向规划的端到端自动驾驶：架构、评估与新兴范式
   - 综述面向规划的端到端架构、场景表征与评测协议
9. [UniTeD: Unified Temporal Diffusion for Joint Perception and Planning in Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2606.25736v1-united-unified-temporal-diffusion-for-joint-perception-and-planning-in-autonomous-driving)（`Arxiv2606` · 10.0分）
   - UniTeD：面向自动驾驶联合感知与规划的统一时序扩散
   - 在共享时序扩散空间中联合去噪感知与多模态驾驶规划
10. [D&#36;^3&#36;-MoE:Dual Disentangled Diffusion Mixture-of-Experts for Style-Controllable End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2606.04884v1-d3-moedual-disentangled-diffusion-mixture-of-experts-for-style-controllable-end-to-end-autonomous-driving)（`Arxiv2606` · 10.0分）
   - D&#36;^3&#36;-MoE：面向风格可控端到端自动驾驶的双重解耦扩散混合专家模型
   - 通过风格条件扩散生成可供选择的端到端驾驶轨迹
11. [Bench2Drive-Robust: Benchmarking Closed-Loop Autonomous Driving under Deployment Perturbations](/20251221-20261220-starter-e2e-ad-core/2605.18059v1-bench2drive-robust-benchmarking-closed-loop-autonomous-driving-under-deployment-perturbations)（`Arxiv2605` · 10.0分）
   - Bench2Drive-Robust：面向部署扰动的闭环自动驾驶基准测试
   - 面向推理延迟和自车状态扰动的闭环驾驶鲁棒性评测
12. [ReflectDrive-2: Reinforcement-Learning-Aligned Self-Editing for Discrete Diffusion Driving](/20251221-20261220-starter-e2e-ad-core/2605.04647v2-reflectdrive-2-reinforcement-learning-aligned-self-editing-for-discrete-diffusion-driving)（`Arxiv2605` · 10.0分）
   - ReflectDrive-2：面向离散扩散驾驶的强化学习对齐自编辑
   - 用掩码离散扩散生成并局部修订驾驶轨迹
13. [FeaXDrive: Feasibility-aware Trajectory-Centric Diffusion Planning for End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2604.12656v2-feaxdrive-feasibility-aware-trajectory-centric-diffusion-planning-for-end-to-end-autonomous-driving)（`Arxiv2604` · 10.0分）
   - FeaXDrive：面向端到端自动驾驶的可行性感知轨迹中心扩散规划
   - 以干净轨迹为核心、显式关注物理可行性的端到端扩散规划
14. [Fail2Drive: Benchmarking Closed-Loop Driving Generalization](/20251221-20261220-starter-e2e-ad-core/2604.08535v1-fail2drive-benchmarking-closed-loop-driving-generalization)（`Arxiv2604` · 10.0分）
   - Fail2Drive：闭环驾驶泛化基准测试
   - 以分布内外配对路线开展闭环驾驶仿真评测
15. [HAD: Combining Hierarchical Diffusion with Metric-Decoupled RL for End-to-End Driving](/20251221-20261220-starter-e2e-ad-core/2604.03581v1-had-combining-hierarchical-diffusion-with-metric-decoupled-rl-for-end-to-end-driving)（`Arxiv2604` · 10.0分）
   - HAD：融合分层扩散与指标解耦强化学习的端到端自动驾驶框架
   - 结合分层扩散与指标解耦强化学习的端到端轨迹规划
16. [Bench2Drive-VL: Benchmarks for Closed-Loop Autonomous Driving with Vision-Language Models](/20251221-20261220-starter-e2e-ad-core/2604.01259v1-bench2drive-vl-benchmarks-for-closed-loop-autonomous-driving-with-vision-language-models)（`Arxiv2604` · 10.0分）
   - Bench2Drive-VL：基于视觉语言模型的自动驾驶闭环评测基准
   - 将视觉语言驾驶模型纳入端到端闭环评测的基准扩展
17. [What Matters for Scalable and Robust Learning in End-to-End Driving Planners?](/20251221-20261220-starter-e2e-ad-core/2603.15185v1-what-matters-for-scalable-and-robust-learning-in-end-to-end-driving-planners)（`Arxiv2603` · 10.0分）
   - 对于端到端驾驶规划器中的可扩展且鲁棒的学习而言，什么最重要？
   - 在闭环中系统复查以鸟瞰图连接感知与规划等端到端架构设计
18. [Unleashing the Potential of Diffusion Models for End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2602.22801v2-unleashing-the-potential-of-diffusion-models-for-end-to-end-autonomous-driving)（`Arxiv2602` · 10.0分）
   - 释放扩散模型在端到端自动驾驶中的潜力
   - 用大规模实车数据和道路测试系统研究端到端扩散规划器
19. [A Unified Candidate Set with Scene-Adaptive Refinement via Diffusion for End-to-End Autonomous Driving](/20251221-20261220-starter-e2e-ad-core/2602.03112v2-a-unified-candidate-set-with-scene-adaptive-refinement-via-diffusion-for-end-to-end-autonomous-driving)（`Arxiv2602` · 10.0分）
   - 通过扩散实现端到端自动驾驶的统一候选集与场景自适应细化
   - 以轨迹词表为条件进行扩散去噪，生成端到端规划的多模态候选
20. [PlannerRFT: Reinforcing Diffusion Planners through Closed-Loop and Sample-Efficient Fine-Tuning](/20251221-20261220-starter-e2e-ad-core/2601.12901v1-plannerrft-reinforcing-diffusion-planners-through-closed-loop-and-sample-efficient-fine-tuning)（`Arxiv2601` · 10.0分）
   - PlannerRFT：通过闭环与样本高效微调强化扩散规划器
   - 面向场景自适应多模态扩散规划的闭环强化微调
