# 扩展 Atlas：SPI 与适配器

## Atlas 不应只认识作者预先想到的框架

一个面向所有 Java 工程的解释系统，如果只能理解 Spring、Axon、JPA，就会很快在真实企业项目面前失效：团队常常有自研 command bus、遗留 RPC、规则工具、消息封装、ORM、配置中心、代码生成器和运行态指标协议。

但扩展不能意味着“任何模块都能往图里塞一段 JSON”。那会让不同项目对 CALLS、规则、Bean、运行态成功的解释不一致，最终又回到不可相信的文档。

Atlas 的扩展原则是：

~~~
技术 Adapter 只声明它能证明的 Facts
      ↓
统一的 DesignAtlasResolver 负责归一化为资产与关系
      ↓
角色视图负责按证据和权限解释

业务语义扩展用注解 Intent
运行态扩展用 RuntimeSignalProvider
存储/HTTP 扩展通过公开端口组合
~~~

## 扩展类型一览

| 你要扩展什么 | 正确入口 | 不能做什么 |
| --- | --- | --- |
| 新框架的源码事实 | SourceFactsAnalyzer | 直接生成 Business View 或假装业务语义。 |
| 团队私有业务声明 | 新注解 + AtlasIntent + 文档/处理逻辑 | 只加元注解就声称所有属性已被理解。 |
| 运行态离线/只读信号 | RuntimeSignalProvider | 直接把原始日志、payload、secret 存入 Package。 |
| Package 存储 | AtlasPackageRepository | 绕过 stable id、schema 与原子写入约定。 |
| 受控 HTTP 资源 | AtlasExpertSourceHttpQuery / AtlasScenarioHttpQuery | 接收任意服务器路径或任意用户配置。 |

## 编写 SourceFactsAnalyzer

### 先定义“事实”，而不是先定义图

分析器的输入是 AnalysisRequest，输出是 AnalyzerContribution。它的责任是回答“从我所读取的输入，哪些事情是技术上可验证的？”例如一个自研 RPC adapter 可以可靠输出：

- 服务接口类型；
- 方法上声明的 RPC route；
- 客户端调用点与协议方法；
- 请求/响应 Java 类型；
- 超时、重试配置的源码注解；
- 源码定位和分析覆盖情况。

它不应直接输出“这是支付领域的关键服务”“调用一定成功”“这条 RPC 会选择生产集群”。这些需要 Intent、Configuration Scenario 或 Runtime Overlay。

### 必须提供的对象

~~~java
public interface SourceFactsAnalyzer {
    AnalyzerDescriptor descriptor();
    AnalyzerContribution analyze(AnalysisRequest request);
}
~~~

建议把 analyzer id 设计为稳定命名空间，例如 organization-rpc-source。descriptor 应表明版本、能力与可用性；每次 analyze 都应返回一个 CoverageReport，即使结果是 NOT_APPLICABLE、PARTIAL 或 FAILED。

AnalyzerContribution 中的每条 SourceFact 应有：

| 要素 | 原因 |
| --- | --- |
| 稳定 fact id | 支持增量比较、去重和诊断引用。 |
| analyzer id | 让读者知道是哪个 adapter 得出的结论。 |
| FactKind | 使用受控事实类别；若需要新类别，要先进行领域 schema 演进。 |
| subject | 被描述的稳定技术主体。 |
| AtlasValue 属性 | 结构化而非模糊字符串，且可安全序列化。 |
| Evidence | 文件/构件/运行导出的定位、版本、来源、可见性。 |

### 覆盖率不是装饰

每个分析器都必须告诉 Atlas 本次分析是否 COMPLETE、PARTIAL、FAILED 或 NOT_APPLICABLE，并提供人能理解的 summary。

| 状态 | 使用时的解释 |
| --- | --- |
| COMPLETE | 在该 adapter 声明的范围内成功完成；不是“整个系统没有未知”。 |
| PARTIAL | 部分文件、语法、依赖或规则无法解析；结果可用但必须显示缺口。 |
| FAILED | 分析器未能生成可信事实；不得沉默降级。 |
| NOT_APPLICABLE | 当前项目没有可分析输入或该框架能力不相关。 |

例如一个 Spring adapter 找不到 JavaCompiler、一个 RPC adapter 缺失 proto schema、一个 JPA adapter 无法解析生成实体，都应留下 Coverage/diagnostic，而不是回传空列表让用户误以为“没有任何 Bean/RPC/实体”。

### ServiceLoader 注册

让 CLI、Maven Plugin 和 starter 自动发现 adapter，需要在 adapter artifact 中注册：

~~~
META-INF/services/
  io.github.vicliu624.explicitarchitecture.atlas.analysis.spi.SourceFactsAnalyzer
~~~

