# Explicit Architecture Atlas 中文 Wiki

## 先从一个熟悉、却很难回答的问题开始

想象你刚接手一个看起来并不小的 Java 系统。业务同事问：

> “客户提交了订单，为什么这次没有进入远程支付渠道？它到底经过了哪些规则？最后哪个查询页面会看到它？”

你可以在 IDE 里找到 Controller，也可以顺着 Service、Repository、Event Handler 一直点下去。但很快会遇到真正困难的部分：某个 `String` 其实是订单号还是渠道号？一个 `require...` 是简单空值校验还是领域不变量？`gateway.charge()` 到底调了本地实现、远程实现，还是被 `@Profile`、`@Primary`、配置属性和代理链改写了？一段“看起来像文档”的描述又是否真的被实现了？

这正是 **Explicit Architecture Atlas** 要解决的问题。

Atlas 不把项目当成一堆类和依赖箭头。它把系统理解为一份需要被不同人共同阅读的、**由证据支撑的实现说明书**：

- 对业务人员，它解释业务动作、规则、状态变化、事件和数据何时可见；
- 对运维人员，它解释异步处理、投影、流程和运行态观测；
- 对开发者和 AI，它解释类、函数、入参、返回值、领域原语、值流、Bean、配置场景、实际实现候选和源码证据；
- 对架构维护者，它把“我们原本想这样设计”与“代码现在实际上是什么”并列，而不混为一谈。

这份 Wiki 的核心不是告诉你“怎样运行一个命令”。更重要的是帮助你理解：**为什么 Atlas 要以这样的方式建模、哪些信息应该写成注解、哪些必须从源码提取、什么时候必须承认不确定性。**

---

## Atlas 的一句话定义

> Atlas 将任意 Java 工程中可证明的源码、构建、配置、框架、注解、文档与运行态证据，编译为一份可离线查询、可角色化呈现、可回跳源码、会显式表达不确定性的 Atlas Package。

它不是：

- 不会靠大模型猜测你的业务规则；
- 不是只有类图、依赖图或调用图的可视化工具；
- 不要求把所有源码都手工再写一遍注释；
- 不会因为没有安装 Axon、Spring 或 JPA adapter，就把“未采集到”伪装成“不存在”；
- 不会为了得到一个好看的答案，假装反射、动态 Bean 注册或自定义条件已经被唯一解析。

---

## 从这里开始：按你的身份选择阅读路线

### 我第一次听说 Explicit Architecture

按这个顺序阅读：

1. [阅读路线、阅读约定与词汇表](00-阅读路线、阅读约定与词汇表.md)
2. [Atlas 要解决的协作断层](01-Atlas要解决的协作断层.md)
3. [Explicit Architecture：先让意图可被看见](02-理解Explicit-Architecture.md)
4. [证据、不确定性与 Atlas Package](03-证据模型与Atlas-Package.md)
5. [第一次生成一个 Package](05-第一次生成Atlas-Package.md)

### 我是领域/应用开发者，想让代码更容易被解释

1. [什么时候应该写 Atlas 注解](06-注解的边界与使用策略.md)
2. [全部公开注解参考](07-注解完整参考.md)
3. [领域原语、Guard、规则、入参和返回值](08-领域原语、规则与操作契约.md)
4. [注解处理器与意图清单](09-注解处理器与Intent-Manifest.md)

### 我需要解释 Spring Bean、配置和实际调用

1. [Spring Bean、配置场景与有效调用](11-Spring-Bean、配置场景与有效调用.md)
2. [公共接口与嵌入式 API](14-公共接口与嵌入式API.md)
3. [CLI、HTTP 与 Web Explorer](12-CLI、HTTP与Web-Explorer.md)

### 我负责 Maven、发布或平台集成

