# 注解处理器与 Intent Manifest

## 注解写完以后，谁来相信它？

一段标了 AtlasOperation 的 Java 源码，并不会因为“看起来有意义”就自动成为架构事实。要让这份意图能被 CLI、Maven Plugin、HTTP 服务、Web Explorer 和其他 AI 稳定读取，它必须离开编辑器，成为一个可版本化、可校验、可合并的构建产物。

这就是 atlas-annotation-processor 的职责。它不是运行时扫描器，不会启动应用、读取数据库或调用 Spring；它是一个 Java 编译期处理器，将开发者**明确标出的 Atlas 意图**写为 Intent Manifest。

~~~
Java 源码中的 Atlas 注解
      │
      │ javac / Maven 编译期
      ▼
atlas-annotation-processor
      │  校验可在编译期证明的错误
      ▼
target/classes/META-INF/explicit-architecture-atlas/atlas-intent.json
      │
      │ atlas extract
      ▼
Intent Bundle + JVM/Maven/框架 Facts + 源码归档
      ▼
可审计 Atlas Package
~~~

这条链的意义是：注解作者只负责“我郑重声明了什么”，处理器负责“声明在什么元素上、有哪些属性、是否通过最低一致性检查”，解析器才负责“这份意图如何与源码事实组合”。每层都不越权。

## 处理器的公开行为

处理器类是 AtlasIntentProcessor，支持 Java 21，声明支持所有注解类型。支持星号并不表示它会把任意注解都写进 Manifest；它会检查每个源码元素上的注解类型是否带有 AtlasIntent 元注解。只有满足该条件的注解才属于 Atlas 意图。

这样做有两个重要效果：

- Atlas 自带的 23 个注解不需要维护一份容易过时的硬编码白名单；
- 团队可定义自己的源码期注解，并以 AtlasIntent 指定已有资产类别，而不必修改处理器的注解发现逻辑。

处理器会递归遍历顶层元素、嵌套元素、字段、record component、方法/构造器，以及**方法参数**。最后一点不可忽略：方法参数不在一般的 enclosed elements 列表中；若不显式遍历，AtlasInput 将永远不会进入产物。

## Manifest 的位置与形状

每个编译输出目录会生成一个资源：

~~~
META-INF/explicit-architecture-atlas/atlas-intent.json
~~~

其 schemaVersion 目前为 1.0。简化后的形状如下：

~~~json
{
  "schemaVersion": "1.0",
  "declarations": [
    {
      "id": "intent:AtlasOperation:operation.order.cancel",
      "annotationType": "io.github...AtlasOperation",
      "assetKind": "OPERATION_CONTRACT",
      "target": {
        "kind": "METHOD",
        "binaryName": "example.order.OrderApplicationService",
        "memberDescriptor": "cancel(example.order.OrderId,example.order.CancellationReason)"
      },
      "attributes": {
        "capability": "订单管理",
        "id": "operation.order.cancel",
        "name": "取消订单",
        "purpose": "在订单尚未结算时撤销其履约承诺。",
        "useCase": "取消订单"
      }
    }
  ]
}
~~~

字段的含义如下。

| 字段 | 谁负责生成 | 用途与注意点 |
| --- | --- | --- |
| schemaVersion | 处理器 | 读取器据此决定兼容策略。不要把它误作业务版本。 |
| declarations | 处理器 | 按 Manifest id 排序，保证同一源码输入的产物可复现、便于 diff。 |
| id | 处理器 | Manifest 声明身份。显式业务 id 存在时以它为 seed；没有时以注解类型与目标签名生成稳定形式。 |
| annotationType | 处理器 | 注解的完整 Java 类型名，供读取器识别属性语义。 |
| assetKind | AtlasIntent 元注解 | 这条意图属于哪一类 Atlas 资产，而不是 Java ElementKind。 |
| target.kind | 编译器元素模型 | CLASS、METHOD、PARAMETER、FIELD、RECORD_COMPONENT 等目标种类。 |
| target.binaryName | 编译器元素模型 | 声明类型的二进制名称；嵌套类会保留可唯一定位的形式。 |
| target.memberDescriptor | 编译器元素模型 | 方法/构造器的参数类型签名，或参数、字段、record component 名称。 |
| attributes | 注解镜像 | 所有显式值与默认值的 JSON 表达；键按字典序稳定输出。 |

Manifest 是**意图载体**，而不是整份 Atlas Package。它没有源码全文、Maven 依赖、静态 CALLS 边、Spring Bean、运行时 Bean 实例，也不应包含秘密。

## 稳定 id：为什么处理器会强制要求一部分注解提供它

以下 Atlas 自带注解必须有非空、全编译轮唯一的稳定 id：

- AtlasDomainPrimitive
- AtlasGuard
- AtlasRuleSet 与 AtlasRule
- AtlasOperation
- AtlasInput 与 AtlasOutput
- AtlasAdapter
- AtlasOperationSummary
- AtlasMigrationMapping
- AtlasCompatibilityTarget

处理器会在编译时报告空 id 或重复 id，并且不把无效声明写入 Manifest。原因很简单：这些声明通常会被跨文件、跨版本、跨 Package 和跨团队引用；如果让它们依赖类名/行号，一次普通重构就会割裂历史解释。

其他注解当前可能没有 id 属性或不在这份强制名单中。即便如此，也应使用完整 name、purpose、fact、description、businessMeaning 等字段，避免生成一个“技术上存在、业务上无意义”的资产。

