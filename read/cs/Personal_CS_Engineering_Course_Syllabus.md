# 个人计算机工程速通 · 逐课阅读大纲

[总计划](Personal_CS_Engineering_Fast_Track.md)保留完整教材目录、知识优先级和进度表。本篇回答每次学习时的三个问题：读哪一段原文、用它解释什么现象、怎样知道自己读懂了。M0–M8 共 25 小时，M9 为 6 小时 Agent 进阶。列出的章节均为选读范围，单次学习可止于能回答验收题的位置。

## M0　知识诊断与阅读方法 · 1 小时

- **选读**　浏览 CS2023 报告里的 SE、PDC、DM、SEC 四个知识领域，用章节标题定位旧知识。再浏览 SWEBOK 的需求、设计、测试与运维目录，区分一个问题属于哪个环节。[CS2023 报告](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm) · [SWEBOK 分章目录](https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics)
- **知识与验收**　从接口、并发、事务、授权、重试五个词中任选三个。每个词给出一个适用条件、一个反例、一种观察结果的方法。能举例但说不清条件的主题标记为待补。
- **案例选取**　抽看一条测试断言和一段产品说明，判断它们各自能支持什么结论。[Ariadne 材料](#ariadne)

## M1　软件架构与接口设计 · 3 小时

- **选读**　先读 MIT 6.031 的 Specifications，重点看前置条件、后置条件、调用者和实现者的责任。用 SWEBOK 第 1–3 章的需求、架构、设计目录补全视角。DDIA 第二版第 1–2 章选读架构取舍和非功能需求，第 5 章按需查接口演进。[MIT 6.031 · Specifications](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/) · [SWEBOK](https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics) · [DDIA 第二版](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781098119058/)
- **知识与验收**　需求到契约、内聚与耦合、状态归属、错误语义、兼容性。给一个查询接口增加结果字段，再改变已有字段的含义，分别判断哪些调用者会受影响，以及应在哪一层捕获错误。
- **案例选取**　追踪一条前端请求到本地桥接服务的调用，或用规则生成器与游戏引擎区分配置和执行。[Theseus 材料](#theseus) · [GAMEMods 材料](#gamemods)

## M2　测试、调试与版本控制 · 4 小时

- **选读**　MIT 6.031 的 Testing 选读输入空间划分、边界值和面向规格的测试。Missing Semester 选读调试课中的复现与观察、Git 课中的变更历史、质量课中的静态检查和自动测试。[MIT 6.031 · Testing](https://web.mit.edu/6.031/www/sp21/classes/03-testing/) · [Debugging and Profiling](https://missing.csail.mit.edu/2026/debugging-profiling/) · [Version Control and Git](https://missing.csail.mit.edu/2026/version-control/) · [Code Quality](https://missing.csail.mit.edu/2026/code-quality/)
- **知识与验收**　单元、集成和端到端测试，不变量、替身、最小复现、回归和变更审阅。给“允许多个同时生效的规则”设计一个普通用例、一个边界用例，指出哪项断言需要在真实宿主中验证。
- **案例选取**　用游戏版本记录比较 SQL 校验、Lua 模拟、玩家观察；或用同一小节比较乐谱解析、浏览器功能与试听。[GAMEMods 材料](#gamemods) · [Ariadne 材料](#ariadne)

## M3　并发、并行与性能 · 3 小时

- **选读**　先读 MIT 性能分析讲义，区分测量耗时、定位热点与选择优化。再从 Python 任务文档选读创建、等待、取消与超时；从 futures 文档对读线程池和进程池的使用条件及开销。[MIT · Debugging and Profiling](https://missing.csail.mit.edu/2026/debugging-profiling/) · [Python · Coroutines and Tasks](https://docs.python.org/3.12/library/asyncio-task.html) · [Python · concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html)
- **知识与验收**　I/O 等待与 CPU 计算、任务粒度、共享状态、并发上限、取消与背压。分别为“等待多个慢接口”和“重复运行独立数值计算”选择执行方式，指出加大并发后可能先耗尽的资源，以及你要测量的指标。
- **案例选取**　看筛选服务的并发上限，或沿等待模型期间的停止请求追一次取消。纯计算的并行开销直接用教材里的进程池例题。[EasyInternship 材料](#easyinternship) · [WechatBot 材料](#wechatbot)

## M4　分布式系统与可靠任务 · 4 小时

- **选读**　主读 DDIA 第二版第 9 章的部分失败与超时，再回第 8、10 章对照事务边界和一致性。MIT 6.5840 第 2 讲读 RPC 响应丢失的情形，第 8 讲读线性一致性的定义；想追问副本或跨库协调时再查第 6–7、11 讲。Temporal 只选读 Activity 的幂等要求。[DDIA 第二版](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781098119058/) · [MIT 6.5840 讲次与阅读安排](https://pdos.csail.mit.edu/6.5840/schedule.html) · [Temporal · Activity Definition](https://docs.temporal.io/activity-definition)
- **知识与验收**　超时、退避、幂等标识、重复消息、持久状态和恢复。画出“服务端未收到请求”和“服务端已完成、响应丢失”两条时序。若客户端看到同样的超时，什么操作可直接重做，什么操作必须先对账？
- **案例选取**　对读发送确认与草稿找回。共识和复制的故障模型直接用 MIT 的例题。[WechatBot 材料](#wechatbot) · [EasyInternship 材料](#easyinternship)

## M5　数据库、数据管线与可复现性 · 3 小时

- **选读**　DDIA 第二版第 8 章读事务，第 11–12 章选读批处理、事件顺序与派生数据。SQLite 文档选读读写事务、显式提交与回滚；按需查 WAL 的 checkpoint 和 UPSERT 的冲突目标。[DDIA 第二版](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781098119058/) · [SQLite · Transactions](https://sqlite.org/lang_transaction.html) · [WAL](https://sqlite.org/wal.html) · [UPSERT](https://www.sqlite.org/lang_upsert.html)
- **知识与验收**　业务主键、内容指纹、增量水位、事务边界、时区、来源与结果复现。让两个账号共享一个远端 ID，加入一条跨午夜记录，手算重复导入后的记录数和按日统计。再说出重算同一份报告需要保存的输入和版本。
- **案例选取**　用一组导入与统计测试核对手算结果，或追踪一个乐谱结论引用的源事件。[Aistory 材料](#aistory) · [Ariadne 材料](#ariadne)

## M6　应用安全、隐私与授权 · 2.5 小时

- **选读**　SWEBOK 第 13 章与 OWASP Top 10 用于定位访问控制、配置、依赖和日志风险。细读 OWASP 授权指南中的默认拒绝、最小权限、逐请求检查，再用 Gmail 权限表理解应用获得的授权范围。[SWEBOK](https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics) · [OWASP Top 10](https://top10.owasp.org/) · [OWASP 授权指南](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [Gmail 权限范围](https://developers.google.com/workspace/gmail/api/auth/scopes)
- **知识与验收**　身份、资源、关系、动作、撤销与信任边界。对同一用户换会话、同一会话换用户、请求等待期间撤权三种情形，各写出应检查的属性与执行时点。
- **案例选取**　对照任务所有者、来源会话和实际允许的外部操作。[WechatBot 材料](#wechatbot) · [EasyInternship 材料](#easyinternship)

## M7　打包、部署与运维 · 2.5 小时

- **选读**　Missing Semester 的发布课选读依赖、版本与交付。GitHub Actions 教程选读构建产物上传和任务间传递；容器部分用 Docker Compose Quickstart 的服务与卷示例理解状态去向。[MIT · Packaging and Shipping Code](https://missing.csail.mit.edu/2026/shipping-code/) · [GitHub Actions · 构建产物](https://docs.github.com/en/actions/tutorials/store-and-share-data) · [Docker Compose Quickstart](https://docs.docker.com/compose/gettingstarted/)
- **知识与验收**　构建输入、运行配置、依赖锁定、发行包、持久数据与恢复。为一次版本升级列出要替换的文件、要保留的用户数据，以及恢复成功时用户应重新看到什么。
- **案例选取**　检查安装包显式复制的配置，或对读两个独立产品的发布说明与附件。[Theseus 材料](#theseus) · [WechatBot 材料](#wechatbot)

## M8　Agent 工程基础与总体复盘 · 2 小时

- **选读**　MIT Agentic Coding 讲义与 Anthropic 的模式比较。选读任务拆分、工具选择、工作流与自主决策，再比较顺序、路由、并行和独立评审的适用条件。[MIT · Agentic Coding](https://missing.csail.mit.edu/2026/agentic-coding/) · [Anthropic · Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- **知识与验收**　任务规格、输入输出契约、依赖图、预算、人工确认与完成条件。为“依据原始材料提出一个可核验的结论”写一份任务说明，指定谁执行、谁复核、何时停止。指出一个适合固定流程的步骤和一个需要判断的步骤。
- **案例选取**　对读筛选流程中可以自动检查的条件，以及一条和声解释需要人工复核的原因。[EasyInternship 材料](#easyinternship) · [Ariadne 材料](#ariadne)

<a id="m9"></a>

## M9　Agent 工具调用、上下文与评估 · 6 小时

| 学习单元 | 必读范围 | 学完应能作出的判断 |
|---|---|---|
| 工具调用循环与宿主权限 · 2 h | ReAct 原论文的方法与一个行动—观察示例；MCP 2025-11-25 的初始化、能力协商、工具发现与调用。[ReAct](https://react-lm.github.io/) · [MCP 生命周期](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) · [工具规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) | 画一次调用时序，标出模型提出的动作、宿主的参数和权限检查、工具结果、错误与终止条件。说明“能发现工具”与“获准执行这次操作”分别取决于什么。 |
| 上下文与长任务恢复 · 2 h | 选读上下文工程中的动态取材、压缩与结构化笔记，再读长任务文章中的初始设置、进度记录与后续接手。[Context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) · [Long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | 分开模型当前看到的材料、持久任务状态、外部服务状态。假设写入后会话中断，列出接手者需要的来源引用、已完成步骤和待核实的副作用。 |
| 评估设计与重复试验 · 2 h | 读任务、试验、轨迹、最终结果与评分器的定义，以及多次试验指标。选读代码评分、人工评分和模型评分各自的适用范围。[Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 给虚构任务写成功、失败、应请人判断三种样本。区分多次尝试至少成功一次与每次均成功；同时记下调用成本、延迟和人工干预。 |

**综合验收**　设任务为“为一个虚构岗位保存一份供本人确认的草稿”。给 Agent 一项读工具和一项写工具，分别说明调用条件。让第一次写入响应丢失，再推演上下文压缩和任务重启。交一张评分表，能识别零份、一份、多份、写入错账号及误发送五种结果即可。实际案例可查阅本地与远端标识如何关联，以及授权在何处复查。[EasyInternship 材料](#easyinternship) · [WechatBot 材料](#wechatbot)

<a id="cases"></a>

## 案例材料索引

以下链接固定到排课时查看的源码版本。每次按知识问题取其中一项即可。

<a id="theseus"></a>

### Theseus

从前端请求追到主进程启动本地服务的位置，标明哪一步跨进程、哪一步只是导入模块。然后找出打包时显式复制 `persona_path.json` 的规则，只看文件名与去向即可。[前端请求](https://github.com/Sundance0604/Theseus/blob/71c07c61bd2947a4cfecc1181e42571ac71db989/src/api/claudeBridge.js) · [主进程入口](https://github.com/Sundance0604/Theseus/blob/71c07c61bd2947a4cfecc1181e42571ac71db989/electron/main.cjs) · [本地服务](https://github.com/Sundance0604/Theseus/blob/71c07c61bd2947a4cfecc1181e42571ac71db989/bridge-server/server.js) · [打包清单](https://github.com/Sundance0604/Theseus/blob/71c07c61bd2947a4cfecc1181e42571ac71db989/package.json)

<a id="wechatbot"></a>

### WechatBot

在 Violet 的 Agent 实现中找任务如何绑定所有者、来源与工作区，再读私聊和次级管理员用例。对每个预期结果都写出决定它的字段。[任务与会话](https://github.com/Sundance0604/wechatbot/blob/c2529f69bfe53a8e4955509fa54b447526f16b81/violet_wechat/violet/agent.py) · [私聊测试](https://github.com/Sundance0604/wechatbot/blob/c2529f69bfe53a8e4955509fa54b447526f16b81/violet_wechat/tests/test_private_conversations.py) · [次级管理员测试](https://github.com/Sundance0604/wechatbot/blob/c2529f69bfe53a8e4955509fa54b447526f16b81/violet_wechat/tests/test_secondary_admins.py)

沿 `stop`、`review_chat_delivery`、`delivery_allowed`、`deliver` 阅读。找出准备发送后再次检查的时刻，以及代码如何用数据库中的服务端消息标识确认结果。对照停止测试，留意调用发送器前后程序掌握的证据有何变化。[Violet 调度与发送](https://github.com/Sundance0604/wechatbot/blob/c2529f69bfe53a8e4955509fa54b447526f16b81/violet_wechat/violet/engine.py) · [停止与工具测试](https://github.com/Sundance0604/wechatbot/blob/c2529f69bfe53a8e4955509fa54b447526f16b81/violet_wechat/tests/test_stop_and_tools.py)

清简先在副本准备变更，由 `journal.py` 执行和恢复。圈出替换前持久化的信息、逐文件核对的位置和拒绝恢复的条件。随后对读同仓库两款产品实际提供的下载附件及说明。[清简准备流程](https://github.com/Sundance0604/wechatbot/blob/c2529f69bfe53a8e4955509fa54b447526f16b81/wechat_cleaner/cleaner/service.py) · [替换与恢复](https://github.com/Sundance0604/wechatbot/blob/c2529f69bfe53a8e4955509fa54b447526f16b81/wechat_cleaner/cleaner/journal.py) · [清简发布流程](https://github.com/Sundance0604/wechatbot/blob/c2529f69bfe53a8e4955509fa54b447526f16b81/.github/workflows/cleaner-release.yml) · [清简 v0.3.0 alpha](https://github.com/Sundance0604/wechatbot/releases/tag/cleaner-v0.3.0-alpha.1) · [Violet v0.8.1](https://github.com/Sundance0604/wechatbot/releases/tag/violet-v0.8.1)

<a id="aistory"></a>

### Aistory

先看唯一索引，再找增量同步遇到首条未变化记录时的停止条件。最后读两个短测试：一个只统计当前可见分支，一个让时区变化把活动移到另一天。[数据库约束](https://github.com/Sundance0604/Aistory/blob/9c56678de4d6839bf16f16bac7ae7cbeb786052b/gpt_activity/db.py) · [同步策略](https://github.com/Sundance0604/Aistory/blob/9c56678de4d6839bf16f16bac7ae7cbeb786052b/gpt_activity/sync.py) · [原始文件存储](https://github.com/Sundance0604/Aistory/blob/9c56678de4d6839bf16f16bac7ae7cbeb786052b/gpt_activity/storage.py) · [增量同步测试](https://github.com/Sundance0604/Aistory/blob/9c56678de4d6839bf16f16bac7ae7cbeb786052b/backend/tests/test_sync.py) · [导入与统计测试](https://github.com/Sundance0604/Aistory/blob/9c56678de4d6839bf16f16bac7ae7cbeb786052b/backend/tests/test_import_analytics.py)

<a id="gamemods"></a>

### GAMEMods

取“军事槽转为通配槽”一条规则，从生成脚本追到 SQL，结合 UI 读取与 Gameplay 更新的分工看一次换政体。再读版本 25、26、28 的记录：25 曾出现计数正确而加成不对，26 的相邻修复有玩家反馈，28 补充 `ReplacesAll` 后的实机复测仍待完成。[规则生成](https://github.com/Sundance0604/GAMEMods/blob/5b0b9572984e77d4e2c8bb2e3724a4601f7ef03f/文明6/自由共同体/tools/build.py) · [生成的规则](https://github.com/Sundance0604/GAMEMods/blob/5b0b9572984e77d4e2c8bb2e3724a4601f7ef03f/文明6/自由共同体/FreeCommunity_V2_1/Data/FreeCommunity.sql) · [UI 桥接](https://github.com/Sundance0604/GAMEMods/blob/5b0b9572984e77d4e2c8bb2e3724a4601f7ef03f/文明6/自由共同体/FreeCommunity_V2_1/Scripts/Bridge.lua) · [Gameplay](https://github.com/Sundance0604/GAMEMods/blob/5b0b9572984e77d4e2c8bb2e3724a4601f7ef03f/文明6/自由共同体/FreeCommunity_V2_1/Scripts/Gameplay.lua) · [版本与验证记录](https://github.com/Sundance0604/GAMEMods/blob/5b0b9572984e77d4e2c8bb2e3724a4601f7ef03f/文明6/说明文档.md)

用两个军事槽作边界用例，对照可自动检查的槽型变化和仍待实机确认的效果。[Lua 回归用例](https://github.com/Sundance0604/GAMEMods/blob/5b0b9572984e77d4e2c8bb2e3724a4601f7ef03f/文明6/自由共同体/tools/lua-runtime/cases.lua)

<a id="easyinternship"></a>

### EasyInternship

沿筛选服务看岗位、简历、条件、模型配置和评估版本如何进入缓存键。切到 Gmail 适配器，找本地草稿 ID、邮件头 `Message-ID` 与 Gmail 草稿 ID 的对应关系，以及前次创建结果未知时的查询分支。[筛选与缓存](https://github.com/Sundance0604/EasyInternship/blob/d29858a2a462cb27ea9a4baa84ea69a1c856f8dc/internship_agent/pipeline/screening_service.py) · [规则过滤](https://github.com/Sundance0604/EasyInternship/blob/d29858a2a462cb27ea9a4baa84ea69a1c856f8dc/internship_agent/pipeline/filter_engine.py) · [草稿组装](https://github.com/Sundance0604/EasyInternship/blob/d29858a2a462cb27ea9a4baa84ea69a1c856f8dc/internship_agent/mail/draft_builder.py) · [Gmail 适配器](https://github.com/Sundance0604/EasyInternship/blob/d29858a2a462cb27ea9a4baa84ea69a1c856f8dc/internship_agent/mail/gmail.py) · [草稿测试](https://github.com/Sundance0604/EasyInternship/blob/d29858a2a462cb27ea9a4baa84ea69a1c856f8dc/tests/test_gmail.py)

<a id="ariadne"></a>

### Ariadne

先看测试如何处理低音与移调，再读第 64 小节的验收记录。报告保留 E 大三和弦上层和 A 持续层两种同时可见的材料，也分别记录浏览器跳转、播放与人类签核情况。[MusicXML 音乐语义测试](https://github.com/Sundance0604/Ariadne/blob/eeed46e35db394610a60961422a061f3678f4ba5/tests/test_musicxml_analysis.py) · [拉威尔验收与谱例](https://github.com/Sundance0604/Ariadne/blob/eeed46e35db394610a60961422a061f3678f4ba5/reports/ravel-acceptance-20261026.md)
