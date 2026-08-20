# Spring Bean、配置场景与有效调用

## 你看到 gateway.charge() 时，真正的问题才刚开始

在普通 Java 代码里，下面这一行已经足以让静态调用图画出一条边：

~~~java
gateway.charge(orderId, amount);
~~~

但在 Spring 系统里，这行代码不是答案，只是问题的入口。

- gateway 是字段、构造器参数、方法参数、局部变量，还是一次动态查找？
- 它声明为接口时，RemoteGateway、LocalGateway、MockGateway 哪个会成为 Bean？
- prod Profile、payment.gateway 属性、classpath 中的 starter、自动配置条件会怎样改变集合？
- 多个候选出现后，是 Qualifier、beanName、Primary、集合注入、Optional、Provider 还是启动失败决定结果？
- 被注入的是目标对象、JDK Proxy、CGLIB Proxy，还是带事务、缓存、重试、安全、异步拦截器的对象？
- 自定义 Condition、BeanDefinitionRegistryPostProcessor、ImportSelector、FactoryBean 或测试替身是否改变了它？

如果 Atlas 把静态 CALLS 边直接写成“实际调用了 RemoteGateway#charge”，它就会在最需要可信度的地方撒谎。

因此 Atlas 把 Spring 解释建模为四层证据，而非一张“万能调用图”。

~~~
1. 源码声明图：可能有哪些组件、注入点、条件、静态调用？
2. 命名配置场景：在一组明确 Profile/属性/classpath 下，哪些候选可被静态规则选中？
3. 有效调用推演：静态 receiver 是否能连接到唯一注入点、唯一 Bean 和唯一局部实现方法？
4. 运行态 Overlay：某个真实 ApplicationContext 在某时间实际注册、选择、代理和执行了什么？
~~~

这四层必须同时显示其来源和边界。层 2 不是层 4；层 4 的一次观察也不改写层 1 的设计事实。

## 当前实现已经做了什么

Atlas 的 Spring Source Facts Analyzer 是一个可选 Maven 适配器。它从生产 Java 源码提取 Spring 声明，而不把 Spring 依赖带入核心模块。

### 组件和 Bean 定义

当前可识别的来源包括：

- stereotype 组件，例如 Component、Service、Repository、Controller 等；
- 配置类中的 Bean 工厂方法；
- Bean 的名称、候选/声明类型、scope、Primary、Qualifier；
- 配置类和 Bean 方法上叠加的激活条件；
- 工厂方法的参数依赖；
- 声明的 AOP Advisor 候选。

每项组件进入 Atlas 后都是 ComponentDefinition，并通过 DEFINES_BEAN 等关系连接到其源码类型或工厂方法。它不只是一个字符串 beanName；至少要携带 candidateType、declaredType、scope、primary、qualifiers、activationCondition 与证据定位。

### 注入点

当前分析器会为以下常见形式生成 InjectionPoint：

- 构造器注入，包括单构造器的隐式 Spring 注入；
- 显式标注的字段注入；
- 工厂 Bean 方法的参数注入；
- Qualifier、Resource(name)、Named 等限定信息；
- required/optional 语义；
- 单值、Optional、Provider/ObjectFactory、Collection、Map 等 cardinality。

注入点的所有者、成员名、请求类型、限定符、是否必需以及来源位置必须分开保留。只记录“Service 依赖 Gateway”不够，因为同一个类型中可能有多个字段、不同 qualifier，或一个 factory method 参数在与 Service 完全不同的条件下被解析。

### 条件

当前静态场景解析支持如下可证实的条件子集：

