---
title: "SimLingo: Vision-Only Closed-Loop Autonomous Driving with Language-Action Alignment"
title_zh: SimLingo：基于语言—动作对齐的纯视觉闭环自动驾驶
authors: "Renz, Katrin, Chen, Long, Arani, Elahe, Sinavski, Oleg"
date: 2025-06-01
pdf: "https://openaccess.thecvf.com/content/CVPR2025/papers/Renz_SimLingo_Vision-Only_Closed-Loop_Autonomous_Driving_with_Language-Action_Alignment_CVPR_2025_paper.pdf"
tags: ["query:e2e-ad-core"]
score: 10.0
evidence: 在Bench2Drive中闭环评测对齐语言与动作的纯视觉驾驶模型
tldr: 驾驶视觉语言模型即使能正确回答场景问题，也不一定会执行与回答一致的动作，单独评估问答难以反映实际驾驶表现。SimLingo将纯视觉闭环驾驶与视觉语言理解纳入同一模型，并强调语言输出应与动作空间对齐。论文通过Bench2Drive检验模型在交互式驾驶中的表现，所给摘要片段未列出具体分数。这项工作说明，评估此类系统既要考察语言能力，也要观察其决策在闭环中产生的后果。
source: CVPR-2025-Accepted
selection_source: topic_research
id: cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper
canonical_id: "work:77682c4531fbb2c18db96733"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1024, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1024, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-004.webp\", \"caption\": \"\", \"page\": 6, \"index\": 4, \"width\": 1024, \"height\": 812}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 1024, \"height\": 812}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-006.webp\", \"caption\": \"\", \"page\": 6, \"index\": 6, \"width\": 1024, \"height\": 812}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-007.webp\", \"caption\": \"\", \"page\": 6, \"index\": 7, \"width\": 1024, \"height\": 812}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-008.webp\", \"caption\": \"\", \"page\": 6, \"index\": 8, \"width\": 1024, \"height\": 812}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-009.webp\", \"caption\": \"\", \"page\": 6, \"index\": 9, \"width\": 2560, \"height\": 812}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-010.webp\", \"caption\": \"\", \"page\": 6, \"index\": 10, \"width\": 2560, \"height\": 812}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 2560, \"height\": 812}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 1024, \"height\": 912}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-013.webp\", \"caption\": \"\", \"page\": 6, \"index\": 13, \"width\": 1024, \"height\": 912}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 1024, \"height\": 912}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 2560, \"height\": 812}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-renz-simlingo-vision-only-closed-loop-autonomous-driving-with-language-action-alignment-cvpr-2025-paper/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 1024, \"height\": 912}]"
motivation: 只做视觉问答无法保证模型的语言判断与实际驾驶动作一致，也难以衡量交互中的驾驶能力。
method: 将纯视觉驾驶与视觉语言理解纳入同一模型，并通过语言与动作对齐连接语言输出和驾驶行为。
result: 论文在闭环驾驶基准上评测模型；所给摘要片段未保留具体成绩或语言与动作一致性的指标。
conclusion: 该研究把纯视觉驾驶和语言理解放到同一闭环评测背景下，而不以问答表现替代驾驶表现。
---

## 摘要
将大型语言模型（LLM）融入自动驾驶已受到广泛关注，人们希望借此提升模型的泛化能力和可解释性。然而，现有方法往往只侧重于驾驶或视觉—语言理解，要同时实现出色的驾驶性能和广泛的语言理解能力仍颇具挑战。此外，当前处理视觉—语言理解的主流方法是采用视觉问答。但对于自动驾驶而言，只有当问答结果与动作空间相对齐时，这种方法才有意义；否则，模型给出的答案可能与其行为不一致。因此，我们提出了一种能够处理三类任务的模型：（1）闭环驾驶；（2）视觉—语言理解；（3）语言—动作对齐。我们的模型 SimLingo 基于视觉语言模型（VLM），仅使用摄像头进行工作，无需依赖 LiDAR 等昂贵传感器。SimLingo 在广泛使用的 CARLA 模拟器的 Bench2Drive 基准测试中取得了最先进的性能，并在 2024 年 CARLA 挑战赛中获胜。此外，我们在多种语言相关任务上均取得了出色结果，同时保持了较高的驾驶性能。

