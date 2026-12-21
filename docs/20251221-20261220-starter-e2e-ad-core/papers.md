# E2E-AD-Core · 大礼包

以下为本次精选论文最终清单，按相关性评分降序排列。

- **研究需求**：端到端自动驾驶核心架构与规划范式（BEV/Query-based、Sparse 稀疏架构、Diffusion 扩散规划器）及其优劣与闭环评测（nuScenes / NAVSIM / Bench2Drive）
- **覆盖范围**：arXiv 2025-12-21 ~ 2026-12-20；顶会近 24 个月（2024-12-21 ~ 2026-12-20）

## 精读区（20 篇）

1. [DiffE2E: Rethinking End-to-End Driving with a Hybrid Diffusion-Regression-Classification Policy](https://papers.neurips.cc/paper_files/paper/2025/hash/61162d94822d468ee6e92803340f2040-Abstract-Conference.html) · `NeurIPS25` · 分数 10.0
   - 中文标题：DiffE2E：基于混合扩散—回归—分类策略，重新思考端到端自动驾驶
   - 核心亮点：端到端驾驶中联合训练扩散、回归与分类混合策略
2. [DriveTransformer: Unified Transformer for Scalable End-to-End Autonomous Driving](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a7afc9957f1190223763b6ea93218f98-Abstract-Conference.html) · `ICLR25` · 分数 10.0
   - 中文标题：DriveTransformer：面向可扩展端到端自动驾驶的统一 Transformer
   - 核心亮点：以统一变换器替代感知、预测与规划的串行组织
3. [DiffusionDrive: Truncated Diffusion Model for End-to-End Autonomous Driving](https://openaccess.thecvf.com/content/CVPR2025/html/Liao_DiffusionDrive_Truncated_Diffusion_Model_for_End-to-End_Autonomous_Driving_CVPR_2025_paper.html) · `CVPR25` · 分数 10.0
   - 中文标题：DiffusionDrive：用于端到端自动驾驶的截断扩散模型
   - 核心亮点：以多模态锚点和截断扩散生成端到端驾驶轨迹
4. [Navigation-Guided Sparse Scene Representation for End-to-End Autonomous Driving](https://proceedings.iclr.cc/paper_files/paper/2025/hash/47cf6de08432fb54ffd6b44fc1260413-Abstract-Conference.html) · `ICLR25` · 分数 10.0
   - 中文标题：导航引导的端到端自动驾驶稀疏场景表示
   - 核心亮点：仅用十六个导航引导词元形成面向规划的稀疏场景表示
5. [SimLingo: Vision-Only Closed-Loop Autonomous Driving with Language-Action Alignment](https://openaccess.thecvf.com/content/CVPR2025/html/Renz_SimLingo_Vision-Only_Closed-Loop_Autonomous_Driving_with_Language-Action_Alignment_CVPR_2025_paper.html) · `CVPR25` · 分数 10.0
   - 中文标题：SimLingo：基于语言—动作对齐的纯视觉闭环自动驾驶
   - 核心亮点：在Bench2Drive中闭环评测对齐语言与动作的纯视觉驾驶模型
6. [Your Diffusion-Based Driving Planner Only Needs a Nudge](https://arxiv.org/abs/2611.29123v1) · `Arxiv2611` · 分数 10.0
   - 中文标题：你的扩散式驾驶规划器只需轻轻推一把
   - 核心亮点：以学习式轨迹微调改善多模态扩散规划的闭环表现
7. [Beyond Waypoint Regression: Query-Based Cost Learning over Reachable Ego Futures for End-to-End Driving](https://arxiv.org/abs/2610.08123v1) · `Arxiv2610` · 分数 10.0
   - 中文标题：超越航点回归：面向端到端驾驶的可达自车未来轨迹查询式代价学习
   - 核心亮点：以可达自车轨迹查询和紧凑场景令牌替代稠密鸟瞰代价格网
8. [Planning-Oriented End-to-End Autonomous Driving: Architectures, Evaluation, and Emerging Paradigms](https://arxiv.org/abs/2608.20111v1) · `Arxiv2608` · 分数 10.0
   - 中文标题：面向规划的端到端自动驾驶：架构、评估与新兴范式
   - 核心亮点：综述面向规划的端到端架构、场景表征与评测协议
9. [UniTeD: Unified Temporal Diffusion for Joint Perception and Planning in Autonomous Driving](https://arxiv.org/abs/2606.25736v1) · `Arxiv2606` · 分数 10.0
   - 中文标题：UniTeD：面向自动驾驶联合感知与规划的统一时序扩散
   - 核心亮点：在共享时序扩散空间中联合去噪感知与多模态驾驶规划
10. [D&#36;^3&#36;-MoE:Dual Disentangled Diffusion Mixture-of-Experts for Style-Controllable End-to-End Autonomous Driving](https://arxiv.org/abs/2606.04884v1) · `Arxiv2606` · 分数 10.0
   - 中文标题：D&#36;^3&#36;-MoE：面向风格可控端到端自动驾驶的双重解耦扩散混合专家模型
   - 核心亮点：通过风格条件扩散生成可供选择的端到端驾驶轨迹
11. [Bench2Drive-Robust: Benchmarking Closed-Loop Autonomous Driving under Deployment Perturbations](https://arxiv.org/abs/2605.18059v1) · `Arxiv2605` · 分数 10.0
   - 中文标题：Bench2Drive-Robust：面向部署扰动的闭环自动驾驶基准测试
   - 核心亮点：面向推理延迟和自车状态扰动的闭环驾驶鲁棒性评测
12. [ReflectDrive-2: Reinforcement-Learning-Aligned Self-Editing for Discrete Diffusion Driving](https://arxiv.org/abs/2605.04647v2) · `Arxiv2605` · 分数 10.0
   - 中文标题：ReflectDrive-2：面向离散扩散驾驶的强化学习对齐自编辑
   - 核心亮点：用掩码离散扩散生成并局部修订驾驶轨迹
13. [FeaXDrive: Feasibility-aware Trajectory-Centric Diffusion Planning for End-to-End Autonomous Driving](https://arxiv.org/abs/2604.12656v2) · `Arxiv2604` · 分数 10.0
   - 中文标题：FeaXDrive：面向端到端自动驾驶的可行性感知轨迹中心扩散规划
   - 核心亮点：以干净轨迹为核心、显式关注物理可行性的端到端扩散规划
14. [Fail2Drive: Benchmarking Closed-Loop Driving Generalization](https://arxiv.org/abs/2604.08535v1) · `Arxiv2604` · 分数 10.0
   - 中文标题：Fail2Drive：闭环驾驶泛化基准测试
   - 核心亮点：以分布内外配对路线开展闭环驾驶仿真评测
15. [HAD: Combining Hierarchical Diffusion with Metric-Decoupled RL for End-to-End Driving](https://arxiv.org/abs/2604.03581v1) · `Arxiv2604` · 分数 10.0
   - 中文标题：HAD：融合分层扩散与指标解耦强化学习的端到端自动驾驶框架
   - 核心亮点：结合分层扩散与指标解耦强化学习的端到端轨迹规划
16. [Bench2Drive-VL: Benchmarks for Closed-Loop Autonomous Driving with Vision-Language Models](https://arxiv.org/abs/2604.01259v1) · `Arxiv2604` · 分数 10.0
   - 中文标题：Bench2Drive-VL：基于视觉语言模型的自动驾驶闭环评测基准
   - 核心亮点：将视觉语言驾驶模型纳入端到端闭环评测的基准扩展
17. [What Matters for Scalable and Robust Learning in End-to-End Driving Planners?](https://arxiv.org/abs/2603.15185v1) · `Arxiv2603` · 分数 10.0
   - 中文标题：对于端到端驾驶规划器中的可扩展且鲁棒的学习而言，什么最重要？
   - 核心亮点：在闭环中系统复查以鸟瞰图连接感知与规划等端到端架构设计
18. [Unleashing the Potential of Diffusion Models for End-to-End Autonomous Driving](https://arxiv.org/abs/2602.22801v2) · `Arxiv2602` · 分数 10.0
   - 中文标题：释放扩散模型在端到端自动驾驶中的潜力
   - 核心亮点：用大规模实车数据和道路测试系统研究端到端扩散规划器
19. [A Unified Candidate Set with Scene-Adaptive Refinement via Diffusion for End-to-End Autonomous Driving](https://arxiv.org/abs/2602.03112v2) · `Arxiv2602` · 分数 10.0
   - 中文标题：通过扩散实现端到端自动驾驶的统一候选集与场景自适应细化
   - 核心亮点：以轨迹词表为条件进行扩散去噪，生成端到端规划的多模态候选
20. [PlannerRFT: Reinforcing Diffusion Planners through Closed-Loop and Sample-Efficient Fine-Tuning](https://arxiv.org/abs/2601.12901v1) · `Arxiv2601` · 分数 10.0
   - 中文标题：PlannerRFT：通过闭环与样本高效微调强化扩散规划器
   - 核心亮点：面向场景自适应多模态扩散规划的闭环强化微调