## 处理器实际校验了什么

处理器采用“可证明的最小校验”原则。它不会假装能在编译期判断领域规则是否正确、Spring 条件会不会匹配或外部系统是否存在；但会拒绝下游一定无法可信使用的声明。

| 校验 | 失败时的结果 | 为什么重要 |
| --- | --- | --- |
| 强制稳定 id 非空且不重复 | 编译错误；无效声明不写入 | 防止链接和资产身份漂移。 |
| 部分注解的元素种类正确 | 编译错误；无效声明不写入 | 防止把操作标在字段、把输入标在类型等明显错误。 |
| AtlasGuard 参数索引在 -1 到参数数减一之间 | 编译错误 | 防止 guard 语义指向不存在的参数。 |
| AtlasGuard 同一参数不承担多个角色 | 编译错误 | 防止 subject/predicate/pattern/message 解释自相矛盾。 |
| AtlasPrecondition、AtlasPostcondition 至少一条非空规则 | 编译错误 | 空规则数组看似有契约，实际没有可读承诺。 |

第三方以 AtlasIntent 扩展的注解保持开放：处理器会收集它们，但不会假设团队私有属性的校验规则。扩展作者必须在自己的处理器、测试和 Wiki 中承担这部分语义责任。

## 它刻意不校验什么

以下事情不属于处理器的权力范围：

- description 是否真的符合业务；
- enforcedBy 的字符串是否确实命中某个方法；
- Pre/Postcondition 的自然语言是否已由代码实现；
- AtlasEffect 声明的外部调用是否一定发生；
- Java 方法的动态分派、Spring Bean 的选择、代理链或运行时异常路径；
- 通过反射、代码生成、配置导入或外部输入决定的事实。

这些结论需要由 Source Facts、Configuration Scenario 或 Runtime Overlay 证实。若它们与意图相互矛盾，Atlas 应展示冲突/缺失证据，而不是让编译期注解压倒现实。

## Maven 中如何启用

在需要产生意图的业务模块中，annotations 是普通编译依赖，processor 是 annotation processor path 上的依赖。概念性 Maven 配置如下；版本应与 Atlas BOM/父 POM 保持一致。

~~~xml
<dependencies>
  <dependency>
    <groupId>io.github.vicliu624.explicitarchitecture</groupId>
    <artifactId>explicit-architecture-atlas-annotations</artifactId>
    <version>0.0.1</version>
  </dependency>
</dependencies>

<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-compiler-plugin</artifactId>
      <configuration>
        <annotationProcessorPaths>
          <path>
            <groupId>io.github.vicliu624.explicitarchitecture</groupId>
            <artifactId>explicit-architecture-atlas-annotation-processor</artifactId>
            <version>0.0.1</version>
          </path>
        </annotationProcessorPaths>
      </configuration>
    </plugin>
  </plugins>
</build>
~~~

使用 Maven 4 或不同编译插件配置时，写法可能不同，但不可省略的本质是：processor 必须在编译器的处理器路径上被发现，而 annotations 必须可供业务源代码编译。

完成一次编译后，检查模块输出目录中的 Manifest。多模块工程会各自产生资源；extract 阶段应从 reactor/module 输出与归档中收集它们，而不是只读取根模块。

## Gradle、IDE 与增量编译的原则

Atlas 的处理器基于标准 JSR 269 API，不依赖 Maven 运行时。Gradle 应将 annotations 放在 implementation 或 compileOnly（按项目需要）并将 processor 放在 annotationProcessor 配置；IDE 必须打开 annotation processing，否则本地编辑时看似可编译、CI 才会发现 Manifest 缺失。

对于增量编译，请把 Manifest 视为由本轮所有声明汇总出来的资源。若构建工具的增量策略无法可靠重建它，应在 clean/package 或专用 Atlas 检查阶段生成；不要手工编辑 target 下的 JSON，也不要把它作为人工维护文件提交。

## 从 Manifest 到 Atlas Package 的匹配原则

提取过程要把 Manifest target 与 JVM Source Fact 的代码资产匹配。匹配不是靠“方法名字像不像”，而是以：

1. 声明类型的二进制/限定名称；
2. 方法或构造器的完整参数类型 descriptor；
3. 参数、字段或 record component 名称；
4. 可定位的源码证据；

共同完成。若因为生成代码、Kotlin 映射、字节码改写、缺失源码或版本不一致无法唯一匹配，Atlas 应保留该 Intent、显示未链接诊断和原始 target，而不是把它随意绑定到同名方法。

## 开发者与 AI 的维护协议

当你或 AI 修改带 Atlas 注解的代码时，按这份顺序检查：

1. 概念/规则/操作的业务语义是否变化，还是仅重命名/移动？
2. 若只是重构，稳定 id 是否保持不变？
3. 若语义变化，是否应创建新 id 并补 Migration Mapping？
4. 参数次序变化后，所有 AtlasGuard 的参数索引是否仍然正确？
5. 返回语义变化后，AtlasOutput、Postcondition、Effect、Failure 是否同步更新？
6. 编译是否已重新生成 Manifest，并且重复 id/空规则等检查通过？
7. extract 后是否能从专家视图回到这条声明与对应源码？

把这一流程放进 CI，团队就不会依赖某个人记得“改代码时顺便改文档”。这里的文档不是副本，而是被编译、被打包、被证据模型消费的设计输入。
