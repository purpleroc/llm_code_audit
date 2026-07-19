# Deepaudit - 国产 AI 代码审计平台(Github 6k+star)

Deepaudit - 国产 AI 代码审计平台(Github 6k+star)
原创 卡布奇诺的派对 卡布奇诺的派对
 2026年7月5日 07:30
    声明：文章内容仅限授权安全测试与学术研究，不得用于任何违法或未授权行为。使用者须自行承担全部法律及连带责任。作者及发布方不承担任何责任。
不想错过任何消息？设置星标⬆
DeepAudit 是GitHub上 lintsinghua 开发的一个开源的AI代码安全审计平台。它定位为“人人拥有的AI黑客战队”，旨在让漏洞挖掘更简单、更普及。
它的核心亮点在于采用 Multi-Agent（多智能体）协作架构，模拟安全专家的思维模式进行自动化审计。目前该项目在GitHub上已获得超过6k Star，并已成功发现49个CVE漏洞和6个GHSA安全公告。
🏛️ 核心架构：四个AI“专家”协同作战
DeepAudit不是简单的规则扫描，而是由四个各司其职的AI Agent协作完成审计：
· Orchestrator（总指挥）：负责制定审计计划、协调各Agent工作并汇总生成最终报告。
· Recon Agent（侦察兵）：扫描项目结构，识别技术栈和API入口，勾勒出潜在“攻击面”。
· Analysis Agent（分析师）：结合内置的RAG知识库（含CWE/CVE数据）和代码语义进行深度漏洞挖掘。
· Verification Agent（验证师）：最关键的环节。自动为发现的漏洞生成PoC（概念验证）脚本，并在Docker沙箱中执行验证。验证失败的漏洞会被直接丢弃，极大降低了误报率。
🚀 主要功能与工作流程
用户只需导入项目，DeepAudit便会自动完成从分析到出报告的全流程：
1. 一键部署与私有化：支持Ollama等本地模型部署，确保核心代码数据安全。
2. 两种审计模式：
   · Agent深度审计：完整走完上述四Agent协作的流程，适合全面安全检测。
   · 即时分析：快速分析代码片段，覆盖安全、性能等多维度问题。
3. 多源导入与报告：支持从GitHub/GitLab导入项目，或上传ZIP文件，审计完成后可一键导出PDF/Markdown/JSON格式的专业报告。
4. 广泛的检查能力：支持检测SQL注入、XSS、命令注入等12类漏洞，覆盖Python、JavaScript、Java等主流语言，并集成了Semgrep、Gitleaks等知名扫描工具。
🏆 实战成果
DeepAudit已在多个知名开源项目中发现了真实漏洞。例如，在对OpenClaw项目的审计中，发现了6个已被官方确认的安全漏洞，类型包括命令注入、远程代码执行、凭证泄露等。在禅道PMS、Dataease等项目中挖掘出的漏洞也获得了CVE编号。
DeepAudit 官方主要推荐使用 Docker 进行部署，整个过程可以非常快速，也支持源码构建。
📋 前提准备
部署前，请确保系统满足以下要求：
· Docker：版本 20.10+
· Docker Compose：版本 2.0+
· 硬件：至少 4GB 内存（推荐 8GB+）和 10GB 可用磁盘空间
· 网络：如需调用云端大模型 API，需保证网络畅通；使用本地 Ollama 则可离线部署。
🚀 部署方式
方式一：一键生产部署（最推荐）
直接使用预构建镜像，无需克隆代码。
```bash
curl -fsSL https://raw.githubusercontent.com/lintsinghua/DeepAudit/v3.0.0/docker-compose.prod.yml | docker compose -f - up -d
```
方式二：国内加速部署
专为国内用户设置，使用南京大学镜像加速。
```bash
curl -fsSL https://raw.githubusercontent.com/lintsinghua/DeepAudit/v3.0.0/docker-compose.prod.cn.yml | docker compose -f - up -d
```
方式三：开发部署（源码构建）
适用于二次开发或定制配置。
```bash
git clone https://github.com/lintsinghua/DeepAudit.git
cd DeepAudit
cp backend/env.example backend/.env
# 编辑 backend/.env 填写你的 LLM API 密钥等配置[reference:15]
docker compose up -d
```
✅ 验证部署
执行 docker ps 命令，确认以下 4 个核心服务容器均在运行：
· frontend：前端界面，端口 3000
· backend：后端 API，端口 8000
· redis：缓存与队列
· db：PostgreSQL 数据库
启动成功后，浏览器访问 http://localhost:3000 即可开始配置 LLM 模型。💎 总结
DeepAudit是一个将AI Agent、RAG和沙箱验证技术整合在一起的自动化代码审计平台。它通过模拟安全专家的协作模式，旨在提供更智能、更准确的漏洞挖掘体验。项目采用 AGPL-3.0 许可证，你可以通过其 GitHub仓库 了解部署详情。
https://github.com/lintsinghua/DeepAudit
,
选择留言身份
