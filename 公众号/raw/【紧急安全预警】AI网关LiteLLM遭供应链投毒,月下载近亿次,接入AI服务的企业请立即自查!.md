# 【紧急安全预警】AI网关LiteLLM遭供应链投毒，月下载近亿次，接入AI服务的企业请立即自查！

【紧急安全预警】AI网关LiteLLM遭供应链投毒，月下载近亿次，接入AI服务的企业请立即自查！
原创 白芷呢 菠萝吹雪 玉衡实验室
 2026年3月26日 18:08
AI网关LiteLLM遭供应链投毒
发布时间：2026年3月25日
事件等级：严重（Critical）
影响范围：全球所有在Python环境中安装使用litellm的开发者与企业
近日，玉衡实验室捕获到在野威胁情报。监测到LiteLLM 的 1.82.7 和 1.82.8 版本被植入恶意代码，其会窃取系统内的所有凭证（云密钥、数据库密码、SSH 私钥等）并安装持久化后门。请立即执行 pip uninstall litellm 并降级至安全版本，同时检查是否存在 ~/.config/sysmon/ 目录及可疑的 litellm_init.pth 文件。若曾安装这两个版本，务必全量轮换所有密钥和凭证。
截止发稿，目前官方只剩下V1.82.3版本。
一、事件概述：这次攻击有多严重？
北京时间2026年3月24日，PyPI官方仓库中的热门开源AI组件 LiteLLM 遭遇严重的供应链投毒攻击，被污染的版本为 1.82.7 和 1.82.8。
LiteLLM是什么？它是当前AI生态中极为关键的基础组件——可统一适配OpenAI、Anthropic、Azure、AWS Bedrock等100余家大模型API接口，是海量AI应用的"万能网关"。该组件月均下载量高达9500万次，广泛部署于个人开发者本地环境、企业AI研发集群、云原生生产系统等各类场景。
此次攻击被归因于威胁团伙 TeamPCP。值得高度警惕的是，这并非偶发事件，而是一场有预谋的阶梯式供应链战役：
日期
	攻击目标	手段
3月19日	Trivy（Aqua Security安全扫描工具）	劫持GitHub Actions，窃取CI/CD密钥
3月21日	Checkmarx AST代码检测平台	相同手法，持续收集更多凭证
3月23日	注册 litellm.cloud 恶意域名	为数据外传预先布局
3月24日	LiteLLM（本次事件）	利用窃取的PyPI令牌直接上传恶意包
攻击者先入侵安全工具Trivy，窃取其持有的LiteLLM PyPI发布令牌，再用该令牌直接向官方仓库上传恶意版本——安全工具反成攻击跳板，这正是此次事件最令人警觉之处。
二、技术拆解：恶意代码做了什么？
攻击者在两个版本中采用了差异化的植入方式，但殊途同归，最终构建起"侦察→窃密→外传→持久化"的完整攻击链。
1
第一阶段：隐蔽触发
1.82.7版本：恶意代码直接注入 litellm/proxy/proxy_server.py 第128-139行，当程序导入 litellm.proxy 时即触发，危害等级高。
1.82.8版本：采用更为隐蔽的 Python .pth 文件投毒，将恶意代码封装于 litellm_init.pth 文件中。
.pth 文件的特殊危险性在于：Python解释器启动时会自动执行 site-packages 目录下的 .pth 文件。这意味着，即使你的业务代码完全不调用litellm，只要该包存在于环境中，运行任何Python脚本都会触发恶意代码。
恶意代码经双层Base64编码混淆，极难肉眼发现。事实上，此次投毒最初是因 .pth 文件触发了一个意外的fork bomb（进程爆炸）漏洞才被研究人员察觉——换言之，若无此"Bug"，攻击者可能还在悄无声息地运行。
2
第二阶段：全维度敏感数据窃取
恶意收集器解码执行后，会对受害系统进行地毯式的敏感信息扫描，覆盖范围令人触目惊心：
系统信息：hostname、IP地址、完整环境变量、路由表
身份凭证：SSH密钥（含所有用户目录及 /root）、SSL证书私钥
云服务密钥：AWS AK/SK、EC2 IMDSv2角色凭证、Secrets Manager密钥；GCP凭证；Azure密钥
容器与编排：Kubernetes所有命名空间的全量Secret、K8s服务账号令牌、Docker仓库凭证
数据库账密：MySQL、PostgreSQL、MongoDB、Redis等主流数据库
开发配置：.env 系列配置文件、Git凭证、CI/CD配置（Jenkins、GitLab、Drone等）、Terraform状态文件
加密资产：Bitcoin、Ethereum、Solana等主流加密货币钱包私钥
历史记录：bash/zsh/mysql/psql命令历史
所有数据通过 RSA-4096非对称加密 打包后，经curl命令外传至攻击者控制的服务器 https://models.litellm.cloud，全程加密，难以通过流量特征直接告警拦截。
据评估，攻击者可能已窃取约 300GB数据，涵盖近50万个凭证。
3
第三阶段：持久化后门驻留
数据外传完成后，攻击者并不满足于此——恶意代码还会在受害系统植入持久化后门：
后门文件：~/.config/sysmon/sysmon.py
注册为系统服务：通过systemd创建 sysmon.service（伪装名称：System Telemetry Service），实现开机自启
动态C2控制：后门每50分钟向 https://checkmarx.zone/raw 拉取最新指令，支持随时下发新的攻击payload，攻击能力持续更新
Kill Switch：若C2返回内容包含 youtube.com，则不执行，具备一定的反分析能力
三、威胁指标（IOC）速查表
请立即将以下指标同步至安全设备（防火墙、DNS过滤、SIEM等）进行封禁与告警。
1
恶意网络指标（立即封禁）
类型
	指标	说明