## Abstract
Integrating large language models (LLMs) into autonomous driving has attracted significant attention with the hope of improving generalization and explainability. However, existing methods often focus on either driving or vision-language understanding but achieving both high driving performance and extensive language understanding remains challenging. In addition, the dominant approach to tackle vision-language understanding is using visual question answering. However, for autonomous driving, this is only useful if it is aligned with the action space. Otherwise, the model's answers could be inconsistent with its behavior. Therefore, we propose a model that can handle three different tasks: (1) closed-loop driving, (2) vision-language understanding, and (3) language-action alignment. Our model SimLingo is based on a vision language model (VLM) and works using only camera, excluding expensive sensors like LiDAR. SimLingo obtains state-of-the-art performance on the widely used CARLA simulator on the Bench2Drive benchmark and is the winning entry at the CARLA challenge 2024. Additionally, we achieve strong results in a wide variety of language-related tasks while maintaining high driving performance.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：自动驾驶视觉语言模型（VLM）即使能正确回答“场景里有什么、应该怎么做”，也不代表它会实际执行相应动作。例如，模型可能说看到了红灯，动作却仍然是加速。仅评估视觉问答（VQA）无法验证语言理解是否真正影响驾驶决策。
- **核心问题**：如何在保持闭环驾驶能力的同时，让模型具备场景语言理解能力，并使语言指令与车辆动作相一致。
- **整体方案**：论文提出 **SimLingo**，将闭环驾驶、VQA、驾驶评论（Commentary）和语言—动作对齐纳入同一模型。其关键设计是 **Action Dreaming**：让模型根据指令预测相应驾驶动作，但不必在真实驾驶过程中执行危险指令，从而检验模型是否真正响应语言输入。

## 2. 架构范式与方法论

- **技术路线归类**：SimLingo 属于**基于视觉语言模型的端到端闭环驾驶 / VLA 类模型**。它将图像、导航信息和任务提示输入同一模型，联合预测语言与驾驶动作。
  - 不属于 BEV 规划架构、扩散式规划器或强化学习策略。
  - 其动作预测使用可学习的查询 token，但这不等同于以 BEV 或稀疏查询为核心的典型规划架构。
  - 论文没有采用快慢双系统设计；也没有训练可学习的世界模型。Action Dreaming 数据生成时使用仿真器状态和“world-on-rails”假设进行替代轨迹模拟，这属于数据构造手段，而非模型内部的世界模型。
- **基础模型与输入**：
  - 以 InternVL2-1B 为基础：InternViT-300M 视觉编码器加 Qwen2-0.5B-Instruct 语言模型。
  - 输入为前视摄像头图像、当前车速、任务提示，以及 GPS 目标点或高层语言导航指令。
  - 高分辨率图像切成 448×448 图块分别编码；论文设置两个图块，经过 pixel unshuffle 后共形成 512 个视觉 token。
  - 训练时会在 GPS 目标点与语言导航命令之间切换，使模型能接受两类导航条件。
- **输出与控制**：
  - 语言输出采用自回归 token 生成，用于 VQA、驾驶评论或响应 Action Dreaming 指令。
  - 动作输出使用两组分离的 waypoint：**时间速度 waypoint**（每 0.25 秒一个未来位置）和**几何路径 waypoint**（沿路径每 1 米一个位置）。
  - 可学习的 waypoint query token 经过 LLM 和 MLP 生成 waypoint 差分，再累加得到轨迹；由速度 waypoint 得到目标速度、由路径 waypoint 得到目标转角，最后通过 PID 控制器转为转向和加速度。
  - 论文认为分离路径与速度有助于提升转弯、绕障和车辆静止时的横向控制质量。
- **Action Dreaming 数据方法**：
  - 对同一视觉状态生成多个候选指令—动作组合，避免动作完全由图像线索推断、模型因而忽略指令。
  - 在仿真数据基础上模拟变道、调速、驶向指定物体、越过道路标线等替代轨迹，并通过碰撞检查标注动作是否安全。
  - 训练时既要求模型执行安全指令，也要求其拒绝不安全指令；不安全指令仅用于评估和训练，不在实际闭环驾驶中执行。