| Spring 声明 | Atlas 条件模型 | 场景所需输入 |
| --- | --- | --- |
| Profile | PROFILE / MATCHES_ANY 或 Profile 布尔表达式 | activeProfiles。 |
| ConditionalOnProperty | PROPERTY / EQUALS、NOT_EQUALS_IGNORE_CASE、或缺失时匹配 | properties 中的对应键和值。 |
| ConditionalOnClass | CLASSPATH / PRESENT | classpathCapabilities。 |
| ConditionalOnMissingClass | CLASSPATH / ABSENT | classpathCapabilities。 |
| ConditionalOnBean | BEAN / PRESENT | 同一场景中其他 Bean 的活动状态。 |
| ConditionalOnMissingBean | BEAN / ABSENT | 同一场景中其他 Bean 的活动状态。 |
| ConditionalOnSingleCandidate | BEAN / SINGLE_CANDIDATE | 候选数量及唯一 Primary。 |
| 原生 Conditional 或不认识的条件 | CUSTOM | 静态解析结果为 UNRESOLVED。 |

Profile 表达式支持 !、&、| 和括号。Bean 条件不是一次简单遍历就能计算：A 的生效可能依赖 B，B 又可能依赖 A 或 MissingBean。解析器用有限不动点迭代计算状态；无法稳定或存在循环/顺序歧义时，相关结果会被标为 UNRESOLVED，不会随意选择某个 Bean。

### 场景里的注入选择

对单值注入点，解析器按以下顺序操作：

1. 只保留当前场景状态为 ACTIVE 的组件；
2. 依据请求类型与 Package 内可证明的 implements/extends 关系计算可赋值候选；
3. 若注入点有 Qualifier，按 beanName 或组件 Qualifier 进一步筛选；
4. 若只剩一个候选，选择它；
5. 若有多个候选但仅有一个 Primary，选择 Primary；
6. 否则输出 EXCLUDED 或 UNRESOLVED，并写入“无候选”“多个候选没有唯一 Primary”“存在未决候选”等诊断。

Collection/Map 注入会保留所有活动候选；Optional 或非必需注入没有候选也可被视为有效但选择为空；Provider/ObjectFactory 是延迟查找，当前不会把它伪装为注入时的唯一实际目标。

类型兼容优先使用 Atlas 图中由源码证明的 IMPLEMENTS 关系，包括接口与继承层级；没有足够类型关系时只做保守名称匹配。它不会用反射或外部 classpath 猜测一个未被工程源码证明的实现。

## Configuration Scenario 是什么

ConfigurationScenario 不是“在分析者电脑上启动一次应用”。它是一份受控、可审计、可复现的输入：

~~~yaml
scenarios:
  - id: scenario.production.remote-payment
    name: "生产：远程支付通道"
    activeProfiles:
      - prod
    properties:
      payment.gateway:
        value: remote
        provenance: "deployment configuration / 2026-08"
        redacted: false
      payment.api-token:
        value: ""
        provenance: "secret manager"
        redacted: true
    classpathCapabilities:
      - "com.example.payment.RemotePaymentClient"
~~~

它包含：

| 输入 | 为什么必须显式给出 | 重要边界 |
| --- | --- | --- |
| activeProfiles | Profile 会改变组件集合。 | 未列出的 Profile 不应被默认为激活。 |
| properties | 条件属性有值、无值、秘密已脱敏三种不同状态。 | redacted 的值不得进入 Package、HTTP、Web 或日志。 |
| classpathCapabilities | starter/可选依赖控制自动配置。 | 它是受控声明，不等于扫描运行机器全部 classpath。 |
| metadata/id/name | 让结论可被复现和引用。 | 场景名称不能替代版本、来源和时间说明。 |

属性优先级、ConfigData import、环境变量映射、命令行参数、父/子 ApplicationContext、测试 property source 等都会影响真实 Spring Environment。静态 Scenario 不应假装已经重放了整个 Spring Boot 配置加载算法；它应记录已导入输入的 provenance，并对不完整或秘密相关条件给出 UNRESOLVED。

## 有效调用是怎样从静态调用推到场景结果的

设有：

~~~java
@Service
final class PaymentService {
    private final PaymentGateway gateway;

    PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    Receipt pay(OrderId orderId, Money amount) {
        return gateway.charge(orderId, amount);
    }
}
~~~

以及：

