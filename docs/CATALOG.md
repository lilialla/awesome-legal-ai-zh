# 完整项目索引

> 424 个 GitHub 仓库；GitHub 元数据刷新于 2026-12-18T09:23:27Z。完整索引保留同质、轻量、观察和退役项目，不等于推荐清单。

状态：`当前推荐`、`关键备选`、`已索引`、`观察`、`退役`。License 只陈述仓库识别结果及人工提示，不构成授权意见。

## 法律核心

<a id="enterprise-dd"></a>

### 企业核查与尽调

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 当前推荐 | 企查查企业核查（当前推荐） | [duhu2000/qcc-agent-cli](https://github.com/duhu2000/qcc-agent-cli) | MCP | 8 | 2026-10-22 | MIT | 测试通过 | 💎企查查智能体数据平台 CLI：工具自省、配置诊断、企业/文档查询命令；本地实测 98 个 Jest 测试通过，需 QCC 授权（MIT）；注意：仓库的“官方产品”表述未独立核验，本索引不对该身份背书 |
| 已索引 | - | [tyc-tech/mcp-skills](https://github.com/tyc-tech/mcp-skills) | 套件 | 22 | 2026-12-16 | 未识别 | 仓库审阅 | 天眼查 MCP Skills；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [duhu2000/vibe-lawyering-qcc](https://github.com/duhu2000/vibe-lawyering-qcc) | 套件 | 9 | 2026-07-29 | MIT | 仓库审阅 | 企查查 MCP 增强版·法律人 AI 工具箱 |
| 已索引 | - | [Ace-Kelly/qcc-mcp-batch](https://github.com/Ace-Kelly/qcc-mcp-batch) | MCP | 5 | 2026-04-27 | MIT | 仓库审阅 | 企查查 MCP 批量抓取（工商/风险/知产 67 字段）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款 |
| 关键备选 | 企查查企业核查（关键备选） | [zhanglunet/qcc](https://github.com/zhanglunet/qcc) | 套件 | 2 | 2026-06-10 | Apache-2.0 | 仓库审阅 | 💎企查查 Agent MCP 一站式接入：Python/TypeScript 客户端 + 8 个 workflow skill + 146 tool inventory；需自备 QCC API Key |
| 已索引 | - | [malnlda/yd-enterprise-info](https://github.com/malnlda/yd-enterprise-info) | Skill | 1 | 2026-05-20 | 未识别 | 仓库审阅 | 元典开放平台企业信息查询（22 子命令）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 退役 | - | [wgpsec/ENScan_GO](https://github.com/wgpsec/ENScan_GO) | MCP | 0 | 未知 | 未识别 | 仓库审阅 | 💎一键聚合企业工商/控股/对外投资/公众号，支持 MCP；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；仓库当前不可访问 |

<a id="corporate-ma"></a>

### 公司、投融资与并购

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 已索引 | - | [hoangkiann-debug/PE_VC_transaction_docs_review](https://github.com/hoangkiann-debug/PE_VC_transaction_docs_review) | Skill | 21 | 2026-12-01 | Apache-2.0 | 测试通过 | PE/VC 私募交易文件审查 Skill：覆盖人民币境内结构、红筹/VIE 美元结构、跨文件冲突、红线跟踪、市场条款参考和审查完成门禁。；注意：市场条款比例和 benchmark 数据为历史参考，不是法律强制标准，本轮未独立复算样本库；真实交易文件通常含高敏商业信息，使用前需确认保密边界、平台上传策略和人工律师复核 |
| 已索引 | - | [Kianchales/ibd-skills](https://github.com/Kianchales/ibd-skills) | 套件 | 3 | 2026-12-12 | MIT | 测试通过 | A 股投行九包技能集：覆盖申报文件写作、质量与财务复核、法律惯例对照、Word/PDF 批注交付和方法论沉淀。；注意：法律复核只做市场惯例对照，不给法律定性；正式申报仍须由保荐机构、律师和会计师核定。；B 档惯例依赖使用者自备方法论库；缺库时降为 A 档明文核对并应如实标明无例可取。 |
| 已索引 | - | [sublatesublate-design/opc-legal-cn](https://github.com/sublatesublate-design/opc-legal-cn) | Skill | 3 | 2026-07-24 | MIT | 测试通过 | 中国大陆 OPC/互联网创业法律指引与 Agent Skill：覆盖主体选择、设立、税务、产品上线、合同、用工、融资和退出，含 procedures、data、references 和校验脚本（MIT）。；注意：与既有一人公司法律顾问类 Skill 主题重叠，定位为创业法/OPC 细分补充 |
| 已索引 | - | [zzqzzqzzq99/legal-dd-file-organizer](https://github.com/zzqzzqzzq99/legal-dd-file-organizer) | Skill | 0 | 2026-09-03 | MIT | 测试通过 | 法律尽调资料预整理 Skill：把 Excel 资料清单编译为目录树，对受限文本摘录做语义分类，仅复制高置信文件，并保留待人工分类、断点续跑和台账。；注意：当前仓库规模小、提交历史短；测试证明样例链路可跑，不代表已覆盖复杂资料室、重名文件和所有恢复场景；恢复路径对同尺寸既存输出的判断较弱，重要项目应复核哈希、目标文件完整性和台账一致性 |
| 当前推荐 | 政府采购投标与争议救济（当前推荐） | [cuplgjln-afk/government-procurement-skills](https://github.com/cuplgjln-afk/government-procurement-skills) | 套件 | 1 | 2026-08-20 | MIT | Smoke 通过 | 律师政府采购全生命周期六 Skill：找标、评分拆解、标书、模拟评审、专项检查、质疑投诉，附报价模拟、评审聚合和工作日期限脚本。；注意：六个 Skill 的全部法条、地方限额和平台规则尚未逐项独立核验，正式使用前必须核对现行国家和项目属地规则；期限脚本只内置 2025、2026 年节假日，未收录年份会拒绝计算 |
| 关键备选 | 中国法律尽职调查（关键备选） | [Zhlawyer/ma-due-diligence-cn](https://github.com/Zhlawyer/ma-due-diligence-cn) | Skill | 0 | 2026-08-29 | Apache-2.0 | Smoke 通过 | 中国并购法律尽调 Skill：覆盖环境验收、材料摄入、事实证据台账、外部核验路由、法律风险分析和正式交付门禁。；注意：当前仓库提交历史较短且无 CI；自动化门禁用于约束流程，不能替代律师对法律、行业和项目事实的实质复核；完整 OCR 路径依赖 MinerU 3.0.9；缺失时会停在 action-required，不应把受阻运行表述为正式交付通过 |
| 已索引 | - | [anthropics/financial-services](https://github.com/anthropics/financial-services) | 套件 | 41949 | 2026-11-30 | Apache-2.0 | 仓库审阅 | ⭐官方金融插件，PE 含 dd-checklist / dd-meeting-prep |
| 已索引 | - | [papermark/papermark](https://github.com/papermark/papermark) | 套件 | 9540 | 2026-08-28 | NOASSERTION | 仓库审阅 | 💎开源数据室（DocSend 替代，水印/密码/逐页分析）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [AI4Finance-Foundation/FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | Skill | 8607 | 2026-12-15 | Apache-2.0 | 仓库审阅 | 金融/财报分析多 agent 平台 |
| 已索引 | - | [dgunning/edgartools](https://github.com/dgunning/edgartools) | Skill | 2979 | 2026-12-17 | MIT | 仓库审阅 | SEC 申报分析（10-K/8-K/XBRL/Form 3-4-5） |
| 已索引 | - | [LLMQuant/awesome-trading-agents](https://github.com/LLMQuant/awesome-trading-agents) | MCP | 1092 | 2026-11-28 | CC0-1.0 | 仓库审阅 | LLM 金融 agent/MCP 清单；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款 |
| 退役 | - | [captableinc/captable](https://github.com/captableinc/captable) | 应用 | 827 | 2025-06-04 | AGPL-3.0 | 仓库审阅 | 股权表 + 数据室（Carta/Pulley 替代）；注意：仓库已归档，仅作历史索引；截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [stefanoamorelli/sec-edgar-mcp](https://github.com/stefanoamorelli/sec-edgar-mcp) | MCP | 397 | 2026-11-01 | AGPL-3.0 | 仓库审阅 | SEC EDGAR 的 MCP server |
| 已索引 | - | [SEC-API-io/sec-api-python](https://github.com/SEC-API-io/sec-api-python) | 工具 | 327 | 2026-04-13 | MIT | 仓库审阅 | SEC 数据 SDK（2000万+ 申报、招股书） |
| 已索引 | - | [LLMQuant/skills](https://github.com/LLMQuant/skills) | 套件 | 254 | 2026-05-30 | MIT | 仓库审阅 | 华尔街金融投资 Skills 库（财报/估值/监管） |
| 已索引 | - | [Open-Cap-Table-Coalition/Open-Cap-Format-OCF](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF) | 工具 | 198 | 2026-12-17 | NOASSERTION | 仓库审阅 | 开源股权结构数据标准；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [he-yufeng/ContractGuard](https://github.com/he-yufeng/ContractGuard) | 工具 | 156 | 2026-12-17 | MIT | 仓库审阅 | 中文合同 red flag + 公平度评分（A+~F）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款 |
| 关键备选 | 中国法律尽职调查（关键备选） | [zoharbabin/due-diligence-agents](https://github.com/zoharbabin/due-diligence-agents) | MCP | 149 | 2026-12-18 | Apache-2.0 | 仓库审阅 | 💎M&amp;A 尽调 13 agent（读数据室、交叉引证、定位页码）；注意：发现自动上传或遥测描述，处理客户材料前需复核数据流 |
| 已索引 | - | [Ro5s/Startup-Starter-Pack](https://github.com/Ro5s/Startup-Starter-Pack) | 资源 | 119 | 2020-09-30 | 未识别 | 仓库审阅 | ❄️融资范本集（YC SAFE/term sheet/期权，范本不过时）；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [Azure-Samples/ally-legal-assistant](https://github.com/Azure-Samples/ally-legal-assistant) | 工具 | 83 | 2025-04-29 | 未识别 | 仓库审阅 | 合同分析/自动批注 Word 插件；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [sboghossian/master-claude-for-legal](https://github.com/sboghossian/master-claude-for-legal) | Skill | 83 | 2026-05-18 | NOASSERTION | 仓库审阅 | M&amp;A 尽调 tabular-review + 多方版本 diff；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [skala-io/skala-legal-skills](https://github.com/skala-io/skala-legal-skills) | 套件 | 54 | 2026-02-10 | Apache-2.0 | 仓库审阅 | 💎Skala（skala.io）创业法 11 skill：SAFE/SAFT/term sheet 审查·Reg S 离岸发行·startup 尽调·辖区选择（Delaware/Cayman/BVI/新加坡） |
| 当前推荐 | 中国法律尽职调查（当前推荐） | [malnlda/legal-due-diligence](https://github.com/malnlda/legal-due-diligence) | Skill | 6 | 2026-11-02 | 未识别 | 仓库审阅 | 💎中国法律尽职调查 skill（莫成哲）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [chaunsin/go-qcc-sdk](https://github.com/chaunsin/go-qcc-sdk) | 套件 | 1 | 2026-08-25 | MIT | 仓库审阅 | 企查查 SDK（失信/被执行核查） |
| 已索引 | - | [arcstanx-dot/tenderguard-cn](https://github.com/arcstanx-dot/tenderguard-cn) | 工具 | 0 | 2026-12-17 | MIT | 仓库审阅 | 对照招标、答疑和多标段投标文件，检查编号、金额、工期及人员是否一致；注意：不含扫描件 OCR，机械比对无法验证资质。外围 Agent 可能外发片段 |
| 已索引 | - | [Hellyai/investment-legal-dd-skill](https://github.com/Hellyai/investment-legal-dd-skill) | 套件 | 0 | 2026-09-07 | 未识别 | 仓库审阅 | 投资机构分阶段法律尽调 Skill：区分 BP/立项早筛、资料回传后的补充尽调和完整报告，并提供 AI、半导体、先进制造、核聚变及出海行业包。；注意：仓库未提供明确开源许可证；阅读和链接不等于取得复制、修改、再分发或商用授权；当前无自动化测试、CI 或 Release；工程完整度不否定方法价值，但运行与交付表现尚未独立验证 |
| 当前推荐 | 股权转让与公司交易（当前推荐） | [lilialla/equity-transfer-review-skill](https://github.com/lilialla/equity-transfer-review-skill) | Skill | 0 | 2026-06-24 | MIT | 仓库审阅 | 股权转让审核 Skill：交易画像、权属核验、转让限制、监管路径、红旗风险、条款修改建议和交割条件 |
| 已索引 | - | [moonqianqiu/ZhiBiao](https://github.com/moonqianqiu/ZhiBiao) | 应用 | 0 | 2026-12-18 | MIT | 仓库审阅 | 从招标文件定位评分与否决条款，逐章生成投标初稿、Word 文件和自查表；注意：扫描件须另做 OCR，使用外部模型时材料可能出站。检出仓库须支持 Git SHA-256 |

<a id="labor-family"></a>

### 劳动、家事与个人权益

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 已索引 | - | [goodseafly/how-to-make-work-pay](https://github.com/goodseafly/how-to-make-work-pay) | Skill | 1565 | 2026-11-23 | NOASSERTION | 测试通过 | 面向求职、工资、加班、年假、社保、工伤、裁员和劳动仲裁的 576 条职场决策建议、来源索引与本地 workplace-decision-guide Skill。；注意：正文采用 CC BY 4.0、代码采用 MIT；GitHub API 对混合许可识别为 NOASSERTION，复用时须分别遵守。；576 条建议不等于 576 项实体结论均经独立复核，个案适用仍须回到现行法和实际证据。 |
| 当前推荐 | 个人维权与小额纠纷（当前推荐） | [xyl0729/weiquan-agent](https://github.com/xyl0729/weiquan-agent) | 应用 | 3 | 2026-12-17 | MIT | 测试通过 | 面向消费者与小额纠纷的九场景维权应用：法条、verdict、辖区和时效由本地规则生成，模型仅做结构化事实抽取与润色，并受白名单和引用校验约束。；注意：只覆盖租房押金、预付卡、加班工资、退换货、假货、培训退费、自动续费、装修违约和小额诉讼九类场景，不是通用法律助手；生产部署依赖 DeepSeek、邮件验证码、PostgreSQL 和可选 OSS；真实材料外发与保留边界须另行确认 |
| 当前推荐 | 劳动仲裁（当前推荐） | [f12336414-ship-it/labor-arbitration-skill](https://github.com/f12336414-ship-it/labor-arbitration-skill) | Skill | 0 | 2026-07-21 | Apache-2.0 | 测试通过 | 💎劳动仲裁引用完整性内核：法条、时效、金额、证据引用核验流程；本地实测 416 个 unittest 通过（Apache-2.0） |
| 当前推荐 | 住宅租赁合同审查（当前推荐） | [oydxxx/tenant-contract-review-cn](https://github.com/oydxxx/tenant-contract-review-cn) | Skill | 0 | 2026-08-31 | MIT | 测试通过 | 中国大陆住宅租赁合同审查 Skill：覆盖预签约风险、押金/租金/违约/转租等条款核验，74 项 unittest、validators 与 forward eval 通过。；注意：README 发布状态有漂移；GitHub 已有 v0.1.0 release，仍需以仓库实际 release 为准；输出不是律师意见；官方法规和地方规范现行性未在本轮逐条独立复核 |
| 退役 | - | [yuluo554/labor-compliance-calculator](https://github.com/yuluo554/labor-compliance-calculator) | 工具 | 0 | 未知 | 未识别 | 测试通过 | 本地确定性计算经济补偿、赔偿金、加班费、未休年休假和未签劳动合同二倍工资，并按地区与年度参数保留来源和状态。；注意：当前已核参数仅覆盖北京、上海的 2025/2026 四组坐标，其他地区和年度不得外推。；工程测试验证计算实现与门禁，不证明输入事实、适用口径或正式金额结论正确。 |
| 已索引 | - | [jerry046918/labor_rights_skills](https://github.com/jerry046918/labor_rights_skills) | Skill | 8 | 2026-12-01 | NOASSERTION | Smoke 通过 | 💎劳动权益法律顾问 Skill：大陆劳动争议结构化调查、证据采集、法条/类案检索与法律意见书生成，含录音本地 FunASR 处理（Anti-996 条件许可）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [996icu/996.ICU](https://github.com/996icu/996.ICU) | 资源 | 277213 | 2025-08-22 | NOASSERTION | 仓库审阅 | 劳动维权标志项目（加班违法论证/法条引用）；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [RanKKI/LawRefBook](https://github.com/RanKKI/LawRefBook) | 应用 | 2482 | 2026-11-13 | NOASSERTION | 仓库审阅 | 法律快查 App（含婚姻/继承编）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [hellodigua/code996](https://github.com/hellodigua/code996) | 套件 | 2165 | 2026-09-12 | MIT | 仓库审阅 | 💎量化加班证据（commit 时间反推工时）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款 |
| 已索引 | - | [LawRefBook/Laws](https://github.com/LawRefBook/Laws) | 数据/评测 | 1905 | 2026-12-17 | 未识别 | 仓库审阅 | 💎法律法规 MD 数据库（民法典婚姻/继承编），计算器底座；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [DerpZhenjun/LabourLawyer](https://github.com/DerpZhenjun/LabourLawyer) | 应用 | 126 | 2026-12-12 | MIT | 仓库审阅 | 按地区生成劳动仲裁申请书、证据清单并提示当地办理材料；注意：各地指南与可生成文书的覆盖范围不同，提交前核对当地要求 |
| 已索引 | - | [wangchangwei/arb-skill](https://github.com/wangchangwei/arb-skill) | Skill | 32 | 2026-06-22 | NOASSERTION | 仓库审阅 | 💎劳动仲裁 skill（劳动争议实务）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [workingclass-ai/workingclass](https://github.com/workingclass-ai/workingclass) | Skill | 11 | 2026-10-19 | NOASSERTION | 仓库审阅 | 💎劳动者 AI 助手：话术解码、PIP/裁员/加班/薪资谈判、OPSEC 提醒与 9 个法域劳动法地图（Apache-2.0）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [windstudio/arbibuddy](https://github.com/windstudio/arbibuddy) | Skill | 5 | 2026-12-05 | MIT | 仓库审阅 | 按劳动者主张组织事实与证据，辅助测算金额并生成仲裁文书；注意：安装分支与源码版本须对应，地方标准和工资基数须另核 |
| 关键备选 | 劳动仲裁（关键备选） | [worker-aid-ai/worker-aid-agent](https://github.com/worker-aid-ai/worker-aid-agent) | 套件 | 3 | 2026-07-11 | NOASSERTION | 仓库审阅 | 💎劳动者权益自助 Agent/Skill：本地 Web + CLI，欠薪/未签合同/违法解除/加班费材料整理与仲裁申请草稿；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 关键备选 | 录用条件与 Offer 比较（关键备选） | [hwu59741-dot/offer-review-cn](https://github.com/hwu59741-dot/offer-review-cn) | Skill | 1 | 2026-09-14 | MIT | 仓库审阅 | 录用通知、劳动合同与附件审阅：检查录用前提、隐藏条件和退出成本，分开比较固定薪酬、浮动奖金、补贴与股权，形成 HR 追问清单。；注意：指令型 Skill，不是独立法律数据库；依赖宿主文件读取、OCR 与联网法源核验，云端宿主可能处理材料。；公开案例和模拟示例属于方法走查，不是盲测或自动化准确率证明；无当前 checks / Release。 |
| 已索引 | - | [Tiger1136/laoyouju-ai](https://github.com/Tiger1136/laoyouju-ai) | 应用 | 1 | 2026-12-13 | MIT | 仓库审阅 | 检索劳动争议案例及规范，按证据等级整理问答依据；注意：公开代码仅含基础资料，官网扩展功能另计。内容许可单列，联网提问先去除个人信息 |
| 已索引 | - | [kennywu411-dev/laborcheck](https://github.com/kennywu411-dev/laborcheck) | 工具 | 0 | 2026-12-08 | MIT | 仓库审阅 | 用规则核对录用条件、劳动合同和薪酬计算，附模型评测题集；注意：地方参数按地区和年度维护，复算前核对适用城市及期间 |
| 已索引 | - | [liuhange789/dsh-employment-ledger](https://github.com/liuhange789/dsh-employment-ledger) | 工具 | 0 | 2026-12-07 | MIT | 仓库审阅 | 按员工汇总合同、考勤、工资和社保记录，导出带原始页码或行号的证据包；注意：导出件含员工个人信息，须控制访问并抽查同名归并和缺页 |

<a id="contracts"></a>

### 合同审查与红线

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 当前推荐 | 通用合同审查（当前推荐）<br>Word 红线与审查交付（关键备选） | [cat-xierluo/contract-copilot.skill](https://github.com/cat-xierluo/contract-copilot.skill) | Skill | 57 | 2026-06-13 | NOASSERTION | 测试通过 | 合同起草审查（三层分析+四步，杨卫薪律师）；注意：已被 cat-xierluo/legal-skills 套件收录，独立仓适合单独安装；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [pulinnsann/lawAgent](https://github.com/pulinnsann/lawAgent) | 应用 | 3 | 2026-12-07 | Apache-2.0 | 测试通过 | 本地优先的企业合同审查、起草、改稿和报告桌面工作台，支持中英泰合同、来源快照、Word 修订与自带模型端点。；注意：启用模型、检索、MCP 或 SFTP 时会把选定数据发送至用户配置端点，处理客户材料前须确认授权和服务条款。；系统凭据使用操作系统保护且无明文回退，但这不替代终端安全、备份和离职交接管理。 |
| 已索引 | - | [827827sy-design/contract-legal-review](https://github.com/827827sy-design/contract-legal-review) | Skill | 0 | 2026-10-13 | MIT | 测试通过 | 本地解析 TXT/MD/DOCX，执行三法索引检索、证据定位、字段与谈判方案完善、安全编辑，并将确认修改写回新 Word。；注意：内置法源仅覆盖《民法典》《劳动合同法》《公司法》固定快照，原始抓取页和索引重建来源链未完整随仓。；机械核验只能证明条号和原文位置存在，不能证明法律适用、风险结论或建议条款正确。 |
| 已索引 | - | [ChineseCodingboy/contract-review](https://github.com/ChineseCodingboy/contract-review) | 应用 | 0 | 2026-11-16 | MIT | 测试通过 | 单 HTML 合同审查应用：本地解析 DOCX/PDF/TXT、比较两个版本、调用用户选择的 AI，并把确认结果以 Word 修订和批注写回。；注意：启用 AI 后合同正文会发送至用户选择的模型服务；API Key 与审查历史存于浏览器 localStorage，处理客户材料前须确认供应商、终端和清理策略。；221 条内置规则及法条摘录缺少逐条官方来源和现行性台账，不能替代律师核验实体法律结论。 |
| 已索引 | - | [nwwfewx/contract-review](https://github.com/nwwfewx/contract-review) | Skill | 5 | 2026-04-15 | MIT | Smoke 通过 | 💎中文合同审查 Skill：通用/资管/托管协议审查路线，含风险表、证据门禁、DOCX Track Changes/Comments 辅助脚本 |
| 已索引 | - | [FangkeJiang/B2B-AI-FDE-Contract-counsel](https://github.com/FangkeJiang/B2B-AI-FDE-Contract-counsel) | Skill | 0 | 2026-08-26 | MIT | Smoke 通过 | AI/SaaS B2B 合同顾问 Skill：以法律、监管合规、财税和商务四视角审查或起草中英双语合同，覆盖计费事件、对账、模型训练权、验收、责任限制和第三方渠道依赖。；注意：当前仅 1 个提交，无 CI、自动化测试或 Release；本轮 Smoke 只验证标准库 DOCX 读取脚本可运行，不证明完整审查流程或法律内容正确；中国大陆及跨境法域、数据出境和财税提示属于方向性说明，未逐项以现行官方来源独立核验，正式使用前需由相应法域律师复核 |
| 已索引 | - | [CSlawyer1985/contract-review-pro](https://github.com/CSlawyer1985/contract-review-pro) | Skill | 340 | 2026-08-14 | 未识别 | 仓库审阅 | 律师做的合同审查；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [CSlawyer1985/china-lawyer-analyst](https://github.com/CSlawyer1985/china-lawyer-analyst) | Skill | 224 | 2026-02-02 | 未识别 | 仓库审阅 | 合同审查与红线相关开源项目；旧版 README 未单独展示，待能力页说明。；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [zh-xx/legal-assistant-skills](https://github.com/zh-xx/legal-assistant-skills) | 套件 | 182 | 2026-04-18 | Apache-2.0 | 仓库审阅 | 合同 + 广告合规 + 请求权可视化 |
| 已索引 | - | [xiaodingfeng/contract-review](https://github.com/xiaodingfeng/contract-review) | 应用 | 175 | 2026-08-05 | MIT | 仓库审阅 | 合同审查（Vue 全栈） |
| 当前推荐 | Word 红线与审查交付（当前推荐） | [evolsb/legal-redline-tools](https://github.com/evolsb/legal-redline-tools) | Skill | 67 | 2026-07-23 | MIT | 仓库审阅 | 💎合同红线交付：生成 tracked-changes Word + 红线 PDF |
| 已索引 | - | [Daknniel-0881/qulv-china-legal-counsel-skill](https://github.com/Daknniel-0881/qulv-china-legal-counsel-skill) | Skill | 10 | 2026-05-10 | MIT | 仓库审阅 | 💎内置 2189 条法规知识库的法律顾问 |
| 当前推荐 | 标准合同自动填写（当前推荐） | [ttttccxxui/DataInfra-Agentic-Contract-Filler-Skill](https://github.com/ttttccxxui/DataInfra-Agentic-Contract-Filler-Skill) | Skill | 7 | 2026-02-25 | 未识别 | 仓库审阅 | 国家数据局合同自动填写（Tracy）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [5tnb6xgsm5-ops/contract-guardian](https://github.com/5tnb6xgsm5-ops/contract-guardian) | Skill | 3 | 2026-09-06 | NOASSERTION | 仓库审阅 | 中国合同审查 Skill：内置合同审查规则库、红线清单、分类型 playbook、quality gate、示例输入、Verifier 核验报告和审查意见书；需留意“坑自动入库”的客户材料隐私边界，企查查/北大法宝 MCP 仅作授权增强。；注意：CC BY-SA 4.0 允许商用但要求署名原作者并以相同协议共享衍生作品；无自动化测试；本轮仅完成仓库审阅，不能标为测试通过 |
| 已索引 | - | [kennywu411-dev/contract-review-agent](https://github.com/kennywu411-dev/contract-review-agent) | 应用 | 3 | 2026-12-08 | MIT | 仓库审阅 | 将采购条款与法源、示范文本逐项对照，用公式估算潜在损失；注意：全文可能发给模型且本机保留运行记录，限获授权环境。误报和金额假设须人工复核 |
| 关键备选 | 合同审查 Starter / 可 fork 基座（关键备选） | [Xigua9xi/ai-legal-review-skillkit](https://github.com/Xigua9xi/ai-legal-review-skillkit) | Skill | 2 | 2026-06-02 | MIT | 仓库审阅 | 中文合同审查 workflow 模板基座：SKILL.md + 公开规则/profiles/schema/fixtures/tests，适合私有 fork 二次开发 |
| 已索引 | - | [ARTHUR-BBU/Agent-T](https://github.com/ARTHUR-BBU/Agent-T) | 应用 | 1 | 2026-12-01 | 未识别 | 仓库审阅 | 采购、租赁与 NDA 签前审查：确定性规则与 AI 观察分离，保留条款原文、证据位置、追问与候选修改建议，支持 Word 报告。；注意：无根 LICENSE / 正式 Release；仅收录公开项目线索，复制、修改、再分发与商用权限需另行确认。；无模型 Key 时运行规则层；启用 AI 后合同文本与问题外传至所选供应商，默认记录 TTL 为 24 小时。认证凭据可同时留空而关闭认证，公网部署须另行配置访问保护。 |
| 已索引 | - | [malnlda/contract-review](https://github.com/malnlda/contract-review) | Skill | 1 | 2026-07-01 | 未识别 | 仓库审阅 | 💎专业合同审核 Claude Skill：7 步工作流、5 类门禁、终稿三件套、Track Changes + Comments；README 写 MIT 但 GitHub 未识别 license，需复核；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [brucecbi/nda-review-skill](https://github.com/brucecbi/nda-review-skill) | Skill | 0 | 2025-12-30 | Apache-2.0 | 仓库审阅 | NDA 保密协议审查；注意：Fork：上游为 jamietso/nda-review-skill |
| 已索引 | - | [lj105183000/ContractGuard](https://github.com/lj105183000/ContractGuard) | 应用 | 0 | 2026-12-17 | NOASSERTION | 仓库审阅 | 提取中文采购合同条款，逐项展示风险依据并允许人工决定是否采纳；注意：仓库许可文件标注 MIT。历史评测中模型建议误报较多，勿自动改约。合同快照保存在本机，使用云模型前须审查发送范围；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 关键备选 | 合同审查 Starter / 可 fork 基座（关键备选） | [The-Data-Galaxy/contract-review-skill](https://github.com/The-Data-Galaxy/contract-review-skill) | Skill | 0 | 2026-06-11 | MIT | 仓库审阅 | 中文合同审查 Skill Starter：含路由、scope check、deal-breaker 推理、QA、3 类 playbook、虚构 NDA 样本和 28/28 样例评估。；注意：无可执行测试框架和代码路径；本轮只核验仓库结构、虚构样本和自带样例评估；属于 Starter，复杂合同审查仍应优先选择经 DOCX 回归测试的成熟项目 |
| 已索引 | - | [ThomasLiu/contract-review-zh](https://github.com/ThomasLiu/contract-review-zh) | Skill | 0 | 2026-06-28 | Apache-2.0 | 仓库审阅 | 💎委托律师合同审查：面向委托代理/法律服务/风险代理合同，红黄蓝风险清单 + 可复用修改条款（Apache-2.0） |

<a id="law-firm-operations"></a>

### 律所与案件运营

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 关键备选 | 中小律所案件与执业管理（关键备选） | [Lawyer-ray/FachuanHybridSystem](https://github.com/Lawyer-ray/FachuanHybridSystem) | MCP | 372 | 2026-12-18 | NOASSERTION | 仓库审阅 | ⭐💎一线律师自研「法穿 AI Copilot」：法院短信自动解析归档 + 一次生成全套委托材料 + OA/一张网立案 + 本地知识库，Django 6 + React 19 + MCP（127 模型/483 API/35 模块；Elastic 2.0：自用可商用，禁转售为托管服务）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；发现自动上传或遥测描述，处理客户材料前需复核数据流 |
| 已索引 | - | [AnttiHero/lavern](https://github.com/AnttiHero/lavern) | MCP | 333 | 2026-09-05 | Apache-2.0 | 仓库审阅 | 💎法律多智能体系统：67 个 specialist/orchestrator agents + 21 个 MCP tools，证据引用、辩论协议、三层校验与 human gate（Apache-2.0） |
| 已索引 | - | [stella/stella](https://github.com/stella/stella) | 套件 | 299 | 2026-12-18 | Apache-2.0 | 仓库审阅 | 💎开源法律 workspace + data stack：案件/文档/Word 编辑、Tabular Review、Legal Atlas、企业登记客户端、匿名化与 stella MCP server（Apache-2.0）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；发现自动上传或遥测描述，处理客户材料前需复核数据流 |
| 当前推荐 | 中小律所案件与执业管理（当前推荐） | [lawflow-boop/LawLink](https://github.com/lawflow-boop/LawLink) | 工具 | 116 | 2026-12-14 | MIT | 仓库审阅 | 💎开源自部署中小律所案件与执业管理系统：收案登记、冲突检索、正式案件、持续跟进、财务记录、结案归档、数据导出 |
| 已索引 | - | [jlawyerorg/j-lawyer-org](https://github.com/jlawyerorg/j-lawyer-org) | 套件 | 97 | 2026-12-17 | AGPL-3.0 | 仓库审阅 | 德国开源律所管理系统（案件/文档/归档）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款 |
| 已索引 | - | [leo123-tto/case-board](https://github.com/leo123-tto/case-board) | MCP | 63 | 2026-12-07 | NOASSERTION | 仓库审阅 | 💎律师个人案件可视化看板（macOS 桌面端，Tauri+React；已正式公开源码 v0.3.9，可丢给 AI 自行编译 Windows 版；PolyForm 非商业免费）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；发现自动上传或遥测描述，处理客户材料前需复核数据流 |
| 已索引 | - | [createrivabu/Iuris-Soft](https://github.com/createrivabu/Iuris-Soft) | 套件 | 27 | 2025-12-03 | 未识别 | 仓库审阅 | 案件全生命周期 + 开庭管理 + 文档库；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 关键备选 | 律师服务投标与采购响应（关键备选） | [kwf18423059038-pixel/sigma-legal-bid-workflow](https://github.com/kwf18423059038-pixel/sigma-legal-bid-workflow) | Skill | 17 | 2026-09-14 | Apache-2.0 | 仓库审阅 | 律师投标与采购响应：采购文件拆解、资格和业绩证据配置、服务方案、响应文件组装、Word 批注、签章密封清单及私有经验库。；注意：Apache-2.0，v1.1.1；当前 GitHub checks FAILURE，requirements-dev.txt 未列出 Pillow，不能描述为开箱即用。；2026-09-24 本机 153 项测试中 152 passed / 1 failed；清洁导入测试的 pdf-redaction 入口未找到提供 pymupdf 的解释器。 |
| 当前推荐 | 个人律师案件、期限与卷宗工作台（当前推荐） | [zj-ai-lab/anqi](https://github.com/zj-ai-lab/anqi) | 应用 | 12 | 2026-12-15 | AGPL-3.0 | 仓库审阅 | 面向独立执业律师的自托管案件工作台，覆盖案件台账、确定性期限、待办日历、律师费与合作分成、文件桥，以及只生成候选并由人工确认写入的 LLM/LegalRAG。；注意：内置期限规则仅覆盖中国民事诉讼常见程序和有限辖区，作者核准不等于独立法律核验，正式依赖前仍须对照现行法和法院通知；macOS 包尚未 Apple Developer 签名公证；Android 客户端必须连接用户自建服务器 |
| 已索引 | - | [liu-zongjin/apex-legal-os](https://github.com/liu-zongjin/apex-legal-os) | 应用 | 4 | 2026-12-18 | AGPL-3.0 | 仓库审阅 | 按案件管理文书、期限和办理记录，可接入办公及法院系统；注意：开启外部集成后案情可能出站，法院操作应逐项核准 |
| 已索引 | - | [ttttccxxui/awesome-law-firm-design-md](https://github.com/ttttccxxui/awesome-law-firm-design-md) | 资源 | 4 | 2026-04-20 | NOASSERTION | 仓库审阅 | 律所 DESIGN.md 合集（律所设计规范）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [pansong-law/hengzhang-open](https://github.com/pansong-law/hengzhang-open) | 应用 | 3 | 2026-12-01 | NOASSERTION | 仓库审阅 | 本机跟踪案件、律师费、开票到账和顾问续签，可导入导出台账；注意：MIT 附 Commons Clause，限制转售及主要依托本软件收费。启用模型提取时合同文本可能外发；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [imchongliu/law-firm-worklog](https://github.com/imchongliu/law-firm-worklog) | Skill | 2 | 2026-05-28 | MIT | 仓库审阅 | 💎律所工时月报生成（任务→Excel/CSV，刘冲律师） |
| 已索引 | - | [AzureTsui/GiGi](https://github.com/AzureTsui/GiGi) | 应用 | 1 | 2026-07-19 | MIT | 仓库审阅 | 💎法务雪鸮：面向律师的本地优先开庭提醒桌面助手，传票 PDF/OCR 解析、开庭强提醒、卷宗看板，Tauri/Rust/React + SQLite |
| 已索引 | - | [brucecbi/directory-index](https://github.com/brucecbi/directory-index) | Skill | 1 | 2026-04-28 | MIT | 仓库审阅 | 本地目录索引器（案卷目录→Markdown） |
| 已索引 | - | [137330246/legal-tender-radar](https://github.com/137330246/legal-tender-radar) | Skill | 0 | 2026-11-20 | MIT | 仓库审阅 | 按省筛选法律服务招标公告，记录翻页失败与检索遗漏；注意：各省覆盖不齐。初审有一项 macOS 启动测试失败，重要项目须回查采购平台 |
| 已索引 | - | [imchongliu/lpm-skills-zh](https://github.com/imchongliu/lpm-skills-zh) | 套件 | 0 | 2026-03-25 | Apache-2.0 | 仓库审阅 | LPM 法律项目管理 14 skill 中文版 |
| 已索引 | - | [yuhudie598-dev/workbuddy-calendar](https://github.com/yuhudie598-dev/workbuddy-calendar) | Skill | 0 | 2026-06-15 | 未识别 | 仓库审阅 | 龚家勇律师·WorkBuddy 侧边栏日历：开庭/会议/截止日期等日程增删改查，支持从对话同步事件（无 license）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |

<a id="data-compliance"></a>

### 数据合规与脱敏

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 关键备选 | 本地法律材料脱敏（关键备选） | [ttttccxxui/DataInfra-RedactionEverything](https://github.com/ttttccxxui/DataInfra-RedactionEverything) | 应用 | 1140 | 2026-12-17 | NOASSERTION | 测试通过 | Tracy 的多格式本地脱敏工作台：语义 NER、OCR、视觉定位、人工复核、批处理和导出。；注意：默认本地/内网处理，但完整模型链对 GPU、WSL 和部署能力要求较高；仓库 CI 连续失败；实测时 requirements-ci.txt 缺少代码实际导入的 scipy，补充后 548 项测试通过 |
| 当前推荐 | 匿名化判断（当前推荐） | [The-Data-Galaxy/edpb-anonymisation-guidelines-skill](https://github.com/The-Data-Galaxy/edpb-anonymisation-guidelines-skill) | Skill | 0 | 2026-07-20 | MIT | 测试通过 | EDPB Guidelines 02/2026 匿名化判断中文 Codex Skill：围绕记录孤立、关联和推断三项标准组织事实采集、结论分级和 benchmark 自检。；注意：依据为 EDPB Guidelines 02/2026 Version 1.0 公开征求意见稿，尚非最终指南；中文内容不是官方译文，也不构成最终匿名化认证或技术匿名化测试 |
| 当前推荐 | DPA 数据处理协议审查（当前推荐） | [The-Data-Galaxy/dpa-review-skill](https://github.com/The-Data-Galaxy/dpa-review-skill) | Skill | 6 | 2026-06-22 | Apache-2.0 | Smoke 通过 | DPA / 数据处理协议审查 Skill：覆盖 PIPL、GDPR、美国州隐私、controller/customer 与 processor/provider 路径，带 7-task benchmark 和发布包校验。；注意：benchmark 为仓库自带证据，本轮核验文件和发布包校验，未重新跑模型评测；不是完整隐私合规套件，不替代实时法规监控、供应商情报或最终法律意见 |
| 关键备选 | AI 内容透明度与标识合规（关键备选） | [Phoeny-Xu/ai-transparency-compliance-skill](https://github.com/Phoeny-Xu/ai-transparency-compliance-skill) | Skill | 2 | 2026-11-04 | NOASSERTION | Smoke 通过 | 中国大陆、欧盟、加州 AI 内容透明度与标识合规：产品事实问卷、法定角色映射、义务清单、跨法域研究和官方来源复核。；注意：未附统一开源许可证；仅收录公开方法线索，复制、修改、再分发及商用权限需另行确认。；规则库有 90 天复核与高波动监控点；内置文本不等于已核实现行法，实际使用仍须逐项检查适用时点。 |
| 观察 | - | [qwertyzhu/legal-redactor](https://github.com/qwertyzhu/legal-redactor) | Skill | 2 | 2026-12-01 | Apache-2.0 | Smoke 通过 | 中国法律文书本地双模式脱敏：AI 外传前激进去标识，法院或对方交付前保留主体与案号；支持 DOCX/PDF/文本、扫描件、整方遮挡和残留报告。；注意：当前主线本机 61 项测试为 57 passed / 3 failed / 1 skipped，最新 CI 与 v0.10.8 Release workflow 均失败；失败集中在 README 契约与公开树虚构测试数据的安全扫描，不标全量测试通过。；六个虚构 MD/DOCX/PDF 双模式样例与残留扫描通过，但残留报告不能证明自然语言实体全部清除；扫描 PDF、公章和签名须逐页人工复核。 |
| 已索引 | - | [data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio) | 工具 | 12387 | 2026-12-18 | MIT | 仓库审阅 | ⭐🔒PII 检测/脱敏/匿名化框架，行业标准 |
| 已索引 | - | [allenymt/PrivacySentry](https://github.com/allenymt/PrivacySentry) | 工具 | 2292 | 2025-12-30 | MIT | 仓库审阅 | Android 隐私合规整改检测 |
| 已索引 | - | [TongchengOpenSource/AppScan](https://github.com/TongchengOpenSource/AppScan) | 工具 | 1140 | 2025-03-16 | Apache-2.0 | 仓库审阅 | 企业级 App 隐私合规检测；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 退役 | - | [ethyca/fides](https://github.com/ethyca/fides) | MCP | 484 | 2026-08-06 | Apache-2.0 | 仓库审阅 | GDPR/CCPA/LGPD 数据主体请求(DSAR)编排；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；仓库已归档，仅作历史索引 |
| 当前推荐 | 本地法律材料脱敏（当前推荐） | [moyupeng0422/legal-doc-redactor](https://github.com/moyupeng0422/legal-doc-redactor) | Skill | 143 | 2026-03-29 | MIT | 仓库审阅 | 💎🔒彭雨诗律师·离线法律文档脱敏/还原：docx 批量一致替换、白黑名单、自定义类型、保留外部审阅痕迹 |
| 已索引 | - | [OpenPipe/pii-redaction](https://github.com/OpenPipe/pii-redaction) | 工具 | 118 | 2025-03-25 | MIT | 仓库审阅 | 数据合规与脱敏相关开源项目；旧版 README 未单独展示，待能力页说明。；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [philterd/phileas](https://github.com/philterd/phileas) | 工具 | 117 | 2026-12-16 | Apache-2.0 | 仓库审阅 | PII/PHI 去标识（HIPAA/GDPR/CCPA） |
| 已索引 | - | [youdianzhineng-ailaw/privacy-policy-self-service-generator-mvp](https://github.com/youdianzhineng-ailaw/privacy-policy-self-service-generator-mvp) | Skill | 18 | 2026-06-02 | NOASSERTION | 仓库审阅 | 💎隐私协议 MVP 生成器（面向 OPC/founder，事实采集→合规校验→生成复查；于泽辉律师·有点智能事务所，已预告 v2/v3）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 关键备选 | APP 个人信息保护审查（关键备选） | [Youchu-lawhub/app-compliance-review](https://github.com/Youchu-lawhub/app-compliance-review) | Skill | 7 | 2026-12-03 | NOASSERTION | 仓库审阅 | 💎游初·APP 个人信息保护合规检查：APK 静态分析、隐私政策、权限、SDK、敏感个人信息与数据出境检查（CC BY-NC-ND）；注意：scripts/material_validator.py 当前存在括号不匹配的 SyntaxError，修复前不建议作为可运行首选；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [BeiAnBang/anxiaobei](https://github.com/BeiAnBang/anxiaobei) | Skill | 2 | 2026-12-13 | NOASSERTION | 仓库审阅 | 区分算法备案、生成式 AI 备案与登记，整理材料并检查缺件；注意：代码 Apache-2.0，规则、文档、模板和示例 CC BY-SA 4.0。提交前按属地要求核对；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [yuluo554/clauseproof](https://github.com/yuluo554/clauseproof) | 工具 | 1 | 2026-12-02 | NOASSERTION | 仓库审阅 | 用可回溯的规则检查合规条件，支持医疗广告等专项筛查；注意：仓库许可文件标注 MIT。各模块入口和发行版本不同，须核对启用的规则与法源日期；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [aliceyzy101369-maker/legal-redact](https://github.com/aliceyzy101369-maker/legal-redact) | 工具 | 0 | 2026-12-02 | MIT | 仓库审阅 | 本地处理 Word、PDF、图片和文本，按映射表还原敏感信息；注意：映射表含明文，须与脱敏件分开保存。扫描页需复查漏识别 |
| 已索引 | - | [cyontheway/word-replacer](https://github.com/cyontheway/word-replacer) | 模型 | 0 | 2026-03-08 | MIT | 仓库审阅 | Word 号码/字段批量脱敏替换 |
| 已索引 | - | [guoy0701/aml-list-screen](https://github.com/guoy0701/aml-list-screen) | 工具 | 0 | 2026-12-11 | MIT | 仓库审阅 | 下载并比较联合国名单，在本机比对客户资料和交易记录，导出复核表；注意：其他适用名单须另行补齐，姓名相似时应核对身份信息 |
| 已索引 | - | [guoy0701/gold-aml-ledger](https://github.com/guoy0701/gold-aml-ledger) | 工具 | 0 | 2026-12-10 | MIT | 仓库审阅 | 离线汇总黄金回收现金交易，检查报送日期、留存期限和名单线索；注意：工作日历要按年度更新，规则命中须结合原始交易记录复核 |
| 关键备选 | DPA 数据处理协议审查（关键备选） | [LianXU-321/china-outbound-service-dpa-bilingual](https://github.com/LianXU-321/china-outbound-service-dpa-bilingual) | Skill | 0 | 2026-06-06 | Apache-2.0 | 仓库审阅 | 💎艾塔法律AI实验室·徐莲（LianXU）·出海数据处理协议：中英双语 DPA，覆盖 GDPR/UK/CCPA/PIPL 四套规则（包内 LICENSE 与 metadata 许可口径需复核） |
| 已索引 | - | [shaw07x/ad-compliance-review-skill](https://github.com/shaw07x/ad-compliance-review-skill) | Skill | 0 | 2026-07-29 | MIT | 仓库审阅 | 中国广告合规审查 Skill：面向广告文案、落地页、直播/短视频脚本、海报和公众号内容，输出禁限项、资质证明缺口、风险分级和替代表述。；注意：纯 Markdown 指令型 Skill，无自动化测试或 CI；正式结论需复核现行广告监管规则和地方执法口径；医疗、药品、金融、教育、未成年人等特殊品类需要用户补充资质、审批和证明材料 |
| 已索引 | - | [Terry0918/DataPass](https://github.com/Terry0918/DataPass) | 应用 | 0 | 2026-12-13 | MIT | 仓库审阅 | 离线整理 GDPR 影响评估、角色划分、跨境传输和隐私政策工作稿；注意：先确认实际数据流与适用法域，模板不能替代业务访谈 |
| 已索引 | - | [whatcccup/cece_legal_skills](https://github.com/whatcccup/cece_legal_skills) | 应用 | 0 | 2026-10-30 | MIT | 仓库审阅 | 离线识别合同敏感字段，替换后可按映射表恢复原文；注意：明文映射表含原始信息，应分开保管。识别结果须逐项检查 |
| 已索引 | - | [WJY0319/ai-privacy-auditor](https://github.com/WJY0319/ai-privacy-auditor) | 工具 | 0 | 2026-12-18 | Apache-2.0 | 仓库审阅 | 把隐私政策原文与浏览器跨站请求、Cookie 元数据对照，可离线复查差异；注意：真实访问会执行网页脚本，保存的正文为明文。一次访问不能说明全部后台处理 |
| 已索引 | - | [yuhudie598-dev/online-store-webpage-and-other-e-commerce-information-ai-proofreading-plus](https://github.com/yuhudie598-dev/online-store-webpage-and-other-e-commerce-information-ai-proofreading-plus) | Skill | 0 | 2026-06-16 | 未识别 | 仓库审阅 | 龚家勇律师·电商信息 AI 校对 Plus：营业执照/商标/产品资料与网店/网页逐项差异比对，辅助法务/合规核查（无 license）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |

<a id="legal-documents"></a>

### 法律文书与 OCR

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 当前推荐 | Word 法律文书排版（当前推荐） | [lilialla/legal-document-format-skill](https://github.com/lilialla/legal-document-format-skill) | Skill | 21 | 2026-05-29 | MIT | 测试通过 | DOCX 模板执行、内容锁定、渲染校验与格式门禁 Skill。；注意：Python 3.14 下按文档执行 editable install 会因多个顶层目录导致包发现失败；单独安装测试依赖后 67 项 pytest 通过 |
| 已索引 | - | [CSlawyer1985/agent-data-gateway](https://github.com/CSlawyer1985/agent-data-gateway) | 工具 | 3 | 2026-10-17 | MIT | 测试通过 | 面向合同、证据、判决书和混合材料的本地优先摄取编排层，提供完整性入账、质量分级、来源锚点和可追溯输出。；注意：核心零硬依赖，但 OCR、VLM 与音视频 worker 各有额外安装、许可证和计算资源成本。；来源锚点和完整性账本不证明材料真实、内容正确或法律上可采。 |
| 已索引 | - | [kevanwee/legal-extraction-skill](https://github.com/kevanwee/legal-extraction-skill) | Skill | 2 | 2026-10-20 | MIT | 测试通过 | 把合同、判决和函件的字段值绑定到源文件哈希、精确字符区间与原文摘录，并对缺失、歧义和来源变化显式失败。；注意：当前只处理用户另行生成的 UTF-8 文本层，PDF、DOCX 与 OCR 转换及版面核对须另行完成。；精确字符区间只能证明字段来自给定文本，不能证明源文件真实、完整或所选条款法律上正确。 |
| 关键备选 | 通用合同审查（关键备选）<br>诉讼、仲裁与执行期限（关键备选） | [qwertyzhu/openlawkit](https://github.com/qwertyzhu/openlawkit) | 套件 | 2 | 2026-08-29 | Apache-2.0 | 测试通过 | 本地优先的中国法律实务双 Skill：在不改变合同正文的前提下写入 Word 原生批注，并仅依据已核实触发事实和窄规则包计算劳动仲裁、民事执行期限。；注意：v0.1 只支持普通正文段落批注锚点，表格、页眉页脚、文本框、域、修订容器和重叠锚点会主动拒绝；期限规则仅覆盖公开规则包列明的劳动仲裁和民事执行事件，其他程序不得类推 |
| 当前推荐 | 法律文书结构化 / OCR 取证台（当前推荐） | [can4hou6joeng4/Trawl](https://github.com/can4hou6joeng4/Trawl) | 应用 | 1 | 2026-10-09 | MIT | Smoke 通过 | 法律文书结构化/OCR 桌面取证台：Wails + Go + Vue，将 Word/PDF/图片抽取为表格、JSON、XLSX；前端和 gateway-worker 测试通过。；注意：扫描 PDF/图片会上传至 OCR gateway/upstream，并发送机器 ID/可选 license；不可描述为本地私有 OCR；本机无 Go，后端 Go 测试未跑；仅前端、gateway-worker 和仓库文件完成实质核验 |
| 已索引 | - | [AI-WorkDeck/aiworkdeck](https://github.com/AI-WorkDeck/aiworkdeck) | 应用 | 199 | 2026-12-18 | AGPL-3.0 | 仓库审阅 | 按事项管理案卷、Word 原生修订、证据位置和版本协作；注意：同步、遥测及第三方插件的数据范围须逐项核对，云端模型可能接触客户文件 |
| 已索引 | - | [CSlawyer1985/excellent-judgment-doc-skill](https://github.com/CSlawyer1985/excellent-judgment-doc-skill) | Skill | 44 | 2026-02-08 | 未识别 | 仓库审阅 | 裁判文书生成 / 质量评判；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [CSlawyer1985/mineru-converter-skill](https://github.com/CSlawyer1985/mineru-converter-skill) | Skill | 40 | 2026-02-02 | 未识别 | 仓库审阅 | 合同审查与红线相关开源项目；旧版 README 未单独展示，待能力页说明。；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 当前推荐 | 诉讼文书与法律意见书起草（当前推荐） | [fayayy888/legal-document-assistant](https://github.com/fayayy888/legal-document-assistant) | 套件 | 39 | 2026-06-24 | 未识别 | 仓库审阅 | 💎中国法律文书撰写 Skill 套件：答辩状、合同审查、法律意见书、代理前案件分析、案例检索、常法服务等（无 license）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [katejianglaw/refine-legal-chinese](https://github.com/katejianglaw/refine-legal-chinese) | Skill | 30 | 2026-08-17 | NOASSERTION | 仓库审阅 | 💎「法言法语」法律中文改写/审校：保留事实、立场与法律效果，术语辨析 + 质量清单；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [christyxk-ship-it/chinese-lawyer-case-ocr-skill](https://github.com/christyxk-ship-it/chinese-lawyer-case-ocr-skill) | Skill | 8 | 2026-12-10 | MIT | 仓库审阅 | macOS 中文案卷本地 OCR：扫描 PDF 转可搜索 PDF、逐页 Markdown 和质检报告；按需对疑难页使用 PaddleOCR，保护原件。；注意：2026-09-24 本机 16 项测试中 15 项通过、1 项真实 OCR 基线失败：提取文本夹杂空字符导致关键词匹配失败；原因未完全定位，不标全量通过、不升首页。；完整路线限 macOS Apple Silicon；Intel Mac 仅基础 OCR 路线，首次安装及下载模型需要联网。 |
| 已索引 | - | [MarvinLann/contract-cleaner](https://github.com/MarvinLann/contract-cleaner) | Skill | 4 | 2026-04-26 | Apache-2.0 | 仓库审阅 | 中文合同文本清洗/格式化（术语·语法纠正） |
| 已索引 | - | [RHGoodway/legal-proofread](https://github.com/RHGoodway/legal-proofread) | Skill | 2 | 2026-12-03 | MIT | 仓库审阅 | 检查英文法律文书全文并定位问题，可在 Windows Word 中生成批注和修订；注意：正文会发往 Claude，使用前须确认授权和费用 |
| 已索引 | - | [liujunchao-nju/cn-legal-citation](https://github.com/liujunchao-nju/cn-legal-citation) | 工具 | 1 | 2026-12-09 | MIT | 仓库审阅 | 按可配置的体例生成、检查和转换中文法学脚注；注意：格式检查不验证文献真实性及引文页码 |
| 已索引 | - | [liujunchao-nju/legal-writing-samples](https://github.com/liujunchao-nju/legal-writing-samples) | 工具 | 1 | 2026-12-09 | MIT | 仓库审阅 | 按文种和诉讼立场装配文书大纲，检查要素和条号引用；注意：示例依据公开案例或脱敏材料改写，使用前须替换案情并回查条文 |
| 已索引 | - | [qwertyzhu/legal-writing-deai](https://github.com/qwertyzhu/legal-writing-deai) | Skill | 1 | 2026-12-13 | Apache-2.0 | 仓库审阅 | 按文种核对敏感要素，在 Word 中保留原生修订和批注；注意：网页调用外部模型会发送文本并在浏览器本地保存密钥，慎用共享设备 |
| 已索引 | - | [ly15056076670/legal-voice-studio](https://github.com/ly15056076670/legal-voice-studio) | Skill | 0 | 2026-11-24 | MIT | 仓库审阅 | 从审定稿归纳团队行文习惯，分团队导出可复用写作规则；注意：先对样稿脱敏，再检查导出内容有无残留案情 |
| 已索引 | - | [tanchangde/quarto-lawsuit-typst](https://github.com/tanchangde/quarto-lawsuit-typst) | 工具 | 0 | 2026-12-11 | MIT | 仓库审阅 | 用统一的格式扩展将中国民事诉讼文书排成 PDF；注意：依赖本机字体和渲染工具，递交前检查签章位置及分页 |

<a id="legal-research"></a>

### 法规与案例检索

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 关键备选 | 中国法规检索（关键备选） | [ZongziForu/cn-law-hub](https://github.com/ZongziForu/cn-law-hub) | Skill | 118 | 2026-10-15 | Apache-2.0 | 测试通过 | 💎中国国家法律法规数据库 Skill：检索、下载、分类与条文查询，浅克隆实测 33 个 unittest 通过（无 license） |
| 已索引 | - | [whthomas/china-laws](https://github.com/whthomas/china-laws) | 数据/评测 | 21 | 2026-12-17 | MIT | 测试通过 | 中国法律法规 Markdown 数据仓：同步国家法律法规数据库，三万余件法规带 frontmatter、唯一 ID 和官方来源 URL，适合作为本地检索数据底座。；注意：MIT 只覆盖仓库脚本和文档，不覆盖法规数据；仓库要求法规数据仅用于学习研究，不应据此宣传可商用或可再分发；本地验证发现 70 个标题漂移告警，正式引用仍应回到国家法律法规数据库或主管机关页面核对正文、效力和沿革 |
| 当前推荐 | 中国法规检索（当前推荐） | [nh59yytyd5-dev/chinalaw-cli](https://github.com/nh59yytyd5-dev/chinalaw-cli) | 套件 | 12 | 2026-10-30 | Apache-2.0 | 测试通过 | 💎中国法律法规本地检索 CLI + MCP：实测内置 49 部基础规范/7516 条条文，支持官方源按需补全、来源元数据和 7 个 Agent Skill |
| 当前推荐 | 中国案例库检索（当前推荐） | [245678000000/caselaw-mcp-server](https://github.com/245678000000/caselaw-mcp-server) | MCP | 5 | 2026-07-15 | MIT | 测试通过 | 💎中国裁判案例库 MCP + FastAPI：对接 cncases/cases，支持案例检索与结构化接口；本地实测 57 个 pytest 通过（MIT）；注意：57 项 pytest 在 mock 适配器下通过；真实案例数据源仍需用户自行配置和验证 |
| 关键备选 | 法规现行性核验（关键备选） | [yuandian-ailaw/yuandian_dsh_plugin](https://github.com/yuandian-ailaw/yuandian_dsh_plugin) | MCP | 4 | 2026-12-15 | MIT | 测试通过 | 华宇元典 DeepSeek Harness 官方插件：以 OAuth PKCE 或 API Key 接入聚合 MCP，并附法规、案例、企业和证券合规四项官方 Skill。；注意：当前公开仓库提交历史短且无正式 tag 或 Release；安装时应固定可信 commit，并核验自行构建的制品；原创代码采用 MIT，四份官方 Skill 和品牌素材仅按 LICENSES.md 所列范围授权随包分发，不应推定可独立修改或再许可 |
| 关键备选 | 法规 / 合同 RAG 应用平台（关键备选） | [abluedata/regulations_doc_platform](https://github.com/abluedata/regulations_doc_platform) | 应用 | 2 | 2026-08-16 | Apache-2.0 | 测试通过 | 合同 / 法规 RAG + Agent 平台：FastAPI 后端、Vue 前端、MinerU 适配、ES/BM25/向量/RRF 检索、文档解析、索引和问答流程。；注意：代码与样例仍偏保险/工伤问答，FastAPI 标题为“保险智答 API”，与合同/法规平台定位存在领域漂移；运行依赖 Elasticsearch、外部 LLM/Embedding 和可选 MinerU；脚本中的示例 ES 默认密码不应作为生产配置 |
| 已索引 | - | [shiroidaoqi/pkulaw-mcp](https://github.com/shiroidaoqi/pkulaw-mcp) | MCP | 1 | 2026-10-25 | MIT | 测试通过 | 通过本地 stdio 两工具桥接北大法宝聚合 MCP，固定单一上游、环境变量 Token、限时限量并隐藏敏感错误。；注意：必须具备合法北大法宝账号、Token 和额度，实际使用受平台授权与数据处理条款约束。；本轮未执行真实上游查询，离线测试和 npm 包一致性不证明账号端工具可用或结果完整。 |
| 已索引 | - | [weixiaocan/env-reg-rag](https://github.com/weixiaocan/env-reg-rag) | 应用 | 1 | 2026-10-29 | AGPL-3.0 | 测试通过 | 面向环境与排水法规、标准及技术规范的本地证据型 RAG，提供版本治理、页码与 bbox 溯源、证据准入、引用校验和受控拒答。；注意：AGPL-3.0，网络部署和修改分发须履行对应源码开放义务。；当前仓库不附原始法规 PDF，部署者须自备有权材料并自行核验现行性。 |
| 当前推荐 | 法律回答引用与计算护栏（当前推荐） | [1438388098-glitch/legal-hallu-guard](https://github.com/1438388098-glitch/legal-hallu-guard) | 工具 | 0 | 2026-10-06 | MIT | 测试通过 | 法律回答的确定性引用护栏：检查虚构法条、非逐字或拼接引文、无引文断言，并输出错误引用率。；注意：只校验引用存在、引文保真和断言覆盖，不判断引文是否在语义上支持结论，也不判断法律结论正确。；断言词表和引用格式仍为闭集；真实语料评测是确定性构造样本，不能把公布的 100% 检出率外推到真实模型回答。 |
| 已索引 | - | [amphibi-ch/acnlb](https://github.com/amphibi-ch/acnlb) | 工具 | 0 | 2026-10-14 | MIT | 测试通过 | 面向中国法任务的工作成果与评分量表基准框架，支持样例校验、确定性评分和受控模型端点评测。；注意：真实事项经用户配置的模型端点出站，敏感案卷不应提交公开 Actions 或公开结果仓。；合成样例和确定性评分只能验证协议与量表实现，不能证明模型法律结论正确。 |
| 当前推荐 | 法规现行性核验（当前推荐） | [bangchuiLee/yuandian-current-law-verifier](https://github.com/bangchuiLee/yuandian-current-law-verifier) | Skill | 0 | 2026-07-15 | MIT | 测试通过 | 💎元典现行法规核验 Skill：引用具体中国大陆法规前先查版本、正文与时效，MCP 失败时 fail closed；本地实测 7 个 unittest 通过（MIT，需 yuandian-law MCP） |
| 已索引 | - | [futuremeng/OpenLaw](https://github.com/futuremeng/OpenLaw) | 工具 | 0 | 2026-12-17 | Apache-2.0 | 测试通过 | 以本地 PDF、Markdown 和 SQLite 组织来源链、导入校验、离线重解析及版本待确认状态的法律知识底座。；注意：仓库不附真实法规数据，使用者须自备有权文件并核验效力和完整性。；法规修改、废止和版本关系默认 pending 转人工，不应把导入成功理解为现行有效。 |
| 当前推荐 | 药品法规检索与版本追踪（当前推荐） | [leerogerstheman/NMPARegHub](https://github.com/leerogerstheman/NMPARegHub) | 工具 | 0 | 2026-10-03 | MIT | 测试通过 | 药品法规本地知识库：gov.cn 与国家药典委员会采集、离线导入、SQLite FTS5 检索、ICH/CTD 分类、效力提示和版本 diff。；注意：项目创建时间短、当前无 GitHub Actions；22 项本地测试与单次实时抓取不能代表长期采集稳定性。；gov.cn 收录范围有限，NMPA/CDE/NHC 资料依赖用户自行合法下载；效力状态是保守文本推断，正式申报须回到官方最新文本。 |
| 已索引 | - | [lkyyds77/lexvault](https://github.com/lkyyds77/lexvault) | 应用 | 0 | 2026-10-27 | MIT | 测试通过 | Windows 本地优先的个人法规知识库，支持本地导入、法条切分、关键词与索引检索、原文引用及可选 DeepSeek 问答。；注意：项目不附法规数据，内容完整性、版本和效力完全取决于用户导入文件。；关闭本地模式后，问题和命中片段会发送至所选模型服务；须确认客户材料授权。 |
| 关键备选 | 本地法律知识库（关键备选）<br>法规 / 合同 RAG 应用平台（关键备选） | [Youchu-lawhub/legal-kb-builder](https://github.com/Youchu-lawhub/legal-kb-builder) | Skill | 10 | 2026-10-11 | NOASSERTION | Smoke 通过 | 游初·本地法律知识库构建工厂：材料路由、解析、混合检索、质量检查、API 与 MCP 服务。；注意：CC BY-NC-ND 4.0 并附加禁止 AI 训练、企业/政府使用等限制，使用前需阅读完整 LICENSE；34 个 Python 入口编译通过；未使用真实解析后端和法律材料进行功能测试 |
| 当前推荐 | 本地法律知识库（当前推荐） | [code-lawyer/AnyDocsMarked](https://github.com/code-lawyer/AnyDocsMarked) | 套件 | 1 | 2026-10-16 | MIT | Smoke 通过 | 法律案卷材料转 Markdown、本地 wiki/RAG 检索与闭世界问答套件，覆盖 makeitdown、rag-retriever 和 lawiki，强调逐字锚点、覆盖账本、默认本地和云 OCR/embedding 显式同意。；注意：本轮为浅克隆与语法级 smoke，未安装 anydoc 等可选依赖跑完整功能测试；项目仍处 Beta/快速迭代阶段，正式案卷入库、检索质量和法律结论必须人工复核 |
| 当前推荐 | 法规文本条款切分（当前推荐） | [GaaZeon-Hui/legal-text-splitter-mcp](https://github.com/GaaZeon-Hui/legal-text-splitter-mcp) | 应用 | 1 | 2026-06-11 | MIT | Smoke 通过 | 💎中文法规条款切分 MCP：按条/款/项等层级拆分法规文本，含 8 个 pytest 用例；本地运行，MIT |
| 关键备选 | 中国案例库检索（关键备选） | [cncases/cases](https://github.com/cncases/cases) | 工具 | 1268 | 2026-12-16 | MPL-2.0 | 仓库审阅 | 💎中国裁判文书本地离线检索 |
| 已索引 | - | [aa0101181514/tw-legal-rag](https://github.com/aa0101181514/tw-legal-rag) | Skill | 398 | 2026-12-16 | NOASSERTION | 仓库审阅 | 台湾法律 RAG；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [billvsme/law_ai](https://github.com/billvsme/law_ai) | 应用 | 238 | 2024-01-22 | 未识别 | 仓库审阅 | ❄️LangChain 法律 RAG（200+ 手册+网搜，给出处）；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [lawchat-oss/mcp-taiwan-legal-db](https://github.com/lawchat-oss/mcp-taiwan-legal-db) | MCP | 238 | 2026-10-21 | MIT | 仓库审阅 | 台湾司法院判决 + 法规 MCP |
| 已索引 | - | [Golden2002/legal-research-skill](https://github.com/Golden2002/legal-research-skill) | 套件 | 178 | 2026-08-28 | MIT | 仓库审阅 | 法律检索 skill（劳动/合同/侵权/家事/行政/刑事） |
| 已索引 | - | [agentic-ops/legal-mcp](https://github.com/agentic-ops/legal-mcp) | Skill | 43 | 2026-07-17 | AGPL-3.0 | 仓库审阅 | 法规与案例检索相关开源项目；旧版 README 未单独展示，待能力页说明。 |
| 已索引 | - | [lexifina/china-law](https://github.com/lexifina/china-law) | 数据/评测 | 41 | 2026-12-17 | NOASSERTION | 仓库审阅 | 按生效日组织法规条文与修订记录，便于比较历史版本；注意：作者说明采集已于 2026 年 11 月 21 日暂停。自有结构和工具按 CC0 提供，法规覆盖及来源另查；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [JamesANZ/us-legal-mcp](https://github.com/JamesANZ/us-legal-mcp) | MCP | 40 | 2026-12-10 | MIT | 仓库审阅 | 美国立法/判例 MCP |
| 已索引 | - | [freelawproject/courtlistener-api-client](https://github.com/freelawproject/courtlistener-api-client) | MCP | 34 | 2026-12-17 | BSD-2-Clause | 仓库审阅 | 美国 CourtListener 官方 MCP |
| 已索引 | - | [chouenchieh/china-law](https://github.com/chouenchieh/china-law) | 套件 | 13 | 2026-05-21 | 未识别 | 仓库审阅 | 💎中国法律实务 Claude 插件·45 技能· 集成北大法宝；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 关键备选 | 法规现行性核验（关键备选） | [yuandian-ailaw/yuandian-mcp-server](https://github.com/yuandian-ailaw/yuandian-mcp-server) | 工具 | 6 | 2026-05-22 | MIT | 仓库审阅 | 元典官方 MCP Server ：动态注册法规/案例/企业等开放平台 API，需自备 YUANDIAN API KEY |
| 已索引 | - | [Liu8Can/pkulaw-mcp-router](https://github.com/Liu8Can/pkulaw-mcp-router) | 工具 | 3 | 2026-04-16 | MIT | 仓库审阅 | 北大法宝 MCP 多子服务路由 |
| 已索引 | - | [malnlda/legal-research](https://github.com/malnlda/legal-research) | 套件 | 2 | 2026-04-26 | MIT | 仓库审阅 | 元典法规+案例+分析师组合研究序列 |
| 观察 | - | [a1531307144-cell/LexBench](https://github.com/a1531307144-cell/LexBench) | 应用 | 1 | 2026-12-02 | MIT | 仓库审阅 | Windows 个人法研台：导入法律文档、按条切分、BM25 检索、阅读批注与报告导出；v0.8.5 增加预置法规和可选 AI 助手。；注意：API key 以明文存入本机 SQLite；整库备份 ZIP 会包含该配置及原件，应按敏感资料保护，不能将备份直接分享。；AI 功能按用户配置向模型端点发送问题及上下文；不能沿用 README 的笼统“不上传任何服务器”表述。 |
| 当前推荐 | 律师法律晨报与动态跟踪（当前推荐） | [elephantyoung/legal-morning-brief](https://github.com/elephantyoung/legal-morning-brief) | Skill | 1 | 2026-08-15 | 未识别 | 仓库审阅 | 面向律师的官方原文优先法律晨报 Skill，区分发布、成文、裁判、公开和生效时间，提供 72 小时回溯、30 天去重、案例效力分层及 AI 与法律雷达。；注意：仓库根目录没有直接展开 Skill，需从 ZIP 安装；根 GitHub 许可证未识别，ZIP 内为 MIT LICENSE；没有可复跑的真实晨报回归样本、持久化去重数据库或自动化测试 |
| 已索引 | - | [giao-123-sun/treelaw-guides](https://github.com/giao-123-sun/treelaw-guides) | 数据/评测 | 1 | 2026-12-05 | Apache-2.0 | 仓库审阅 | 按来源页、文件状态和附件定位法律指引、案例与官方文件；注意：Apache-2.0 适用于代码和元数据，附件权利另核。引用前回看发布机关原文 |
| 已索引 | - | [malnlda/yd-law-search](https://github.com/malnlda/yd-law-search) | Skill | 1 | 2026-05-20 | 未识别 | 仓库审阅 | 元典法规检索 Copilot Skill（调元典 API）；注意：同版本 Skill 已被 malnlda/legal-research 组合工作流收录；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [hisnontright/jiandawang-jicui-consultation](https://github.com/hisnontright/jiandawang-jicui-consultation) | Skill | 0 | 2026-08-08 | MIT | 仓库审阅 | 💎检答网集萃第 1–140 批本地检索技能：检察业务/最高检答疑 Markdown 内置，强调可溯源检索与免责声明（MIT） |
| 已索引 | - | [qwertyzhu/civil-code-handbook-open](https://github.com/qwertyzhu/civil-code-handbook-open) | 应用 | 0 | 2026-12-09 | MIT | 仓库审阅 | 离线查阅民法典及配套文件，比较版本并辅助计算期间和利息；注意：优先使用单文件版或仅本机可访问的容器，直接启动服务可能监听所有网卡且允许空令牌 |
| 退役 | - | [SenryLee/rule-harness](https://github.com/SenryLee/rule-harness) | 应用 | 0 | 未知 | 未识别 | 仓库审阅 | 💎法律规则抽取/核验/Skill 生成平台：从合同、法规、裁判文书、内规中抽取可溯源审查规则，README/pyproject 写 MIT 但 GitHub 未识别 license；注意：仓库当前不可访问；GitHub 未识别许可证，复制、修改或分发前需另行核验 |

<a id="cross-border-arbitration"></a>

### 涉外与仲裁

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 已索引 | - | [kevanwee/sg-legalresearch-skill](https://github.com/kevanwee/sg-legalresearch-skill) | Skill | 2 | 2026-10-23 | MIT | 测试通过 | 面向新加坡法的判例、成文法和 Hansard 检索，提供法条版本与生效核验、引注核查、证据记录和研究交付。；注意：公开检索不能替代完整 citator、SLR 或 LawNet；LawNet 仅可在用户已有合法授权时使用。；离线测试验证工作流和证据约束，不证明每项新加坡法结论正确。 |
| 已索引 | - | [1438388098-glitch/pdf-legal-zh-translator](https://github.com/1438388098-glitch/pdf-legal-zh-translator) | Skill | 1 | 2026-10-06 | MIT | 测试通过 | 长篇英文法律与政策 PDF 中文翻译 Skill：按页提取、分块并行翻译、术语合并、引注保真，并以缺页校验阻断不完整交付。；注意：仅支持有文本层 PDF，扫描 PDF 和图片没有 OCR 路径；应先转换或人工确认文字层。；公开端到端样本仅为公有领域两页文件，不能据此外推真实长篇法律文件的术语一致性和版面质量。 |
| 退役 | - | [bellaaaaxu/canada-law](https://github.com/bellaaaaxu/canada-law) | MCP | 0 | 未知 | 未识别 | 测试通过 | 面向中国用户和涉外律师的加拿大 BC 省及联邦劳动法 Agent Skill + MCP，直接读取官方现行文本并返回条号、原文链接和 current-to 日期。；注意：只覆盖 BC 省劳动法与加拿大联邦劳动法，不含其他省份、EI 或 CPP；不替代加拿大律师意见。；法规文本依复制许可使用且不是官方版本，应以返回的官方链接和 current-to 日期复核。 |
| 当前推荐 | 进出口贸易单据审查（当前推荐） | [yamazaki82/trade-doc-review](https://github.com/yamazaki82/trade-doc-review) | Skill | 0 | 2026-09-03 | MIT | Smoke 通过 | 进出口贸易单据审查 Skill：逐字段核对合同、发票、箱单、提单和产地证，检查中英文标签、串单抄错及 GACC 在华注册号六维一致性。；注意：扫描件是否发送到外部 OCR 或模型取决于宿主环境，处理客户材料前须确认逐次授权、保留和删除规则；GACC 查询会向公开接口发送注册号及相关企业、商品、日期或国家字段；真实项目应先确认可接受的数据边界 |
| 当前推荐 | 进出口制裁筛查（当前推荐） | [opensanctions/opensanctions](https://github.com/opensanctions/opensanctions) | 套件 | 905 | 2026-12-18 | MIT | 仓库审阅 | 跨境制裁/PEP/监视名单（337 源），涉外尽调底座 |
| 已索引 | - | [moov-io/watchman](https://github.com/moov-io/watchman) | MCP | 539 | 2026-12-18 | Apache-2.0 | 仓库审阅 | OFAC/全球制裁筛查引擎（生产级） |
| 已索引 | - | [worldwidelaw/legal-sources](https://github.com/worldwidelaw/legal-sources) | 工具 | 494 | 2026-12-18 | AGPL-3.0 | 仓库审阅 | 110+ 国政府法源抓取脚本；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款 |
| 已索引 | - | [open-agreements/open-agreements](https://github.com/open-agreements/open-agreements) | 套件 | 70 | 2026-12-18 | Apache-2.0 | 仓库审阅 | 💎美国/跨境合同模板与法律实践库：NDA、SAFE/NVCA、隐私、雇佣等模板 + checklists + MCP/CLI 生成 DOCX |
| 已索引 | - | [Sociovestix/lenu](https://github.com/Sociovestix/lenu) | 工具 | 25 | 2025-09-25 | CC0-1.0 | 仓库审阅 | ISO 20275 跨 200+ 法域实体法律形式识别；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 关键备选 | 进出口制裁筛查（关键备选） | [ttttccxxui/DataInftra-CrossBoardTrustedDataPace-SanctionScreening](https://github.com/ttttccxxui/DataInftra-CrossBoardTrustedDataPace-SanctionScreening) | Skill | 19 | 2026-03-19 | MIT | 仓库审阅 | 💎律师做的跨境可信数据空间 + 进出口制裁筛查 |
| 已索引 | - | [spartypkp/open-source-legislation](https://github.com/spartypkp/open-source-legislation) | 数据/评测 | 17 | 2025-11-15 | 未识别 | 仓库审阅 | 50+ 法域立法统一成 SQL 知识图谱；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 当前推荐 | 域外法律研究（当前推荐） | [imchongliu/foreign-law-research](https://github.com/imchongliu/foreign-law-research) | Skill | 9 | 2026-05-12 | MIT | 仓库审阅 | 💎域外法律研究 skill（刘冲律师·涉外） |
| 已索引 | - | [beerbottle90/arthurlegal-mcp](https://github.com/beerbottle90/arthurlegal-mcp) | MCP | 3 | 2026-12-17 | MIT | 仓库审阅 | 通过统一接口检索法国、德国、美国等法域及欧洲人权法院的资料；注意：不同入口可用工具不同，查询会传至外部服务，须核对来源及使用条件 |
| 当前推荐 | 法律翻译与双语审阅（当前推荐） | [Emnllawlab/legal-translation-workflow](https://github.com/Emnllawlab/legal-translation-workflow) | Skill | 1 | 2026-08-16 | NOASSERTION | 仓库审阅 | 英中法律翻译与双语审阅 Skill：先识别法系、用途和法律效果，再按合同、诉讼仲裁、法规或法律意见文种加载风险锚点并完成交付前核对。；注意：CC BY-NC 4.0 禁止商用，不能直接用于律师收费生产、认证翻译或商业交付；公开仓不提供完整双语词典、历史法数据库或可复跑盲测结果 |
| 已索引 | - | [AlexDou-Y/employment-terms-probation-verification](https://github.com/AlexDou-Y/employment-terms-probation-verification) | Skill | 0 | 2026-10-29 | MIT | 仓库审阅 | 按用工地核查固定期限、续签转换、试用期与解除条件，保留来源路径；注意：查询可能发给模型服务商，需复核当地规则与生效日期 |
| 已索引 | - | [guoy0701/cpsc-efile-cn](https://github.com/guoy0701/cpsc-efile-cn) | 工具 | 0 | 2026-12-04 | MIT | 仓库审阅 | 将中国工厂产品资料转为美国 CPSC 申报 CSV，逐格检查代码、日期和字段长度；注意：转换不包含提交，须核对当期模板及产品证书原件 |
| 已索引 | - | [The-Data-Galaxy/translate-legal-contracts](https://github.com/The-Data-Galaxy/translate-legal-contracts) | Skill | 0 | 2026-11-15 | NOASSERTION | 仓库审阅 | 逐条生成中英对照 Word 文件，检查编号、表格和页码域是否保留；注意：自 v0.1.2 起代码 Apache-2.0，文档和技能等 CC BY 4.0。译文效力与交叉引用须逐项核对；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [Youchu-lawhub/commercial-arbitration-suite](https://github.com/Youchu-lawhub/commercial-arbitration-suite) | 套件 | 0 | 2026-12-12 | NOASSERTION | 仓库审阅 | 从仲裁条款、管辖异议、举证和庭审延伸至裁决后救济及跨境执行；注意：CC BY-NC 4.0 另附收费办案和组织内部使用授权，对外商业化须另获许可。逐案核对仲裁规则版本及原文；GitHub 未识别许可证，复制、修改或分发前需另行核验 |

<a id="ip-competition"></a>

### 知识产权与竞争法

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 当前推荐 | 专利交底与起草（当前推荐） | [handsomestWei/patent-disclosure-skill](https://github.com/handsomestWei/patent-disclosure-skill) | Skill | 14429 | 2026-12-18 | MIT | 测试通过 | 💎专利技术交底书（含🔒脱敏 + 国知局查新）；注意：8 项离线测试通过；未运行需访问国知局网站的 Playwright 联调链路 |
| 当前推荐 | 专利侵权、无效与 FTO（当前推荐） | [yuc16/PatentRadar](https://github.com/yuc16/PatentRadar) | Skill | 70 | 2026-08-29 | 未识别 | 测试通过 | 💎专利侵权竞品分析系统：专利 claim 拆解、竞品搜索、逐特征 claim chart、证据 URL 与 PDF 报告；README 写 MIT 但缺标准 LICENSE，需自备 LLM/Search API；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 当前推荐 | 跨境版权 / DMCA 维权辅助（当前推荐） | [dungnotnull/dmca-takedown-assistant-agent-skill](https://github.com/dungnotnull/dmca-takedown-assistant-agent-skill) | Skill | 4 | 2026-07-21 | MIT | 测试通过 | 跨境版权/DMCA 证据包与通知生成 Skill：pHash/dHash 初筛、HMAC 证据封存、法域初筛，69/69 suite 与 123/123 scenarios 通过。；注意：无 GitHub Release/CI，README、SKILL 与 config 版本口径不一致；不要承接 production-ready 宣传；通知发送、平台规则、法域判断和 DMCA/版权实体适用性需人工核验；正式证据应覆盖 DMCA_CUSTODY_SECRET |
| 已索引 | - | [7toCR/paper2patent](https://github.com/7toCR/paper2patent) | Skill | 790 | 2026-10-10 | MIT | Smoke 通过 | 把科研论文整理为中国发明专利申请草稿、说明书与附图的提示词、模板和 Agent Skill 工具包。；注意：样例生成通过不代表新颖性、创造性、权利要求范围或正式申请质量已获验证。；README/CLAUSE 的社区使用文案与 MIT 商用口径存在表达张力，复用时宜保留署名并核对许可原文。 |
| 当前推荐 | 软件著作权申请材料（当前推荐） | [Fokkyp/SoftwareCopyright-Skill](https://github.com/Fokkyp/SoftwareCopyright-Skill) | 套件 | 6795 | 2026-12-03 | AGPL-3.0 | 仓库审阅 | 💎软件著作权申请材料生成 |
| 已索引 | - | [cat-xierluo/code2patent.skill](https://github.com/cat-xierluo/code2patent.skill) | Skill | 5 | 2026-09-07 | NOASSERTION | 仓库审阅 | 代码仓库转发明专利交底材料；注意：已被 cat-xierluo/legal-skills 套件收录，独立仓适合单独安装；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 关键备选 | 专利侵权、无效与 FTO（关键备选） | [cat-xierluo/patent-analysis.skill](https://github.com/cat-xierluo/patent-analysis.skill) | Skill | 5 | 2026-04-23 | NOASSERTION | 仓库审阅 | 专利侵权评估/权利要求比对（7 场景）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 当前推荐 | 商标申请与可注册性初筛（当前推荐） | [cat-xierluo/trademark-assistant.skill](https://github.com/cat-xierluo/trademark-assistant.skill) | Skill | 5 | 2026-11-30 | NOASSERTION | 仓库审阅 | 商标申请类别规划与可注册性初筛；注意：已被 cat-xierluo/legal-skills 套件收录，独立仓适合单独安装；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [xujian519/sati](https://github.com/xujian519/sati) | 应用 | 3 | 2026-11-30 | NOASSERTION | 仓库审阅 | 对照权利要求逐项整理检索结果，辅助专利起草、侵权、无效和自由实施分析；注意：知识库与检索源须另核，未公开技术资料接入外部服务前须获授权。许可见 AGPL-3.0 及上游说明；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 当前推荐 | 经营者集中申报评估（当前推荐） | [ettajingruyang/PRC-merger-control-assessment](https://github.com/ettajingruyang/PRC-merger-control-assessment) | Skill | 0 | 2026-05-22 | NOASSERTION | 仓库审阅 | 💎 反垄断/竞争法 ：经营者集中申报评估（艾塔法律AI实验室·Etta/Jingru Yang）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [fangwenhe/china-trademark-toolkit](https://github.com/fangwenhe/china-trademark-toolkit) | 资源 | 0 | 2026-12-14 | NOASSERTION | 仓库审阅 | 为境外申请人提供中英类别表、申请材料模板及费用试算；注意：代码 MIT，文字与数据 CC BY 4.0。申请时核查当期收费和代理要求；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [panzehui-gh/short-drama-ip-guard](https://github.com/panzehui-gh/short-drama-ip-guard) | Skill | 0 | 2026-12-06 | MIT | 仓库审阅 | 从改编来源到人物肖像、声音和音乐，按发布环节核对授权范围；注意：需回看原授权文件，并逐一核对发行地规则和平台条款 |
| 已索引 | - | [SinHom/trademark-review](https://github.com/SinHom/trademark-review) | 工具 | 0 | 2026-11-11 | NOASSERTION | 仓库审阅 | 按文字、地名、类别和通用名称筛查禁用标志与显著性问题；注意：仓库许可文件标注 MIT。未接数据源时未做在先近似检索，估算值不能作为注册成功率；GitHub 未识别许可证，复制、修改或分发前需另行核验 |

<a id="tax-bankruptcy-realestate"></a>

### 税务、破产与房地产

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 关键备选 | 税务与发票技术参考（关键备选） | [openaccountants/openaccountants](https://github.com/openaccountants/openaccountants) | MCP | 567 | 2026-12-18 | AGPL-3.0 | 仓库审阅 | 💎371 个税务 skill 覆盖 134 国（中国可扩展） |
| 关键备选 | 税务与发票技术参考（关键备选） | [fapiaoapi/invoice](https://github.com/fapiaoapi/invoice) | 工具 | 76 | 2026-07-15 | 未识别 | 仓库审阅 | 数电/全电发票 SDK（金税·开票接口）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [openbankruptcyproject/bankruptcy-discharge-screener](https://github.com/openbankruptcyproject/bankruptcy-discharge-screener) | 资源 | 1 | 2026-09-11 | MIT | 仓库审阅 | 税务、破产与房地产相关开源项目；旧版 README 未单独展示，待能力页说明。 |
| 已索引 | - | [CSOAI-ORG/tax-calculator-ai-mcp](https://github.com/CSOAI-ORG/tax-calculator-ai-mcp) | MCP | 0 | 2026-12-07 | MIT | 仓库审阅 | 税额计算 MCP（英/美/欧） |
| 退役 | - | [f4de01/lawyer-workbench-v3](https://github.com/f4de01/lawyer-workbench-v3) | 套件 | 0 | 未知 | 未识别 | 仓库审阅 | 破产管理人工作台：以 12 模块、72 节点组织材料、指引、模板与办理状态，7 个 Skill 衔接案件建档、DOCX 出件及律师确认。；注意：代码与文档 LICENSE 为 MIT，GitHub 识别 NOASSERTION；随仓第三方官方模板和指引不在 MIT 覆盖范围。；2026-09-24 出件模块 75 项测试：59 passed / 1 failed / 15 skipped；失败为隔离测试进程缺 docx，跳过项涉及本机缺渲染通道，未做全套或真实破产案件验收。 |

<a id="starter-suites"></a>

### 综合套件

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 已索引 | - | [code-lawyer/Legal-Agent-Skills](https://github.com/code-lawyer/Legal-Agent-Skills) | 套件 | 8 | 2026-08-22 | MIT | 测试通过 | Legal Agent Skills 三件套：合同审查、法律研究与按案卷来源填充文书，强调来源/状态标签、防幻觉、可选法律库 MCP、真实 Word 红线和逐字取证闸门。；注意：legal-research 以可靠法律库 MCP 为硬前置；未接入时只能显式降级为带水印草稿；contract-review 可离线运行核心方法，但真实 Word 红线依赖 python-docx；正式交付仍需律师复核 |
| 已索引 | - | [384363367-dot/legal-os](https://github.com/384363367-dot/legal-os) | 套件 | 3 | 2026-12-11 | Apache-2.0 | 测试通过 | 中国法务 Legal OS：12 个可安装 Skill + 24 个模板，覆盖事项分流、合同、诉讼、证据、函件、数据核验、文件交付、质量闸门和版本治理；43 项测试通过（Apache-2.0）。；注意：仓库 LICENSE/README 标注 Apache-2.0，商用前仍应以仓库 LICENSE 原文为准 |
| 已索引 | - | [245678000000/lawdesk](https://github.com/245678000000/lawdesk) | 应用 | 1 | 2026-10-27 | MIT | 测试通过 | 本地法律 Agent 工作台，可接本机 Claude Code、Codex、ChatGPT 套餐或自有 API，并提供 macOS 与 Windows 客户端。；注意：自有 API Key 明文保存在本机 config.json；ChatGPT access/refresh token 虽限制为仅本人读写，但未使用系统钥匙串加密。；启用云模型或联网 CLI 后，消息和所选附件可能发送至相应服务，须确认客户材料授权与平台条款。 |
| 已索引 | - | [yangyc03/yangyc-legalai-skills](https://github.com/yangyc03/yangyc-legalai-skills) | 套件 | 1 | 2026-08-16 | Apache-2.0 | 测试通过 | 💎法律 AI 插件套件：本地脱敏、法律关系网络核验、法律事项归档；本地实测 22 个 unittest 通过（Apache-2.0） |
| 退役 | - | [zgbrenner/agentcounsel](https://github.com/zgbrenner/agentcounsel) | 套件 | 0 | 未知 | 未识别 | 测试通过 | 💎AI-agnostic 法律团队 skill 库：221 个 skills + matter packs / playbooks / review panels，含 CI、验证脚本与核心 unittest（MIT）；注意：仓库当前不可访问；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [NEU-ZHA/legal-ai-skills](https://github.com/NEU-ZHA/legal-ai-skills) | 套件 | 74 | 2026-11-25 | MIT | Smoke 通过 | 💎法律 AI Skills 集：北大法宝 MCP、法律事实核查、引注核验、DOCX/证据目录工作流；公开包不附第三方手册索引，严格引注全量核验需用户自备合法来源；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款 |
| 已索引 | - | [Hylouis233/mcodeforlegal](https://github.com/Hylouis233/mcodeforlegal) | 套件 | 1 | 2026-08-19 | NOASSERTION | Smoke 通过 | 中国法优先的七插件、43 Skill 套件，内置国家法律法规数据库连接、法条状态核验、引文占位与发送前 citation-audit，并覆盖合同、诉讼、公司、劳动、数据和知产工作流。；注意：43 个 Skill 的结构与路由检查不能证明全部实体法律内容正确，正式结论仍须逐项核法和律师复核；国家法律法规数据库连接使用未公开网页接口，当前可用但可能漂移；not_found 不得解释为法规不存在 |
| 退役 | - | [lawyerllsx-dotcom/Legal-Workflow-Chain](https://github.com/lawyerllsx-dotcom/Legal-Workflow-Chain) | 套件 | 0 | 未知 | 未识别 | Smoke 通过 | 中国大陆法律 AI 五层工作流与 15 个 Skill/WorkBuddy 编排包，围绕接案评估、检索、事实核查、引注、证据目录、OCR 和文书编辑组织可追溯工作流。；注意：推理层 3 个 Skill 因 CC BY-NC-ND 未随仓分发，需用户自行取得并本地接线；回归测试主要是手动 checklist，本轮未发现自动化测试目录 |
| 已索引 | - | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | 套件 | 38407 | 2026-12-17 | Apache-2.0 | 仓库审阅 | ⭐官方知识工作插件集（含 legal 工作流）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款 |
| 关键备选 | 大型法律 Skill 库（关键备选） | [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal) | 套件 | 10273 | 2026-12-16 | Apache-2.0 | 仓库审阅 | ⭐Anthropic 官方法律套件，80+ agent / 12 plugin / ~20 MCP |
| 已索引 | - | [zubair-trabzada/ai-legal-claude](https://github.com/zubair-trabzada/ai-legal-claude) | 套件 | 1918 | 2026-03-27 | 未识别 | 仓库审阅 | 14 skill + 5 agent：合同/NDA/合规/谈判/PDF；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [THUYRan/Legal-Skills-Chinese](https://github.com/THUYRan/Legal-Skills-Chinese) | 套件 | 1066 | 2026-11-15 | 未识别 | 仓库审阅 | 清华系 38 个律师手验的法律推理 skill（非商用协议）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 关键备选 | 大型法律 Skill 库（关键备选） | [CSlawyer1985/claude-for-legal-ZH](https://github.com/CSlawyer1985/claude-for-legal-ZH) | 套件 | 971 | 2026-09-28 | Apache-2.0 | 仓库审阅 | ⭐官方版的中国法适配 + 元典 MCP，覆盖 12 法域；注意：Fork：上游为 anthropics/claude-for-legal |
| 当前推荐 | 中国律师日常套件（当前推荐）<br>专利交底与起草（关键备选） | [cat-xierluo/legal-skills](https://github.com/cat-xierluo/legal-skills) | 套件 | 874 | 2026-12-18 | 未识别 | 仓库审阅 | 杨卫薪律师维护的法律人 Skill 套件：50 个 Skill，覆盖合同、诉讼、检索、知产、文书和个人工作流。；注意：定向实测中同库合同和可视化 10 项通过，听悟转写 4 项因测试与实现签名漂移而报错；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [evolsb/claude-legal-skill](https://github.com/evolsb/claude-legal-skill) | Skill | 537 | 2026-07-23 | MIT | 仓库审阅 | CUAD 风险检测合同审查，兼容 26+ 工具 |
| 已索引 | - | [ttttccxxui/legal-prompts-for-gpt](https://github.com/ttttccxxui/legal-prompts-for-gpt) | 套件 | 389 | 2023-03-15 | MIT | 仓库审阅 | 💎律师开源的法律提示词集；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 观察 | - | [zhou210712/claude-for-legal-ZH](https://github.com/zhou210712/claude-for-legal-ZH) | 套件 | 261 | 2026-05-15 | Apache-2.0 | 仓库审阅 | 另一作者的中国法 Claude 工作层（公司/商事/IP/劳动/AI治理多域插件）；注意：与 CSlawyer1985/claude-for-legal-ZH 的大量 Skill 高度相似，来源和差异化需进一步核验；与 CSlawyer1985/claude-for-legal-ZH 及 anthropics/claude-for-legal 的大量 Skill 高度相似，来源和差异化需进一步核验 |
| 已索引 | - | [pa1nrui1/legal-skills](https://github.com/pa1nrui1/legal-skills) | 套件 | 127 | 2026-07-03 | MIT | 仓库审阅 | 💎潘睿律师·中文法律工作 Skill 集合：59 个 SKILL.md，覆盖咨询/诉讼/刑辩/劳动/破产/合同/合规/检索/文书交付 |
| 观察 | - | [sunyifeisb-art/legalwork](https://github.com/sunyifeisb-art/legalwork) | 套件 | 71 | 2026-09-16 | NOASSERTION | 仓库审阅 | LegalWork 本地优先法律 AI 工作台：70+ 法律技能 + 智能 OCR + 文件脱敏 + 案件管理（bytelegal.cn）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；发现自动上传或遥测描述，处理客户材料前需复核数据流 |
| 已索引 | - | [ttttccxxui/AnythingButLaw](https://github.com/ttttccxxui/AnythingButLaw) | Skill | 47 | 2026-04-09 | MIT | 仓库审阅 | 给律师的非法律商业分析（博弈/估值/财报） |
| 已索引 | - | [abaiar/-LexAI](https://github.com/abaiar/-LexAI) | 套件 | 39 | 2026-06-09 | 未识别 | 仓库审阅 | 小理智法 AI 法律咨询平台：咨询/合同审查/起草/对比/文书解读，LangChain Agent + 得理法律数据库检索；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 观察 | - | [yuandian-ailaw/Agent-for-legal-cn](https://github.com/yuandian-ailaw/Agent-for-legal-cn) | 套件 | 18 | 2026-09-10 | NOASSERTION | 仓库审阅 | ⭐ 元典官方 ：claude-for-legal 中国法本地化套件（Apache）；注意：与 CSlawyer1985/claude-for-legal-ZH 的公司法和诉讼 Skill 存在多个 0.90 以上近重复匹配，来源与差异化待复核；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [cat-xierluo/opc-legal-counsel.skill](https://github.com/cat-xierluo/opc-legal-counsel.skill) | Skill | 16 | 2026-04-23 | NOASSERTION | 仓库审阅 | 一人公司/小微企业开源法律顾问；注意：已被 cat-xierluo/legal-skills 套件收录，独立仓保留为单独安装入口；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 关键备选 | 中国律师日常套件（关键备选） | [zj-ai-lab/shuanglv-legal-skills](https://github.com/zj-ai-lab/shuanglv-legal-skills) | 套件 | 16 | 2026-08-20 | NOASSERTION | 仓库审阅 | 由执业律师署名终审的中国律师专业工作流系统，强调指令与材料分离、事实证据来源状态、最小能力加载、重大人工决定、对抗性复核和正式交付授权边界。；注意：ShuangLaw Professional Use License 1.0 允许律师和律所正常专业使用，但不是 OSI 开源许可，并限制公开修改版分发及 SaaS/收费 Agent 集成；仓库无自动化测试、CI 或 Release；现有结构检查不能证明全部实体法律内容正确 |
| 已索引 | - | [legalskill/legalskill](https://github.com/legalskill/legalskill) | 套件 | 12 | 2026-06-24 | Apache-2.0 | 仓库审阅 | 律锥·legalskill 社区组织 |
| 已索引 | - | [Lawyeah-Tech/lawyeah](https://github.com/Lawyeah-Tech/lawyeah) | 套件 | 9 | 2026-08-31 | Apache-2.0 | 仓库审阅 | 律页公开中国大陆法律技能库：32 个领域/合同包、1998 个原子 Skill，以正负触发、来源状态、字段停止、工作节点和交付合同组织细分律师任务。；注意：本轮只完成结构全检和公司、破产、国资、税务、涉外及合同原子的分层抽样，不能表述为 1998 个原子 Skill 均已验证法律正确；当前提交无公开 CI、自动化测试或 Release，公开仓说明完整评测位于私有边界 |
| 已索引 | - | [MAXXXXXLI/workbuddy-cn-legal-skills](https://github.com/MAXXXXXLI/workbuddy-cn-legal-skills) | 套件 | 9 | 2026-05-14 | Apache-2.0 | 仓库审阅 | WorkBuddy 中国法适配（合同/数据/劳动/IP/争议） |
| 已索引 | - | [QAyong/XTLaw](https://github.com/QAyong/XTLaw) | 应用 | 7 | 2026-12-17 | AGPL-3.0 | 仓库审阅 | 并排处理法律检索、对话与 Office 文档，可配置只读检索工具；注意：模型和检索平台可能收到材料，部分连接需要单独账号及额度；Fork：上游为 useLexora/Lexora |
| 已索引 | - | [choosemoon/legal-skills](https://github.com/choosemoon/legal-skills) | 套件 | 6 | 2026-05-05 | MIT | 仓库审阅 | 💎四大法学名家 832 篇论文蒸馏的法学 AI 技能库 |
| 已索引 | - | [leo123-tto/legal-ai](https://github.com/leo123-tto/legal-ai) | 套件 | 5 | 2026-12-07 | MIT | 仓库审阅 | 💎刘成律师·本地法律知识库增强包：legal-kb + 元典检索 + MinerU OCR + ZIP 导入导出，共享给法律人使用（MIT，法律元力工具包） |
| 已索引 | - | [AIExcel1949/excel1949-cn-legal-skills](https://github.com/AIExcel1949/excel1949-cn-legal-skills) | 套件 | 4 | 2026-11-23 | GPL-3.0 | 仓库审阅 | 按角色分派合同、诉讼、尽调与合规任务，提供期限计算和终检模块；注意：部分模块做过工程测试，模板和法律口径仍须逐项核验 |
| 已索引 | - | [qwertyzhu/cn-lawyer-ai-toolbox](https://github.com/qwertyzhu/cn-lawyer-ai-toolbox) | 应用 | 4 | 2026-12-14 | Apache-2.0 | 仓库审阅 | 将诉辩示范文本、费用计算、离线法规、脱敏和证据 PDF 工具集中到浏览器；注意：离线法源须检查版本，使用自带密钥调用模型时内容可出站 |
| 已索引 | - | [Hill-1024/Lawyance](https://github.com/Hill-1024/Lawyance) | MCP | 2 | 2026-11-29 | AGPL-3.0 | 仓库审阅 | 中文法律 AI 助手原型：法条/案例检索、企业信息、PDF/Word 处理、对话记忆、模拟法庭与 React/FastAPI 工作区（AGPLv3）；注意：涉及登录态或访问令牌，使用前核验获取方式与平台条款 |
| 已索引 | - | [gcheng001/legal-skills](https://github.com/gcheng001/legal-skills) | 套件 | 1 | 2026-10-30 | MIT | 仓库审阅 | 💎27 个 skill：民诉九步法 + 刑辩 + 文书自动化 |
| 已索引 | - | [MasterBenC/commercial-lawyer-julie](https://github.com/MasterBenC/commercial-lawyer-julie) | Skill | 0 | 2026-11-22 | MIT | 仓库审阅 | 为小型经营团队梳理报价、履约变更、验收、开票与收款证据；注意：内部知识库资料须与有效法源区分，挂载前限定可读目录 |
| 已索引 | - | [Rethymus/LegalHigh](https://github.com/Rethymus/LegalHigh) | 应用 | 0 | 2026-10-15 | 未识别 | 仓库审阅 | 本地优先法律工作台原型：法条与案例检索、引用绑定、事实证据梳理、合同规则审查、文书辅助与只读检索 MCP。；注意：仓库明确未附开源许可证、保留全部权利；公开可读不等于允许复制、修改、分发或商业使用。；AI 默认关闭，启用后会连接配置的模型端点；源码原型仅供本机审阅，不应将开发服务直接暴露公网。 |
| 已索引 | - | [sealawyer2026/ai-legal-standard-v2](https://github.com/sealawyer2026/ai-legal-standard-v2) | 套件 | 0 | 2026-03-30 | MIT | 仓库审阅 | 综合套件相关开源项目；旧版 README 未单独展示，待能力页说明。 |

<a id="litigation"></a>

### 诉讼、证据与期限

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 当前推荐 | 诉讼图与事实时间轴（当前推荐） | [MiaoQichuan/new-litigation-visualization](https://github.com/MiaoQichuan/new-litigation-visualization) | 套件 | 193 | 2026-12-07 | AGPL-3.0 | 测试通过 | 诉讼图与时间轴双 Skill：把语义抽取和确定性几何分离，交付 SVG、PNG、PPTX、VSDX、drawio 及逐项溯源索引，并以原句忠实性守卫阻止改写事实。；注意：完整图形与导出能力需要 Graphviz、LibreOffice、Poppler、Node 或相应字体工具；缺失时应按 doctor 结果降级；扫描件或图片没有文字层时不能做逐字自动比对，必须人工复核 |
| 已索引 | - | [zh-xx/Antu](https://github.com/zh-xx/Antu) | 套件 | 9 | 2026-12-13 | AGPL-3.0 | 测试通过 | 把结构化案件事实转换为单文件离线法律图，覆盖事实时间轴、程序、主体/股权关系和论证树，并提供 Skill、CLI 与 MCP。；注意：AGPL-3.0，网络部署、修改和再分发须履行对应源码开放义务。；与已收录的 MiaoQichuan/new-litigation-visualization 存在任务重叠，本项目仅定位为更轻量的单 HTML/Skill/MCP 备选。 |
| 关键备选 | 案件材料整理与双向复核（关键备选） | [yel66026-stack/case-material-organizer](https://github.com/yel66026-stack/case-material-organizer) | Skill | 2 | 2026-09-10 | MIT | 测试通过 | 案件材料只读清点、来源定位、时间轴、主体与金额核对；材料到输出及输出回材料双向复检，成果改动后复检失效。；注意：确定性脚本本地运行；语义整理依赖宿主模型，云端宿主的数据传输政策仍适用。；不内置完整 OCR；图片未识别时须保持待视觉复核，不把材料陈述直接认定为事实。 |
| 当前推荐 | 法律利息与执行款计算（当前推荐） | [kkaann7744/legal-interest-calculator-skill](https://github.com/kkaann7744/legal-interest-calculator-skill) | Skill | 0 | 2026-10-04 | MIT | 测试通过 | 一般债务利息与迟延履行加倍部分的本地确定性计算，支持固定/动态 LPR、还本、排除期间、Word/Excel/HTML 导出和独立复算。；注意：程序只执行已确认参数，不自动判断计息请求、清偿顺序、保护上限、起止节点或一般债务利息与加倍部分的法律适用。；当前不支持复利、整月结息、自动分配费用与利息、复杂银行重定价或 2014 年前迟延履行规则。 |
| 当前推荐 | 民商事诉讼全流程（当前推荐） | [Youchu-lawhub/cn-litigation-toolkit](https://github.com/Youchu-lawhub/cn-litigation-toolkit) | 套件 | 39 | 2026-07-11 | NOASSERTION | Smoke 通过 | 游初·中国民商事诉讼全流程工具箱：23 个 Skill 覆盖案情、要件、证据、文书、庭审和质控。；注意：CC BY-NC-ND 4.0 及附加条款；个人学习可用，执业交付、企业使用和公开改编前需核对授权边界；Python 脚本编译通过；仓库未提供自动化功能测试 |
| 已索引 | - | [yel66026-stack/cn-criminal-defense-skill](https://github.com/yel66026-stack/cn-criminal-defense-skill) | Skill | 2 | 2026-10-15 | MIT | Smoke 通过 | 覆盖刑事案件接案、会见、阅卷与证据溯源、认罪认罚、量刑、庭审和救济的大陆刑辩工作流 Skill。；注意：50 项检查主要覆盖结构、CLI 和安装包，不证明个案策略、量刑判断或法律引用正确。；正式使用必须回到现行法律、司法解释、当地实践和完整案卷，由刑辩律师复核。 |
| 已索引 | - | [thunlp/CAIL](https://github.com/thunlp/CAIL) | 数据/评测 | 519 | 2019-05-13 | MIT | 仓库审阅 | 法研杯·量刑预测数据集（268 万刑事文书）；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 关键备选 | 民商事诉讼全流程（关键备选） | [cat-xierluo/SuitAgent](https://github.com/cat-xierluo/SuitAgent) | 套件 | 216 | 2026-08-16 | AGPL-3.0 | 仓库审阅 | 诉讼分析 10-SubAgent 系统；注意：同版本 Skill 也在 cat-xierluo/legal-skills 套件中；独立仓保留为诉讼任务入口 |
| 当前推荐 | 民事请求权与鉴定式分析（当前推荐） | [Youchu-lawhub/gutachten-civil-case](https://github.com/Youchu-lawhub/gutachten-civil-case) | Skill | 92 | 2026-08-01 | NOASSERTION | 仓库审阅 | 💎民法典请求权基础·德国鉴定式案例研习报告（留空白能力槽接自配 MCP/知识库，游初）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [Dai-shen/LAiW](https://github.com/Dai-shen/LAiW) | 数据/评测 | 91 | 2024-07-03 | MIT | 仓库审阅 | 中文法律 LLM 14 任务基准 + 指令微调数据；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [PolarisRisingWar/LJP_Collection](https://github.com/PolarisRisingWar/LJP_Collection) | 数据/评测 | 65 | 2024-05-10 | 未识别 | 仓库审阅 | 判决/刑期预测模型可复现合集；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [yxk-lawyer/litigation-prep-skill-cn](https://github.com/yxk-lawyer/litigation-prep-skill-cn) | Skill | 25 | 2026-06-13 | 未识别 | 仓库审阅 | 💎CorpClaim CN·公司民商事诉讼指导：案由→请求权基础→构成要件→证据清单→诉讼策略（执业律师，无 license）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [CSlawyer1985/case-type-guide](https://github.com/CSlawyer1985/case-type-guide) | Skill | 22 | 2026-01-24 | 未识别 | 仓库审阅 | 💎类案办案要件指南（案件类型识别+要件式清单）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 关键备选 | 刑事三阶层鉴定式分析（关键备选） | [Youchu-lawhub/gutachten-criminal-case](https://github.com/Youchu-lawhub/gutachten-criminal-case) | Skill | 20 | 2026-06-15 | NOASSERTION | 仓库审阅 | 💎鉴定式刑法案例研习：三阶层犯罪论、罪名发现、双闸确认、并行写作、法条校验与 Word 输出（Apache 文本，GitHub 未自动识别）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [lilialla/request-right-skill-reference](https://github.com/lilialla/request-right-skill-reference) | Skill | 12 | 2026-06-17 | NOASSERTION | 仓库审阅 | 中国民事请求权基础分析 Skill 参考实现。；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 当前推荐 | 诉讼、仲裁与执行期限（当前推荐） | [SimbaCD/legal-period-manager-skills](https://github.com/SimbaCD/legal-period-manager-skills) | 套件 | 9 | 2026-05-08 | MIT | 仓库审阅 | 💎杜思敏律师·诉讼/劳动仲裁/ 执行 /待办 期限管家 |
| 已索引 | - | [lololo-xiao/MultiJustice-MPMCP](https://github.com/lololo-xiao/MultiJustice-MPMCP) | 数据/评测 | 7 | 2026-02-01 | MIT | 仓库审阅 | 💎多被告多罪名判决预测数据集 |
| 关键备选 | 行政行为合法性与鉴定式分析（关键备选） | [Youchu-lawhub/gutachten-admin-case](https://github.com/Youchu-lawhub/gutachten-admin-case) | Skill | 7 | 2026-07-03 | NOASSERTION | 仓库审阅 | 💎鉴定式行政法案例研习：可受理性 8 闸门 + 行政行为类型路由 + 六要素合法性审查 + 比例原则/裁量审查（CC BY-NC-ND）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [PerryLink/dsh-evidence-check](https://github.com/PerryLink/dsh-evidence-check) | 工具 | 3 | 2026-12-16 | Apache-2.0 | 仓库审阅 | 只读检查结构化证据清单中的待证事实、来源、日期、编号和缺项；注意：部分规则需配置才执行，跳过项和警告须单独处理。未验证证据真实性 |
| 已索引 | - | [reng599-sys/court-case-digest-generation](https://github.com/reng599-sys/court-case-digest-generation) | Skill | 3 | 2026-08-06 | 未识别 | 仓库审阅 | 裁判文书转人民法院案例库风格案例编写稿 Skill：民事、刑事、行政三版，强调脱敏、案例价值识别、裁判规则提炼、法条案号核验和质量审查。；注意：仓库未提供标准 LICENSE；当前仅低位索引，不标商用；纯 Markdown 指令型 Skill，无自动化测试；法条、案号和案例库引用需人工或 MCP 核验 |
| 已索引 | - | [xtgmf/minfadian](https://github.com/xtgmf/minfadian) | Skill | 3 | 2026-04-09 | MIT | 仓库审阅 | 民法典 Skills（数字法务专家） |
| 已索引 | - | [l252916991-cyber/law-review-local](https://github.com/l252916991-cyber/law-review-local) | 应用 | 2 | 2026-11-23 | MIT | 仓库审阅 | 按页检索卷宗并回到原文，保留证据审批、利益冲突检查和审计记录；注意：需自行配置语料、访问隔离和模型，接入外部模型前核对材料范围 |
| 已索引 | - | [Bigchaozi/ClaimFlow-Agent](https://github.com/Bigchaozi/ClaimFlow-Agent) | Skill | 1 | 2026-12-10 | MIT | 仓库审阅 | 按原告诉请核对民事立案材料、复算金额并生成起诉状和附件；注意：动态标准须联网复核，提交前逐项核对当地立案要求及证据原件 |
| 已索引 | - | [liujunchao-nju/gutachten-cn](https://github.com/liujunchao-nju/gutachten-cn) | 工具 | 1 | 2026-12-09 | MIT | 仓库审阅 | 按民事请求权、刑法及行政行为审查体系生成分析大纲并自检结构；注意：结构完整仍可能遗漏事实争议和反方理由 |
| 已索引 | - | [wheelcog778/legal-defense-multi-agent](https://github.com/wheelcog778/legal-defense-multi-agent) | Skill | 1 | 2026-11-13 | MIT | 仓库审阅 | 分工核查处罚依据、不利类案和规范冲突，组织申辩、复议及诉讼理由；注意：手册可单独使用，自动生成的引用仍需逐条回查 |
| 已索引 | - | [yuhudie598-dev/legal-case-analysis-plus](https://github.com/yuhudie598-dev/legal-case-analysis-plus) | Skill | 1 | 2026-06-13 | 未识别 | 仓库审阅 | 💎龚家勇律师·案件分析报告（法律关系分析法 Plus）：接华宇元典 MCP 检索法规/案例/法答网，按法律关系分析法输出结构化报告（无 license）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [mazihua-lgtm/wenlv](https://github.com/mazihua-lgtm/wenlv) | 工具 | 0 | 2026-11-20 | Apache-2.0 | 仓库审阅 | 按请求要件追问事实、估算时效，并联网复核引用条文；注意：仅覆盖部分请求类型，起算日由用户提供，法源无法获取时应转人工 |
| 已索引 | - | [Terry0918/enforcement-lawyer-advisory-suite](https://github.com/Terry0918/enforcement-lawyer-advisory-suite) | 套件 | 0 | 2026-12-09 | MIT | 仓库审阅 | 按申请执行人和被执行人区分财产调查、控制处置、终本恢复与应对措施；注意：调查线索须通过合法渠道核实，执行状态及期限以个案材料为准 |
| 已索引 | - | [wusuozhang/civil-claim-basis-review](https://github.com/wusuozhang/civil-claim-basis-review) | Skill | 0 | 2026-11-04 | GPL-3.0 | 仓库审阅 | 将事实、请求权、抗辩和证据逐项关联，用脚本检查分析报告有无漏项；注意：结构校验通过仍需回查事实原件和法源 |
| 已索引 | - | [yizhi-shi/loan_recovery_skills](https://github.com/yizhi-shi/loan_recovery_skills) | Skill | 0 | 2026-11-10 | MIT | 仓库审阅 | 梳理借贷证据、时效、管辖、保全与执行，按利率表辅助计算利息；注意：核对实际交付和还款记录，更新 LPR 表后再复算 |


## 法律支撑资源

<a id="datasets-models"></a>

### 数据集、模型与评测

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 已索引 | - | [wasabihu/vericorpus](https://github.com/wasabihu/vericorpus) | 工具 | 7 | 2026-11-25 | Apache-2.0 | 仓库审阅 | 记录语料来源和许可，重建 PDF 表格并评测中英双语检索；注意：可选 PyMuPDF 另受 AGPL 约束，公开样本结果不能代表真实案卷表现 |
| 已索引 | - | [toprakkara/open-surgeon](https://github.com/toprakkara/open-surgeon) | 模型 | 1 | 2026-11-13 | MIT | 仓库审阅 | 用英文合同修改样本评测一次修订是否超出必要范围；注意：代码 MIT，衍生数据 CC BY 4.0。英文标注结果不能外推至中文合同，27B 模型对硬件要求高 |
| 已索引 | - | [Sensitiveh/legal-extraction-evals](https://github.com/Sensitiveh/legal-extraction-evals) | 工具 | 0 | 2026-12-14 | MIT | 仓库审阅 | 用合成民事判决检验字段结构、原文定位和两次抽取结果的差异；注意：合成样本不能代表真实判决，字段能定位也不保证法律含义正确 |
| 已索引 | - | [PKU-YuanGroup/ChatLaw](https://github.com/PKU-YuanGroup/ChatLaw) | 模型 | 7655 | 2025-01-04 | AGPL-3.0 | 元数据核验 | ❄️北大袁粒团队，中文法律 LLM 里最出圈的一个；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [pengxiao-song/LaWGPT](https://github.com/pengxiao-song/LaWGPT) | 模型 | 6052 | 2024-06-11 | GPL-3.0 | 元数据核验 | ❄️中文法律知识微调 LLM（法律语料预训练）；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [liuhuanyong/CrimeKgAssitant](https://github.com/liuhuanyong/CrimeKgAssitant) | 数据/评测 | 1589 | 2023-12-05 | 未识别 | 元数据核验 | ❄️罪名预测+法律知识图谱+20w 问答（经典）；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [freelawproject/courtlistener](https://github.com/freelawproject/courtlistener) | 数据/评测 | 1094 | 2026-12-18 | NOASSERTION | 元数据核验 | 美国判例数据库平台；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [CSHaitao/LexiLaw](https://github.com/CSHaitao/LexiLaw) | 模型 | 1064 | 2026-03-12 | MIT | 元数据核验 | 清华 THUIR，ChatGLM-6B 基座法律大模型 |
| 已索引 | - | [jhpyle/docassemble](https://github.com/jhpyle/docassemble) | 数据/评测 | 1027 | 2026-12-18 | MIT | 元数据核验 | 💎法律文书自动化老牌平台 |
| 已索引 | - | [AndrewZhe/lawyer-llama](https://github.com/AndrewZhe/lawyer-llama) | 模型 | 1005 | 2024-08-28 | Apache-2.0 | 元数据核验 | ❄️中文法律 LLaMA（律师 llama，经典）；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [FudanDISC/DISC-LawLLM](https://github.com/FudanDISC/DISC-LawLLM) | 模型 | 964 | 2025-05-27 | Apache-2.0 | 元数据核验 | 复旦 DISC 中文法律大模型；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [Liquid-Legal-Institute/Legal-Text-Analytics](https://github.com/Liquid-Legal-Institute/Legal-Text-Analytics) | 数据/评测 | 749 | 2026-12-07 | CC-BY-SA-4.0 | 元数据核验 | ❄️法律文本分析方法库 |
| 已索引 | - | [HazyResearch/legalbench](https://github.com/HazyResearch/legalbench) | 数据/评测 | 665 | 2026-03-30 | 未识别 | 元数据核验 | 法律 LLM 评测基准（斯坦福 HazyResearch）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [zhihaiLLM/wisdomInterrogatory](https://github.com/zhihaiLLM/wisdomInterrogatory) | 模型 | 554 | 2026-04-09 | Apache-2.0 | 元数据核验 | 🔒智海-录问（浙大） |
| 已索引 | - | [open-compass/LawBench](https://github.com/open-compass/LawBench) | 数据/评测 | 464 | 2023-11-13 | Apache-2.0 | 元数据核验 | 💎中文法律能力评测基准（司法部系+多机构，引用最广）；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [neelguha/legal-ml-datasets](https://github.com/neelguha/legal-ml-datasets) | 数据/评测 | 452 | 2026-04-19 | 未识别 | 元数据核验 | 法律 ML 数据集合集；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [freelawproject/eyecite](https://github.com/freelawproject/eyecite) | 数据/评测 | 308 | 2026-12-18 | BSD-2-Clause | 元数据核验 | 💎判例引证解析 |
| 已索引 | - | [thunlp/LegalPLMs](https://github.com/thunlp/LegalPLMs) | 模型 | 196 | 2021-05-09 | 未识别 | 元数据核验 | 清华 Lawformer 等长文书法律预训练模型；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [harveyai/biglaw-bench](https://github.com/harveyai/biglaw-bench) | 数据/评测 | 194 | 2026-03-17 | 未识别 | 元数据核验 | 💎Harvey AI 官方 BigLaw Bench：律所级真实法律任务评测基准（无明确协议，仅参考/引用）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [Breakend/PileOfLaw](https://github.com/Breakend/PileOfLaw) | 数据/评测 | 151 | 2022-06-30 | 未识别 | 元数据核验 | 数据集、模型与评测相关开源项目；旧版 README 未单独展示，待能力页说明。；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [siat-nlp/HanFei](https://github.com/siat-nlp/HanFei) | 模型 | 133 | 2023-10-28 | Apache-2.0 | 元数据核验 | ❄️韩非·国内首个全参数训练法律大模型（中科院深圳）；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [THUIR/LeCaRDv2](https://github.com/THUIR/LeCaRDv2) | 数据/评测 | 112 | 2024-12-29 | MIT | 元数据核验 | 清华大规模中文法律案例检索数据集 v2；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [MetaGLM/LawGLM](https://github.com/MetaGLM/LawGLM) | 模型 | 102 | 2024-12-10 | Apache-2.0 | 元数据核验 | 数据集、模型与评测相关开源项目；旧版 README 未单独展示，待能力页说明。；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [CSHaitao/LegalOne](https://github.com/CSHaitao/LegalOne) | 模型 | 84 | 2026-02-03 | Apache-2.0 | 元数据核验 | 💎法律推理基座（1.7B/4B/8B） |
| 已索引 | - | [SKYLENAGE-AI/PLawBench](https://github.com/SKYLENAGE-AI/PLawBench) | 数据/评测 | 46 | 2026-02-09 | 未识别 | 元数据核验 | 💎法律实务评测基准（Qwen×阿里AIData×晓天衡宇·13 场景 850 题 12500 条 rubric，模拟真实咨询而非考题）；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [davidpig/lychee_law](https://github.com/davidpig/lychee_law) | 模型 | 39 | 2023-07-19 | Apache-2.0 | 元数据核验 | ❄️「律知」法律咨询大模型；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [YouGram-001/legal-empirical-research-skills](https://github.com/YouGram-001/legal-empirical-research-skills) | 数据/评测 | 21 | 2026-07-14 | GPL-3.0 | 元数据核验 | 💎裁判文书实证研究 Skill 套件：文书转换、清洗去重、字段抽取、标签统一、质量/幻觉抽检，输出回归分析用 CSV；README 写 MIT 但 GitHub 未识别 license |
| 已索引 | - | [THUIR/LegalOne-R1](https://github.com/THUIR/LegalOne-R1) | 模型 | 17 | 2026-01-23 | Apache-2.0 | 元数据核验 | LegalOne-R1 法律推理模型系列发布页（1.7B/4B/8B HF 权重；仓库本体以 README/图表为主，低位收录）；注意：Fork：上游为 CSHaitao/LegalOne |

<a id="supporting-resources"></a>

### 法律资源导航

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 已索引 | - | [shawndeng321/legal-academic-research-skills](https://github.com/shawndeng321/legal-academic-research-skills) | 套件 | 9 | 2026-12-05 | 未识别 | 测试通过 | Hermes/Codex 中国法学研究 Skill 包，覆盖 legal-research-wiki、legal-wiki-audit-repair 和 chinese-law-paper-writing，并含更新器、脚本安全测试和 DOCX 脚注工具。；注意：偏法学研究/论文写作和 Obsidian Wiki，不适用于直接生成客户法律意见或诉讼策略；GitHub API 未识别 root license；子技能目录含 MIT LICENSE，但整体复制、修改或分发前仍需按仓库原文核验 |
| 已索引 | - | [lexchang53/Legal-Pleading-Suite](https://github.com/lexchang53/Legal-Pleading-Suite) | 套件 | 13 | 2026-11-16 | NOASSERTION | Smoke 通过 | 台湾法律实务诉讼书状、法律意见、表格、DOCX/ODT、NotebookLM 和 twlegalrag 引用校验 Skill 套件，含真实 Python 排版与校验脚本。；注意：台湾法域，不适合作为中国大陆法主线工具；根许可证为 CC BY-NC-SA 4.0，禁止按可商用工具宣传或嵌入收费产品/SaaS 前直接复用 |
| 已索引 | - | [kennethkhoocy/legal-scholarship-skills](https://github.com/kennethkhoocy/legal-scholarship-skills) | 套件 | 5 | 2026-09-04 | MIT | Smoke 通过 | 法学研究写作 Skill 套件：覆盖论文规划、文献综述、引用放置、Word/LaTeX 修订、PDF 处理和格式校对，强调预筛文献和外部文献库核验。；注意：定位是法学研究与论文写作工作流，不是律师出具客户法律意见的审查 Skill；引用放置能力依赖用户预筛文献和外部索引核验，不能直接替代人工学术核查 |
| 已索引 | - | [Open-Source-Legal/OpenContracts](https://github.com/Open-Source-Legal/OpenContracts) | 资源 | 1587 | 2026-12-17 | MIT | 元数据核验 | 法律资源导航相关开源项目；旧版 README 未单独展示，待能力页说明。 |
| 已索引 | - | [lawve-ai/awesome-legal-skills](https://github.com/lawve-ai/awesome-legal-skills) | Skill | 1029 | 2026-12-16 | NOASSERTION | 元数据核验 | 法律 Skill 索引；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [pengxiao-song/awesome-chinese-legal-resources](https://github.com/pengxiao-song/awesome-chinese-legal-resources) | Skill | 1007 | 2023-06-20 | 未识别 | 元数据核验 | 中文法律资源总集；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [thunlp/LegalPapers](https://github.com/thunlp/LegalPapers) | Skill | 502 | 2021-01-22 | 未识别 | 元数据核验 | 清华 NLP；法律智能必读论文；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [international-explore/awesome-privacy-chinese](https://github.com/international-explore/awesome-privacy-chinese) | Skill | 491 | 2026-10-05 | CC0-1.0 | 元数据核验 | 隐私合规 |
| 已索引 | - | [CNIPA/PatentDatabases](https://github.com/CNIPA/PatentDatabases) | 资源 | 472 | 2026-10-06 | GPL-3.0 | 元数据核验 | 个人整理的全球专利数据库 URL 清单（账户名 CNIPA，非官方机构） |
| 已索引 | - | [maastrichtlawtech/awesome-legal-nlp](https://github.com/maastrichtlawtech/awesome-legal-nlp) | Skill | 350 | 2025-10-14 | MIT | 元数据核验 | 国际法律 NLP；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [lawglance/lawglance](https://github.com/lawglance/lawglance) | 资源 | 344 | 2026-09-21 | Apache-2.0 | 元数据核验 | 法律资源导航相关开源项目；旧版 README 未单独展示，待能力页说明。 |
| 已索引 | - | [openlegaldata/awesome-legal-data](https://github.com/openlegaldata/awesome-legal-data) | Skill | 335 | 2026-12-01 | 未识别 | 元数据核验 | 法律文本处理数据集与相关资源导航。；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [Vaquill-AI/awesome-legaltech](https://github.com/Vaquill-AI/awesome-legaltech) | Skill | 287 | 2026-10-26 | 未识别 | 元数据核验 | 全球 LegalTech 开源平台、模型、MCP、数据集与工具导航。；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [LegalQuants/lq-ai](https://github.com/LegalQuants/lq-ai) | 资源 | 164 | 2026-12-17 | Apache-2.0 | 元数据核验 | 法律资源导航相关开源项目；旧版 README 未单独展示，待能力页说明。 |


## 辅助与相邻资源

<a id="adjacent-resources"></a>

### 辅助与相邻资源

| 状态 | 对应任务 | 项目 | 类型 | ★ | 最近更新 | License | 核验 | 一句话定位 / 注意事项 |
|---|---|---|---|---:|---|---|---|---|
| 已索引 | - | [cat-xierluo/Folia](https://github.com/cat-xierluo/Folia) | 应用 | 15 | 2026-12-16 | Apache-2.0 | 测试通过 | 本地 Markdown/HTML 表格阅读、Word 纸张预览和 DOCX/HTML 导出桌面工具，适合作为 AI 生成法律文档的交付相邻工具，不承担法律分析。；注意：它是知识工作者桌面工具，不提供法律分析、法条核验或案件判断能力；macOS 安装包尚未 Apple Developer 公证，移除 quarantine 前应确认下载来源和校验值 |
| 关键备选 | 法律回答引用与计算护栏（关键备选） | [QWED-AI/qwed-legal](https://github.com/QWED-AI/qwed-legal) | 工具 | 4 | 2026-11-15 | Apache-2.0 | 测试通过 | 法律计算输出的确定性拒绝层：验证结构化期限、金额、责任上限和有限约束，证据不足或日期含歧义时显式拒绝。；注意：不验证中国法语义、法源是否真实或现行，也不判断法律结论；业务日、时效和法域事实必须由上游正确提供。；引文模块只核格式与自声明元数据，不能把格式匹配解释为官方法源验证。 |
| 已索引 | - | [MiaoQichuan/mqc-female-lawyer-brandcast](https://github.com/MiaoQichuan/mqc-female-lawyer-brandcast) | Skill | 13 | 2026-08-10 | NOASSERTION | Smoke 通过 | 女律师 IP 法律内容工作台：内置 53 张 MIT 形象素材，将同一法律内容确定性编排为朋友圈九宫格、小红书、公众号封面与插图、方图和长图，并生成法条核实清单。；注意：本项目用于律师内容传播与个人品牌图文，不提供个案法律分析，也不替代发布前的法条和执业规范复核；法律 MCP 为可选增强；未核验引用必须标 verified=false 并在交付时列入核实清单 |
| 已索引 | - | [Eysn0130/DeepLaw](https://github.com/Eysn0130/DeepLaw) | 套件 | 7 | 2026-10-05 | Apache-2.0 | Smoke 通过 | 本地优先的 Agent Knowledge OS：保留 Source Revision、Fragment 与 Locator，把原始资料编译为受治理 Living Wiki，并向 Agent 返回有界、可验证的 Knowledge Capsule。；注意：DeepLaw 不是法律裁判、法律意见或现行法结论系统，不能把知识治理能力扩张为法律正确性背书；当前公开稳定口径为 0.12.0 Beta；0.13 qualification 仍是 machine_evaluation_pending 且 release_ready=false |
| 已索引 | - | [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Skill | 85419 | 2026-12-18 | MIT | 仓库审阅 | PPT Master：面向 AI agent 的原生 PowerPoint 生成、模板填充和增强 workflow Skill，支持可编辑 PPTX、图表表格、动画和旁白，适合作为律师汇报材料制作辅助。；注意：非法律专用工具，不做事实、法条或案例核验；律师汇报内容仍需独立审稿；处理客户材料前需核验模型/API、图片生成、TTS、网页抓取和可选依赖的数据流与服务条款 |
| 当前推荐 | 案卷 OCR 与 PDF 解析（当前推荐）<br>法律文书结构化 / OCR 取证台（关键备选） | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 应用 | 85381 | 2026-12-18 | NOASSERTION | 仓库审阅 | PDF→Markdown/OCR，中文案卷首选；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [larashero3-dotcom/writing-dna-skill](https://github.com/larashero3-dotcom/writing-dna-skill) | 套件 | 3556 | 2026-11-11 | NOASSERTION | 仓库审阅 | 写作 DNA 蒸馏 Skill：从至少 20 篇完整文章提炼语言、结构、选题、素材、认知和视觉六层风格资产，再据相关原文约束新稿。；注意：至少需要 20 篇有权使用的完整文章；采集、存储和生成时须处理版权、隐私、署名及模仿特定在世作者的边界；主仓无代码、自动化测试、CI、tag 或 Release；关联研究语料未公开，效果数字和优于其他工具的宣传未获独立复核 |
| 已索引 | - | [XJHwxjb/lawyer-svg-kit](https://github.com/XJHwxjb/lawyer-svg-kit) | Skill | 0 | 2026-11-16 | MIT | 仓库审阅 | 用法律人物、图标和动作素材制作横竖屏普法视频；注意：实拍素材须核对肖像和使用授权，输出前检查遮挡和字幕位置 |
| 已索引 | - | [anthropics/skills](https://github.com/anthropics/skills) | Skill | 209222 | 2026-12-17 | 未识别 | 元数据核验 | 官方 Agent Skills：docx/pdf/pptx/xlsx/skill-creator；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [microsoft/markitdown](https://github.com/microsoft/markitdown) | 模型 | 202548 | 2026-12-14 | MIT | 元数据核验 | 各类文档→Markdown |
| 已索引 | - | [f/prompts.chat](https://github.com/f/prompts.chat) | Skill | 180271 | 2026-12-18 | NOASSERTION | 元数据核验 | f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the community. Free and open source — self-host for your organization with complete privacy.；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | MCP | 151841 | 2026-12-18 | GPL-3.0 | 元数据核验 | 节点式出图 |
| 已索引 | - | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 资源 | 137609 | 2026-12-17 | MIT | 元数据核验 | 手绘白板 |
| 已索引 | - | [d3/d3](https://github.com/d3/d3) | 资源 | 114155 | 2026-12-12 | ISC | 元数据核验 | Bring data to life with SVG, Canvas and HTML. :bar_chart::chart_with_upwards_trend::tada: |
| 已索引 | - | [nexu-io/open-design](https://github.com/nexu-io/open-design) | 套件 | 112662 | 2026-12-18 | Apache-2.0 | 元数据核验 | Open Design ——本地优先的开源 Claude Design 替代 |
| 已索引 | - | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Skill | 95659 | 2026-12-18 | Apache-2.0 | 元数据核验 | 深度文档理解 RAG |
| 已索引 | - | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | 模型 | 94640 | 2026-12-03 | Apache-2.0 | 元数据核验 | PP-OCR/文档解析/表格与版面识别，100+ 语言 |
| 已索引 | - | [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | 资源 | 91570 | 2026-12-18 | MIT | 元数据核验 | 文本生成流程图/时序图 |
| 已索引 | - | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Skill | 81836 | 2026-09-18 | 未识别 | 元数据核验 | A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | Skill | 80897 | 2026-03-11 | MIT | 元数据核验 | 🐙 Guides, papers, lessons, notebooks and resources for prompt engineering, context engineering, RAG, and AI Agents. |
| 已索引 | - | [hakimel/reveal.js](https://github.com/hakimel/reveal.js) | MCP | 72791 | 2026-09-30 | MIT | 元数据核验 | HTML 演示 |
| 已索引 | - | [mem0ai/mem0](https://github.com/mem0ai/mem0) | Skill | 70666 | 2026-12-16 | Apache-2.0 | 元数据核验 | AI Agent 通用长期记忆层 |
| 已索引 | - | [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | Skill | 69371 | 2026-12-17 | MIT | 元数据核验 | 开箱即用本地知识库 |
| 已索引 | - | [apache/echarts](https://github.com/apache/echarts) | 资源 | 67978 | 2026-12-15 | Apache-2.0 | 元数据核验 | Apache ECharts is a powerful, interactive charting and data visualization library for browser |
| 已索引 | - | [chartjs/Chart.js](https://github.com/chartjs/Chart.js) | 资源 | 67869 | 2026-12-12 | MIT | 元数据核验 | Simple HTML5 Charts using the &lt;canvas&gt; tag |
| 已索引 | - | [penpot/penpot](https://github.com/penpot/penpot) | 套件 | 63593 | 2026-12-18 | MPL-2.0 | 元数据核验 | 开源 Figma，设计协作 |
| 已索引 | - | [slidevjs/slidev](https://github.com/slidevjs/slidev) | MCP | 49879 | 2026-12-17 | MIT | 元数据核验 | MD 演示 |
| 已索引 | - | [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | 数据/评测 | 41382 | 2026-12-17 | MIT | 元数据核验 | Vectorless reasoning-based RAG 文档索引 |
| 已索引 | - | [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | Skill | 41222 | 2026-12-18 | MIT | 元数据核验 | 轻量知识图谱 RAG |
| 已索引 | - | [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | Skill | 40815 | 2026-12-15 | 未识别 | 元数据核验 | 官方互动教程；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [2noise/ChatTTS](https://github.com/2noise/ChatTTS) | 资源 | 40070 | 2026-04-10 | AGPL-3.0 | 元数据核验 | 对话 TTS |
| 已索引 | - | [khoj-ai/khoj](https://github.com/khoj-ai/khoj) | Skill | 38479 | 2026-12-18 | AGPL-3.0 | 元数据核验 | 自托管 AI second brain / 本地文档问答，AGPLv3 |
| 已索引 | - | [microsoft/graphrag](https://github.com/microsoft/graphrag) | Skill | 37136 | 2026-12-14 | MIT | 元数据核验 | 微软模块化 GraphRAG |
| 已索引 | - | [datawhalechina/happy-llm](https://github.com/datawhalechina/happy-llm) | 应用 | 35367 | 2026-12-15 | NOASSERTION | 元数据核验 | 📚 从零开始构建大模型；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) | 资源 | 34216 | 2026-12-07 | NOASSERTION | 元数据核验 | TTS 声音克隆；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) | 模型 | 33705 | 2026-12-16 | MIT | 元数据核验 | 长文档 one-shot OCR，OmniDocBench SOTA，模型/代码已开源 |
| 已索引 | - | [getzep/graphiti](https://github.com/getzep/graphiti) | Skill | 33655 | 2026-12-18 | Apache-2.0 | 元数据核验 | 实时知识图谱记忆，面向 AI Agent |
| 已索引 | - | [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | Skill | 31468 | 2026-10-30 | AGPL-3.0 | 元数据核验 | AI 生成 HTML 幻灯片 |
| 已索引 | - | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | Skill | 31394 | 2026-12-05 | MIT | 元数据核验 | 330+ skills 含 compliance/finance |
| 已索引 | - | [onlook-dev/onlook](https://github.com/onlook-dev/onlook) | 套件 | 28378 | 2026-12-18 | Apache-2.0 | 元数据核验 | 「设计师版 Cursor」，AI 可视化设计转代码 |
| 已索引 | - | [lucide-icons/lucide](https://github.com/lucide-icons/lucide) | 资源 | 26594 | 2026-12-17 | NOASSERTION | 元数据核验 | Beautiful &amp; consistent icon toolkit made by the community. Open-source project and a fork of Feather Icons.；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [black-forest-labs/flux](https://github.com/black-forest-labs/flux) | MCP | 26116 | 2025-07-31 | Apache-2.0 | 元数据核验 | FLUX 文生图；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) | 数据/评测 | 25724 | 2026-12-16 | MIT | 元数据核验 | 港大 all-in-one RAG 框架 |
| 已索引 | - | [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | Skill | 25171 | 2026-09-23 | MIT | 元数据核验 | 去 AI 味（汉化版） |
| 已索引 | - | [datawhalechina/llm-cookbook](https://github.com/datawhalechina/llm-cookbook) | 应用 | 25017 | 2026-12-07 | 未识别 | 元数据核验 | 面向开发者的 LLM 入门教程，吴恩达大模型系列课程中文版；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice) | 资源 | 24786 | 2026-12-11 | Apache-2.0 | 元数据核验 | 阿里多语言 TTS |
| 已索引 | - | [deepseek-ai/DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR) | 模型 | 24261 | 2026-01-27 | MIT | 元数据核验 | 视觉文本压缩 OCR，长文档解析底座 |
| 已索引 | - | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | Skill | 24182 | 2026-12-09 | MIT | 元数据核验 | 卡兹克 AI Skills 合集 |
| 已索引 | - | [tailwindlabs/heroicons](https://github.com/tailwindlabs/heroicons) | 资源 | 23960 | 2026-05-12 | MIT | 元数据核验 | A set of free MIT-licensed high-quality SVG icons for UI development. |
| 退役 | - | [anthropics/courses](https://github.com/anthropics/courses) | Skill | 23785 | 2026-08-28 | NOASSERTION | 元数据核验 | 官方课程；注意：仓库已归档，仅作历史索引；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [tabler/tabler-icons](https://github.com/tabler/tabler-icons) | 资源 | 23063 | 2026-12-14 | MIT | 元数据核验 | A set of over 6000 free MIT-licensed high-quality SVG icons for you to use in your web projects. |
| 已索引 | - | [liyupi/ai-guide](https://github.com/liyupi/ai-guide) | 应用 | 23022 | 2026-12-18 | NOASSERTION | 元数据核验 | 鱼皮 AI 上手；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | Skill | 22814 | 2026-12-17 | MIT | 元数据核验 | 211 中文专家角色 |
| 已索引 | - | [AiHubCN/Awesome-Chinese-LLM](https://github.com/AiHubCN/Awesome-Chinese-LLM) | 应用 | 22784 | 2026-05-10 | 未识别 | 元数据核验 | 整理开源的中文大语言模型，以规模较小、可私有化部署、训练成本较低的模型为主，包括底座模型，垂直领域微调及应用，数据集与教程等。；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [nashsu/llm_wiki](https://github.com/nashsu/llm_wiki) | Skill | 22329 | 2026-10-21 | NOASSERTION | 元数据核验 | 本地文档自动维护互链 Wiki，GPLv3；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [google/fonts](https://github.com/google/fonts) | 资源 | 20908 | 2026-12-18 | 未识别 | 元数据核验 | Font files available from Google Fonts, and a public issue tracker for all things Google Fonts；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [jianchang512/pyvideotrans](https://github.com/jianchang512/pyvideotrans) | 资源 | 20135 | 2026-12-18 | GPL-3.0 | 元数据核验 | 视频翻译配音 |
| 已索引 | - | [dreammis/social-auto-upload](https://github.com/dreammis/social-auto-upload) | 套件 | 17607 | 2026-11-27 | MIT | 元数据核验 | 抖音/小红书/视频号自动发 |
| 已索引 | - | [adobe-fonts/source-han-sans](https://github.com/adobe-fonts/source-han-sans) | 资源 | 17596 | 2025-06-25 | NOASSERTION | 元数据核验 | 思源黑体；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [WEIFENG2333/VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) | 资源 | 16814 | 2026-09-12 | GPL-3.0 | 元数据核验 | 智能字幕 |
| 已索引 | - | [vercel/satori](https://github.com/vercel/satori) | MCP | 14302 | 2026-12-18 | MPL-2.0 | 元数据核验 | HTML→封面图 |
| 已索引 | - | [doocs/md](https://github.com/doocs/md) | 套件 | 13616 | 2026-12-17 | WTFPL | 元数据核验 | 公众号 MD 编辑器 |
| 已索引 | - | [presenton/presenton](https://github.com/presenton/presenton) | MCP | 12358 | 2026-12-17 | Apache-2.0 | 元数据核验 | AI 生成演示 |
| 已索引 | - | [lipku/LiveTalking](https://github.com/lipku/LiveTalking) | 资源 | 12009 | 2026-12-17 | Apache-2.0 | 元数据核验 | 实时数字人 |
| 已索引 | - | [adobe-fonts/source-han-serif](https://github.com/adobe-fonts/source-han-serif) | 资源 | 9909 | 2024-07-30 | NOASSERTION | 元数据核验 | 思源宋体；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [pipipi-pikachu/PPTist](https://github.com/pipipi-pikachu/PPTist) | MCP | 9551 | 2026-12-17 | AGPL-3.0 | 元数据核验 | 在线 PPT 编辑 |
| 已索引 | - | [op7418/guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) | Skill | 8552 | 2026-10-30 | AGPL-3.0 | 元数据核验 | 小红书 3:4 配图卡片 |
| 已索引 | - | [ehl-markets/R2R](https://github.com/ehl-markets/R2R) | 数据/评测 | 8139 | 2025-11-07 | MIT | 元数据核验 | 生产级 Agentic RAG / REST API；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [TheCraigHewitt/seomachine](https://github.com/TheCraigHewitt/seomachine) | Skill | 7687 | 2026-10-23 | MIT | 元数据核验 | 长文 SEO 内容研究、写作和优化工作区。 |
| 已索引 | - | [Anil-matcha/AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) | 资源 | 6825 | 2026-12-18 | MIT | 元数据核验 | 长视频切爆款 |
| 已索引 | - | [wechatsync/Wechatsync](https://github.com/wechatsync/Wechatsync) | 套件 | 6775 | 2026-12-18 | GPL-3.0 | 元数据核验 | 同步 29+ 平台 |
| 已索引 | - | [op7418/CodePilot](https://github.com/op7418/CodePilot) | 应用 | 6553 | 2026-12-03 | NOASSERTION | 元数据核验 | 多模型 AI agent 桌面端；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor) | 资源 | 6490 | 2026-12-18 | Unlicense | 元数据核验 | 自动剪辑 |
| 已索引 | - | [gitbrent/PptxGenJS](https://github.com/gitbrent/PptxGenJS) | MCP | 6485 | 2025-11-28 | MIT | 元数据核验 | JS 生成 PPTX；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [ikaijua/Awesome-AITools](https://github.com/ikaijua/Awesome-AITools) | 应用 | 6450 | 2026-12-17 | CC-BY-4.0 | 元数据核验 | AI 工具导航 |
| 已索引 | - | [langgptai/wonderful-prompts](https://github.com/langgptai/wonderful-prompts) | Skill | 6396 | 2026-08-25 | MIT | 元数据核验 | 🔥中文 prompt 精选🔥，ChatGPT 使用指南，提升 ChatGPT 可玩性和可用性！🚀 |
| 已索引 | - | [icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent) | MCP | 5325 | 2026-12-18 | MIT | 元数据核验 | Agent 化 PPT |
| 已索引 | - | [iconoir-icons/iconoir](https://github.com/iconoir-icons/iconoir) | 资源 | 4750 | 2026-12-17 | MIT | 元数据核验 | 支持多个前端框架和设计工具的开源图标库。 |
| 已索引 | - | [notofonts/noto-cjk](https://github.com/notofonts/noto-cjk) | 资源 | 4221 | 2025-12-16 | 未识别 | 元数据核验 | Google Noto 中日韩开源字体资源。；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [marp-team/marp-cli](https://github.com/marp-team/marp-cli) | MCP | 3971 | 2026-09-08 | MIT | 元数据核验 | MD→PPTX |
| 已索引 | - | [geekjourneyx/md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill) | 套件 | 3848 | 2026-12-04 | NOASSERTION | 元数据核验 | Markdown 到微信公众号的排版与发布 CLI。；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [SamurAIGPT/llm-wiki-agent](https://github.com/SamurAIGPT/llm-wiki-agent) | Skill | 3798 | 2026-12-14 | MIT | 元数据核验 | Claude/Codex/Gemini 维护 Markdown Wiki 知识库 |
| 已索引 | - | [scanny/python-pptx](https://github.com/scanny/python-pptx) | MCP | 3618 | 2024-08-07 | MIT | 元数据核验 | Python 生成 PPTX；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [op7418/NanoBanana-PPT-Skills](https://github.com/op7418/NanoBanana-PPT-Skills) | Skill | 3452 | 2026-01-19 | 未识别 | 元数据核验 | AI PPT 图片/视频；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [Zleap-AI/SAG](https://github.com/Zleap-AI/SAG) | 数据/评测 | 3147 | 2026-12-08 | MIT | 元数据核验 | 面向 Agent 的增量写入/多跳检索数据底座 |
| 已索引 | - | [op7418/Claude-to-IM-skill](https://github.com/op7418/Claude-to-IM-skill) | Skill | 2905 | 2026-03-23 | MIT | 元数据核验 | Claude 接 IM 平台 |
| 已索引 | - | [gridaco/grida](https://github.com/gridaco/grida) | 套件 | 2742 | 2026-12-17 | Apache-2.0 | 元数据核验 | Grida Open Design |
| 已索引 | - | [op7418/logo-generator-skill](https://github.com/op7418/logo-generator-skill) | Skill | 2453 | 2026-04-15 | 未识别 | 元数据核验 | Logo 生成；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [op7418/Youtube-clipper-skill](https://github.com/op7418/Youtube-clipper-skill) | Skill | 2453 | 2026-01-22 | MIT | 元数据核验 | YouTube 视频切片 |
| 已索引 | - | [jdecked/twemoji](https://github.com/jdecked/twemoji) | 资源 | 1961 | 2026-06-01 | MIT | 元数据核验 | emoji |
| 退役 | - | [GongRzhe/Office-PowerPoint-MCP-Server](https://github.com/GongRzhe/Office-PowerPoint-MCP-Server) | MCP | 1863 | 2025-12-31 | MIT | 元数据核验 | MCP；已归档但可用；注意：仓库已归档，仅作历史索引 |
| 已索引 | - | [neo4j/neo4j-graphrag-python](https://github.com/neo4j/neo4j-graphrag-python) | Skill | 1354 | 2026-12-17 | NOASSERTION | 元数据核验 | Neo4j Python GraphRAG SDK；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [laolaoshiren/claude-code-skills-zh](https://github.com/laolaoshiren/claude-code-skills-zh) | Skill | 945 | 2026-12-17 | MIT | 元数据核验 | 中文 Claude skills 100+ |
| 已索引 | - | [op7418/Document-illustrator-skill](https://github.com/op7418/Document-illustrator-skill) | Skill | 614 | 2026-01-21 | MIT | 元数据核验 | 文档自动配图（16:9/3:4） |
| 已索引 | - | [aaron-he-zhu/seo-geo-claude-skills](https://github.com/aaron-he-zhu/seo-geo-claude-skills) | Skill | 269 | 2026-09-04 | Apache-2.0 | 元数据核验 | 20 个 SEO/GEO skill |
| 已索引 | - | [kevchentw/awesome-chinese-fonts](https://github.com/kevchentw/awesome-chinese-fonts) | 资源 | 52 | 2016-06-05 | MIT | 元数据核验 | 中文字体清单；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [xcollantes/free-stock-images-mcp](https://github.com/xcollantes/free-stock-images-mcp) | MCP | 22 | 2025-08-24 | MIT | 元数据核验 | 免费图库 MCP；注意：截至元数据快照已超过一年未更新，保留为历史或基础资源 |
| 已索引 | - | [MarvinLann/rightclick-creator](https://github.com/MarvinLann/rightclick-creator) | Skill | 4 | 2026-04-28 | NOASSERTION | 元数据核验 | macOS Finder 右键神器；注意：GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 已索引 | - | [cyontheway/pdf-watermark-tool](https://github.com/cyontheway/pdf-watermark-tool) | 模型 | 1 | 2026-08-08 | MIT | 元数据核验 | 离线 PDF 水印，纯前端不上传 |
| 已索引 | - | [SimbaCD/html-slides-studio](https://github.com/SimbaCD/html-slides-studio) | MCP | 1 | 2026-03-11 | MIT | 元数据核验 | HTML 幻灯片 |
| 已索引 | - | [cyontheway/mac-clipboard-to-md](https://github.com/cyontheway/mac-clipboard-to-md) | Skill | 0 | 2026-08-08 | MIT | 元数据核验 | 剪贴板转 MD |
| 退役 | - | [handsomestWei/red-seal-ocr](https://github.com/handsomestWei/red-seal-ocr) | 模型 | 0 | 未知 | 未识别 | 元数据核验 | 印章/红章文字识别；注意：仓库当前不可访问；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 退役 | - | [KKKKhazix/wechat-article-exporter](https://github.com/KKKKhazix/wechat-article-exporter) | Skill | 0 | 未知 | 未识别 | 元数据核验 | 公众号文章批量导出；注意：仓库当前不可访问；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
| 退役 | - | [PlexPt/awesome-chatgpt-prompts-zh](https://github.com/PlexPt/awesome-chatgpt-prompts-zh) | Skill | 0 | 未知 | 未识别 | 元数据核验 | ChatGPT 中文调教指南。各种场景使用指南。学习怎么让它听你的话。；注意：仓库当前不可访问；GitHub 未识别许可证，复制、修改或分发前需另行核验 |