1. [Maven Central 与 POM 完整使用手册](https://github.com/vicliu624/Explicit-Architecture-Atlas/wiki/18-Maven-Central-POM-Consumer-Guide?ref=master)
2. [Maven 工件、依赖边界与 Starter](04-Maven工件与依赖边界.md)
3. [Maven Plugin：在构建中生成 Package](13-Maven-Plugin使用指南.md)
4. [自定义分析器和运行态 Provider](15-扩展Atlas：SPI与适配器.md)
5. [安全、Workspace 与发布](16-安全、Workspace与发布.md)

---

## 最小心智模型：先记住这六个词

| 词 | 不要把它误解为 | Atlas 中的含义 |
| --- | --- | --- |
| **事实（Fact）** | 一段自动生成的解释文字 | 源码、POM、注解、框架声明等直接可观察到的技术事实。 |
| **意图（Intent）** | 覆盖源码的“正确答案” | 开发者显式声明的业务名称、责任、规则含义或私有抽象语义。 |
| **证据（Evidence）** | 一个文件路径 | 结论来自哪里、版本是什么、可信度如何、谁能看到。 |
| **资产（Asset）** | 只有一个 `Map<String,Object>` 的节点 | 领域规则、事件、操作、Bean、配置项、语义值等有独立类型的图谱对象。 |
| **场景（Scenario）** | 运行当前机器上的 Spring 应用 | 一组受控 Profile、脱敏配置和 classpath capability，用来解析可能 Bean 图。 |
| **未决（UNRESOLVED）** | 错误或失败 | Atlas 有证据证明“不能可靠唯一判断”；这比编造唯一结论更有价值。 |

---

## Atlas 生成的不是报告，而是一份可审计的数据包

```text
Java / Maven / Spring / Axon / JPA 源码
              +
Atlas 注解与编译期 Intent Manifest
              +
受控 Workspace 的场景与运行态观测
              ↓
         Atlas Package
              ↓
业务视图 / 运维视图 / 专家视图 / HTTP / Web / CLI
```

一份 Package 包含：

- 图谱节点与关系；
- 原始事实与事实关系；
- 证据和覆盖状态；
- 意图清单；
- 可选的运行态 Overlay；
- 配置场景、Bean 解析、注入解析和场景调用分派结果；
- 诊断信息，而不是被静默丢弃的失败或不确定性。

Package 可以保存、审查、离线阅读，也可以被 HTTP API 和 Web Explorer 以不同角色的方式查询。

---

## 当前实现的诚实边界

Atlas 已实现 JVM/Maven 通用分析，并以独立 Maven adapter 支持 Spring 源码/Bean 条件、Axon 源码与运行态观测、JPA 目标解析。普通用户不会因引用核心或普通 CLI 而得到 Spring、Axon、JPA 或 JDBC 传递依赖。

对于 Spring，Atlas 已能从源码和受控场景解析：`@Profile`、常见 `@ConditionalOn*`、`@Qualifier`、`@Resource(name)`、`@Named`、`@Primary`、单构造器注入、集合/Optional/Provider、接口 `implements`/父类 `extends`、配置属性和声明的 Advisor。它可以把 `gateway.charge()` 从静态接口调用进一步解析为场景中唯一活动 Bean 的本地实现方法。

但以下情况不会被伪装成确定结果：自定义 `Condition` 的任意运行逻辑、反射、动态 BeanDefinition 注册、依赖外部秘密的配置、FactoryBean 的动态产物、未被源码或运行态证据证明的代理链。Atlas 会展示候选、条件、源码和 `UNRESOLVED` 原因。

这不是功能退化，而是 Atlas 对使用者最重要的承诺：**解释必须能够经得起追问。**

---

## Wiki 的使用方式

本目录采用 GitHub Wiki 兼容的结构：

- `Home.md` 是入口；
- `_Sidebar.md` 是完整导航；
- 文件名使用中文主题，链接可直接在 GitHub Wiki、常见 Markdown 阅读器和本地编辑器中打开；
- 每页都明确区分“为什么存在”“什么时候使用”“如何使用”“不会替你做什么”。

如果你正在让另一个 AI 阅读本项目，请先让它阅读本页、[Explicit Architecture](02-理解Explicit-Architecture.md)、[Maven 工件边界](04-Maven工件与依赖边界.md)、[注解使用策略](06-注解的边界与使用策略.md) 与 [Spring 场景](11-Spring-Bean、配置场景与有效调用.md)。这样它会先理解约束和意图，再开始解释或修改项目。
