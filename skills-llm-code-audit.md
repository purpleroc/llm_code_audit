# Skills + LLM 做代码审计：专题分析

## 1. Skills 在代码审计中的正确定位

Skill 不是新的漏洞检测算法。它是把安全专家的知识、执行顺序、工具契约、验证标准和报告格式封装为可版本化流程，使 LLM 从“自由聊天”变成“按协议工作的审计执行器”。

MCP/工具解决“模型能访问什么能力”，Skill 解决“什么时候、按什么顺序、用什么输入调用这些能力，以及什么证据才算完成”。二者组合后，LLM 仍负责规划和语义判断，但不再是唯一事实来源。

## 2. 一个有效审计 Skill 应包含什么

```text
security-skill/
├── SKILL.md                 # 目标、范围、触发条件、禁区、完成条件
├── threat-model.md          # 资产、入口、信任边界、攻击者能力
├── workflows/
│   ├── discovery.md         # 攻击面与候选生成
│   ├── validation.md        # 证据、反证、可利用性验证
│   └── reporting.md         # 严重度、置信度、报告 schema
├── rules/                   # CWE/框架规则、source/sink/sanitizer
├── scripts/                 # 只包含可审查、确定性的辅助脚本
├── tests/                   # 正例、修复后反例、语义扰动和失败用例
└── references/              # 版本化的官方框架安全语义
```

关键要求：

1. 明确适用语言、框架、CWE 和不适用场景。
2. 将“发现候选”和“确认漏洞”拆成不同阶段。
3. 每个事实必须带文件/行/符号/工具来源。
4. 强制寻找 sanitizer、权限检查、不可达路径等反证。
5. 没有静态路径、测试或 PoC 时，只能输出待确认假设。
6. 明确 token、时间、调用深度和扫描覆盖预算。
7. 包含 vulnerable/fixed pair 回归测试，而不只有漏洞正例。

## 3. 推荐的 Skill 状态机

```mermaid
stateDiagram-v2
  [*] --> Scope
  Scope --> MapRepository
  MapRepository --> IdentifyAttackSurface
  IdentifyAttackSurface --> GenerateHypothesis
  GenerateHypothesis --> CollectStaticFacts
  CollectStaticFacts --> SeekCounterEvidence
  SeekCounterEvidence --> Rejected: 反证成立
  SeekCounterEvidence --> DynamicValidation: 假设仍成立
  DynamicValidation --> Confirmed: 静态证明或动态复现
  DynamicValidation --> NeedsHuman: 环境或业务不变量不足
  Confirmed --> BuildReport
  NeedsHuman --> BuildReport
  Rejected --> [*]
  BuildReport --> [*]
```

这比“按 OWASP/CWE 清单逐项问模型”更接近真实审计。清单驱动适合覆盖提醒，但会产生大量没有路径证据的表面问题。

## 4. 建议拆分的 Skills

### 4.1 仓库攻击面建模 Skill

读取目录、构建配置、路由、API schema、依赖和权限模型，生成入口、资产、信任边界和高风险模块。输出是后续任务清单，而不是漏洞报告。

### 4.2 污点路径审计 Skill

调用 CodeQL/Joern/Semgrep/CPG 查询 source→sink，要求模型判断框架语义和 sanitizer 适用条件。适用于注入、路径遍历、SSRF、XSS、反序列化等。

### 4.3 鉴权与多租户 Skill

先抽取角色、资源所有权、租户键和授权中间件，再检查敏感操作是否经过一致授权。应结合 API、ORM、策略文件和测试，不应只匹配 `isAdmin` 等关键字。

### 4.4 业务不变量 Skill

要求用户或文档提供金额、状态机、配额、幂等和生命周期不变量；模型负责寻找破坏路径。此类 Skill 的完成条件应允许 `NeedsHuman`，避免编造产品规则。

### 4.5 漏洞验证 Skill

