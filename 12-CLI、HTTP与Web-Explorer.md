# CLI、HTTP 与 Web Explorer

## 同一份 Atlas Package，面向不同的人说不同的话

Atlas 不应把原始领域对象 JSON 直接扔给用户，然后要求每位开发者、架构师、运维人员和 AI 自己拼图。它应以同一份可审计 Package 为底座，提供不同粒度、不同安全边界的入口：

~~~
CLI：构建、检查和离线自动化
HTTP：受控的机器查询接口
Web Explorer：帮助人类从故事进入证据
专家源码查看：受显式开关和 Workspace 白名单约束
~~~

这些入口都不改变 Package 的语义。它们只能查询角色化视图、解析已命名场景，或在授权下读取已有的受控源码归档。

## CLI

CLI 命令的第一参数是动词。当前提供 extract、scenario、observe 三个命令。

### extract：从受控 Workspace 生成 Package

~~~powershell
atlas extract --workspace C:\atlas-private\workspace.yaml --package-id package:orders:2026-08-20 --source-revision 4e9c2f1
~~~

必填参数：

| 参数 | 含义 |
| --- | --- |
| --workspace | 私有 Atlas Workspace YAML 的路径。 |
| --package-id | 本次 Package 的稳定身份。 |
| --source-revision | 可选；默认 working-tree。建议 CI 传入 commit SHA 或不可变构建版本。 |

extract 的过程是：

1. 读取 Workspace，取得项目身份、源码根、排除项、Manifest、源归档位置、Convention Profile 和命名场景；
2. 读取 Intent Manifest；
3. 通过 ServiceLoader 发现已安装的 SourceFactsAnalyzer；
4. 运行通用/可选框架分析器；
5. 用设计解析器把 Facts、Intent、Content 组合为 Atlas Package；
6. 保存 Package，并报告节点、关系、事实与每个分析器的 Coverage。

CLI 不硬编码“项目一定是 Spring/Axon/JPA”。如果 classpath 只含 starter-jvm，就只会发现 JVM/Maven 通用事实；若需要 Spring、Axon、JPA，必须明确安装包含相应 adapter 的 starter 或依赖。未安装 adapter 表示能力未安装，不表示被分析工程没有使用该框架。

### scenario：解析已经命名的配置场景

~~~powershell
atlas scenario --workspace C:\atlas-private\workspace.yaml --package-id package:orders:2026-08-20 --scenario-id scenario:production
~~~

它读取已保存 Package 中的 ConfigurationScenario，输出：

- Profile 与场景身份；
- 每个组件的 ACTIVE、EXCLUDED、UNRESOLVED 状态及理由；
- 每个注入点的候选和 selected Bean；
- 每条可关联静态调用的有效分派状态、实现方法和声明 Advisor；
- 注入歧义、无候选等诊断。

它不会读取当前操作系统环境变量，不会连接配置中心，不会启动 Spring 应用。若你期待的是生产容器的真实状态，应使用受控 Runtime Overlay，而不是误用 scenario 命令。

### observe：叠加运行态观测

~~~powershell
atlas observe --workspace C:\atlas-private\workspace.yaml --package-id package:orders:2026-08-20
~~~

observe 只有在 Workspace 的 runtime.enabled 为 true 且 observationFiles 非空时才会执行。它通过 ServiceLoader 发现选定的 RuntimeSignalProvider，读取受控、已脱敏的信号，编译为 Runtime Overlay，然后保存回同一 Package 身份的文件存储。

当前已提供 Axon 离线观测链路。其他运行态适配器（包括最终所需的 Spring Runtime Adapter）应以同样的最小权限、脱敏、证据 URI 和时间戳原则接入。不要把生产日志全文、事件 payload、异常堆栈或凭据扔进 observationFiles。

### CLI 错误与退出语义

命令帮助、未知命令或非法参数会给出明确用法；业务输入不合法、Package 不存在、运行态未启用、所需 provider/analyzer 未安装等错误以非零退出。CI 应把非零退出视为“未生成可信产物”，而不是继续发布一个陈旧 Package。

## HTTP：角色化查询，而不是原始 Package 泄露

Atlas HTTP Router 是无框架、仅 GET 的路由器。JDK HttpServer、Spring Web 或其他服务器可将请求适配到它，但 URL、JSON 形状和错误语义保持一致。默认 JSON content type 为 UTF-8。