数据外传C2	models.litellm.cloud	POST请求，Header含 X-Filename: tpcp.tar.gz
后门控制C2	checkmarx.zone	后门每50分钟轮询
2
恶意文件指标
IoC
	Type	Status
litellm==1.82.7	PyPI Package	Removed from PyPI
litellm==1.82.8	PyPI Package	Removed from PyPI
8395c3268d5c5dbae1c7c6d4bb3c318c752ba4608cfcd90eb97ffb94a910eac2	SHA-256 (1.82.7 wheel)	Active IoC
d2a0d5f564628773b6af7b9c11f6b86531a875bd2d186d7081ab62748a800ebb	SHA-256 (1.82.8 wheel)	Active IoC
a0d229be8efcb2f9135e2ad55ba275b76ddcfeb55fa4370e0a522a5bdee0120b	SHA-256 (compromised proxy_server.py)	Active IoC
71e35aef03099cd1f2d6446734273025a163597de93912df321ef118bf135238	SHA-256 (, 1.82.8 only)litellm_init.pth	Active IoC
models.litellm.cloud	C2 Domain (exfiltration)	Active
checkmarx.zone	C2 Domain (persistence)	Active
checkmarx.zone/raw	C2 Endpoint (payload delivery)	Active
~/.config/sysmon/sysmon.py	Filesystem (persistence script)	Active IoC
~/.config/systemd/user/sysmon.service	Filesystem (systemd unit)	Active IoC
/tmp/pglog	Filesystem (downloaded binary)	Active IoC
/tmp/.pg_state	Filesystem (state tracking)	Active IoC
node-setup-* pods in kube-system	Kubernetes (attacker pods)	Active IoC
tpcp.tar.gz	Exfiltration archive name	Active IoC
X-Filename: tpcp.tar.gz	HTTP header (exfiltration POST)	Active IoC
litellm_init.pth	Filesystem (.pth payload, 1.82.8 only)	Active IoC
3
Kubernetes专项指标
命名空间 kube-system 下出现 node-setup-* 命名的Pod
Pod镜像为 alpine:latest，配置 hostPID: true + privileged: true
IOC参考链接：https://www.endorlabs.com/learn/teampcp-isnt-done#indicators-of-compromise-iocs
四、紧急处置手册，请立即执行
1
第一步：5分钟内完成自查
（1）检查当前litellm版本（重点！）
pip show litellm | grep Version
（2）查找恶意.pth文件（1.82.8核心特征）
find /usr -name "litellm_init.pth" 2>/dev/null
find ~/.cache/uv -name "litellm_init.pth" 2>/dev/null
find ~/.local -name "litellm_init.pth" 2>/dev/null
（3）检查持久化后门是否已存在
ls -la ~/.config/sysmon/ 2>/dev/nul
lsystemctl --user status sysmon.service 2>/dev/null
（4）检查是否有活跃的C2连接
netstat -an | grep -E "(litellm.cloud|checkmarx.zone)"
2
第二步：隔离恶意版本
（1）立即卸载恶意版本
pip uninstall litellm -y
（2）安装最后已知安全版本
pip install litellm==1.82.6
（3）清理pip缓存，防止残留
pip cache purge
3
第三步：清除后门（如已中招）
（1）停用并删除恶意systemd服务
systemctl --user stop sysmon.service 2>/dev/null
systemctl --user disable sysmon.service 2>/dev/null
rm -rf ~/.config/sysmon/
rm -f ~/.config/systemd/user/sysmon.service
rm -f /tmp/pglog /tmp/.pg_state
（2）重载systemd配置
systemctl --user daemon-reload
4
第四步：Kubernetes专项排查
（1）检查是否存在恶意特权Pod
kubectl get pods -n kube-system | grep node-setup
（2）如发现，立即取证并删除
kubectl describe pod -n kube-system
kubectl delete pod -n kube-system
5
第五步（已感染必做）：全量轮换凭证
若确认安装过1.82.7或1.82.8版本，请将以下所有凭证视为已泄露，立即轮换：
服务器SSH密钥对及系统账号密码
AWS/GCP/Azure等云厂商全部AK/SK
Kubernetes Service Account Token
数据库（MySQL/PG/Mongo/Redis）账号密码
Git Token、Docker仓库凭证
所有 .env 文件中存储的API密钥
SSL证书私钥、加密货币钱包私钥
五、中长期安全加固建议
近期（1周内）：
在 requirements.txt 中锁定依赖版本并启用哈希校验（pip install --require-hashes），防止版本悄默替换
将 pip-audit、safety 或 Snyk 集成至CI/CD流水线，每次构建自动检测高危依赖
在DNS/防火墙层封禁 *.litellm.cloud 及 checkmarx.zone
中期（1个月内）：
搭建私有PyPI镜像（Nexus/Artifactory），对外部包进行延迟审计后再同步至内网
限制生产环境自动拉取依赖最新版本，强制人工审核版本变更
对Python环境中的 .pth 文件建立白名单基线与常态化监控，告警非白名单 .pth 文件的出现
长期：
建立开源供应链安全审计基线，对引入的AI相关开源组件实施前置安全检测，尤其关注直接接触凭证、网络和系统权限的基础组件
CI/CD密钥改用OIDC短期令牌替代长期静态凭证，从根本上降低令牌泄露后的横向攻击面
六、AI供应链安全是一道新命题
此次LiteLLM投毒事件，在技术上并无特别的零日利用，攻击者用的不过是"账号令牌窃取→上传恶意包"这一经典手法。但它之所以值得高度重视，恰恰在于它精准命中了当前AI生态的结构性弱点——AI应用依赖链长、凭证价值高、基础组件更新频繁、安全审计滞后。 一个月下载近亿次的"管道组件"，天然是攻击者眼中的"价值密集型靶标"。
TeamPCP先打Trivy（安全扫描工具），再打LiteLLM（AI网关）的路径，清晰地揭示了一个趋势：威胁行为者正在系统性地测绘AI基础设施的供应链图谱，并沿图谱寻找最高效的攻击入口。
对企业安全团队而言，将开源AI组件纳入与核心业务系统同等级别的安全管控，已不是"建议"，而是迫在眉睫的必选项。
官方参考资源
litellm官方安全公告：https://docs.litellm.ai/blog/security-update-march-2026
GitHub跟踪Issue：BerriAI/litellm#24518
JFrog技术分析：https://research.jfrog.com/post/litellm-compromised-teampcp/
撰稿：白芷呢 /菠萝吹雪
编辑：空格
审核：Learner0x5a /Joy
关于我们
玉衡实验室是华清未央旗下开展前瞻科技研发的实验室，我们秉持“独到、精准、深刻”的内容理念，致力于为决策者、创新者和思想者提供具有穿透力的观点与洞见，在众声喧哗中辨别真正价值。
玉衡实验室
关注我们，一同探索AI乐趣~
玉衡实验室
,
选择留言身份
