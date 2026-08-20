# 公共接口与嵌入式 API

## 先区分：稳定边界、内部实现与数据模型

Atlas 的实现中当然有很多 public class 和 record，但“public”不等于鼓励所有用户直接 new 一个实现类。对宿主项目、插件作者、HTTP/UI 组合根和 AI 集成而言，真正应该依赖的是本章列出的**公开接口边界**与稳定领域记录。

选择接口而非实现的原因不是教条：Atlas 必须允许文件存储、对象存储、数据库、不同 Web 框架、不同技术适配器并存，而不让使用者复制核心推理逻辑。

~~~
调用者 / CLI / HTTP / Web
        │ 只依赖 Application API
        ▼
Build、Query、Scenario、Runtime Overlay 等用例接口
        ▼
核心实现与领域模型
        ▲
分析器、存储、运行态 Provider 等 Adapter/SPI
~~~

本章逐一解释当前所有公开 interface（包括 AtlasValue 这种 sealed 数据接口）的输入、输出、正确使用方式和不应承担的职责。

## Application API：使用 Atlas，而不是重写 Atlas

### AtlasBuildUseCase

方法：AtlasPackage build(AtlasBuildRequest request)

它是“把明确输入构造成一份 Atlas Package”的应用用例入口。输入 AtlasBuildRequest 至少携带 Package id、项目 id、项目根、source revision、Convention Profile、Intent Bundle、Content Bundle、源码根、排除路径以及可选场景；输出是已归一化、带 Coverage 和诊断的 AtlasPackage。

调用者应：

- 在 CLI、Maven Plugin 或 CI 组合根中构造明确请求；
- 提供稳定的 sourceRevision，避免不可重现快照；
- 将实现发现的 SourceFactsAnalyzer 列表显式传入组合根；
- 保存输出前检查 Coverage 和 diagnostics。

调用者不应：

- 让 Web 请求直接触发任意工程扫描；
- 在 build 之后偷偷修改图或删除诊断；
- 以运行时观测替代静态输入。

默认实现是 DefaultAtlasBuildService；它协调分析、解析、存储，而不是对外暴露一套可随意拼装的 Graph API。

### AtlasPackageQueryUseCase

方法：Optional<AtlasPackage> findById(AtlasId packageId)

它按稳定 Package id 读取一个**已经生成**的 Package。Optional 表示“没有这个 Package”是可预期查询结果，不是底层存储自动抛出的异常。HTTP 服务和角色化 view service 应依赖这个接口，而不是了解文件目录、对象存储 key 或数据库 schema。

它不代表“查询最新版本”。若需要最新版本策略，应由上层以版本索引/发布约定实现，并最终仍解析到一个明确 Package id。

### AtlasPackageRepository

方法：

~~~java
void save(AtlasPackage atlasPackage);
Optional<AtlasPackage> findById(AtlasId packageId);
~~~

这是持久化端口。文件系统、对象存储、数据库都可以实现它。实现必须保证：

- Package id 是读取身份；
- 写入与读取使用一致的序列化 schema；
- 不把私有 Workspace、明文 secret、机器路径等无意间写入 Package；
- 失败时不把半写入快照伪装成完整 Package；
- 并发、覆盖、版本保留策略有明确部署级约定。

Repository 不负责重新分析源码、合并运行态、渲染 HTTP 或猜测业务语义。

### AtlasRoleViewQueryUseCase

方法：

~~~java
Optional<AtlasViewSummary> findOverview(AtlasId packageId);
Optional<BusinessAtlasView> findBusinessView(AtlasId packageId);
Optional<OperationsAtlasView> findOperationsView(AtlasId packageId);
Optional<ExpertAtlasView> findExpertView(AtlasId packageId);
Optional<ExpertAtlasView.AssetDetail> findExpertAssetDetail(AtlasId packageId, AtlasId assetId);
~~~

这是 HTTP、桌面端、Web 前端和 AI 的**唯一解释入口**。它把同一 Package 组装为不同受众视图：

| 返回类型 | 读者 | 内容取向 |
| --- | --- | --- |
| AtlasViewSummary | 所有人 | Package 身份、覆盖率、计数与入口摘要。 |
| BusinessAtlasView | 业务/产品/新成员 | Context、概念、规则、事件、用例的叙事。 |
| OperationsAtlasView | 运维/支持 | 运行态健康、风险、受影响目标和建议动作。 |
| ExpertAtlasView | 开发/架构/审计 | 资产、关系、证据、源码引用和未决诊断。 |
| AssetDetail | 深入单一资产 | 入/出关系、运行观察、可见证据与受控源码引用。 |

调用者不得绕过它自行扫描源码、读取 Axon 存储、推断投影落点，或将“没有运行态数据”解释成“运行成功”。原因是这些行为会绕过权限、证据、Coverage 和安全边界。

### ConfigurationScenarioResolveUseCase

方法：ScenarioResolution resolve(AtlasPackage atlasPackage, ConfigurationScenario scenario)