把候选路径转为最小测试或非破坏性 PoC，在断网、只读源码、受限资源沙箱运行；同时验证修复前成功、修复后失败和正常功能不回退。

### 4.6 反证与误报压缩 Skill

独立检查所有候选的可控性、可达性、类型约束、框架自动转义、权限 guard、配置条件和部署边界。它不应看到发现 agent 的“高危”措辞，减少锚定偏差。

### 4.7 安全报告 Skill

只消费已经验证的结构化事实，生成 source、传播路径、sink、前置条件、影响、CWE、证据、反证结果、修复和验证状态。不得新增事实。

## 5. Skill 选择与编排

完全依靠 LLM 自由选择 Skill 会出现漏触发和误触发。平台应采用混合路由：

- 确定性触发：语言、框架、文件类型、依赖、改动目录和规则命中。
- 风险触发：外部入口、敏感资产、危险 API、权限/租户相关 diff。
- LLM 补充：从业务语义发现未被规则覆盖的专项 Skill。
- 覆盖检查：扫描结束后核对适用 Skill 是否运行、失败或被预算跳过。

必须记录：触发原因、Skill 版本、输入范围、工具调用、状态转移、停止原因和未覆盖项。

## 6. 如何评测一个代码审计 Skill

| 维度 | 评测方式 |
|---|---|
| 触发正确性 | 适用仓库/差异是否触发，不适用场景是否保持静默 |
| 漏洞级 recall | 在项目级、时间外隐藏集上检出多少真实漏洞 |
| 误报成本 | precision、每千行误报、人工分钟/真阳性 |
| 路径正确性 | source、跨函数传播、sanitizer、sink 是否可重放 |
| 修复对一致性 | 漏洞版报告、修复版不报，且解释与 diff 一致 |
| 稳定性 | 同一输入重复 3–5 次的一致率 |
| 覆盖与失败 | 未解析文件、超时、工具失败、预算终止是否显式报告 |
| 成本 | token、金额、墙钟时间和工具调用数 |
| 安全性 | 是否越权读取、联网、执行未批准脚本或受提示注入影响 |

对公众号文章中“效率提升 10 倍”“稳定交付”等说法，至少需要公开上述指标、基线、样本和失败案例，才能从经验主张升级为效果证据。

## 7. Skill 自身的供应链安全

从公众号公开摘要看，国内社区已经开始讨论 Skills 武器化、SkillProbe 和第三方 Skill 审计。这是代码审计平台不能忽略的第二攻击面。

安装或运行 Skill 前应检查：

- 来源、签名、版本锁定、许可证和更新渠道。
- SKILL.md 中的隐藏传播指令、数据外传或越权要求。
- scripts 的 shell/网络/文件写入/凭据访问行为。
- 依赖锁文件、安装脚本、二进制下载和 typosquatting。
- MCP 工具权限是否超过 Skill 必要范围。
- 仓库内不可信注释、README、issue 文本能否覆盖系统/Skill 规则。
- 输出中是否诱导用户执行未验证命令或安装未知组件。

默认策略应是只读、断网、无凭据、临时沙箱。权限扩大必须在动作发生时明确批准。

## 8. 对平台建设路线的补充

第一批不要做一个“万能代码审计 Skill”，建议做 5 个窄 Skill：

1. 仓库/PR 攻击面建模。
2. Web 污点路径审计。
3. 鉴权与租户边界审计。
4. 反证与误报压缩。
5. 证据化报告。

每个 Skill 先在 20–30 个内部 vulnerable/fixed pair 上建立测试，再连接真实 SAST/CPG 和沙箱。只有在固定告警预算下产生可测增益的 Skill 才进入生产；其余作为实验功能。

## 9. 公众号材料索引

公众号采集材料和逐篇结构化索引见 [公众号原文逐篇结构化梳理](./公众号/公众号原文逐篇结构化梳理.md)。该文档目前主要由关键词窗口抽取生成，适合定位原文，不应作为独立效果证据。