- **训练组织**：
  - 专家驾驶轨迹与 Dreaming 轨迹各占约 50%。
  - 专家轨迹中的语言监督由 VQA、Commentary 和无语言监督等任务混合构成；Dreaming 样本中执行模式与拒绝不安全指令模式各占一半。
  - 最终模型默认先生成 Commentary，再据此预测动作，形成一种语言中间推理的使用方式；论文未证明这种设置能带来显著驾驶提升。

## 3. 实验设计

- **驾驶数据与场景**：
  - 使用 CARLA 模拟器中的 PDM-lite 规则专家采集约 **310 万条样本**，采样频率为 **4 fps**。
  - 数据涵盖多个 CARLA 城镇、天气和驾驶场景，包括行人横穿、施工区、汇入交通、无保护转弯、停车场出口等。
  - VQA 和 Commentary 数据由仿真驾驶数据生成；Action Dreaming 使用 Town 12 训练、Town 13 验证。
- **闭环驾驶 benchmark**：
  - **CARLA Leaderboard 2.0 官方测试服务器**：评测 Driving Score（DS）、Route Completion（RC）和 Infraction Score（IS）。官方榜单提交的是轻量版 **SimLingo-BASE**，不是完整语言版 SimLingo。
  - **Bench2Drive**：CARLA 0.9.15 上的 220 条短路线，主要在 Town01–Town15 评测。报告 DS、成功率（SR）、效率和舒适度；完整 SimLingo 在此闭环测试。
- **语言与指令评测**：
  - **DriveLM-hard VQA**：在 Town 13 上评估，使用按答案类型均衡抽样的较难验证集。
  - **Commentary**：评估模型对“接下来应做什么、原因是什么”的描述。
  - **Action Dreaming**：在 Town 13 上对减速、加速、达到目标速度、变道和目标物体相关指令进行开环动作评估，指标为成功率；它不是现实闭环安全性测试。
  - 另比较 GPS 目标点与高层语言导航指令的闭环驾驶效果。
- **基线方法**：
  - Leaderboard 2.0 对比 CaRINA、Kyber-E2E、TF++ 等方法。
  - Bench2Drive 对比 TCP、ThinkTwice、DriveAdapter、UniAD、VAD 等；为处理专家数据来源不一致，论文还用 PDM-lite 数据重训 TCP-traj，并报告调参后的结果。
  - 语言能力比较包括零样本 InternVL2-1B/2B/4B；Action Dreaming 则与未使用 Dreaming 数据的模型比较。

## 4. 资源与算力

- 训练使用 **8 张 NVIDIA A100 80GB GPU**，训练 **14 个 epoch，约 24 小时**，batch size 为 12。
- 优化采用 AdamW、学习率 3e-5 和余弦退火；LLM 使用 LoRA 微调，其余组件按论文设置训练。
- 论文没有明确报告推理帧率、端到端延迟、显存占用或车载实时性测试结果。因此，不能据此判断完整 VLM 是否满足真实车辆的实时部署要求。

## 5. 实验数量与充分性

- 论文大致覆盖了 **四类主要评测**：闭环驾驶、语言理解、语言导航、Action Dreaming；另有架构与训练配方消融。
- 主要实验包括：
  - 两套闭环驾驶基准（官方 Leaderboard 2.0 与 Bench2Drive）。
  - VQA 与 Commentary 两种语言任务。
  - Action Dreaming 多类别指令测试。
  - GPS 与语言导航条件对比。
  - 路径—速度 waypoint 表征、视觉编码器和语言任务混合等消融。
  - Bench2Drive 多随机种子评测：SimLingo 报告三次训练的均值与标准差。
- **充分性评价**：实验覆盖面较广，尤其同时包含闭环驾驶和语言—动作测试，优于只做开放环 VQA 的评估方式。但主要证据仍来自 CARLA 仿真；Action Dreaming 是开环指标，也不能代替真实闭环执行安全指令的验证。
- **公平性注意**：
  - 官方排行榜只提交了 SimLingo-BASE，而完整 SimLingo 未能提交；论文以 Bench2Drive 检验完整模型与基础版性能。
  - 不同 Bench2Drive 方法使用的专家和数据来源并不完全一致。论文通过 PDM-lite 数据重训 TCP-traj 进行一定程度的控制，但不同数据集、控制器和训练设置仍可能影响横向比较。
  - 官方 DS 的计算机制存在作者指出的指标特性，排行榜模型还使用 early stopping；因此 DS 不宜脱离 RC、IS 等指标单独解读。

