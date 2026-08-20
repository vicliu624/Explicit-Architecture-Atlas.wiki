# 证据模型与 Atlas Package

## 为什么 Atlas 不能只生成一段解释文字？

“这个方法会调用远程支付”这种话在会议中很有用，但它经不起下一句追问：**依据是什么？在哪个版本？在什么配置下？如果条件不满足会怎样？**

Atlas 的第一原则因此是证据优先。每个重要节点和关系都保留可回跳的 `Evidence`，每个推导都保留输入事实，每个未能可靠推导的部分都保留诊断或 `UNRESOLVED`。

## 五种信息，不要混在一起

| 信息层 | 例子 | 在 Package 中的作用 |
| --- | --- | --- |
| **Fact** | 源码存在 `gateway.charge()`；POM 声明一个模块 | 技术事实底座。 |
| **Intent** | `@AtlasProjection` 说它是“订单摘要” | 赋予稳定业务名称、责任和非显然语义。 |
| **Content** | ADR、术语说明、运维处置文档 | 人类可读知识；不伪装成源码事实。 |
| **Derived** | 由注入、条件、场景推导出有效实现 | 必须保留规则与输入证据。 |
| **Runtime Overlay** | 某时投影处理成功、重试、延迟 | 独立于静态设计，可过期且可撤换。 |

## Evidence 的六个问题

每份 `Evidence` 至少回答：

1. **来自哪里**：`SOURCE_CODE`、`ANNOTATION_MANIFEST`、`WORKSPACE_CONFIGURATION`、`RUNTIME_SYSTEM` 等；
2. **这是观察、声明还是推导**：例如 `OBSERVED`、`DECLARED`、`DERIVED`；
3. **可信状态**：可验证、冲突、过期还是未决；
4. **定位在哪里**：使用 `project://`、`archive://`、`maven://`、`runtime://`、`document://`、`generated://` 等受控 URI，而不是直接泄露本机绝对路径；
5. **对应哪个版本**：`sourceRevision` 让解释与代码版本相连；
6. **谁可以看到**：业务安全、运维安全或仅专家可见。

因此，Atlas 不把源码路径、私有 Workspace、Token、原始 payload 塞进公开 Package。

## Atlas Package 的结构

```text
AtlasPackage
├── manifest                 版本、Package ID、项目 ID、分析覆盖度
├── designAtlas              类型化节点与关系
├── facts                    原始可验证事实及事实关系
├── intents                  注解处理器产生的显式意图
├── content                  可选人类内容
├── runtimeOverlay           可选、可过期的运行态观测
└── diagnostics              歧义、失败、未决和安全提醒
```

### Manifest：先看“覆盖了什么”，再看“没有什么”

每个分析器会生成一条 `CoverageReport`，状态例如：

- `COMPLETE`：在该能力的承诺范围内已完成；
- `PARTIAL`：发现部分可解析内容，也有错误/无法解析项；
- `NOT_APPLICABLE`：当前项目不适用，例如没有 `pom.xml` 时 Maven 分析不适用；
- `FAILED`：分析器自身无法执行；
- `NOT_IMPLEMENTED`：契约预留但当前能力未实现。

这意味着“没有发现 Axon Event”与“没有安装 Axon adapter”不是同一句话。前者需要查看已运行 Axon 分析器的覆盖；后者只能说明这项事实尚未采集。

### Design Atlas：不是一张万能表

Atlas 的节点实现 `ArchitectureAsset`。它们共享稳定 ID、名称、属性与证据，但仍有不同类型：

- `BusinessConcept`、`ApplicationUseCase`、`DomainConstraint`；
- `DomainEvent`、`Projection`、`ProcessManager`、`EndpointOperation`；
- `CodeElement`、`DataTarget`、`ExternalBoundary`；
- `SemanticValue`、`OperationContract`；
- `ComponentDefinition`、`InjectionPoint`、`ConfigurationProperty`、`ConfigurationScenario`。

关系也拥有受控语义，例如 `CALLS`、`ACCEPTS`、`RETURNS`、`VALIDATES`、`DEFINES_BEAN`、`REQUESTS_BEAN`、`RESOLVES_TO`、`ACTIVATES_WHEN`、`INTERCEPTS`、`IMPLEMENTS`。不要把这些关系当作任意字符串；它们决定专家视图和场景解析器如何解释图谱。

## 稳定 ID 为什么重要

`AtlasId` 是 Package 内跨版本引用的稳定身份。业务注解中的 `id` 应反映业务概念，而不是一行源码的位置；自动产生的技术节点会使用 `derived:` 等可辨认前缀。Windows 文件名不允许 `:`，因此文件存储会以安全编码保存 Package 文件，但 JSON Manifest 内仍保留原始稳定 ID。

一个好的 ID 例子：

```text
order-id-format
order-created
order-summary-projection
package:billing:2026-08-20
scenario:production
```

一个坏的 ID 例子：

```text
rule-1
customerId-check-v2-final
C:\work\project\src\main\java\... 
```

## 场景解析结果也属于 Package 的可读对象

静态 Package 保存可能 Bean 图和命名 `ConfigurationScenario`。当 CLI、HTTP 或 Web 请求某个场景时，会得到 `ScenarioResolution`：

- 每个组件的 `ACTIVE` / `EXCLUDED` / `UNRESOLVED` 状态及原因；
- 每个注入点的候选与最终选择；
- 每条相关调用的 `STATIC_ONLY` / `RESOLVED` / `EXCLUDED` / `UNRESOLVED`；
- 已选择的 Bean、有效本地实现方法和声明 Advisor；
- 诊断，例如未满足或歧义的 Bean 注入。

详情见 [Spring Bean、配置场景与有效调用](11-Spring-Bean、配置场景与有效调用.md)。

## 一条重要的安全规则

`ScenarioProperty` 一旦标记 `redacted: true`，值会在领域对象构造时被清空。它不会因为序列化、HTTP、Web、日志或再次读取 Package 而重新出现。Atlas 可以用“该秘密决定了条件但不可见”解释不确定性，却不能泄露秘密本身。