| 路由 | 返回 | 目的 |
| --- | --- | --- |
| GET /health | 服务状态与 API 版本 | 存活检查。 |
| GET /api/v1/packages/{packageId}/overview | AtlasViewSummary | Package 总览。 |
| GET /api/v1/packages/{packageId}/business | BusinessAtlasView | 业务概念、规则、事件和用例的叙事视图。 |
| GET /api/v1/packages/{packageId}/operations | OperationsAtlasView | 运维相关资产与运行态健康摘要。 |
| GET /api/v1/packages/{packageId}/expert | ExpertAtlasView | 资产、关系、证据和源码引用的专家视图。 |
| GET /api/v1/packages/{packageId}/assets/{assetId} | ExpertAtlasView.AssetDetail | 一个资产的详细关系与证据；方法代码资产还包含 `functionContracts`（输入、输出及已证明的参数/返回值流）。 |
| GET /api/v1/packages/{packageId}/scenarios/{scenarioId} | ScenarioResolution | 解析已命名的配置场景。 |
| GET /api/v1/packages/{packageId}/assets/{assetId}/source | SourceFile | 已授权的 Workspace 工程源码或本地 source JAR 片段。 |

其中 source 路由不是默认开放。服务必须以 --enable-expert-source 明确启动；它只会在 Workspace 已声明的项目根/源码根和受控 sourceArchives 中定位 Package 已知资产。即使开放后，它也只接受 Package 已知 assetId，不会接收任意文件路径，因此不能成为“读取服务器任意源码文件”的接口。

同理，scenario 路由只接受 Package 内已有 scenarioId。HTTP 客户端不能在 query 参数里注入一份临时 Profile、明文 secret 或任意 classpath 来迫使服务器重新推演。

### HTTP 错误语义

| 状态 | 代码示例 | 含义 |
| --- | --- | --- |
| 400 | INVALID_REQUEST | id/path 不合法。 |
| 404 | PACKAGE_NOT_FOUND、ASSET_NOT_FOUND、SOURCE_NOT_FOUND | 请求对象不存在或不可用。 |
| 404 | VIEW_NOT_FOUND、ROUTE_NOT_FOUND | 路由或角色视图不支持。 |
| 405 | METHOD_NOT_ALLOWED | 只支持 GET。 |
| 409 | EXPERT_SOURCE_DISABLED、SCENARIO_QUERY_DISABLED | 功能需服务管理员显式开启。 |
| 500 | INTERNAL_ERROR | 服务器无法完成查询；不暴露内部异常文本。 |

HTTP 返回的是角色化 DTO，不是 AtlasPackage 原始 JSON。这样既能减轻客户端的理解负担，也能阻止客户端绕过 EvidenceVisibility、源代码白名单和隐私策略。

## 启动本地/内网查询服务

~~~powershell
atlas-server --workspace C:\atlas-private\workspace.yaml --port 8080
~~~

默认绑定本机回环地址，输出角色化 JSON，开放命名场景解析但不开放源码。需要审查源码时：

~~~powershell
atlas-server --workspace C:\atlas-private\workspace.yaml --port 8080 --enable-expert-source
~~~

开启前先确认 sourceArchives 仅指向团队认可、版本匹配且不含秘密的 source JAR。不要把这个服务直接暴露到公网上；认证、网络边界、访问日志与传输加密由承载它的部署环境负责。

## Web Explorer：帮助人类从问题进入证据

Web 层应只调用上述角色化 HTTP API，而不是自己扫描源码、读取 Workspace 或重新实现图谱推理。推荐的用户体验是：

1. 首页先让用户选择“理解业务”“追踪一个操作”“诊断运行状态”“专家审计”；
2. 业务视图用 Context、Aggregate、Domain Primitive、规则、事件和用例讲故事；
3. 操作详情依次呈现输入、guard、前置条件、调用/值流、输出、效果、失败和源码证据；
4. Spring 调用详情显式选择一个命名 Scenario，分别展示静态调用、候选 Bean、selected Bean、实际实现与未决原因；
5. 专家页面才展示 asset id、relation kind、evidence locator、Coverage 和原始 JSON 细节；
6. 运行态信息一定显示采集时间、采样范围、环境/场景指纹和脱敏说明。

这不是“给同一张图换颜色”。不同读者需要不同认知入口，但每个摘要都必须能回到同一条证据链。

## 供 AI 使用 HTTP 的协议

如果一个 AI 通过 Atlas HTTP 解答问题，应遵守：

- 先访问 overview 或相关角色视图，再请求单一 asset 细节；
- 回答时区分 declaration、source fact、scenario resolution、runtime observation；
- 说“生产实际”前必须存在合适时间与范围的 Runtime Overlay；
- source 路由不可用时，不要推测文件内容；
- 对 UNRESOLVED、PARTIAL、FAILED coverage 直接报告原因与缺失证据；
- 不将 HTTP 读取到的 expert-only 定位、私有 Workspace 路径或任何脱敏边界外的数据复制到低权限输出。

这样 CLI、HTTP、Web 和 AI 的差异只是交互方式，而不是可信度标准的差异。
