# LLM 源代码审计论文目录（40 篇）

更新日期：2026-07-18。优先收录直接研究漏洞发现、定位、仓库级审计、程序分析融合、评测集和修复验证的论文。`数据/评测`为空不代表论文没有实验，而是本轮公开摘要不足以支持精确数字，阅读时应回到原文表格。

| # | 论文与原文 | 年份 | 方向 | 数据/评测与主要结论 | 优点 | 局限 |
|---:|---|---:|---|---|---|---|
| 1 | [Vulnerability Detection with Code Language Models: How Far Are We?](https://arxiv.org/abs/2403.18624) | 2024/25 | PrimeVul 基准 | 约 7k 漏洞、229k 良性函数、140+ CWE；7B 模型 BigVul F1 68.26%→PrimeVul 3.09% | 去重、时间切分、真实不平衡、修复对 | C/C++ 函数级 |
| 2 | [IRIS: LLM-Assisted Static Analysis](https://arxiv.org/abs/2405.17238) | 2024/25 | LLM+CodeQL | CWE-Bench-Java 120 个真漏洞；CodeQL 27，IRIS+GPT-4 55，另发现 6 个未知漏洞 | 仓库级神经符号、有事实路径 | Java/污点类，样本较小 |
| 3 | [RepoAudit](https://arxiv.org/abs/2501.18160) | 2025 | 自主审计 Agent | 15 个系统、38 个真 bug；平均 0.44 小时、$2.54/项目 | 按需路径、记忆、validator | 项目数少，模型/提示敏感 |
| 4 | [JITVul: Benchmarking LLMs and Agents](https://aclanthology.org/2025.acl-long.1490/) | 2025 | 仓库上下文/修复对 | 879 CVE、91 类；ReAct 优于单轮 LLM，但仍误判 guard | 引入/修复成对评测 | 给定 JIT 候选，不是开放世界扫描 |
| 5 | [SecVulEval](https://arxiv.org/abs/2505.19828) | 2025 | 语句定位+理由 | 25,440 函数、5,867 CVE；最佳 Claude 3.7 Sonnet F1 23.83% | 细粒度且标准严格 | C/C++、预印本 |
| 6 | [VulDetectBench](https://arxiv.org/abs/2406.07595) | 2024 | 五级能力评测 | 17 模型；基础识别可超 80%，深层分析低于 30% | 区分识别、分类和定位 | 与完整仓库工作流仍有距离 |
| 7 | [LLM4Vuln](https://arxiv.org/abs/2401.16185) | 2024 | 推理解耦框架 | 75 个 Code4rena 漏洞、4,950 场景；解耦知识、上下文、模型与格式 | 消融设计清晰 | 智能合约、根样本少 |
| 8 | [LLift](https://dl.acm.org/doi/10.1145/3649828) | 2024 | LLM 增强静态分析 | 针对 use-before-initialization，让 LLM 回答静态分析难判条件 | 问题窄、可验证 | 不可直接外推所有 CWE |
| 9 | [LLMxCPG](https://arxiv.org/abs/2507.16585) | 2025 | CPG 引导 LLM | 用代码属性图抽取与漏洞相关的结构/路径上下文 | 程序事实与语义推理结合 | 依赖 CPG 质量与语言前端 |
| 10 | [LLMDFA](https://chengpeng-wang.github.io/publications/LLMDFA_NeurIPS2024.pdf) | 2024 | LLM 数据流分析 | 评估模型理解和执行数据流事实的能力 | 直指跨过程核心能力 | 受上下文长度和事实一致性限制 |
| 11 | [LLMSAN](https://aclanthology.org/2024.findings-emnlp.217/) | 2024 | 数据流消毒/验证 | 用数据流机制约束 LLM bug detection | 减少纯文本幻觉 | 适用 bug 类型和语言有限 |
| 12 | [GPTScan](https://doi.org/10.1145/3597503.3639117) | 2024 | 智能合约逻辑漏洞 | GPT 识别高层场景，程序分析确认代码属性 | 语义+确定性检查 | 智能合约特化 |
| 13 | [RealVul](https://aclanthology.org/2024.emnlp-main.472) | 2024 | Web 应用真实漏洞 | 研究 LLM 是否能在真实 Web 应用中检测漏洞 | 比函数片段更接近现实 | 构建/框架覆盖限制泛化 |
| 14 | [VulEval](https://arxiv.org/abs/2404.15596) | 2024 | 仓库级评测 | 面向 repository-level 的漏洞检测评价 | 保留仓库上下文 | 成本高、评测 oracle 复杂 |
| 15 | [VulBench](https://arxiv.org/abs/2311.12420) | 2023 | CTF+真实漏洞基准 | CTF 与真实漏洞组合，比较多种 LLM | 早期综合评测 | CTF 分布不等于生产环境 |
| 16 | [Vul-RAG](https://arxiv.org/abs/2406.11147) | 2024 | 知识级 RAG | 抽取高层漏洞知识而非只检索相似代码 | 知识可迁移、可解释 | 需防近重复和训练污染 |
| 17 | [VulLLM](https://aclanthology.org/2024.findings-acl.625/) | 2024 | 多任务指令微调 | 分类、根因等任务联合训练以增强泛化 | 学习因果而非单标签 | 受训练标签与切分影响 |
| 18 | [DLAP](https://arxiv.org/abs/2405.01202) | 2024 | DL+LLM Prompt | 深度学习模型信号增强 LLM 漏洞判断 | 混合模型思路 | 模块误差可能级联 |
| 19 | [M2CVD](https://arxiv.org/abs/2406.05940) | 2024 | 多模型协作 | 多模型增强漏洞语义 | 多视角融合 | 协作成本和同质偏差 |
| 20 | [Multi-role Consensus for Vulnerability Detection](https://arxiv.org/abs/2403.14274) | 2024 | 多角色讨论 | 让多个 LLM 角色讨论并形成共识 | 可暴露部分推理冲突 | 多数票不是事实验证 |
| 21 | [LLMs Cannot Reliably Identify and Reason About Vulnerabilities (Yet?)](https://www.computer.org/csdl/proceedings-article/sp/2024/313000a019/1RjE9Wb4Wze) | 2024 | 综合可靠性评测 | 系统评估识别、推理与稳定性 | 强调负面结果与边界 | 模型迭代后需持续复测 |
| 22 | [To Err is Machine](https://arxiv.org/abs/2403.17218) | 2024 | 推理失效分析 | 分析模型在漏洞检测中的推理挑战 | 关注失败模式 | 任务设置影响外推 |
| 23 | [Top Score on the Wrong Exam](https://arxiv.org/abs/2408.12986) | 2024 | 基准方法论 | 揭示 ML 漏洞检测高分与现实目标错位 | 对平台评测非常关键 | 不直接提供生产检测器 |
| 24 | [SAST vs LLMs for Repo-level Detection](https://arxiv.org/abs/2407.16235) | 2024 | 工具横评 | 比较静态工具与 LLM 仓库级检测 | 实践者视角 | 结论依赖 CWE、规则和 prompt |
| 25 | [Investigating LLMs for Code Vulnerability Detection](https://arxiv.org/abs/2412.18260) | 2024 | 实证研究 | 比较多模型/提示/数据设置 | 系统实验 | 仍需核查项目和时间泄漏 |
| 26 | [CleanVul](https://arxiv.org/abs/2411.17274) | 2024 | LLM 辅助数据清洗 | 用 LLM heuristics 改善提交级函数标签 | 直面标签噪声 | LLM 清洗本身可能引入偏差 |
| 27 | [SCALE](https://doi.org/10.1145/3650212.3652124) | 2024 | 结构化自然语言注释 | 构造 comment tree 增强漏洞表示 | 融合语义与代码结构 | 生成注释可靠性需验证 |
| 28 | [Security Vulnerability Detection with Multitask Self-Instructed FT](https://arxiv.org/abs/2406.05892) | 2024 | 自指令微调 | 多任务安全数据微调 | 降低人工指令成本 | 合成指令质量和污染风险 |
| 29 | [R2Vul](https://arxiv.org/abs/2504.04699) | 2025 | 强化学习+结构化推理蒸馏 | 训练模型按结构化链路分析漏洞 | 强化因果推理 | 奖励设计可能被投机 |
| 30 | [Neuro-symbolic Static Analysis with LLM-generated Patterns](https://arxiv.org/abs/2504.16057) | 2025 | 规则生成+静态分析 | LLM 生成漏洞模式，再由静态引擎执行 | 规则可审阅、可批量运行 | 自动规则的 soundness/coverage |
| 31 | [SV-TrustEval-C](https://arxiv.org/abs/2505.20630) | 2025 | 结构与语义可信评测 | 分离结构理解和语义漏洞推理 | 诊断性强 | C 语言范围 |
| 32 | [Learning to Focus](https://arxiv.org/abs/2505.17460) | 2025 | 上下文抽取 | 学习提取高价值代码上下文以降成本 | 针对长仓库瓶颈 | 抽取错误造成不可恢复漏报 |
| 33 | [Mono: Is Your Clean Dataset Really Solvable?](https://arxiv.org/abs/2506.03651) | 2025 | 数据可判定性 | 识别仅凭给定函数无法判定的样本 | 避免错误 oracle | 过滤可能缩窄现实复杂性 |
| 34 | [Everything You Wanted to Know About LLM-based VD](https://arxiv.org/abs/2504.13474) | 2025 | 方法校准/复核 | 系统复核常见结论与实验因素 | 适合选型校准 | 需结合最新模型持续更新 |
| 35 | [A Systematic Literature Review on LLM SVD](https://arxiv.org/abs/2507.22659) | 2025 | 系统综述 | 配套项目称分析 263 项研究（2020–2025/11） | 覆盖全面、分类体系 | 二手综述，原始结果仍需核验 |
| 36 | [VulTriage](https://arxiv.org/abs/2605.09461) | 2026 | 三路径上下文增强 | 组合多种上下文路径支持 LLM 判断 | 面向上下文缺失 | 新预印本，独立复现不足 |
| 37 | [QRS](https://arxiv.org/abs/2602.09774) | 2026 | 规则合成神经符号三元组 | LLM 合成规则并配合符号分析/验证 | 符合确定性验证趋势 | 新工作、工程复杂 |
| 38 | [LLM-based VD at Project Scale](https://arxiv.org/abs/2601.19239) | 2026 | 项目级复现实证 | 发现忽略隐式 sanitizer、偏离 CWE、误报良性代码等共性 | 关注真实失败 | 预印本 |
| 39 | [RealSec-bench](https://aclanthology.org/2026.findings-acl.1786/) | 2026 | 真实仓库安全生成 | 105 个 Java 实例、19 CWE、最长 34-hop；RAG 对安全收益很小 | 人工核验、功能+安全复合指标 | 偏安全生成而非未知发现 |
| 40 | [Agent Audit](https://arxiv.org/abs/2603.22853) | 2026 | LLM Agent 应用源码审计 | 22 样本、42 漏洞，检出 40、6 FP；代码/配置/凭据/MCP 联合分析 | 面向 Agent 特有攻击面 | 小规模基准、Python 为主 |

## 研究共识

1. 函数级随机切分高分不能代表仓库级未知漏洞发现。
2. 时间切分、项目隔离、语义去重、漏洞/修复对和真实低基率是最低评测要求。
3. LLM 最稳定的价值在规格推断、语义判断、上下文选择和解释；程序分析负责传播与证据。
4. 语句定位、跨过程推理、sanitizer/guard 判断和业务逻辑仍是主要瓶颈。
5. Agent/多模型会改善探索，但不能替代静态证明、测试、PoC 或人工复核。