输入是一个静态 Package 和其中/与其一致的一份命名场景；输出包含：

- 每个 ComponentDefinition 的条件状态和理由；
- 每个 InjectionPoint 的候选/选中 Bean 与诊断；
- 每条相关 CALLS 的 ScenarioInvocationResolution；
- 场景总体诊断。

它的职责是将“可能 Bean 图”投影为一个受控场景下的**有效候选图**。它不是 Spring ApplicationContext 的替代品，也不读取本机环境、配置中心、秘密或网络。有关结果状态和 Runtime Overlay 的边界见第 11 章。

### RuntimeOverlayCompileUseCase

方法：RuntimeOverlayCompileResult compile(RuntimeOverlayCompileRequest request)

该接口把一个静态 Package 与一批已经脱敏的 RuntimeSignal 进行确定性关联，输出：

- RuntimeOverlay；
- 对资产的 RuntimeAssetHealth 评估；
- 无法关联、冲突或不安全输入的诊断。

调用者应让框架 runtime adapter 先把专用导出映射为通用 RuntimeSignal，再调用此接口。它不会直接依赖 Axon、Spring、JDBC 或任何监控 SDK。没有静态图证据可关联的信号不应被硬绑到某个资产。

### RuntimeSignalProvider

方法：

~~~java
AtlasId id();
RuntimeSignalBatch read(WorkspaceRuntime runtime);
~~~

这是运行态适配器的发现端口。id 是 provider 的稳定身份，也是 Workspace 中 runtime.providers 选择它的值；read 接收私有 Workspace runtime 配置，返回通用、已脱敏的信号批次。

实现通过 ServiceLoader 安装在各自 adapter artifact 中。CLI/Server 只依赖该接口，不能直接依赖 Axon、未来 Spring 或任意框架 reader。

一个正确 Provider 必须：

- 只读取 Workspace 显式允许的来源；
- 删除 payload、token、异常全文、连接串等敏感信息；
- 为每条信号提供可审计 Evidence；
- 如实记录 capture time 和能力边界；
- 不发起会改变业务状态的调用。

## 核心归一化边界

### DesignAtlasResolver

方法：DesignAtlasResolution resolve(FactBundle facts, IntentBundle intents, ContentBundle content)

技术分析器只产生 Facts，不能自行制造业务节点或解释视图；Intent 处理器只产生声明；DesignAtlasResolver 是允许把两者归一为类型化资产与关系的核心边界。

输入：

| 输入 | 含义 |
| --- | --- |
| FactBundle | 从 JVM、Maven、Spring、Axon、JPA 等获得、可证据化的技术事实。 |
| IntentBundle | 编译期显式声明的业务/契约意图。 |
| ContentBundle | 可控内容引用与源码归档元数据，不等于任意本机文件读取。 |

输出 DesignAtlasResolution 应含设计图、解析诊断与任何需要上层保存的信息。实现必须保持确定性：同一输入顺序不同也应产生同一逻辑结果；无法匹配的 Intent 或冲突事实应变成诊断，而不是静默猜测。

该接口位于 application-core，因为它是 Atlas 的核心组装规则。绝大多数宿主项目不需要替换它；替换意味着改变 Atlas 的解释语义，应以严格兼容测试和版本策略对待。

## 领域模型接口

### ArchitectureAsset

方法：

~~~java
AssetMetadata metadata();
AssetKind kind();
default AtlasId id();
default String name();
default Map<String, AtlasValue> attributes();
default List<Evidence> evidence();
~~~

它是 Atlas 图中所有节点的公共根。它只统一身份、名称、结构化属性和证据；具体资产仍由各自类型表达，例如 DomainConstraint、DomainEvent、ComponentDefinition、InjectionPoint、ConfigurationScenario、CodeElement、Projection。

不要把 ArchitectureAsset 当成“万能 JSON 节点”并只根据 kind 分支处理。正确做法是按具体类型读取其强类型字段，同时使用共同 metadata/evidence 进行导航和审计。

### AtlasValue

这是一个 public sealed interface，而不是供第三方随意实现的 SPI。它限制可序列化属性值为：

| 子类型 | 工厂方法 | 用途 |
| --- | --- | --- |
| Text | AtlasValue.text | 文本。 |
| Decimal | AtlasValue.decimal | BigDecimal 数值。 |
| Bool | AtlasValue.bool | 布尔。 |
| Values | AtlasValue.values | 有序/不可变值列表。 |
| ObjectValue | AtlasValue.object | 键非空的属性对象。 |

采用 sealed 类型而非 Map<String, Object>，是为了让分析器、文件序列化、HTTP 和 Web 对同一个字段有一致类型约定。外部代码应使用工厂方法或允许的嵌套 record，不应试图扩展新的 subtype；若需要新语义，使用明确资产类型、适配器协议或演进后的 schema，而非把任意对象塞进属性 Map。

## 分析与框架 SPI

### SourceFactsAnalyzer

方法：

~~~java
AnalyzerDescriptor descriptor();
AnalyzerContribution analyze(AnalysisRequest request);
~~~

