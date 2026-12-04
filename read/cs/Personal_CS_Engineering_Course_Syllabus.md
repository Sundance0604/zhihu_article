# 个人计算机工程速通 · 逐课阅读大纲

[总计划](Personal_CS_Engineering_Fast_Track.md)保留完整教材目录、知识优先级和进度表。本篇回答每次学习时的三个问题：读哪一段原文、用它解释什么现象、怎样知道自己读懂了。M0–M8 共 25 小时，M9 为 6 小时 Agent 进阶，M10 为 6 小时运行环境与量化系统专题，总计 37 小时。完成 M7 后可优先进入 M10。列出的章节均为选读范围，单次学习可止于能回答验收题的位置。

## M0　知识诊断与阅读方法 · 1 小时

**完整讲义**　[第 0 课（M0）：怎样理解一个软件问题，以及怎样判断自己已经学会](lessons/M0_Knowledge_Diagnosis_and_Reading_Method.md)。讲义逐步解释概念与测试代码，附诊断题和可填写的知识现状表。

- **选读**　浏览 CS2023 报告里的 SE、PDC、DM、SEC 四个知识领域，用章节标题定位旧知识。再浏览 SWEBOK 的需求、设计、测试与运维目录，区分一个问题属于哪个环节。[CS2023 报告](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm) · [SWEBOK 分章目录](https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics)
- **知识与验收**　从接口、并发、事务、授权、重试五个词中任选三个。每个词给出一个适用条件、一个反例、一种观察结果的方法。能举例但说不清条件的主题标记为待补。
- **案例选取**　抽看一条测试断言和一段产品说明，判断它们各自能支持什么结论。[Ariadne 材料](#ariadne)

## M1　软件架构与接口设计 · 3 小时

**完整讲义**　[第 1 课（M1）：软件架构与接口设计](lessons/M1_Software_Architecture_and_Interface_Design.md)。从需求和契约展开到抽象、不变量、模块与状态，进一步讨论错误、兼容性与架构取舍，附真实调用链和完整设计练习。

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


<a id="m10"></a>

## M10　Linux、虚拟化与量化交易系统 · 6 小时

**学习次序**　完成 M7 后优先学习本模块，再按兴趣进入 M8–M9。沿用 M3–M6 的并发、故障、事务与授权概念，本模块把它们用于运行环境和金融系统。五个单元共 6 小时，读不熟的系统概念时可适当延长。每个单元只选一项验收，已有能力标 S 后直接进入下一项。


### 教材主线与课程大纲

先用教材建立框架，再按各单元的教程核对当前软件行为。下表给的是定位范围，6 小时预算只取与验收题直接相关的段落；完整读完这些章可另行增加时间。已核对作者或出版社公开目录，教材正文按本人可用版本阅读。

| 单元 | 教材或课程 | 具体选读与用途 |
|---|---|---|
| M10.1 | William Shotts，《The Linux Command Line》，纸质第 3 版；作者另提供免费网络版。[作者入口](https://linuxcommand.org/tlcl.php) · [第 3 版目录](https://nostarch.com/linux-command-line-3e) | 主读第 2、4–7、9–11 章中路径、命令、重定向、展开、权限、进程和环境的相关段落。第 14 章包管理按需查。版本不同先按章名定位。 |
| M10.2 | Brian Ward，《How Linux Works》第 3 版。[出版社目录](https://nostarch.com/howlinuxworks3) | 第 17 章重点读 17.1 虚拟机、17.2 容器；查第 4 章的文件系统与挂载。用 Microsoft WSL 文档补充 Windows 上的实际层次。 |
| M10.3 | 《How Linux Works》第 3 版，与 MIT Missing Semester 命令行课。[详细目录](https://nostarch.com/download/samples/HLW3rd_DTOC.pdf) · [MIT 讲义](https://missing.csail.mit.edu/2026/command-line-environment/) | 第 6–8 章选读服务启动、日志、任务、用户、进程和资源；第 9–10 章只取网络配置与服务。MIT 的远程机器和终端复用器部分作为一次学习会的大纲。 |
| M10.4 | Ernest P. Chan，《Quantitative Trading: How to Build Your Own Algorithmic Trading Business》第 2 版。[Wiley 目录](https://www.wiley.com/en-us/quantitative-trading-how-to-build-your-own-algorithmic-trading-business-2nd-edition-p-9781119800071) | 第 4 章只读运行设施；第 5 章主读自动执行系统、模拟测试、交易成本和预期偏离。用 Freqtrade 的实时循环与回测文档对应到具体软件。 |
| M10.5 | Chan 同书，第 3、6 章。[Wiley 目录](https://www.wiley.com/en-us/quantitative-trading-how-to-build-your-own-algorithmic-trading-business-2nd-edition-p-9781119800071) | 第 3 章选择回测常见偏差，第 6 章选择风险管理中的模型与软件风险。用未来数据扰动测试和输入陈旧标记检验自己的理解。 |

教材层次与官方文档配合使用。Shotts 负责 Shell 使用的连贯解释，Ward 解释服务与环境的组成，Chan 解释研究到执行的工程问题；WSL、Docker、Freqtrade 文档负责版本相关的设置和运行约束。

### M10.1　Linux 系统与 Shell · 1.5 小时

**教程选读**

- MIT 的 Shell 入门选读导航、路径、文件与目录权限；Command-line Environment 选读 Arguments、Streams、Environment variables、Return codes、Signals、Customizing the Shell。把一条命令看成带参数、输入流、环境与退出状态的程序。[Introduction to the Shell](https://missing.csail.mit.edu/2026/course-shell/) · [Command-line Environment](https://missing.csail.mit.edu/2026/command-line-environment/)
- Microsoft 的跨文件系统文档选读 File storage and performance、View your current directory in Windows File Explorer。识别 Linux 自己的文件系统与挂载的 Windows 盘，理解工具和文件所在位置。[Working across file systems](https://learn.microsoft.com/en-us/windows/wsl/filesystems)

| 深度 | 知识点 | 应能作出的判断 |
|---|---|---|
| P0 | 根目录、主目录、相对路径、工作目录、挂载点 | 同名文件可能存在于不同文件系统；相对路径随当前目录变化。 |
| P0 | UID/GID、用户组、读写执行权限、sudo | 解释普通用户、容器进程与文件所有者的关系，定位权限错误。 |
| P0 | PATH、环境变量、Shell 初始化与引号 | 解释交互终端能运行而服务找不到程序的原因，识别参数被意外拆分。 |
| P0 | 标准输入/输出/错误、管道、重定向、退出状态 | 区分日志输出和程序成功，判断管道中需要检查哪一步的失败。 |
| P0 | 进程、信号、前后台任务、终端会话 | 根据进程和会话的关系判断关终端后的行为。 |
| P1 | apt、系统软件包与 Python 依赖 | 找出依赖由系统、镜像还是 Python 环境提供。 |
| P2 | 内核源码与系统机制的实现细节 | 遇到明确的底层故障时再定位。 |

**案例与验收**　读 Freqtrade 启动脚本的工作目录假设、环境检查和退出条件，再对照研究 Compose 的 `user` 与 `working_dir`。解释“找不到配置”“目录不可写”“命令未找到”三个错误分别先查哪里。可用临时文件推演，素材见[运行环境材料](#quant-environment)。

### M10.2　虚拟机、WSL 与容器 · 1 小时

**教程选读**　Microsoft 的版本比较选读 Comparing WSL 1 and WSL 2，Docker 的容器介绍选读 What a container is 和镜像概念，Bind mounts 选读只读挂载及宿主路径。Python venv 只读开头的环境用途。[WSL 架构](https://learn.microsoft.com/en-us/windows/wsl/compare-versions) · [Docker 容器](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) · [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) · [venv](https://docs.python.org/3/library/venv.html)

| 深度 | 技术与知识 | 隔离、共享与持久化问题 |
|---|---|---|
| P0 | VMware、Hyper-V、KVM 等虚拟机 | 虚拟硬件上运行客体系统，辨认宿主与客体的文件和网络。 |
| P0 | WSL 2 | Linux 内核运行于托管虚拟机，发行版文件系统与 Windows 挂载盘有不同路径。 |
| P0 | Linux 容器、镜像、bind mount、volume | 容器共享所在 Linux 环境的内核；读写层与挂载数据有不同生命周期。 |
| P0 | Conda、venv | 管理软件依赖与解释器环境，权限和网络仍受所在系统控制。 |
| P1 | Docker Desktop 后端、镜像 tag 与 digest | 画清实际后端；可移动的 tag 与内容标识提供不同的版本保证。 |
| P2 | 虚拟机管理、容器内核隔离的实现 | 有平台开发需求再展开。 |

**案例与验收**　画 Windows、WSL 或 Docker Desktop 后端、容器、Python 程序的关系图，按实际配置填写容器宿主。分别标出研究源码只读挂载和公共行情目录可写挂载。推演删除并重建容器后，源码、数据和临时文件各在哪里。[运行环境材料](#quant-environment)

### M10.3　服务器与远程运维 · 1 小时

**教程选读**　Missing Semester 的 Remote Machines、Terminal Multiplexers，OpenSSH 手册的连接目的地、密钥认证与本地端口转发。Docker 选读端口发布与重启策略。systemd 作为 P1 读 service 的启动、退出和重启语义，WSL 使用时先核对是否启用。[MIT 命令行环境](https://missing.csail.mit.edu/2026/command-line-environment/) · [OpenSSH](https://man.openbsd.org/ssh) · [Docker 端口发布](https://docs.docker.com/engine/network/port-publishing/) · [重启策略](https://docs.docker.com/engine/containers/start-containers-automatically/) · [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) · [WSL systemd](https://learn.microsoft.com/en-us/windows/wsl/systemd)

| 深度 | 知识点 | 应能作出的判断 |
|---|---|---|
| P0 | 本机、VPS、云服务器；SSH 密钥与主机身份 | 知道命令在哪台机器执行，以及登录和服务进程各由谁管理。 |
| P0 | tmux、后台进程、服务生命周期 | 区分会话保持、进程重启和主机重启后的恢复。 |
| P0 | IP、端口、localhost、防火墙、端口映射 | 解释容器内部监听地址和宿主暴露地址；远端的 localhost 指向远端。 |
| P0 | CPU、内存、磁盘、日志、数据更新时间 | 选择 `ps`、`top`、`df`、`du`、`ss` 或容器状态作初步诊断。 |
| P1 | systemd、定时任务、Nginx 反向代理 | 根据一次任务或长期服务选择生命周期管理方式。 |
| P2 | Kubernetes 与集群运维 | 出现多节点长期运维需求时再学。 |

**案例与验收**　根据 Freqtrade 的宿主回环端口映射推演 SSH 本地转发。若“网页打不开”，按客户端、宿主映射、容器监听和应用日志逐层提问。若容器显示运行但行情停止更新，指出还缺哪个业务指标。可用纸面时序或 WSL 临时服务完成，无需购买服务器。[运行环境材料](#quant-environment)

### M10.4　量化交易系统架构 · 1.5 小时

**教程选读**　Freqtrade Basics 选读 terminology、Bot execution logic、Backtesting / Hyperopt execution logic。Docker Quickstart 选读 Monitoring the bot、Database 和 Updating freqtrade with docker。Backtesting 选读 Assumptions made by backtesting，核对成交与时序假设。[Freqtrade Basics](https://www.freqtrade.io/en/stable/bot-basics/) · [Docker Quickstart](https://www.freqtrade.io/en/stable/docker_quickstart/) · [Backtesting](https://www.freqtrade.io/en/stable/backtesting/)

| 深度 | 知识点 | 应能作出的判断 |
|---|---|---|
| P0 | 市场数据、策略信号、风控、执行、订单状态、持仓账本 | 画出逻辑职责及数据流，标出需要持久化的状态。 |
| P0 | K 线闭合、事件时间、决策时点、成交时点 | 列出生成信号时可知的信息，核对成交发生的条件。 |
| P0 | Backtest、Freqtrade dry-run、Live Trading | 对照历史输入、实时公共输入、模拟成交和交易所确认各自的证据。 |
| P0 | 新建、已提交、部分成交、撤单中、完成、结果未知 | 用通用订单时序解释资金、订单和成交的关系。具体实现再查对应适配器。 |
| P1 | 费用、滑点、最小数量、资金费率、模拟撮合假设 | 识别账本中的单位、扣费时点和约束。 |
| P2 | 高频低延迟、交易所微观结构与专用撮合器 | 有明确交易研究需求再深入。 |

**案例与验收**　分别画 Freqtrade dry-run 和 cypto-quant 的入口与数据流。前者按本机启动脚本定位模拟交易循环，后者从 `collect.py` 到 `engine.py` 定位公共数据与历史模拟账本。研究容器的 `observe.py` 是公共行情归档入口。用一根已闭合 K 线和下一次模拟成交，说明两套引擎各自怎样定义决策与执行。[研究系统材料](#quant-research)

### M10.5　交易系统可靠性与风险控制 · 1 小时

**教程选读**　Freqtrade Lookahead analysis 读 Introduction、How does the command work、Examples、Caveats。看它如何比较基线与切片回测，理解信号覆盖不足时的漏检风险。把 M4 的超时与对账、M5 的时间语义用于本节。[Lookahead analysis](https://www.freqtrade.io/en/stable/lookahead-analysis/)

| 深度 | 知识点 | 应能作出的判断 |
|---|---|---|
| P0 | 行情陈旧、缺口、时钟偏差、多源时间差 | 为停止使用输入定义可观察条件，解释进程心跳为何不够。 |
| P0 | 提交结果未知、幂等标识、部分成交、撤单竞态 | 依据交易场所支持的订单查询和标识规则恢复，先核对订单与成交。 |
| P0 | 持久状态、订单/成交/持仓对账、重启 | 列出恢复时必须重新确认的余额、持仓、未完成订单及最后处理事件。 |
| P0 | 头寸和保证金上限、资金约束、停止新开仓 | 区分停止建仓、撤销挂单和处理已有风险敞口需要的动作。 |
| P0 | 因果时间、费用与资金费率核算、数据完整性 | 让未来输入变化不改写过去的决定，检查余额和成交对应关系。 |
| P1 | API 最小权限、版本固定、恢复演练 | 用 M6–M7 的方法审阅教学配置和回滚方案。 |
| P2 | 实盘执行与交易场所专项规则 | 单独研究并验证，当前练习以公共数据和模拟账本完成。 |

**案例与验收**　从五种故障选两种口头诊断：行情陈旧、下单响应丢失、只成交部分、重启后账本不一致、未来数据影响过去信号。说清检测证据、允许的下一步和仍待确认的状态。对读研究引擎里的资金不足、费用、未来数据扰动测试；`lookahead-analysis` 用于 Freqtrade 策略，研究引擎用自己的因果测试验证。[研究系统材料](#quant-research)

**综合产出**　一页运行环境图、一张两套系统的模式比较表、一张两种故障的诊断记录。各自写明来源、观察结果和未验证处。当前编写课程时只读核对文件，教学中的演示留待学习时执行。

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

<a id="quant-environment"></a>

### Freqtrade 本机运行环境

已只读核对本机 WSL 中 Freqtrade 根目录的 `docker-compose.yml` 与 `scripts/start_dry_run.sh`。Compose 使用 Freqtrade stable 镜像和 dry-run 启动参数，发布宿主回环端口，并把策略、配置、数据、日志、数据库分别挂载。启动脚本会检查模式和配置，再执行公共行情预检与启动请求。选择镜像标签时同时核对实际版本，日后学习前复查本机文件。[运维流程记录](https://github.com/Sundance0604/cypto-quant/blob/b1d6fdf2176189e263fd95822c728810a67f0b9b/OPERATIONS.zh-CN.md)

教材讨论的运行状态须在学习时重新观察。本次只读了脚本与 Compose 的教学字段。上述本机文件独立存在，研究仓库中的运维文档为它们提供背景。

<a id="quant-research"></a>

### cypto-quant 私人研究系统

以下是经读取核对的私人库文件链接，访问需拥有仓库权限。课程引用文件用途与检验问题。回测收益和运行报告有各自的样本与环境条件。

| 文件材料 | 阅读时要回答的问题 | 对应单元 |
|---|---|---|
| [compose.research.yml](https://github.com/Sundance0604/cypto-quant/blob/b1d6fdf2176189e263fd95822c728810a67f0b9b/compose.research.yml) | 镜像固定到 digest 后，UID/GID、工作目录、只读源码和可写行情目录各有什么作用？启动入口实际执行哪个模块？ | M10.1–3 |
| [requirements.lock](https://github.com/Sundance0604/cypto-quant/blob/b1d6fdf2176189e263fd95822c728810a67f0b9b/requirements.lock) · [pyproject.toml](https://github.com/Sundance0604/cypto-quant/blob/b1d6fdf2176189e263fd95822c728810a67f0b9b/pyproject.toml) | 固定依赖版本和声明支持范围各承担什么责任？如何核对镜像实际安装版本？ | M10.2 |
| [collect.py](https://github.com/Sundance0604/cypto-quant/blob/b1d6fdf2176189e263fd95822c728810a67f0b9b/src/quantlab/collect.py) · [test_data.py](https://github.com/Sundance0604/cypto-quant/blob/b1d6fdf2176189e263fd95822c728810a67f0b9b/tests/test_data.py) | 公共 GET 白名单、翻页推进、输入哈希检查怎样保护数据来源？ | M10.4–5 |
| [observe.py](https://github.com/Sundance0604/cypto-quant/blob/b1d6fdf2176189e263fd95822c728810a67f0b9b/src/quantlab/observe.py) | 采集失败、源时间、行情陈旧与盘口时间差怎样记录？一个“可用于研究”的标记还依赖哪些完整性条件？ | M10.3、5 |
| [engine.py](https://github.com/Sundance0604/cypto-quant/blob/b1d6fdf2176189e263fd95822c728810a67f0b9b/src/quantlab/engine.py) | 模拟持仓、费用、资金费率与排队成交按什么时序更新？ | M10.4–5 |
| [test_engine.py](https://github.com/Sundance0604/cypto-quant/blob/b1d6fdf2176189e263fd95822c728810a67f0b9b/tests/test_engine.py) | 资金不足、数量向下取整、费用一次扣除与未来数据扰动分别约束什么？ | M10.5 |

研究 Compose 虽采用 Freqtrade 的容器镜像，入口被指定为 `python -m quantlab.observe`。阅读时按入口确定业务职责。原 Freqtrade dry-run 使用框架交易循环及其模拟数据库，cypto-quant 的历史模拟由独立研究引擎管理。两套系统的账本、时序假设和验证结果分别核对。