~~~java
@Bean
@Profile("prod")
@ConditionalOnProperty(name = "payment.gateway", havingValue = "remote")
@Primary
PaymentGateway remoteGateway(RemoteClient client) { ... }

@Bean
@Profile("local")
PaymentGateway localGateway() { ... }
~~~

在 production.remote-payment 场景中，Atlas 的逻辑是：

1. JVM 事实记录 PaymentService#pay 到 gateway.charge 的静态 CALLS；
2. Spring 事实记录 receiver 名 gateway 对应 PaymentService 的构造器 InjectionPoint；
3. 场景解析活动组件：remoteGateway ACTIVE，localGateway EXCLUDED；
4. 注入解析按 PaymentGateway 类型找到 remoteGateway，并选中它；
5. 调用解析只在 receiver、注入点、选中 Bean、局部实现方法都能唯一对应时，才将静态边投影成有效调用；
6. 结果明确保留：调用方代码、静态目标代码、注入点 id、全部候选、selected Bean、effectiveTargetCodeId、声明 Advisor、理由。

对应的 ScenarioInvocationResolution 并非一条含糊边，而是一个带字段的判定：

| 字段 | 回答的问题 |
| --- | --- |
| callerCodeId | 哪个源码方法发起此调用？ |
| staticTargetCodeId | 编译期看到的接口/静态目标是什么？ |
| receiverInjectionPointIds | receiver 关联到了哪个/哪些注入点？ |
| candidateComponents | 场景中有哪些可选 Bean？ |
| selectedComponents | 容器规则选中了哪些 Bean？ |
| effectiveTargetCodeIds | 本 Package 中可唯一定位的实际实现方法是什么？ |
| declaredAdvisorIds | 源码声明了哪些可能拦截该目标的 Advisor？ |
| status 和 reasons | 为什么这是已解析、仅静态、排除还是未决？ |

状态含义必须严格区分：

| 状态 | 可对用户说什么 | 绝对不能说什么 |
| --- | --- | --- |
| RESOLVED | 在该受控静态场景中，receiver 绑定到唯一活动 Bean，且匹配到唯一的本地实现方法。 | 已证明生产进程必然执行了它。 |
| STATIC_ONLY | 只存在源码调用，未能安全关联容器 receiver。 | Spring 肯定没有参与。 |
| EXCLUDED | 调用方或所需组件在本场景被已知条件排除。 | 所有其他场景也不会调用。 |
| UNRESOLVED | 条件、候选、动态查找、实现定位或其他关键信息不唯一。 | 任选一个“最可能”的实现。 |

## 当前调用解析的刻意保守边界

当前实现只对能安全关联的 receiver 做有效分派：

- receiver 必须能关联到调用方活动组件中的注入点；简单字段名和 this.field 可解析；
- 复杂链式表达式、方法返回值、数组访问、局部变量别名等不能可靠关联时保留 STATIC_ONLY；
- selected Bean 必须唯一；
- 从 Bean 到实现方法时目前要求本 Package 内能按候选类型、方法名和参数数量唯一定位；
- 多个同名/同参数数候选、外部 jar 实现、动态生成类、桥接/复杂泛型分派会保留 UNRESOLVED；
- Advisor 目前是“源码声明的拦截候选”，不是已经排序、已经实际应用的代理链。

保守不是能力不足，而是 Atlas 的可信度政策。一个标记为 UNRESOLVED、并列出所缺证据的回答，比一条错误的“实际调用”边更能帮助排障和维护。

## 这还不是 Spring 容器的完整真相：最终形态必须有 Runtime Overlay

仅靠源码和人工场景，不可能完整重演一个真实 Spring/Boot ApplicationContext。最终产品形态应增加独立的 Spring Runtime Adapter，将安全采集到的容器事实编译为 Runtime Overlay，而不是在核心层复制 Spring 的实现。

### Runtime Adapter 必须采集的最小事实

在经授权的目标环境或可复现的隔离启动环境中，适配器应读取并脱敏导出：

