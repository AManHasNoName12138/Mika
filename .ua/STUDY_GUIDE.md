# Mika 0.1.73 学习路线

[Mika](../README.md) 是一款 Android AI 助手。读源码时可以先跟着一句「下载这张表并计算平均值」走一遍，观察它如何从前台对话进入后台任务，最后把结果交回用户。

以下内容对应 [`study-notes` 的合并提交 `085ea2f7`](https://github.com/AManHasNoName12138/Mika/commit/085ea2f7d036bb6d91949d15e01db9d27bbe0f05)。可先看[图谱预览](preview.png)，或按[查看说明](README.md)打开交互图谱。

## 一条消息如何变成任务

```mermaid
flowchart TD
    Text["文字消息"] --> Desk["DeskLine.reply 与前台模型"]
    Desk -->|直接回复| Chat["聊天页"]
    Desk -->|调用派单工具| Dispatch["DeskToolExecutor"]
    Files["带附件的消息"] -->|dispatchFiles| Dispatch
    Dispatch -->|提交请求| Port["AppDeskTaskPort 创建子对话"]
    Port -->|注入的启动回调| Service["TaskService 接收启动请求"]
    Service --> Launch["TaskLaunchOps 协调排队与启动"]
    Launch --> Run["TaskRun 装配模型和工具"]
    Run --> Loop["AgentLoop"]
    Loop -->|选择下一步| Model["ModelCaller"]
    Model -->|返回回复或工具请求| Loop
    Loop -->|单个动作| Action["ActionExecutor 检查与确认"]
    Action --> Tools["ToolDispatcher 分发工具"]
    Tools -->|工具结果| Loop
    Dispatch -.->|登记任务| Front["FrontDesk 跟踪进度"]
    Run -.->|状态变化| Front
    Front -->|进展与结果| Chat
```

图中实线表示主要处理流程，虚线表示跟踪与通知。`FrontDesk` 负责会话中的任务跟踪，`TaskService` 是 Android 前台服务。两者通过任务端口和状态流联系。

| 想弄清的问题 | 建议从这里读起 |
| --- | --- |
| 普通文字和附件在哪里分流？ | 对比 [send](../app/src/main/java/com/wangzan101/mika/chat/ui/DeskChatOps.kt#L263) 与 [sendFiles](../app/src/main/java/com/wangzan101/mika/chat/ui/DeskChatOps.kt#L340)。附件走 [dispatchFiles](../app/src/main/java/com/wangzan101/mika/frontdesk/DeskTurns.kt#L201)，直接准备子任务。 |
| 谁决定何时派单？ | [DeskLine.reply](../app/src/main/java/com/wangzan101/mika/frontdesk/DeskTurns.kt#L157) 让前台模型回复。出现工具请求时，由 [callTool](../app/src/main/java/com/wangzan101/mika/frontdesk/DeskTurns.kt#L254) 调用前台执行器。[dispatch](../core/src/main/kotlin/com/wangzan101/mika/core/frontdesk/DeskToolExecutor.kt#L89) 检查用户原话并查重。 |
| 如何从核心层进入 Android？ | [AppDeskTaskPort](../app/src/main/java/com/wangzan101/mika/frontdesk/AppDeskTaskPort.kt#L116) 实现任务端口。[DeskRegistry](../app/src/main/java/com/wangzan101/mika/frontdesk/DeskRegistry.kt#L67) 注入启动回调，[TaskService.start](../app/src/main/java/com/wangzan101/mika/task/TaskService.kt#L453) 发出 Intent。 |
| 任务在哪里开始执行？ | 从 [onStartCommand](../app/src/main/java/com/wangzan101/mika/task/TaskService.kt#L163) 读到 [begin](../app/src/main/java/com/wangzan101/mika/task/TaskLaunchOps.kt#L62) 和 [run.execute](../app/src/main/java/com/wangzan101/mika/task/TaskLaunchOps.kt#L249)，再看 [工具装配与主循环启动](../app/src/main/java/com/wangzan101/mika/task/TaskRun.kt#L789)。 |
| 模型请求如何落到工具？ | [runStep](../core/src/main/kotlin/com/wangzan101/mika/core/agent/AgentLoop.kt#L506) 请求模型。符合条件的读操作可走 [parallelReads](../core/src/main/kotlin/com/wangzan101/mika/core/agent/AgentLoop.kt#L669)。单动作从 [executor.run](../core/src/main/kotlin/com/wangzan101/mika/core/agent/AgentLoop.kt#L720) 进入执行器，再由 [tools.execute](../core/src/main/kotlin/com/wangzan101/mika/core/action/ActionExecutor.kt#L392) 调用分发器。 |
| 为什么用户能看到进展？ | [派单完成回调](../app/src/main/java/com/wangzan101/mika/frontdesk/DeskRegistry.kt#L110) 开始跟踪任务。[follow](../core/src/main/kotlin/com/wangzan101/mika/core/frontdesk/FrontDesk.kt#L124) 观察状态，[deliver](../app/src/main/java/com/wangzan101/mika/chat/ui/DeskChatOps.kt#L389) 接收汇报。 |

## 架构分层

下表按图谱中的文件级节点统计。5,857 个文件各有一个主节点，另外列入 8 个工作流作业、3 个镜像构建阶段和 3 个 Compose 服务，共 5,871 个节点。类与函数通过所属文件定位。

| 架构层 | 节点数 | 主要职责 |
| --- | ---: | --- |
| 前台会话与 Android 界面 | 642 | MikaApp 装配应用服务，MainActivity 承载 Compose 界面。聊天、语音和电话入口可以派发后台任务，FrontDesk 跟踪进度并向会话汇报。 |
| 任务调度与运行记录 | 99 | TaskService 接收即时或定时任务，任务中心按会话排队并分配手机操作席位，TaskRun 管理执行和结果交付，运行记录用于重启后核对未完成的任务。 |
| 智能体与工具调度 | 215 | RunAssembler 按任务需求组合能力，AgentLoop 组织上下文并调用模型。ActionExecutor 检查动作，ToolDispatcher 校验参数并转交给具体工具。 |
| 设备与工具实现 | 595 | 通过无障碍服务、手机助手和虚拟屏读取并操作应用，为智能体提供网页浏览、沙箱命令、文件处理、多媒体和小应用等工具，并支持插件扩展。 |
| 操作安全与经验学习 | 168 | 执行动作前识别风险并核对用户授权，依据观察记录核查回答，再从任务结果、操作示范和经筛选的通知中提取记忆、技能与应用知识。 |
| 远程接入与配套程序 | 144 | 手机端通过任务 API、MCP 和消息渠道接收请求，电脑端 CLI 与飞书连接器可派发任务，网页控制台提供只读视图，自建中继或 Tailscale 提供远程连接。 |
| 内置资源与本地化 | 1,698 | 提供 Android 多语言文案、图标、服务配置和随包网页资源，以及核心模块加载的提示词、模型目录、应用知识与内置技能。 |
| 测试与行为评测 | 1,847 | 通过 JVM 单测、Android 设备测试、配套程序测试和兼容性自检验证各模块，评测器依据任务记录和屏幕证据核对场景结果。 |
| 指南与设计规格 | 390 | 收录中英文使用指南、开发说明、界面原型、OpenSpec 变更规格及许可声明，说明功能用法、实现约束与验收条件。 |
| 构建与部署 | 73 | 管理 Gradle 构建、资源生成和发布脚本，通过 GitHub Actions 运行检查并打包 APK，使用 Docker Compose 和反向代理部署 Go 中继。 |

## 15 步源码导览

每一步都能在查看器中定位到相同的文件。以下链接指向本分支的源码。

### 1. 认识 Mika 的分工

Mika 0.1.73 是一款 Android 助手，用户在聊天里交代任务，Mika 可以在独立屏幕上操作应用。对照 README 和 Gradle 配置看两个模块的分工，app 负责界面与设备接入，core 负责对话、智能体和工具调度。

[README.md](../README.md) → [architecture.md](../docs/dev/architecture.md) → [settings.gradle.kts](../settings.gradle.kts) → [app/build.gradle.kts](../app/build.gradle.kts)

### 2. 从启动进入聊天

沿 AndroidManifest.xml 找到应用入口。MikaApp 创建会话、设备和模型等共享服务，MainActivity 承载 Compose 界面，聊天页通过 ConversationStore 读取保存的对话。

[AndroidManifest.xml](../app/src/main/AndroidManifest.xml) → [MikaApp.kt](../app/src/main/java/com/wangzan101/mika/MikaApp.kt) → [MainActivity.kt](../app/src/main/java/com/wangzan101/mika/ui/MainActivity.kt) → [ConversationStore.kt](../app/src/main/java/com/wangzan101/mika/chat/ConversationStore.kt)

### 3. 跟进一条文字消息

用户发来“下载这张表并计算平均值”时，DeskChatOps 按会话排队，轮到这条消息就调用 DeskTurns.kt 中的 DeskLine.reply。DeskBrain 结合历史和前台提示词生成回复，需要派单时通过 ReplyContext.callTool 调用 DeskToolExecutor。

[DeskChatOps.kt](../app/src/main/java/com/wangzan101/mika/chat/ui/DeskChatOps.kt) → [DeskTurns.kt](../app/src/main/java/com/wangzan101/mika/frontdesk/DeskTurns.kt) → [DeskBrain.kt](../core/src/main/kotlin/com/wangzan101/mika/core/frontdesk/DeskBrain.kt) → [front_desk.md](../core/src/main/resources/prompts/roles/front_desk.md) → [DeskToolExecutor.kt](../core/src/main/kotlin/com/wangzan101/mika/core/frontdesk/DeskToolExecutor.kt)

### 4. 把请求交给后台

DeskToolExecutor 核对用户原话，再调用 DeskTaskPort.dispatch，由 Android 端的 AppDeskTaskPort 创建子会话。若用户直接附上表格，DeskLine.dispatchFiles 会调用 dispatchWithFiles，先准备子会话工作区里的文件。两条路径都通过 DeskRegistry 注入的回调调用 TaskService.start。

[DeskTools.kt](../core/src/main/kotlin/com/wangzan101/mika/core/frontdesk/DeskTools.kt) → [DeskTaskPort.kt](../core/src/main/kotlin/com/wangzan101/mika/core/frontdesk/DeskTaskPort.kt) → [AppDeskTaskPort.kt](../app/src/main/java/com/wangzan101/mika/frontdesk/AppDeskTaskPort.kt) → [DeskRegistry.kt](../app/src/main/java/com/wangzan101/mika/frontdesk/DeskRegistry.kt)

### 5. 决定任务何时启动

TaskService 接收启动指令，TaskLaunchOps.kt 按会话和并发上限决定排队或启动 TaskRun.execute。任务第一次操作手机时才向 PhoneSeats 申请名额。浏览网页和运行沙箱命令都不占手机操作名额。

[TaskService.kt](../app/src/main/java/com/wangzan101/mika/task/TaskService.kt) → [TaskLaunchOps.kt](../app/src/main/java/com/wangzan101/mika/task/TaskLaunchOps.kt) → [TaskQueueOps.kt](../app/src/main/java/com/wangzan101/mika/task/TaskQueueOps.kt) → [TaskRun.kt](../app/src/main/java/com/wangzan101/mika/task/TaskRun.kt) → [PhoneSeats.kt](../app/src/main/java/com/wangzan101/mika/task/PhoneSeats.kt)

### 6. 为任务装配工具

TaskRun 先准备模型和提示词，再调用 RunToolStage.kt 中的 assembleTools。RunAssembler 根据任务来源和权限筛选可用能力，RunAgentStage.kt 中的 assembleAgent 把模型、工具和运行记录接入 AgentLoop。

[RunPrepStages.kt](../app/src/main/java/com/wangzan101/mika/task/RunPrepStages.kt) → [RunToolStage.kt](../app/src/main/java/com/wangzan101/mika/task/RunToolStage.kt) → [RunAssembler.kt](../core/src/main/kotlin/com/wangzan101/mika/core/assembly/RunAssembler.kt) → [RunAgentStage.kt](../app/src/main/java/com/wangzan101/mika/task/RunAgentStage.kt)

### 7. 跟随智能体的一轮决策

AgentLoop 通过 ChatModel 请求模型给出下一步，把工具结果带回后续轮次，直到任务结束。等待期间，RunInbox 接收补充说明、回答和确认，TaskState 让界面区分运行中、等待用户和已结束等状态。

[AgentLoop.kt](../core/src/main/kotlin/com/wangzan101/mika/core/agent/AgentLoop.kt) → [ModelCaller.kt](../core/src/main/kotlin/com/wangzan101/mika/core/agent/ModelCaller.kt) → [ChatModel.kt](../core/src/main/kotlin/com/wangzan101/mika/core/model/ChatModel.kt) → [RunInbox.kt](../core/src/main/kotlin/com/wangzan101/mika/core/run/RunInbox.kt) → [TaskState.kt](../core/src/main/kotlin/com/wangzan101/mika/core/agent/TaskState.kt)

### 8. 检查并执行动作

AgentLoop 把模型提出的工具调用交给 ActionExecutor 检查，涉及用户确认时由 ConfirmationGate 核对授权范围。获准执行后，ToolDispatcher 查找工具声明、校验参数，再调用对应的 AgentTool。

[ActionExecutor.kt](../core/src/main/kotlin/com/wangzan101/mika/core/action/ActionExecutor.kt) → [OperationGuards.kt](../core/src/main/kotlin/com/wangzan101/mika/core/safety/guard/OperationGuards.kt) → [ConfirmationGate.kt](../core/src/main/kotlin/com/wangzan101/mika/core/safety/gate/ConfirmationGate.kt) → [ToolDispatcher.kt](../core/src/main/kotlin/com/wangzan101/mika/core/tool/ToolDispatcher.kt) → [AgentTool.kt](../core/src/main/kotlin/com/wangzan101/mika/core/tool/AgentTool.kt)

### 9. 查看工具如何操作设备

手机工具通过 ScreenPort 读取界面和执行手势，AndroidScreen 在虚拟屏上核对动作后的变化。回到表格任务，WebCapability 提供网页下载，SandboxCapability 提供工作区和运行 Python 的环境。

[PhoneCapability.kt](../core/src/main/kotlin/com/wangzan101/mika/core/cap/phone/PhoneCapability.kt) → [ScreenPort.kt](../core/src/main/kotlin/com/wangzan101/mika/core/screen/uistate/ScreenPort.kt) → [AndroidScreen.kt](../app/src/main/java/com/wangzan101/mika/cap/phone/a11y/AndroidScreen.kt) → [WebCapability.kt](../core/src/main/kotlin/com/wangzan101/mika/core/cap/web/WebCapability.kt) → [SandboxCapability.kt](../core/src/main/kotlin/com/wangzan101/mika/core/cap/sandbox/SandboxCapability.kt)

### 10. 追溯回答的依据

工具取回网页、文件或命令输出后，EvidenceLedger 保存观察内容，AnswerSources 据此查找回答中事实的来源。RunRecordStore 把 RunEvent 写入 events.jsonl，便于回看计算过程。任务结束后，RunLearning 还可以从成功的做法中起草技能。

[EvidenceLedger.kt](../core/src/main/kotlin/com/wangzan101/mika/core/safety/verify/EvidenceLedger.kt) → [AnswerSources.kt](../core/src/main/kotlin/com/wangzan101/mika/core/safety/verify/AnswerSources.kt) → [RunEvent.kt](../core/src/main/kotlin/com/wangzan101/mika/core/run/record/RunEvent.kt) → [RunRecordStore.kt](../app/src/main/java/com/wangzan101/mika/record/RunRecordStore.kt) → [RunLearning.kt](../app/src/main/java/com/wangzan101/mika/task/RunLearning.kt)

### 11. 把结果送回会话

任务派出后，FrontDesk.track 按任务编号跟踪状态，ReportPolicy 筛选需要汇报的进展、确认请求和结果。当前入口按顺序接收汇报，入口离线时由 DeskNotifier 把结束信息和交付物写回原会话。

[FrontDesk.kt](../core/src/main/kotlin/com/wangzan101/mika/core/frontdesk/FrontDesk.kt) → [ReportPolicy.kt](../core/src/main/kotlin/com/wangzan101/mika/core/frontdesk/ReportPolicy.kt) → [DeskNotifier.kt](../app/src/main/java/com/wangzan101/mika/frontdesk/DeskNotifier.kt)

### 12. 从电脑发起请求

电脑端 mika_cli.py 可通过 HTTP 提交任务，RemoteTaskApi 解析请求，RemoteTaskHub 按令牌限制查询和控制范围。外部 AI 也可通过 McpDeskTools 和 ExternalDesk 进入手机端的同一条会话队列，继续跟进任务。

[mika_cli.py](../companions/mika/scripts/mika_cli.py) → [RemoteTaskApi.kt](../core/src/main/kotlin/com/wangzan101/mika/core/remote/RemoteTaskApi.kt) → [RemoteTaskHub.kt](../app/src/main/java/com/wangzan101/mika/task/RemoteTaskHub.kt) → [McpDeskTools.kt](../core/src/main/kotlin/com/wangzan101/mika/core/mcp/McpDeskTools.kt) → [ExternalDesk.kt](../core/src/main/kotlin/com/wangzan101/mika/core/remote/ExternalDesk.kt)

### 13. 用单测核对派单流程

先看 DeskChatOpsTest 如何覆盖附件派单失败，再看 DeskToolExecutorTest 如何验证原话核对规则。接着看任务延迟登记时能否跟踪、智能体能否执行首次工具调用，以及同一条汇报能否只送达一次。

[DeskChatOpsTest.kt](../app/src/test/java/com/wangzan101/mika/chat/ui/DeskChatOpsTest.kt) → [DeskToolExecutorTest.kt](../core/src/test/kotlin/com/wangzan101/mika/core/frontdesk/DeskToolExecutorTest.kt) → [AppDeskTaskPortTest.kt](../app/src/test/java/com/wangzan101/mika/frontdesk/AppDeskTaskPortTest.kt) → [AgentLoopTest.kt](../core/src/test/kotlin/com/wangzan101/mika/core/agent/AgentLoopTest.kt) → [FrontDeskTest.kt](../core/src/test/kotlin/com/wangzan101/mika/core/frontdesk/FrontDeskTest.kt)

### 14. 在真机评测表格任务

打开 web-sandbox-csv-mean.json，查看下载 CSV、用 Python 计算 Age 列均值并保留两位小数的要求。沿 EvalRunTest 找到执行入口，再看 RecordedEvidence 如何从运行记录重建观察内容，对照 Scoring 理解评测结果。

[eval/README.md](../eval/README.md) → [web-sandbox-csv-mean.json](../eval/tasks/web/web-sandbox-csv-mean.json) → [EvalRunTest.kt](../app/src/androidTest/java/com/wangzan101/mika/eval/EvalRunTest.kt) → [RecordedEvidence.kt](../core/src/main/kotlin/com/wangzan101/mika/core/eval/RecordedEvidence.kt) → [Scoring.kt](../core/src/main/kotlin/com/wangzan101/mika/core/eval/Scoring.kt)

### 15. 对照本地检查与 CI

提交改动前，可用 tools/check.sh 分别检查 core、CLI、Android 应用和 Go 中继。GitHub Actions 在拉取请求和推送到 main 时调用同一脚本，Android 作业还会构建调试包、编译设备测试并运行 Lint。

[check.sh](../tools/check.sh) → [ci.yml](../.github/workflows/ci.yml)

## 用测试核对理解

可以先预测结果，再打开对应的测试看断言。

| 场景 | 回归测试 |
| --- | --- |
| 派单内容与用户原话不符 | [dispatchRejectsUnverifiedWords](../core/src/test/kotlin/com/wangzan101/mika/core/frontdesk/DeskToolExecutorTest.kt#L104) |
| 相同任务还在执行时再次派单 | [dispatchSameWordsTwiceReturnsExistingTask](../core/src/test/kotlin/com/wangzan101/mika/core/frontdesk/DeskToolExecutorTest.kt#L145) |
| 任务数达到并发上限 | [queuedWhenParallelLimitReached](../app/src/test/java/com/wangzan101/mika/frontdesk/AppDeskTaskPortTest.kt#L259) |
| 工具参数不合法 | [badArgsReturnStructuredError](../core/src/test/kotlin/com/wangzan101/mika/core/tool/ToolDispatcherTest.kt#L129) |

完整的开发资料见[项目开发文档](../docs/dev/README.md)。各项检查由 [tools/check.sh](../tools/check.sh) 统一定义。图谱中的 `calls` 包含静态推断，排查实际行为时请结合源码和测试。详见[分析报告](analysis-report.json)。
