# Maven Plugin 使用指南

## 为什么 Maven Plugin 不是 CLI 的别名

CLI 面向一个私有 Workspace 和离线分析流程；Maven Plugin 面向“在构建这个 Java 项目时，让这个项目自己产出架构包”的场景。二者复用相同的领域模型、分析 SPI 与构建服务，但 Plugin 不要求把一个外部 Workspace 带进业务仓库。

它的目标是让 CI 在 package 阶段给出一个与本次构建版本绑定的 Atlas Package：

~~~
业务模块编译
  ├─ 注解处理器生成 Intent Manifest
  └─ atlas:extract 读取编译结果、生产源码和 Maven 声明
       └─ target/atlas 下写出可发布/归档的 Atlas Package
~~~

默认输出位于 Maven target 目录，因此不会改写业务源码、不会向仓库根目录写私有配置，也不会影响被分析项目运行时。

## 最基本配置

在需要生成 Package 的 Maven 模块中加入：

~~~xml
<build>
  <plugins>
    <plugin>
      <groupId>io.github.vicliu624.explicitarchitecture</groupId>
      <artifactId>explicit-architecture-atlas-maven-plugin</artifactId>
      <version>0.0.1</version>
      <executions>
        <execution>
          <goals>
            <goal>extract</goal>
          </goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
~~~

Goal 名为 atlas:extract，默认绑定 Maven package 阶段，且声明为 threadSafe。运行：

~~~powershell
mvn package
~~~

或在已编译条件下单独运行：

~~~powershell
mvn atlas:extract
~~~

Plugin 本体自带 JVM 与 Maven 两种**通用**分析器：它会分析生产 Java 源码和 Maven 声明，但不会因为业务工程恰好使用 Spring、Axon 或 JPA 就暗中拉入这些框架 adapter。

## Plugin 参数完整说明

| 参数 | 默认值 | 用途 |
| --- | --- | --- |
| outputDirectory | Maven 的 target/atlas | Atlas 文件存储根。可设相对项目目录的路径；不要指向源码目录。 |
| packageId | 由 groupId、artifactId、sourceRevision 确定生成 | 本次 Package 的稳定身份。显式设置可对齐组织版本规范。 |
| projectId | 由 groupId、artifactId 确定生成 | 被分析项目的稳定身份。 |
| sourceRevision | Maven project.version | 写入所有证据的版本。CI 强烈建议覆盖为 Git commit SHA 或不可变构建号。 |
| conventionProfile | 无 | 相对 project.basedir 的 Convention Profile JSON。 |
| intentManifests | 默认读取 target/classes 下 Atlas Manifest | 一个或多个显式 Intent Manifest 路径。 |
| sourceRoots | 默认由分析器决定 | 仅分析这些源码根；路径相对 project.basedir。 |
| excludedPaths | 空 | 永不分析的路径；路径相对 project.basedir。 |

概念性配置：

~~~xml
<configuration>
  <packageId>package:orders:2026.08.20</packageId>
  <projectId>project:billing:orders</projectId>
  <sourceRevision>由 CI 注入的 commit SHA</sourceRevision>
  <outputDirectory>target/atlas</outputDirectory>
  <conventionProfile>architecture/atlas-conventions.json</conventionProfile>
  <intentManifests>
    <intentManifest>target/classes/META-INF/explicit-architecture-atlas/atlas-intent.json</intentManifest>
    <intentManifest>other-module/target/classes/META-INF/explicit-architecture-atlas/atlas-intent.json</intentManifest>
  </intentManifests>
  <sourceRoots>
    <sourceRoot>src/main/java</sourceRoot>
  </sourceRoots>
  <excludedPaths>
    <excludedPath>src/test</excludedPath>
    <excludedPath>.tmp</excludedPath>
  </excludedPaths>
</configuration>
~~~

在 XML 属性或代码片段中出现 Maven property 的写法取决于宿主项目；上例的“由 CI 注入的 commit SHA”只是占位示意，必须由项目自身的 Git metadata 插件或 CI 注入。

## Intent Manifest 的默认行为

若不配置 intentManifests，Plugin 尝试读取：

~~~
target/classes/META-INF/explicit-architecture-atlas/atlas-intent.json
~~~