1. ApplicationContext 标识、父子上下文、Spring/Boot 版本、启动时间与场景指纹；
2. 已注册 BeanDefinition：beanName、aliases、scope、origin resource、factory method、target type、primary、qualifier、role；
3. 实际活动 Bean 集合，以及 getDependenciesForBean/getDependentBeans 能证明的依赖关系；
4. Spring Boot ConditionEvaluationReport 的正向/负向匹配结果及原因摘要；
5. FactoryBean 的 product type 与实际产物身份；
6. 经由 AOP 的 proxy 类型、target class、Advisor 顺序与可安全公开的 advice 类型；
7. BeanDefinitionRegistryPostProcessor、ImportSelector、自动配置、动态注册所导致的实际定义来源；
8. 可选的安全调用观测：调用点/目标方法、时间窗、采样率、trace id 摘要，而非完整业务 payload。

这些信息应以版本、采集时间、环境标识、范围、脱敏规则和证据 URI 进入 Overlay。Overlay 只能补充或证实某个 Package 版本；它不能悄悄修改设计 Package，也不能跨版本套用。

### 为什么不直接“启动被分析项目”

因为启动一个业务系统可能触发消息消费、数据库迁移、外部扣款、定时任务、密钥读取或数据写入。Atlas 不应把文档工具变成一次不可控的生产操作。

安全的最终方案是两种可审计方式并存：

| 方式 | 适用场景 | 安全要求 |
| --- | --- | --- |
| 隔离可复现 Context | 测试/预生产，依赖可替换 | 禁用业务副作用、明确 profile/property/classpath、限制网络与凭据。 |
| 已运行实例的只读导出/Agent | 生产排障或真实配置核验 | 最小权限、白名单字段、严格脱敏、采集审计、无业务 payload、可撤销。 |

两者都应输出“观察到什么”和“未覆盖什么”，而不是仅输出一个绿色的“已验证”。

## 必须在 UI/API 中暴露的证据层级

对一个用户点击的调用，最终 Explorer 应按下列顺序显示：

~~~text
静态代码：PaymentService#pay → PaymentGateway#charge
场景：production.remote-payment
  条件：prod = active；payment.gateway = remote（来源：部署配置）
  候选：remoteGateway、localGateway
  排除：localGateway（Profile local 不匹配）
  选择：remoteGateway（唯一活动候选，Primary）
  本地实现：RemotePaymentGateway#charge(OrderId, Money)
  声明 Advisor：TransactionalAdvisor、RetryAdvisor
运行态 Overlay（若有）：
  采集于 …；上下文 …；目标 Bean …；JDK Proxy；Advisor 顺序 …
可信度：场景推演已证实 / 运行态已观察 / 未覆盖说明
~~~

读者必须能展开每一步的源码、Manifest、配置或运行证据；AI 也必须在回答中保留这一步的状态。这是处理 Spring 复杂性的唯一可维护方式：不回避动态性，但绝不把动态性压缩成一句未经证明的话。

## 当前缺口与演进优先级

当前 Atlas 已有通用 Runtime Overlay 模型和 Axon 离线运行态适配能力，但尚没有专门的 Spring Runtime Adapter。因此以下能力应被明确列为**最终形态还需补齐的框架适配器职责**，不能声称已经完成：

- 读取真实 ConditionEvaluationReport；
- 精确还原 Spring Boot 配置数据加载、属性源优先级和自动配置导入；
- 读取动态 BeanDefinition 注册、FactoryBean 产物与上下文层级；
- 获取实际 Proxy/Advisor 链及其顺序；
- 在受控范围内观察实际方法执行并关联 trace；
- 将运行态 Bean identity 与静态 Package 中的 ComponentDefinition/CodeElement 稳健匹配。

在这些能力交付之前，正确的产品行为是：静态场景能解决的就给出带理由的 RESOLVED；解决不了的就给出候选和 UNRESOLVED 原因；绝不让用户把“场景推演”误读成“生产运行证明”。
