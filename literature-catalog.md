# LLM 源代码审计文章、论文与技术资料目录

更新时间：2026-07-18。评价中的“优点/不足”是本调研的分析，不等同于原作者自评。

## 一、优先阅读：有数据、有评测的论文

### 1. Vulnerability Detection with Code Language Models: How Far Are We?（PrimeVul）

- 来源：[论文](https://arxiv.org/abs/2403.18624) / [数据与代码](https://github.com/DLVulDet/PrimeVul)，ICSE 2025。证据 A。
- 强调：旧数据集标签噪声、重复、随机切分和不现实的类别平衡会夸大性能；提出去重、时间切分、修复对和 VD-Score。
- 数据/实验：约 7k 漏洞函数、229k 良性函数、140+ CWE；7B 模型从 BigVul F1 68.26% 降到 PrimeVul 3.09%。
- 优点：当前最重要的“反泡沫”基准之一，指标贴近低基率告警。
- 不足：函数级、C/C++ 为主；对完整仓库探索、动态可利用性覆盖不足。
- 经验：任何平台选型都应先复现“时间外、真实分布、paired”结果，再谈模型能力。

### 2. LLM-Assisted Static Analysis for Detecting Security Vulnerabilities（IRIS）

- 来源：[论文](https://arxiv.org/abs/2405.17238) / [代码](https://github.com/iris-sast/iris) / [CWE-Bench-Java](https://github.com/iris-sast/cwe-bench-java)，ICLR 2025。证据 A。
- 强调：让 LLM 生成 CWE 特定的 source/sink/sanitizer 规格并辅助上下文判定，由 CodeQL 完成全仓数据流。
- 数据/实验：120 个人工核验的真实 Java 漏洞；CodeQL 27，IRIS+GPT-4 55；FDR 平均改善 5 个百分点；另发现 6 个未知漏洞。
- 优点：职责分工清晰、可解释、仓库级、可复现；证明“LLM+程序分析”优于替代式路线。
- 不足：Java/污点分析偏重；120 个样本；依赖 CodeQL 建模和可构建性。
- 经验：LLM 应补“规格与语义”，确定性引擎应保留“全局传播与证据”。

### 3. RepoAudit: An Autonomous LLM-Agent for Repository-Level Code Auditing

- 来源：[论文](https://arxiv.org/abs/2501.18160) / [项目文档](https://repoaudit-home.github.io/documentation.html)。证据 A-/B+。
- 强调：模拟人工审计，按需探索函数，维护 agent memory，路径敏感追踪，validator 检查数据流事实和路径可满足性。
- 数据/实验：15 个真实系统，Claude 3.5 Sonnet 找到 38 个真 bug；平均 0.44 小时、2.54 美元/项目；项目方称 precision 约 78.43%。
- 优点：直接处理成本、上下文和幻觉；仓库级结构很适合平台原型。
- 不足：项目数少，结果受目标漏洞提示、人工确认和模型版本影响；并非完全开放世界的通用审计证明。
- 经验：按需分析和“事实缓存”比把全仓塞进长上下文更可控；validator 必须是一等组件。

### 4. Benchmarking LLMs and LLM-based Agents in Practical Vulnerability Detection（JITVul）

- 来源：[ACL 2025 论文与数据入口](https://aclanthology.org/2025.acl-long.1490/)。证据 A。
- 强调：真实漏洞跨过程；单函数基准不足；引入提交与修复提交的成对评测可检验模型是否理解修复。
- 数据/实验：879 CVE、91 类漏洞；比较普通提示、CoT、ReAct agent 和上下文检索。
- 优点：paired、仓库上下文、agent 对比设计合理。
- 不足：JIT 场景仍给定候选函数/提交，弱于全仓未知漏洞发现；agent 仍会过度分析防护逻辑。
- 经验：将“修复前报漏洞、修复后不报且理由变化正确”设为平台回归硬门槛。

### 5. SecVulEval: Benchmarking LLMs for Real-World C/C++ Vulnerability Detection

- 来源：[论文](https://arxiv.org/abs/2505.19828)。证据 B+（预印本）。
- 强调：函数标签不足，应评语句定位、上下文和正确理由。
- 数据/实验：25,440 函数、5,867 个唯一 CVE，1999–2024；最佳 Claude 3.7 Sonnet 在“语句正确且理由正确”上 F1 23.83%。
- 优点：规模大、时间跨度长、细粒度标准严格。
- 不足：C/C++；仍受 CVE 挖掘和语句标签质量影响；多代理编排可能与基础模型能力混杂。
- 经验：报告生成必须将定位、数据流、CWE、可利用条件分别评分。

### 6. VulDetectBench

- 来源：[论文](https://arxiv.org/abs/2406.07595) / [代码](https://github.com/Sweetaroo/VulDetectBench)。证据 A-/B+。
- 强调：从漏洞识别、类型判断到具体定位，设计五个难度递增任务。
- 数据/实验：17 个开闭源模型；简单识别/分类可超过 80%，深层具体分析低于 30%。
- 优点：揭示“会分类”不等于“会审计”。
- 不足：分任务评估与真实仓库工作流仍有距离；自动打分需核验语义等价。
- 经验：平台不能以“是否提到正确 CWE”作为成功标准。

### 7. LLM4Vuln

- 来源：[论文](https://arxiv.org/abs/2401.16185)。证据 A-/B+。
- 强调：把模型推理、漏洞知识检索、附加上下文和结构化指令遵循解耦。
- 数据/实验：75 个 Code4rena 高风险漏洞，GPT-4/Mixtral/Code Llama，4,950 个受控组合。
- 优点：消融设计非常适合指导平台模块化评测。
- 不足：智能合约、根样本少；审计竞赛报告可能有选择偏差。
- 经验：分别测“检索到了吗、知识对吗、推理对吗、格式对吗”，不要只看最终命中。

### 8. Enhancing Static Analysis for Practical Bug Detection: LLift

- 来源：[OOPSLA 2024 论文](https://www.cs.ucr.edu/~zhiyunq/pub/oopsla24_llift.pdf)。证据 A。
- 强调：LLM 回答静态分析难以判定的 use-before-initialization 条件，静态分析提供精确查询与上下文。
- 优点：问题边界窄、查询可验证、工程收益清晰。
- 不足：主要针对 UBI，不可直接外推所有 CWE；Linux 内核分布特殊。
- 经验：优先挑选传统引擎“卡住但能生成精确问题”的判定点接入 LLM。

### 9. VulBench: A Comprehensive Vulnerability Benchmark for LLMs

- 来源：[论文](https://openreview.net/pdf?id=Q3GVrWRKuB)。证据 B+。
- 强调：组合 CTF 和真实世界漏洞，评估 GPT-3.5/GPT-4 等模型的漏洞发现。
- 优点：比只用合成 CWE 样例更接近推理任务。
- 不足：CTF 有人为谜题结构；规模和代码上下文有限；命中率对 prompt 敏感。
- 经验：CTF 可做推理回归，但不能估算生产 precision。

### 10. Benchmarking Large Language Models for Multi-Language SVD

- 来源：[论文](https://arxiv.org/abs/2503.01449)。证据 B+。
- 数据/实验：Python 8,260、Java 7,505、JavaScript 28,983 个漏洞函数；比较微调、数据平衡和集成。
- 优点：补充非 C/C++ 语言，研究模型与数据策略。
- 不足：函数级、再平衡结果易与真实低基率脱节；必须检查项目/时间泄漏。
- 经验：多语言应共享平台协议，但分别建模语言框架、source/sink 与构建工具。

### 11. VulnRepairEval

- 来源：[论文](https://arxiv.org/abs/2509.03331)。证据 B+。
- 强调：补丁必须让原始 exploit 失败，同时保持功能；容器化差分验证。
- 数据/实验：从 400+ CVE 和约 2,500 个候选来源筛出 23 个 Python CVE 与工作 PoC。
- 优点：判分强、可重放，避免“看起来像修复”的文本判断。
- 不足：样本小且筛选偏向易构建/易复现漏洞；PoC 不完备。
- 经验：平台高危发现应尽量进入隔离沙箱，生成最小非破坏性验证。

### 12. SEC-bench

- 来源：[论文配套仓库](https://github.com/SEC-bench/SEC-bench)，NeurIPS 2025。证据 A-/B+。
- 强调：从 OSV/CVE 自动构建真实、可复现的软件安全代理任务，测 PoC 生成和补丁。
- 优点：执行式评估、容器化、可扩展到 fuzzing/SAST。
- 不足：自动构建失败会造成数据选择偏差；任务常从已知 CVE 出发。
- 经验：评测基础设施本身应版本化，保存镜像、依赖、PoC、轨迹和模型配置。

### 13. CVE-Bench

- 来源：[NAACL 2025 论文](https://aclanthology.org/anthology-files/anthology-files/pdf/naacl/2025.naacl-long.212.pdf)。证据 A。
- 强调：LLM 软件工程代理对真实 CVE 的仓库级修复。
- 优点：真实 repo、构建和测试，接近工程工作流。
- 不足：给定问题描述后的修补并不等于从未知代码中发现；隐藏测试也可能不覆盖全部攻击面。
- 经验：发现、定界、验证、修复四阶段要分别测。

### 14. A.S.E / AICGSecEval

- 来源：[论文](https://arxiv.org/abs/2508.18106) / [腾讯悟空代码安全团队仓库](https://github.com/Tencent/AICGSecEval)。证据 B+。
- 强调：真实仓库上下文、容器化、专家规则、静态+动态混合判分；覆盖 29 CWE 与多语言。
- 结果要点：论文报告 Claude 3.7 Sonnet 综合表现最好，Qwen3-235B-A22B-Instruct 安全分最高；简洁“快思考”修补优于复杂慢思考。
- 优点：国内团队公开、仓库级、评测可审计。
- 不足：偏安全生成/修复；结论会随模型版本变化。
- 经验：更长推理不必然更安全，平台应按任务测 token-效果 Pareto 前沿。

### 15. SecCodeBench V2

- 来源：[阿里/高校联合开源仓库](https://github.com/alibaba/sec-code-bench)。证据 B+。
- 强调：人工治理测试题质量、严重度加权、原生提示与安全提示、避免污染和无解题。
- 优点：覆盖 Python/Java/C/Go/JS，工具链完整，工业评测意识强。
- 不足：主要测 Agent 生成代码是否安全，不是开放世界审计检出率。
- 经验：可复用其容器、verifier 和任务质量审查机制。

### 16. VulLLM

- 来源：[ACL Findings 2024](https://aclanthology.org/2024.findings-acl.625/)。证据 A。
- 强调：多任务指令微调，让模型同时学习分类、根因和修复相关任务，减少表面特征过拟合。
- 优点：研究“为什么脆弱”的监督信号，利于可解释性与泛化。
- 不足：微调效果高度依赖训练标签和切分；不能替代仓库级验证。
- 经验：训练数据应包含因果链、修复 diff 和反例，而不只是 0/1 标签。

### 17. Vul-RAG / KnowledgeRAG4LLMVulD

- 来源：[代码与结果](https://github.com/KnowledgeRAG4LLMVulD/KnowledgeRAG4LLMVulD)。证据 B。
- 强调：从训练集高频 CVE 抽取高层漏洞知识，以知识级 RAG 辅助检测，并公开详细结果和用户研究材料。
- 优点：比直接检索相似代码更注重可迁移知识；结果文件可审计。
- 不足：top-10 CWE 知识范围有限；检索命中和数据泄漏需谨慎区分。
- 经验：RAG 应检索“规则/因果模式/框架语义”，避免直接把近重复漏洞答案喂给模型。

### 18. Large Language Model for Vulnerability Detection and Repair: Literature Review and the Road Ahead

- 来源：[ACM TOSEM 综述](https://doi.org/10.1145/3708522)，2025。证据 A。
- 强调：系统梳理 LLM 漏洞检测与修复、数据集、技术路线和未来方向。
- 优点：适合建立研究地图。
- 不足：综述截止日之后的 agent/执行式评测发展很快；二手汇总不能替代原论文核验。

### 19. LLM-based Vulnerability Detection at Project Scale

- 来源：[论文](https://arxiv.org/html/2601.19239v1)，2026。证据 B+。
- 强调：在项目规模复核多种 LLM 方法；常见失败包括忽略隐式 sanitizer、对良性代码报错、偏离指定 CWE。
- 优点：关注已有方法在真实规模的共同失败原因，而非只提新架构。
- 不足：预印本；应结合具体复现实验版本阅读。
- 经验：sanitizer/guard 建模和“遵循 CWE 定义”必须有独立 verifier。

### 20. OpenAnt: LLM-Powered Vulnerability Discovery Through Program Analysis

- 来源：[论文](https://arxiv.org/html/2606.19149v2)，2026。证据 B（新预印本）。
- 强调：以程序分析控制代码范围和事实，让 LLM 做针对性推理，缓解全仓上下文成本和不完整上下文幻觉。
- 优点：代表 2026 年“代码属性图/程序分析 + agent”主流方向。
- 不足：很新，独立复现和跨项目泛化证据尚少。
- 经验：平台应把 CPG/调用图/污点事实暴露成受限查询工具，而不是文本 dump。

## 二、工程、产品与公开项目

### 21. LineVul

- 来源：[仓库](https://github.com/awsm-research/LineVul)。证据 B。
- 价值：经典行级 Transformer 基线，仓库给出消融结果；适合与 LLM 定位做历史对比。
- 局限：仍受 BigVul 标签、随机切分和函数上下文限制。

### 22. A curated Awesome LLMs for Vulnerability Detection

- 来源：[持续更新目录](https://github.com/huhusmang/Awesome-LLMs-for-Vulnerability-Detection)。证据 C（索引）。
- 价值：覆盖论文、项目、agent skill、数据集和 2026 新工作，适合作为后续雷达。
- 局限：收录不代表质量；每条仍须回到原文和仓库核验。

### 23. Research on LLM for Vulnerability Detection

- 来源：[Fernweh 技术博客](https://blog.wohin.me/posts/recent-llm-for-vuln-detection/)，2024。证据 C。
- 强调：梳理早期 GPT-4/Claude、VulBench、智能合约提示工程；提到部分实验约 40% 命中且误报高。
- 优点：中文阅读友好、研究脉络清楚。
- 不足：二手总结、时间较早，数字需回到原论文。

### 24. Large Language Models Versus Static Code Analysis Tools

- 来源：[论文](https://arxiv.org/abs/2508.04448) / [代码线索](https://github.com/Damian0401/MasterThesis)。证据 B+。
- 强调：以开放 JSON harness 系统比较 LLM 与 SAST。
- 优点：实践者视角、强调可复现横评。
- 不足：具体结论依赖选取 CWE、prompt、工具规则和测试样本；不能概括所有语言。

### 25. DeepAudit（开源平台线索）

- 来源：公众号公开索引文章《Deepaudit - 国产 AI 代码审计平台(Github 6k+star)》，卡布奇诺的派对，2026-07-05；[搜狗微信检索入口](https://weixin.sogou.com/weixin?type=2&query=LLM%20%E4%BB%A3%E7%A0%81%E5%AE%A1%E8%AE%A1)。证据 C。
- 强调：AI Agent、RAG、沙箱验证、模拟专家协作。
- 优点：贴近国内开源工具使用者，便于观察产品形态。
- 不足：文章摘要没有给出严谨公开基准、真阳性/误报和复现实验；“star 数”不是效果证据。

## 三、公众号专题（公开索引核验）

> 微信正文常有反爬、临时链接和转载链。本节记录“标题、公众号、日期、公开摘要、检索入口”，并把公众号作为经验/线索来源；涉及效果数字时以其引用的原论文为准。检索于 2026-07-18，查询词 `LLM 代码审计`，约 675 条结果。

### 26. 代码审计代码桥：建立 LLM 与代码的 MCP 桥梁

- 公众号：海燕技术栈，2026-03-29。[检索入口](https://weixin.sogou.com/weixin?type=2&query=LLM%20%E4%BB%A3%E7%A0%81%E5%AE%A1%E8%AE%A1)。证据 C。
- 强调：LLM 与 Joern 代码属性图之间的桥；避免把超长完整代码库直接交给模型。
- 优点：技术方向正确，CPG/MCP 查询接口有平台可操作性。
- 不足：公开摘要未展示基准、召回/精度、成本或与 Joern 单独运行的消融。
- 可借鉴：把查询结果做成有 provenance 的结构化事实，限制工具权限和查询预算。

### 27. 利用 Claude Code 提升安全代码审计水平

- 公众号：SecLink安全空间，2026-04-01。[检索入口](https://weixin.sogou.com/weixin?type=2&query=LLM%20%E4%BB%A3%E7%A0%81%E5%AE%A1%E8%AE%A1)。证据 C。
- 强调：泛化提示“找漏洞”会制造长清单和大量误报，增加研究员积压；应采用更专业的审计工作流。
- 优点：抓住生产系统的核心——人工告警预算与误报成本。
- 不足：摘要未见对照实验和公开数据集；Claude Code 版本变化快。
- 可借鉴：强制假设→证据→反证→复现→置信度流程，不允许无证据高危结论。

### 28. 论文速递：大模型代码审计：前沿研究、技术栈与方向展望

- 公众号：海燕技术栈，2026-04-01。[检索入口](https://weixin.sogou.com/weixin?type=2&query=LLM%20%E4%BB%A3%E7%A0%81%E5%AE%A1%E8%AE%A1)。证据 C。
- 强调：筛选核心论文，覆盖代码分析、安全审计和程序推理。
- 优点：适合中文读者快速建立地图。
- 不足：二手论文速递可能压缩实验条件；应回到 PrimeVul、IRIS、RepoAudit 等原文。

### 29. AI 代码审计的核心思路和方法深度研究

- 公众号：中科天齐软件安全中心，2026-03-26。[检索入口](https://weixin.sogou.com/weixin?type=2&query=LLM%20%E4%BB%A3%E7%A0%81%E5%AE%A1%E8%AE%A1)。证据 C。
- 强调：从纯 LLM 推理转向 LLM 与传统工具融合；企业核心不是盲追最大模型和最长上下文。
- 优点：与学术强证据一致，重视工程闭环。
- 不足：摘要未见公开评测集和量化对照。
- 可借鉴：平台优先建设上下文工程、程序分析、验证、反馈数据，而不是先微调大模型。

### 30. LLM 生成代码漏洞困局与扩散模型的破局之道

- 公众号：自动话，2026-03-28。[检索入口](https://weixin.sogou.com/weixin?type=2&query=LLM%20%E4%BB%A3%E7%A0%81%E5%AE%A1%E8%AE%A1)。证据 C。
- 强调：生成代码常省略防御性检查，讨论扩散模型等替代路线。
- 优点：提醒“生成安全”与“审计安全”需联动。
- 不足：主题更偏生成；“远高于人类”若无同任务、同分布对照不可直接采信。

### 31. VulReaD 知识图谱与大模型驱动的漏洞检测

- 公众号：自动话，2026-03-12。[检索入口](https://weixin.sogou.com/weixin?type=2&query=%E5%A4%A7%E6%A8%A1%E5%9E%8B%20%E6%BC%8F%E6%B4%9E%E6%A3%80%E6%B5%8B%20%E8%AF%84%E6%B5%8B)。证据 C。
- 强调：专业标注成本、CWE 知识图谱、教师—学生模型与工业落地。
- 优点：关注知识结构化和标注稀缺。
- 不足：公开摘要没有足够实验数字；需追查原论文/项目、数据许可和时间切分。

### 32. AI Review 代码审计工具完整实操

- 公众号：码间寻文，2026-07（索引显示“2天前”）。[检索入口](https://weixin.sogou.com/weixin?type=2&query=LLM%20%E4%BB%A3%E7%A0%81%E5%AE%A1%E8%AE%A1)。证据 C。
- 强调：工具配置、模型切换和交叉审计的实操。
- 优点：有助于理解用户使用路径和集成摩擦。
- 不足：实操成功不等于漏洞检测有效；未见隐藏集、真阳性和误报实验。

### 33. AI 代码安全审计系统开源：一条命令完成全流程

- 公众号：GPP开源人工智能号，2026-07-13。[检索入口](https://weixin.sogou.com/weixin?type=2&query=LLM%20%E4%BB%A3%E7%A0%81%E5%AE%A1%E8%AE%A1)。证据 C/D。
- 强调：代码属性图、LLM 全节点推理和自动流程。
- 优点：说明 CPG+LLM 正在成为国内产品常见叙事。
- 不足：“一条命令”“精准”等是产品表述；没有独立评测前不能判断效果。

## 四、总体文献评价

- 最可信的结果来自：严格时间切分/去重、人工核验、漏洞/修复对、完整仓库、PoC/测试执行。
- 最常见的夸大来自：平衡函数集、随机切分、已知位置提示、只报 Accuracy、展示少量成功案例、LLM 自己当唯一 judge。
- 2024–2026 的明显趋势是：纯 prompt → RAG/长上下文 → agent 工具调用 → LLM+CPG/静态分析 → 可执行验证。
- 公众号最有价值的是工程经验、国内工具和产品形态；目前公开摘要中真正给出完整数据集、对照组、误报率和复现脚本的文章很少。