文件存在时将它读为 Intent Bundle；不存在时按“没有意图”继续，而不是让纯源码分析失败。这使 Atlas 可以立即用于未注解项目，也意味着：如果你期望有 Atlas 注解语义，却看到 Package 里没有意图资产，首先检查 annotation processor 是否真的在该模块编译时运行。

多模块 reactor 通常不应只分析父 POM。请选择一个明确的聚合策略：

- 每个业务模块独立执行 Plugin，产生各自 Package；
- 或由专门聚合模块显式列出各子模块的 Manifest、源码根和排除目录；
- 对跨模块的同一业务 id 制定治理规则，避免两个模块在同一 Package 内生成冲突资产。

不要依赖“顺便扫描整个 reactor”这种隐式行为；项目边界必须可复现。

## 为 Plugin 显式安装框架适配器

Maven Plugin 通过 ServiceLoader 发现 SourceFactsAnalyzer。Plugin 自带通用 JVM/Maven adapter；要让它识别 Spring Bean、条件、HTTP Endpoint 等，请把 Spring source adapter 添加为**Plugin 依赖**，而非业务应用的运行依赖。

~~~xml
<plugin>
  <groupId>io.github.vicliu624.explicitarchitecture</groupId>
  <artifactId>explicit-architecture-atlas-maven-plugin</artifactId>
  <version>0.0.1</version>
  <dependencies>
    <dependency>
      <groupId>io.github.vicliu624.explicitarchitecture</groupId>
      <artifactId>explicit-architecture-atlas-spring-source</artifactId>
      <version>0.0.1</version>
    </dependency>
  </dependencies>
</plugin>
~~~

同样的模式适用于 Axon、JPA 和未来的私有框架 adapter。这里的边界非常关键：

- Plugin dependency 只影响构建期 Atlas 分析 classpath；
- 它不应被打进业务应用的运行时依赖；
- Atlas 核心和默认 Plugin 不应因某一个项目需要 Spring 而对所有项目施加 Spring 依赖；
- 没有 adapter 时，Coverage 必须体现未安装/不适用，而不是假装已完整分析。

## 输出、存储和 CI 归档

Plugin 使用 AtlasPackageFileRepository 和以 outputDirectory 为根的 AtlasWorkspacePaths 保存 Package。每次成功执行后，Maven 日志会输出 Package 文件位置，以及节点、关系、事实、覆盖分析器数量的摘要。

CI 推荐做法：

1. 在 compile/package 之后执行 atlas:extract；
2. sourceRevision 使用构建对应 commit SHA；
3. 归档 target/atlas 作为构建工件，或推送到受访问控制的 Atlas 存储；
4. 保存本次使用的 Adapter 版本和 Convention Profile；
5. 对关键模块检查 Coverage 不能是 FAILED，必要时对 PARTIAL 设质量阈值；
6. 将 Package id、sourceRevision、构建 URL 记录到发布元数据。

不要把 target/atlas 当作业务源码提交到 Git。它是构建产物，应该与二进制、测试报告同样按版本归档。

## 常见误用

| 现象 | 原因 | 正确处理 |
| --- | --- | --- |
| Package 没有 AtlasOperation 等意图 | annotation processor 未配置或 Manifest 路径错误。 | 先检查编译输出与第 09 章。 |
| Spring 项目没有 Bean/条件 | Spring adapter 没放在 Plugin dependencies。 | 显式添加 spring-source adapter。 |
| 图里出现测试/旧代码的假候选 | sourceRoots/excludedPaths 过宽。 | 只分析生产根，排除 .tmp、test、生成目录。 |
| 每次构建 Package id 都不同 | sourceRevision 使用了不稳定时间戳或 working tree。 | 使用 commit SHA/发布版本。 |
| 认为 Plugin 会启动业务应用 | 将构建期静态分析与运行态观测混淆。 | 用 Scenario 或受控 Runtime Overlay。 |
| 将 plugin 依赖放到业务 dependencies | 可能污染运行 classpath。 | 放到 Maven Plugin 的 dependencies 节点。 |

Maven Plugin 的价值不在于“多一个命令”，而在于让 Atlas 成为 Java 工程交付物的一部分：同一版本的二进制、测试、依赖清单和架构解释可以被一起构建、一起审计、一起交接。
