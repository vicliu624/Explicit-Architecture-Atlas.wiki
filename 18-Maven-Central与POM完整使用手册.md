# Maven Central 与 POM 完整使用手册

> **适用版本：`0.0.1`**
>
> **坐标前缀：`io.github.vicliu624.explicitarchitecture`**
>
> 正式、随源码 CI 校验的版本位于 [仓库的 Maven Central 与 POM 完整使用手册](https://github.com/vicliu624/Explicit-Architecture-Atlas/blob/main/docs/maven/01-Maven-Central-Consumer-Guide.md)。本页保留完整坐标索引和可复制的 POM 配置，方便直接从 Wiki 使用。

Atlas 不是一个“大而全”的 Jar。它将稳定 API、编译期注解、通用源码分析、Spring/Axon/JPA 适配器、可执行工具和本地 HTTP 服务分成公开 Maven 工件。**选什么坐标，就获得什么能力；没有明确选择的框架能力不会被悄悄带入。**

所有坐标已在 [Maven Central](https://search.maven.org/search?q=g%3Aio.github.vicliu624.explicitarchitecture) 发布。普通消费者不需要额外 repository、用户名或 token。工件以 Java 21 编译；使用公开 Parent 的扩展项目还需 Maven 3.9+。

## 先选使用路径

```text
给领域代码补充业务约束/领域原语/操作含义？  annotations + annotation-processor
构建时自动生成 Atlas Package？              maven-plugin（按需加 plugin dependency）
在自己的 JVM 服务中嵌入 Atlas？              focused starter 或细粒度 library
开发私有 Analyzer、Provider 或适配器？        parent + analysis-spi
只运行命令行分析？                            cli 或 cli-full，java -jar
只启动本地查询服务？                          server-bootstrap，java -jar
```

不同用途对应不同 POM 区块：普通 SDK 放 `<dependencies>`；编译处理器放 `annotationProcessorPaths`；Maven 目标放 `<build><plugins>`；分析器的 **plugin dependency** 放在 Plugin 的 `<dependencies>`；CLI/服务器则独立下载后执行。不能因为它们都在 Maven Central 就互换位置。

## 所有普通 Jar 的共同起点：BOM

在消费项目的 `pom.xml` 导入 BOM，之后选择的普通 Atlas dependency 可以不写版本：

~~~xml
<properties>
  <atlas.version>0.0.1</atlas.version>
</properties>

<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.github.vicliu624.explicitarchitecture</groupId>
      <artifactId>explicit-architecture-atlas-bom</artifactId>
      <version>${atlas.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
~~~

`dependencyManagement` 只管版本，**不把任何功能放进 classpath**。有三项刻意不由 BOM 管理：

| 工件 | 正确位置 | 为什么例外 |
| --- | --- | --- |
| `explicit-architecture-atlas-parent` | 项目根 `<parent>`，显式版本。 | Parent 不是 dependency。对外只能继承它，不能继承 Atlas 根 Reactor。 |
| `explicit-architecture-atlas-bom` | 如上 `<dependencyManagement>` import，显式版本。 | BOM 不能管理自身版本。 |
| `explicit-architecture-atlas-maven-plugin` | `<build><plugins>`，显式版本。 | Maven 不使用项目 BOM 给 build plugin 解析版本。 |

## 完整公开工件目录

每行都给出了实际 POM 放置位置、选择理由和边界。除非表中明确标为独立分发物，不应执行 `java -jar`；除非标为 Maven Plugin，不应放 `<build><plugins>`。

### 构建、契约和应用层

| 工件 | POM 位置 | 选择它的时机 | 不要误用为 |
| --- | --- | --- | --- |
| `explicit-architecture-atlas-parent`（`pom`） | 根 `<parent>`，版本 `0.0.1`。 | 开发 Atlas 扩展或采用其构建基线。 | 普通 dependency 或内部 Reactor Parent。 |
| `explicit-architecture-atlas-bom`（`pom`） | `dependencyManagement` import。 | 管理全部普通 Atlas Jar 的兼容版本。 | 自动安装器或 runtime dependency。 |
| `explicit-architecture-atlas-contract` | 普通 `<dependency>`。 | 需要稳定 contract/schema 资源。 | 完整业务实现。 |
| `explicit-architecture-atlas-domain-model` | 普通 `<dependency>`。 | 使用 JDK-only Atlas 领域类型。 | Spring/Axon/JPA bundle。 |
| `explicit-architecture-atlas-domain-testkit` | `<dependency>` + `test` scope。 | 测试领域模型消费者。 | 生产运行时依赖。 |
| `explicit-architecture-atlas-application-api` | 普通 `<dependency>`。 | 使用 Workspace 输入、应用端口、角色视图 contract。 | 可执行应用实现。 |
| `explicit-architecture-atlas-application-core` | 普通 `<dependency>`，常由组合根带入。 | 自己组装 Atlas 用例参考实现。 | 轻量公共接口。 |
| `explicit-architecture-atlas-core` | 普通 `<dependency>` 或 Starter 间接引入。 | 嵌入框架无关的稳定 Facade。 | 自动发现全部框架 adapter。 |

外部扩展项目的 Parent 示例：

~~~xml
<parent>
  <groupId>io.github.vicliu624.explicitarchitecture</groupId>
  <artifactId>explicit-architecture-atlas-parent</artifactId>
  <version>0.0.1</version>
</parent>
~~~

### 注解与 Intent Manifest

| 工件 | POM 位置 | 选择它的时机 | 不要误用为 |
| --- | --- | --- | --- |
| `explicit-architecture-atlas-annotations` | 普通 `<dependency>`。 | 在业务/领域源码声明领域原语、约束、规则、操作、输入和返回值的业务语义。 | 单独会生成解释的运行时引擎。 |
| `explicit-architecture-atlas-annotation-processor` | `maven-compiler-plugin` 的 `annotationProcessorPaths`。 | 编译期写出 Intent Manifest。 | 业务应用的 runtime dependency。 |

~~~xml
<dependencies>
  <dependency>
    <groupId>io.github.vicliu624.explicitarchitecture</groupId>
    <artifactId>explicit-architecture-atlas-annotations</artifactId>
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
            <version>${atlas.version}</version>
          </path>
        </annotationProcessorPaths>
      </configuration>
    </plugin>
  </plugins>
</build>
~~~

成功编译后检查 `target/classes/META-INF/explicit-architecture-atlas/atlas-intent.json`。此文件不存在时，Atlas 仍能提取通用源码事实，但不能把注解意图（例如领域规则）伪装成已知。

### SPI 与源码/框架适配器

| 工件 | POM 位置 | 选择它的时机 | 不要误用为 |
| --- | --- | --- | --- |
| `explicit-architecture-atlas-analysis-spi` | 扩展项目的普通 `<dependency>`。 | 实现自定义 Analyzer/Provider/adapter。 | 自动服务注册；实现仍须按 SPI 注册。 |
| `explicit-architecture-atlas-source-jvm` | 宿主 dependency 或 Plugin dependency。 | 取得通用 Java/JVM 源码事实。 | Maven 或框架分析器。 |
| `explicit-architecture-atlas-maven-source` | 宿主 dependency 或 Plugin dependency。 | 取得 POM、模块、依赖事实。 | Java AST 分析器。 |
| `explicit-architecture-atlas-spring-source` | `starter-spring`，宿主 dependency 或 Plugin dependency。 | Spring Bean、条件、Profile、注入、Endpoint 源码事实。 | 所有项目的默认依赖。 |
| `explicit-architecture-atlas-axon-source` | `starter-axon`，宿主 dependency 或 Plugin dependency。 | Axon 静态命令、事件、处理器事实。 | Axon 运行态观测。 |
| `explicit-architecture-atlas-jpa-target-resolver` | `starter-jpa`，宿主 dependency 或 Plugin dependency。 | JPA 持久化/投影目标解析。 | 让无 JPA 项目获得 JPA 依赖。 |

### 运行态、受控来源和存储

| 工件 | POM 位置 | 选择它的时机 | 不要误用为 |
| --- | --- | --- | --- |
| `explicit-architecture-atlas-axon-runtime` | 宿主 dependency 或 `starter-axon` 间接引入。 | 导入并解释受控的 Axon runtime overlay、投影/流程健康度。 | Axon 静态源码 adapter 或启动业务 Axon。 |
| `explicit-architecture-atlas-source-archive` | 宿主普通 dependency。 | 专家模式下受控读取本地 source archive。 | 上传或公开源码的工具。 |
| `explicit-architecture-atlas-file-store` | 宿主普通 dependency，常由服务器/Plugin 组合带入。 | 使用本地 Workspace 与 Atlas Package 文件存储。 | 组织级远程持久化/权限系统。 |
| `explicit-architecture-atlas-content-store` | 宿主普通 dependency。 | 接入受控叙事内容包的存储边界。 | CLI 自动导入任意业务文档。 |

这些是自定义宿主的低层组件。仅想使用 Atlas 时，优先选择下面的 Starter、CLI 或 server 分发物，而不是凭名称把它们全部加入。

### Maven Plugin、Starter、HTTP 和可执行分发物

| 工件 | POM 位置 | 选择它的时机 | 不要误用为 |
| --- | --- | --- | --- |
| `explicit-architecture-atlas-maven-plugin`（`maven-plugin`） | `<build><plugins>`，显式 `0.0.1`。 | 在构建期运行 `atlas:extract` 生成 Package。 | 应用 dependency；BOM 不管理其版本。 |
| `explicit-architecture-atlas-cli` | 独立 `java -jar`。 | 只需 JVM/Maven 通用分析的 CLI。 | Spring/Axon/JPA 全套工具或 SDK。 |
| `explicit-architecture-atlas-cli-full` | 独立 `java -jar`。 | 明确需要所有公开 adapter 的 CLI。 | 默认 CLI。 |
| `explicit-architecture-atlas-starter-jvm` | 普通 `<dependency>`。 | core + `source-jvm` + `maven-source`。 | Spring/Axon/JPA adapter 集合。 |
| `explicit-architecture-atlas-starter-spring` | 普通 `<dependency>`。 | `starter-jvm` + `spring-source`。 | Axon/JPA bundle。 |
| `explicit-architecture-atlas-starter-axon` | 普通 `<dependency>`。 | `starter-jvm` + `axon-source` + `axon-runtime`。 | Spring/JPA bundle。 |
| `explicit-architecture-atlas-starter-jpa` | 普通 `<dependency>`。 | `starter-jvm` + `jpa-target-resolver`。 | Spring/Axon bundle。 |
| `explicit-architecture-atlas-starter-full` | 普通 `<dependency>`。 | 同时需要 Spring、Axon、JPA 全量组合。 | 轻量默认 Starter。 |
| `explicit-architecture-atlas-http-api` | 自定义宿主的普通 `<dependency>`。 | 自己托管 HTTP server，复用 host-neutral 路由/响应边界。 | 可独立启动的 server。 |
| `explicit-architecture-atlas-server-bootstrap` | 独立 `java -jar`。 | 直接启动本地 Atlas HTTP 服务组合。 | 业务应用 library 或 `http-api` 的同义词。 |

Starter 的确定组合为：

```text
starter-jvm    = core + source-jvm + maven-source
starter-spring = starter-jvm + spring-source
starter-axon   = starter-jvm + axon-source + axon-runtime
starter-jpa    = starter-jvm + jpa-target-resolver
starter-full   = starter-spring + starter-axon + starter-jpa
```

同时使用 Spring 和 JPA 时，直接依赖两个 focused Starter 是正确的；只有全部三类适配器都需要时才选 `starter-full`。

## 构建期生成 Package：Maven Plugin

Plugin 自带 `source-jvm` 与 `maven-source`；它不为所有用户静态携带 Spring/Axon/JPA。基础配置（目标 `atlas:extract` 默认绑定 `package` 阶段）：

~~~xml
<build>
  <plugins>
    <plugin>
      <groupId>io.github.vicliu624.explicitarchitecture</groupId>
      <artifactId>explicit-architecture-atlas-maven-plugin</artifactId>
      <version>0.0.1</version>
      <configuration>
        <packageId>package:orders:1.4.0</packageId>
        <projectId>project:billing:orders</projectId>
        <sourceRevision>${project.version}</sourceRevision>
        <outputDirectory>target/atlas</outputDirectory>
      </configuration>
      <executions>
        <execution><goals><goal>extract</goal></goals></execution>
      </executions>
    </plugin>
  </plugins>
</build>
~~~

要解析 Spring/Axon/JPA，给 Plugin 加需用的 **plugin dependency**，而不是放到业务应用 `<dependencies>`：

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

按相同模式替换/增加 `axon-source` 与 `jpa-target-resolver`。多模块工程必须明确每个模块各产出 Package，还是用聚合模块显式列出 Manifest、source root；不要依赖隐式 Reactor 扫描。CI 应归档 `target/atlas`，并将 `sourceRevision` 设为 commit SHA 或其他不可变构建号。

## 嵌入式宿主与独立分发物

通用 Java/Maven 宿主最简单的选择：

~~~xml
<dependency>
  <groupId>io.github.vicliu624.explicitarchitecture</groupId>
  <artifactId>explicit-architecture-atlas-starter-jvm</artifactId>
</dependency>
~~~

Spring、Axon、JPA 宿主分别替换为相应 focused Starter。自定义宿主才按表中低层 API/实现/存储/adapter 组合，并负责 ServiceLoader 与 HTTP host 的装配。

CLI、full CLI 和服务器是 shaded 主 Jar，应单独下载、再执行：

~~~powershell
mvn -B -ntp org.apache.maven.plugins:maven-dependency-plugin:3.8.1:copy `
  -Dartifact=io.github.vicliu624.explicitarchitecture:explicit-architecture-atlas-cli:0.0.1 `
  -DoutputDirectory=tools

java -jar tools/explicit-architecture-atlas-cli-0.0.1.jar --help
~~~

把 artifact 改成 `explicit-architecture-atlas-cli-full` 即获得全适配器 CLI；改成 `explicit-architecture-atlas-server-bootstrap` 即可下载本地 HTTP 服务：

~~~powershell
java -jar tools/explicit-architecture-atlas-server-bootstrap-0.0.1.jar --help
~~~

## 最后做一次边界检查

~~~powershell
mvn -q dependency:tree `
  -Dincludes=io.github.vicliu624.explicitarchitecture
~~~

- 使用 `starter-jvm` 或普通 `cli`，不应看到未选择的 Spring/Axon/JPA adapter；
- Spring/Axon/JPA adapter 为 Maven Plugin 服务时，应只在 Plugin 的 dependencies 中；
- Annotation Processor 的结果在 `target/classes/META-INF/explicit-architecture-atlas/atlas-intent.json`；
- 可执行分发物运行 `java -jar`，而不是作为业务 SDK；
- 若 POM 版本、发布工件或 BOM 范围未来改变，以 [CI 校验的权威指南](https://github.com/vicliu624/Explicit-Architecture-Atlas/blob/main/docs/maven/01-Maven-Central-Consumer-Guide.md) 与 Maven Central 为准。
