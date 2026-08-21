# Maven 工件与依赖边界

> 想知道**每一个**公开 Maven 坐标应放在 `<dependencies>`、`annotationProcessorPaths`、`<build><plugins>`、Plugin dependencies 还是 `java -jar` 吗？请先阅读 [Maven Central 与 POM 完整使用手册](https://github.com/vicliu624/Explicit-Architecture-Atlas/wiki/18-Maven-Central-POM-Consumer-Guide?ref=master)。本页继续解释“为什么 Atlas 必须保持这些依赖边界”。

## 先回答最重要的依赖问题

> “我的工程不用 Axon、Spring、JPA 或 JDBC，引用 Atlas 会把它们带进来吗？”

不会。Atlas 不是一个“大而全的 starter”。它将稳定核心、通用 Java 能力、框架适配器和组合分发拆成独立 Maven 工件。核心没有 Spring/Axon/JPA/JDBC/HTTP/Web 依赖；只有你明确选择的 adapter 才会进入依赖树。

这不是目录美观问题，而是公共库的基本契约：如果 `atlas-core` 或普通 CLI 间接带入某个框架，用户就会承担版本冲突、漏洞公告、体积和运行时耦合，即使他根本不用该框架。

## 已发布版本与 Maven Central 坐标

`0.0.1` 已发布到 [Maven Central](https://search.maven.org/search?q=g%3Aio.github.vicliu624.explicitarchitecture)。普通 Maven/Gradle 工程不需要额外 repository，也不需要 token：

```text
groupId:    io.github.vicliu624.explicitarchitecture
artifactId: explicit-architecture-atlas-<module>
version:    0.0.1
```

先导入 BOM，再按需要选择模块。导入 BOM 本身不会引入任何运行时能力：

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.github.vicliu624.explicitarchitecture</groupId>
      <artifactId>explicit-architecture-atlas-bom</artifactId>
      <version>0.0.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>io.github.vicliu624.explicitarchitecture</groupId>
    <artifactId>explicit-architecture-atlas-annotations</artifactId>
  </dependency>
</dependencies>
```

GitHub Packages 仍是并行发布渠道，但它需要 GitHub 凭据；面向普通开源消费者时，应优先使用 Maven Central。已发布版本不能覆盖或删除，修复必须使用新的版本号。

## 工件地图

| 层次 | 代表工件 | 用途 | 不会携带 |
| --- | --- | --- | --- |
| 发布基线 | `explicit-architecture-atlas-parent`、`...-bom` | 编译/版本管理 | 业务能力和 adapter。 |
| 稳定核心 | `...-domain-model`、`...-application-api`、`...-application-core`、`...-core` | 模型、用例端口和嵌入式 Facade | Spring、Axon、JPA、Jackson、HTTP。 |
| 注解 | `...-annotations`、`...-annotation-processor` | SOURCE 注解与编译期 Intent Manifest | Atlas runtime、框架 SDK。 |
| 通用事实 | `...-analysis-spi`、`...-source-jvm`、`...-maven-source` | Java AST 与 Maven POM | 业务框架 SDK。 |
| 专用事实 | `...-spring-source`、`...-axon-source`、`...-jpa-target-resolver` | 框架专属事实 | 其他未选择 adapter。 |
| 运行/存储 | `...-axon-runtime`、`...-file-store`、`...-source-archive`、`...-content-store` | 受控观测与本地存储 | 无关框架。 |
| 驱动入口 | `...-cli`、`...-maven-plugin`、`...-http-api`、`...-server-bootstrap` | 命令、构建、HTTP | 取决于该组合根的明确选择。 |
| 显式组合 | `...-starter-jvm/spring/axon/jpa/full`、`...-cli-full` | 方便地选择一组能力 | 名称未声明的 adapter。 |

## BOM：只管理版本，不自动引入能力

消费者通常先导入 BOM：

```xml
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
```

导入 BOM 不会把任何类放进 classpath；它只让后续选用的 Atlas 工件使用兼容版本。

## 四种常见选择

### 纯 Java / Maven 项目

```xml
<dependency>
  <groupId>io.github.vicliu624.explicitarchitecture</groupId>
  <artifactId>explicit-architecture-atlas-core</artifactId>
</dependency>
<dependency>
  <groupId>io.github.vicliu624.explicitarchitecture</groupId>
  <artifactId>explicit-architecture-atlas-source-jvm</artifactId>
</dependency>
<dependency>
  <groupId>io.github.vicliu624.explicitarchitecture</groupId>
  <artifactId>explicit-architecture-atlas-maven-source</artifactId>
</dependency>
```

也可选择 `explicit-architecture-atlas-starter-jvm`，它组合上述通用能力。

### Spring 项目

在 JVM 基础上显式添加：

```xml
<dependency>
  <groupId>io.github.vicliu624.explicitarchitecture</groupId>
  <artifactId>explicit-architecture-atlas-starter-spring</artifactId>
</dependency>
```

该选择的目的是让 `ServiceLoader` 看见 Spring 源码分析器。它分析源码中的注解文本，不要求 Atlas 核心直接依赖 Spring SDK。

### Axon 或 JPA 项目

分别选择 `...-starter-axon` 或 `...-starter-jpa`。如果二者都需要，可以分别组合；只有想要所有已发布适配器时才使用 `...-starter-full` 或 `...-cli-full`。

### 只使用注解和编译处理器

业务工程仅需运行时零依赖的注解 API，处理器应放在 Maven Compiler 的 `annotationProcessorPaths`，而不是作为业务应用 runtime 依赖。详见 [注解处理器与 Intent Manifest](09-注解处理器与Intent-Manifest.md)。

## 普通 CLI 与 full CLI 的区别

| 分发物 | 内含能力 | 适合谁 |
| --- | --- | --- |
| `explicit-architecture-atlas-cli` | JVM/Maven 通用分析、Workspace、文件存储、SPI 发现 | 大多数不希望引入框架适配器的项目。 |
| `explicit-architecture-atlas-cli-full` | 显式组合所有已发布 adapter 的 fat JAR | 内部工具、演示环境或确认需要全适配器的部署。 |

普通 CLI 的 fat JAR 会合并 `META-INF/services`，确保 JVM 与 Maven 分析器都能被发现；full CLI 是另一份明确选择的分发物，不会污染普通 CLI 的 POM。

## 依赖边界如何被持续验证

仓库中的 `atlas-architecture-conformance` 会递归读取公开 POM，检查：

- `atlas-core`、annotations、analysis SPI、JVM analyzer 不含框架 runtime 依赖；
- 普通 CLI 与 Maven Plugin 不泄漏 Spring/Axon/JPA；
- focused starter 不携带其他 focused adapter；
- full CLI 必须显式依赖 full starter，而不是把全部实现偷偷塞进普通 CLI。

这意味着新增 adapter 时不只要“编译通过”，还要问：它是否被放在正确的 POM 边界？
