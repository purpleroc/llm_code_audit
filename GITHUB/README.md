# LLM 源代码审计 GitHub 项目目录（40 个）

更新日期：2026-07-18。项目分为可运行审计系统、程序分析融合、数据/评测、训练方法和 Agent Skills。是否入选只表示与主题相关，不表示已经达到生产级效果。

| # | 项目 | 类型 | 主要能力 | 评测/证据 | 风险与适用建议 |
|---:|---|---|---|---|---|
| 1 | [DeepAudit](https://github.com/lintsinghua/DeepAudit) | 多 Agent 平台 | RAG、专家协作、Docker 沙箱验证 | 仓库演示/案例，需独立 benchmark | 适合研究产品架构，不以 star 代替效果 |
| 2 | [RepoAudit](https://github.com/PurCL/RepoAudit) | 仓库级 Agent | 按需路径、agent memory、validator | 论文 15 系统/38 真 bug | 重点复现目标选择与人工确认口径 |
| 3 | [IRIS](https://github.com/iris-sast/iris) | LLM+CodeQL | 自动 source/sink/sanitizer 规格与上下文过滤 | CWE-Bench-Java | 最值得做混合平台基线之一 |
| 4 | [OpenAnt](https://github.com/knostic/OpenAnt) | 多阶段漏洞发现 | 程序分析、LLM 推理、对抗验证 | 新项目/论文，待更多复现 | 适合观察 2026 工作流 |
| 5 | [LLMxCPG](https://github.com/qcri/llmxcpg) | CPG+LLM | CPG 引导上下文和漏洞分析 | USENIX 2025 论文配套 | 依赖 Joern/图质量 |
| 6 | [JitVul](https://github.com/alperen21/JitVul) | 数据/Agent 评测 | 引入/修复提交对、ReAct 上下文 | 879 CVE、91 类 | 适合 paired consistency 回归 |
| 7 | [PrimeVul](https://github.com/DLVulDet/PrimeVul) | 数据集/训练评测 | 严格去重、时间切分、真实分布 | 约 7k/229k 函数 | 平台函数级最低基线 |
| 8 | [SecVulEval](https://github.com/basimbd/secvuleval) | 语句级基准 | C/C++ 漏洞语句与理由 | 25,440 函数、5,867 CVE | 适合定位与解释评测 |
| 9 | [VulDetectBench](https://github.com/Sweetaroo/VulDetectBench) | 能力基准 | 五个递进漏洞任务 | 17 模型公开实验 | 适合能力分层，不代表全仓效果 |
| 10 | [CWE-Bench-Java](https://github.com/iris-sast/cwe-bench-java) | 人工核验基准 | 真实 Java 仓库污点漏洞 | 120 真漏洞 | 规模小但标签强 |
| 11 | [CVE-Bench](https://github.com/WhileBug/CVEBench) | 修复 Agent 基准 | 真实 CVE 仓库修补与测试 | NAACL 2025 | 修复能力不能替代发现评测 |
| 12 | [SEC-bench](https://github.com/SEC-bench/SEC-bench) | 可执行安全基准 | OSV/CVE 实例、PoC、补丁、容器 | NeurIPS 2025 配套 | 可构建 CVE 有选择偏差 |
| 13 | [AICGSecEval](https://github.com/Tencent/AICGSecEval) | 仓库级安全生成 | 静态+动态、多语言、29 CWE | 公开 harness | 偏生成/修复 |
| 14 | [SecCodeBench](https://github.com/alibaba/sec-code-bench) | Agent 安全代码生成 | 多语言、严重度加权、verifier | V2 技术报告与结果 | 可复用 verifier，不等于审计召回 |
| 15 | [RealSec-code-Bench](https://github.com/DeepSoftwareAnalytics/Realsec-code-Bench) | 真实仓库安全生成 | Java、CodeQL+人工核验、SecurePass@K | 105 实例、19 CWE | 偏生成，但上下文复杂度有价值 |
| 16 | [Vul-RAG](https://github.com/KnowledgeRAG4LLMVulD/KnowledgeRAG4LLMVulD) | RAG 检测 | 高层漏洞知识抽取与检索 | 公开结果和用户研究 | 防近重复泄漏 |
| 17 | [VulLLM](https://github.com/CGCL-codes/VulLLM) | 多任务微调 | 分类/根因等联合指令训练 | ACL Findings 配套 | 复现切分和训练数据 |
| 18 | [LLift](https://github.com/seclab-ucr/LLift) | 静态分析+LLM | UBI 条件判定 | OOPSLA 2024 | 窄任务但工程可信度高 |
| 19 | [LLMDFA](https://github.com/chengpeng-wang/LLMDFA) | 数据流分析 | LLM 数据流理解/分析 | NeurIPS 2024 | 可用于路径能力诊断 |
| 20 | [LLMSAN](https://github.com/chengpeng-wang/LLMSAN) | 数据流约束检测 | 以数据流事实约束 LLM 输出 | EMNLP Findings | 关注事实一致性 |
| 21 | [VulBench](https://github.com/Hustcw/VulBench) | 基准 | CTF+真实漏洞 | 论文公开实验 | 不用于估算生产 precision |
| 22 | [LLM4CVD](https://github.com/SakiRinn/LLM4CVD) | 实证评测 | 多模型代码漏洞检测实验 | 论文配套 | 检查模型版本与切分 |
| 23 | [CleanVul](https://github.com/yikun-li/CleanVul) | 数据清洗 | LLM heuristics 改善漏洞函数标签 | 公开代码/数据 | 清洗模型也需人工抽样 |
| 24 | [CLeVeR](https://github.com/yoimiya-nlp/CLeVeR) | 多模态表示 | 对比学习漏洞代码表示 | ACL Findings 2025 | 更偏表征学习 |
| 25 | [Mono](https://github.com/vul337/mono) | 数据集审计 | 检出不可判定 patch/样本 | 论文配套 | 适合数据质量流水线 |
| 26 | [SV-TrustEval-C](https://github.com/Jackline97/SV-TrustEval-C) | 可信评测 | 结构与语义推理分离 | IEEE S&P 方向 | C 语言范围 |
| 27 | [R2Vul](https://github.com/martin-wey/R2Vul) | RL/推理训练 | 结构化漏洞推理蒸馏 | 公开训练/评测 | 注意奖励投机 |
| 28 | [M2CVD](https://github.com/HotFrom/M2CVD) | 多模型协作 | 多模型增强漏洞语义 | 论文配套 | 成本与相关误差 |
| 29 | [Comment4Vul / SCALE](https://github.com/Xin-Cheng-Wen/Comment4Vul) | 结构化注释 | 生成 comment tree 辅助检测 | ISSTA 2024 | 注释幻觉需验证 |
| 30 | [VFFinder](https://github.com/CGCL-codes/VFFinder) | CVE→函数定位 | LLM 利用 CVE 描述定位漏洞函数 | ASE 2024 | 已知报告定位≠未知发现 |
| 31 | [StagedVulBERT](https://github.com/YuanJiangGit/StagedVulBERT) | 多粒度模型 | 预训练模型漏洞检测 | 公开训练代码 | 非 Agent，适合作为传统基线 |
| 32 | [Vul-LMGNN](https://github.com/vul-lmgnn/vul-lmggnn) | LM+GNN | 语言模型与在线蒸馏图网络融合 | 论文配套 | 仍受函数数据噪声 |
| 33 | [VulnGym](https://github.com/Tencent/VulnGym) | 项目级 Agent 基准 | 白盒漏洞狩猎真实任务 | 2026 新基准 | 很新，检查版本稳定性 |
| 34 | [VulTriage](https://github.com/vinsontang1/VulTriage) | 上下文增强 | 三路径上下文检索与判断 | 2026 论文配套 | 需测试仓库外泛化 |
| 35 | [agentflow](https://github.com/berabuddies/agentflow) | 多 Agent harness | 自动合成漏洞发现多 Agent 流程 | 2026 预印本 | 编排复杂、成本高 |
| 36 | [SecLens](https://github.com/mattersec-labs/seclens) | 多角色评测 | 以不同安全利益相关者视角评估 406 CVE | 2026 论文配套 | 角色评分口径需校准 |
| 37 | [defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness) | Agent Skills | 威胁建模、扫描、分诊和补丁参考 Skills | 官方参考实现 | 不应把示例当 benchmark |
| 38 | [Cloudflare security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Agent Skill | 六阶段审计、并行 hunting、对抗验证 | 工程实践 | 需按内部隐藏集评测 |
| 39 | [AutoCVE](https://github.com/larlarua/AutoCVE) | 多 Agent 漏洞流程 | 自动检测、验证和报告 | 项目材料 | 核验真阳性与安全边界 |
| 40 | [deepsec](https://github.com/vercel-labs/deepsec) | Coding agent harness | 深度代码库安全扫描 | 开源工程项目 | 需与 SAST/人工基线横评 |

## 推荐优先试跑

1. **评测底座**：PrimeVul、CWE-Bench-Java、JitVul、SecVulEval、CVE-Bench/SEC-bench。
2. **平台架构**：IRIS、RepoAudit、LLMxCPG、OpenAnt、DeepAudit。
3. **Skills 路线**：Anthropic reference harness、Cloudflare security-audit-skill。
4. **数据治理**：Mono、CleanVul、PrimeVul。

试跑时统一记录 commit、模型版本、prompt/Skill 版本、token、金额、墙钟时间、失败率、漏洞级 precision/recall、修复对一致性和可重放证据。

