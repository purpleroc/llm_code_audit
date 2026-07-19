# AI  Review代码审计工具完整实操

AI  Review代码审计工具完整实操
原创 码间寻文 码间寻文
 2026年7月15日 17:27
    还在人工逐行评审代码？担心漏高危漏洞、单元测试缺失？本文带来两套开箱即用 AI 审计工具：open-code-review、code-gate，支持单文件 / 多文件 / 全目录 / Git 变更扫描，同步检测业务缺陷 + UT 规范，多模型自由切换，输出 JSON 一键生成交付报告，附带 AI 幻觉人工复核标准，小白复制命令直接跑。
    环境要求：Node.js ≥16（推荐 v25，完美兼容无报错）、全程在项目根目录打开 PowerShell 执行命令、网络可访问 DeepSeek、通义千问官方接口
     初始化脚本：在你所要审核的项目目录下执行
# 自动创建审计报告存放文件夹
New-Item -ItemType Directory ./audit-report -Force
提示：执行后自动生成audit-report文件夹，所有扫描结果统一存放。
模型对比
服务商
注册密钥地址
可用模型
新用户福利
计费规则
推荐场景
DeepSeek
https://platform.deepseek.com/
deepseek-v4-flash
大额免费 Token
按量低价，代码场景成本极低
默认主审计模型
通义千问（阿里百炼）
https://dashscope.console.aliyun.com/
qwen-plus/qwen-max
100 万免费 Token
阶梯按量计费
交叉核验，降低 AI 幻觉
重要规范
    所有命令内你的XX完整密钥为占位符，每个人自行注册替换，禁止明文上传代码仓库、多人共用密钥。
工具密钥配置 & 模型切换
3.1 open-code-review（持久保存，一次配置永久生效）
① 默认 DeepSeek 配置
# 指定AI服务商
npx @alibaba-group/open-code-review@1.6.1 config set provider deepseek
# 填入个人密钥
npx @alibaba-group/open-code-review@1.6.1 config set providers.deepseek.api_key "你的DeepSeek完整密钥"
# 连通校验
npx @alibaba-group/open-code-review@1.6.1 llm test
成功标识：输出 √ Connection test successful
② 切换通义千问交叉审计
npx @alibaba-group/open-code-review@1.6.1 config set provider qwen
npx @alibaba-group/open-code-review@1.6.1 config set providers.qwen.api_key "你的通义千问完整密钥"
npx @alibaba-group/open-code-review@1.6.1 llm test
3.2 code-gate（仅终端临时生效，新开窗口重配）
# DeepSeek
$env:CG_PROVIDER="deepseek"
$env:CG_API_KEY="你的DeepSeek完整密钥"
# 切换通义千问
$env:CG_PROVIDER="qwen"
$env:CG_API_KEY="你的通义千问完整密钥"
# 连通测试
npx code-gate@1.3.2 test
模型切换通用规则
      切换模型后，所有扫描命令无需修改，直接复用；
质控最优方案：DeepSeek 扫描一轮 + 通义千问扫描一轮，两份结果交叉对比过滤幻觉；
       新用户免费额度足够日常开发、上线审计，无需充值付费。
open-code-review：全场景扫描（无 Git / 单文件 / 文件夹，代码 + UT 同步检测）
核心优势
    不受 Git 仓库限制，新项目、单个组件、全源码目录均可扫描，自动识别业务代码 + 单元测试文件。
场景 1：扫描单个文件（业务组件 / UT 测试用例）
# 前端Vue组件审计
npx @alibaba-group/open-code-review@1.6.1 scan --path ./Be-mkp-agentbackend/src/components/Search.vue --format json --audience agent > ./audit-report/单文件审计.json
# 单独扫描Java单元测试
npx @alibaba-group/open-code-review@1.6.1 scan --path ./src/test/java/OrderTest.java --format json --audience agent > ./audit-report/UT单测审计.json
场景 2：批量扫描多个文件（业务 + UT 一起检测）
npx @alibaba-group/open-code-review@1.6.1 scan --path ./src/OrderService.java ./src/test/java/OrderTest.java --format json --audience agent > ./audit-report/多文件业务UT合并.json
场景 3：全目录一次性扫描（全部业务 + 全部 UT 用例）
npx @alibaba-group/open-code-review@1.6.1 scan --path ./src --format json --audience agent > ./audit-report/全量代码UT扫描.json
参数释义
--path：扫描路径，支持单文件、多空格分隔文件、整个文件夹
--format json 输出结构化纯净数据，用于 AI 生成正式报告
--audience agent 屏蔽控制台冗余扫描日志，输出干净结果
code-gate：Git 变更专用扫描
核心限制
    无scan全量扫描命令，仅支持 git add 暂存的变更代码 / 变更 UT，适合提测、上线前门禁校验。
# 输出JSON，用于双工具交叉对比
npx code-gate@1.3.2 review --format json > ./audit-report/git变更审计.json
# 直接输出可读Markdown
npx code-gate@1.3.2 review --format md > ./audit-report/git变更审计.md
# 指定历史Commit扫描
npx code-gate@1.3.2 review 提交哈希值 --format json > ./audit-report/指定commit审计.json
JSON 一键生成交付报告
    扫描得到 JSON 文件后，全选复制全部内容，粘贴下方提示词发给任意 AI，自动生成区分业务代码、UT 测试的标准交付文档。
通用 AI 提示词（直接复制）
请根据下方审计JSON生成标准可交付Markdown报告，审计分为两大模块：
1、业务代码：区分高危阻断缺陷、普通代码优化，标注文件、行号、问题、修复方案；
2、UT单元测试：识别用例缺失、无边界校验、缺少断言、分支覆盖不全、Mock不规范等短板；
要求：
1、过滤AI幻觉、无中生有的无效问题；
2、末尾给出明确上线结论：高危是否清零、单元测试是否满足发布标准；
3、排版清晰，表格展示，适合发给测试/领导归档。
以下审计JSON数据：
【粘贴完整JSON文本】
使用步骤
执行扫描，拿到audit-report内.json文件
复制文件全部内容
粘贴提示词发送 AI
复制 AI 返回 Markdown，即为正式审核报告
,
选择留言身份