文件内容为实现类的完整名称。不要在 Atlas CLI 核心硬编码新 adapter；那会破坏“按需依赖框架”的模块边界。

### 一个正确的扫描流程

1. 验证 request 中项目根、允许的 source roots、排除路径和范围；
2. 只读取获准的文件，不越过 Workspace/Plugin 的边界；
3. 用 AST、编译器模型、公开 metadata 或受控解析器提取事实；
4. 为每项事实保留 evidence；
5. 将无法识别的语法/外部类型/动态行为记为 diagnostic 或 PARTIAL；
6. 输出排序稳定的 Facts/内容引用；
7. 以 fixture 项目测试正例、歧义、错误输入、秘密脱敏和确定性。

## 设计团队私有 Atlas 注解

如果通用注解不足以表达你们的领域语言，可设计一个新的源码期注解：

~~~java
@Documented
@AtlasIntent(AtlasIntentKind.DOMAIN_CONSTRAINT)
@Retention(RetentionPolicy.SOURCE)
@Target(ElementType.METHOD)
public @interface CreditLimitGuard {
    String id();
    String businessMeaning();
}
~~~

处理器会发现它并把属性写入 Intent Manifest。但这只是“被收集”，不是“被完整解释”。完整扩展至少还要做：

1. 选择合适的 AtlasIntentKind，不创建含义模糊的万能类别；
2. 明确 id、target、必填字段、默认值和版本策略；
3. 在处理器/CI 中补充你的校验，或接受只做开放收集的边界；
4. 在 DesignAtlasResolver 的可扩展映射/后续 schema 中定义它如何成为具体资产/关系；
5. 在 Wiki 写清成功/失败语义、示例、反例、隐私规则；
6. 为 Manifest、解析结果和用户视图写测试。

如果不完成第 4 至第 6 步，新的注解最多是一条可见声明，不能让 Atlas 自动作出你期望的领域解释。把这一点写进团队规范，可以避免“标了注解但图里没有意义”的失望。

## 编写 RuntimeSignalProvider

RuntimeSignalProvider 是运行态能力的通用入口：

~~~java
AtlasId id();
RuntimeSignalBatch read(WorkspaceRuntime runtime);
~~~

它适合对接离线导出、只读管理 API、受控 Agent 或监控快照。它不能直接让运行态 adapter 把任意框架对象塞给核心。

一个高质量 Provider 的输出应包括：

- 一次明确 capturedAt；
- 每条信号的稳定 signalId；
- 技术事件/处理器/目标的可匹配标识；
- 已白名单化的属性；
- Evidence（导出文件、受控 API 响应摘要或 agent 批次 URI）；
- 不能关联、被脱敏或被过滤的说明。

随后 RuntimeOverlayCompileUseCase 只在静态图中确实存在证据关系时把信号关联到 Atlas asset。无法关联的信号应变成诊断，而不是错误地记在名称相似的组件上。

注册 RuntimeSignalProvider 同样使用 ServiceLoader；Workspace runtime.providers 可按 provider id 选择已安装能力。没有选择值时，CLI 可以发现所有已安装 Provider，但部署策略应避免在生产环境意外启用不必要采集。

## 模块与发布边界

一个 adapter artifact 的依赖应该被隔离：

| Artifact 类型 | 可以依赖 | 不应反向依赖 |
| --- | --- | --- |
| atlas-source-xxx | analysis SPI、领域模型、所需框架的源码/metadata API | CLI、HTTP、Web、业务工程运行入口。 |
| atlas-runtime-xxx | application API、领域模型、受控框架 runtime API | UI 或未授权生产控制 API。 |
| starter-xxx | 对应 adapter 与基础 starter | 所有可选框架的大而全依赖。 |
| 核心/应用 API | 领域模型、SPI | 任意可选框架。 |

这样普通 Java 用户只引用 starter-jvm；Spring 用户才引用 starter-spring；需要全套能力的用户才选择 starter-full。模块结构本身就是 Atlas “架构边界可解释”的一部分。

## 扩展验收清单

在发布一个新的 adapter/注解/Provider 前，确认：

- 是否能清楚说出它读取什么、绝不读取什么？
- 每一个输出结论能否回到明确 Evidence？
- 无法分析时是否会生成 Coverage/diagnostic 而不是静默空结果？
- 是否把技术事实和业务意图分开？
- 是否避免把框架依赖泄漏到 core/default CLI？
- 是否支持确定性输出与稳定 id？
- 是否在文档中说明版本、兼容、秘密、权限和场景边界？
- 是否有最小 fixture、歧义 fixture、失败 fixture 与安全 fixture？

只有通过这份清单的扩展，才会增加 Atlas 的解释能力，而不是增加另一种不可验证的噪声。