## 6. 主要结论与发现

- SimLingo 在 Bench2Drive 上实现了较强的闭环驾驶表现，同时保留多项语言能力。其完整模型结果为 **DS 85.07±0.95、成功率 67.27±2.11%**；轻量版 SimLingo-BASE 的结果也相近。
- 在 CARLA Leaderboard 2.0 官方测试中，SimLingo-BASE 报告 **DS 6.87、RC 18.08、IS 0.42**，优于论文所列比较方法；该成绩不能直接视为完整 SimLingo 的官方榜单成绩。
- Action Dreaming 的表 5 显示，加入 Dreaming 数据后平均成功率从 **24.52% 提升至 81.13%**，说明多种候选指令—动作样本有助于模型根据语言调整预测动作。
- 语言导航条件下，模型表现与 GPS 目标点条件接近，说明在该仿真设置中，基本导航可由高层语言命令驱动。
- VQA 和 Commentary 指标优于论文评估的零样本 InternVL2 基线；但两者的数据分布和训练条件不同，不能据此做完全等条件比较。
- 消融显示，单纯的 VQA 或 Commentary 训练没有明显损害闭环驾驶；加入 Action Dreaming 后，驾驶表现有轻微提升。

## 7. 相对优势与亮点

- **语言与动作联合评估**：不把正确回答等同于理解，而是通过同一视觉状态下的多指令候选动作检验模型是否听从语言输入。
- **纯摄像头方案**：驾驶模型不依赖 LiDAR 等昂贵传感器，在 CARLA 闭环任务中取得较强结果。
- **驾驶性能与语言能力兼顾**：完整模型在 Bench2Drive 上的驾驶指标接近纯驾驶版，同时支持 VQA、Commentary 和指令驱动动作预测。
- **动作表征具有针对性**：分离几何路径与时间速度，分别为横向与纵向控制提供监督，论文消融显示相较常见的耦合 waypoint 表征有收益。
- **兼顾指令遵循和拒绝**：Action Dreaming 同时包含安全指令执行与不安全指令拒绝任务，评测设计比单纯的语言问答更贴近动作层面的安全需求。
- **闭环证据较强**：与不少仅在简化环境或开放环轨迹数据上报告结果的语言驾驶工作相比，本文在 CARLA 的闭环基准上给出较完整的驾驶结果。

## 8. 不足与局限

- **真实世界泛化尚未验证**：训练和评测均在 CARLA 仿真中进行，尚无真实道路测试，仿真到现实的外观、交通行为和传感器差异仍是关键风险。
- **完整模型缺少官方 Leaderboard 成绩**：官方榜单关闭等原因使完整 SimLingo 未能提交；其官方结果主要由不具备完整语言能力的 SimLingo-BASE 代表。
- **Action Dreaming 仍是开环验证**：该评测说明模型能预测与指令相关的动作，但并不证明车辆在闭环中执行这些指令时仍安全，也未全面验证多轮交互和复杂交通反馈。
- **数据依赖和标注偏差**：驾驶、VQA、Commentary 与安全标签主要基于仿真器状态、规则专家和启发式生成。模型可能学习到仿真或专家策略偏差；论文也指出稀有答案类型表现较弱。
- **对比并非完全同条件**：不同基线的数据专家、数据集、控制器及训练策略不同。作者提供了更公平的 PDM-lite 重训基线，但无法完全消除设置差异。
- **效率信息不足**：虽然给出训练算力，未提供模型推理延迟或实时帧率；VLM 的计算开销可能限制车载部署。
- **CoT 效果未证实**：默认先生成 Commentary 再预测动作，但论文没有观察到统计显著的驾驶提升，需专门的 CoT 数据和训练方案进一步验证。
- **安全性证据有限**：拒绝危险指令是有价值的设计，但主要依赖仿真合成任务和开环指标，距离真实道路安全保证仍有很大差距。

（完）