这是技术事实分析器的核心扩展接口。JVM、Maven、Spring、Axon、JPA 以及组织私有框架都可实现它。

- descriptor 提供稳定 analyzer id、版本/能力等描述，使 Package Coverage 能说明“谁分析了什么”；
- analyze 接收受控 AnalysisRequest，输出 AnalyzerContribution：CoverageReport、SourceFact 列表、可选内容引用和诊断。

实现者必须只输出能够由技术输入证明的 Facts，且每条 Fact 都要有稳定 id、subject、结构化属性、Evidence 和来源版本。不要在 analyzer 中直接创建 BusinessConcept、OperationContract 或面向 Web 的 DTO；那会跨越事实与解释的边界，导致不同 adapter 的语义无法统一。

ServiceLoader 注册是插件安装协议的一部分。没有 ServiceLoader 元数据的实现即使能编译，也不会被 CLI/Plugin 自动发现。

### AxonRuntimeObservationReader

方法：AxonRuntimeObservationBatch read()

这是 Axon runtime adapter 内部暴露的专用读取端口。它读取一个受控、已脱敏的 Axon 运行态观察批次；随后由 AxonRuntimeSignalMapper 归一为 RuntimeSignalBatch，再交给 RuntimeOverlayCompileUseCase。

宿主项目通常不应直接把它实现为“连接生产 Axon 存储并拉所有事件”的接口。正确实现应是离线导出读取器或经过授权的只读采集器，并保证不包含事件原始 payload、认证信息或未经脱敏的异常细节。

## HTTP 组合边界

### AtlasExpertSourceHttpQuery

方法：Optional<ExpertAtlasView.SourceFile> findSource(AtlasId packageId, AtlasId assetId)

它给 HTTP Router 一个受控的专家源码查询能力。输入是 Package id 和图中已知 asset id，输出是可选 SourceFile。它故意不接受任意路径、URL 或 SourceLocator，以防 Web 客户端借由该接口读取服务器任意文件。

服务器组合根可用 Workspace 声明的 sourceArchives 实现它。Router 只有在管理员显式启用 expert source 后才注入此接口；为空时请求得到 409，而不是绕过策略。

### AtlasScenarioHttpQuery

方法：Optional<ScenarioResolution> resolve(AtlasId packageId, AtlasId scenarioId)

它给 HTTP Router 提供“读取 Package 中已命名场景并解析”的能力。输入没有 properties、profiles、classpath 或文件路径参数，这一设计防止客户端把敏感或任意环境配置提交到服务端。找不到 Package 或场景时返回 Optional.empty，由 Router 映射为清晰 404。

## 常用记录：接口之间传递的不是无结构 JSON

为了让嵌入式调用者不迷路，以下记录最常随接口出现：

| 记录 | 作用 |
| --- | --- |
| AtlasId | 稳定、受校验的身份值。 |
| AtlasPackage | Manifest、DesignAtlas、Facts、Intents、Content、可选 RuntimeOverlay、diagnostics 的不可变快照。 |
| AtlasBuildRequest | 构建用例的全部受控输入。 |
| FactBundle / SourceFact | 技术事实集合及每项事实。 |
| IntentBundle | 编译器处理出的声明集合。 |
| Evidence / SourceLocator / SourceRange | “为何相信它、在哪里看到它”的定位链。 |
| ComponentDefinition / InjectionPoint / ConfigurationScenario | Spring 可能图和场景输入。 |
| ScenarioResolution / ScenarioInvocationResolution | 场景下 Bean、注入与调用分派结果。 |
| RuntimeSignalBatch / RuntimeOverlay / RuntimeObservation | 受控运行态输入与叠加结果。 |
| 各 Role View | 为 HTTP/Web/AI 定义的受众化读取模型。 |

嵌入 Atlas 时，优先从这些强类型记录和公开接口开始；不要反序列化文件后用字符串键猜字段，也不要将内部 Default 类视为永久 API 承诺。

## 选择哪个接口

| 你的目标 | 应用接口 |
| --- | --- |
| 从工程/CI 构建一份 Package | AtlasBuildUseCase。 |
| 保存或读取 Package | AtlasPackageRepository / AtlasPackageQueryUseCase。 |
| 给 UI、HTTP、AI 输出解释 | AtlasRoleViewQueryUseCase。 |
| 在命名配置下解释 Spring Bean/调用 | ConfigurationScenarioResolveUseCase。 |
| 把已脱敏运行态信号叠加到设计图 | RuntimeOverlayCompileUseCase。 |
| 新增一个运行态来源 | RuntimeSignalProvider。 |
| 新增一个源码/技术分析器 | SourceFactsAnalyzer。 |
| 在 HTTP 层安全提供源码或场景 | AtlasExpertSourceHttpQuery / AtlasScenarioHttpQuery。 |

遵循这一边界，Atlas 可以作为库嵌入任何 Java 工程，而不迫使工程知道 Atlas 的存储细节、框架 adapter 实现或解释算法内部结构。
