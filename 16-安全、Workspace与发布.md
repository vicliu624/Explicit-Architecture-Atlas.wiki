# 安全、Workspace 与发布

## Atlas 的解释力越强，越不能忘记它正在接触什么

要解释一个工程，Atlas 可能接触源码、构建描述、编译产物、source JAR、配置条件、运行态导出和运维状态。它们里面很可能有：

- 私有仓库路径和内部模块名；
- 第三方协议、业务规则和未公开实现；
- Profile 与部署结构；
- token、密码、连接串、身份证号、订单号或事件 payload；
- 生产实例的运行状态与故障细节。

因此 Atlas 的安全模型不是“把页面藏起来”这么简单，而是从输入、领域对象、Package、HTTP 到 AI 输出逐层限制。

## Workspace 是私有部署输入，不是 Package 内容

Workspace YAML 告诉 Atlas“在哪里读取、在什么受控场景下解释、允许哪些运行态导出”。它可能包含绝对路径、内部归档位置或部署来源，所以必须位于私有目录、部署配置或受访问控制的 CI secret/config 中。

核心约束是：**Workspace 绝不能整体序列化进 AtlasPackage，也不能作为 Maven 工件或公开资料提交。**

推荐目录布局：

~~~
业务仓库/
  workspace/atlas-workspace.example.yaml       ← 可提交的无秘密模板

私有部署目录/
  workspace.yaml                               ← 实际绝对路径与场景
  content/                                     ← 受控内容包
  source-archives/                             ← 已审核 source JAR
  runtime-exports/                             ← 已脱敏运行态导出
  packages/                                    ← 生成的 Atlas Package
~~~

模板可以解释字段，但不能写入真实路径、用户名、token、秘密 property value 或生产导出文件。

## Workspace 字段与信任边界

### 基础字段

| 字段 | 用途 | 是否应该进入 Package |
| --- | --- | --- |
| schemaVersion | Workspace 格式版本。 | 否。 |
| workspaceId | 私有工作区身份。 | 仅可作为受控证据摘要，不序列化完整 Workspace。 |
| project.id / displayName | 被分析项目身份与展示名。 | 项目 id 可进入 Package；显示名按发布策略。 |
| conventionProfileFile | 团队约定 Profile 路径。 | 路径不进入 Package；其解释结果可进入。 |

### sources

| 字段 | 约束 |
| --- | --- |
| projectRoot | 被分析工程根。是私有路径，不应进入 Package。 |
| sourceRoots | 可选生产源码根，解析后必须在 projectRoot 内。 |
| excludedPaths | 永不分析的路径，解析后必须在 projectRoot 内。 |
| sourceArchives | 可供专家查看的 source JAR；必须由服务管理员显式启用。 |
| intentManifests | 注解处理器产物位置；可有多个模块。 |

sourceRoots/excludedPaths 的“必须位于 projectRoot 内”不是形式校验，而是防止配置把 Atlas 变成任意目录扫描器。sourceArchives 与 intentManifests 仍应由部署策略白名单化，尤其不要把用户可控路径直接写入 Workspace。

### content

content.root 指向私有内容包。Content Bundle 的作用是引用经过允许的设计说明、源归档或补充材料；它不是让 Web 客户端输入任意文件名后由服务端读取文件的后门。内容读取者必须以 Package 中的已知引用为索引，并遵守 EvidenceVisibility。

### runtime

| 字段 | 含义 | 安全要求 |
| --- | --- | --- |
| enabled | 是否允许导入运行态。 | 默认 false；必须由部署负责人显式开启。 |
| providers | 选择哪些已安装 RuntimeSignalProvider。 | 只允许稳定 provider id，避免外部类名/路径注入。 |
| observationFiles | 离线脱敏导出文件位置。 | 不应是生产日志全文或含秘密的文件。 |

连接凭据不属于 WorkspaceRuntime，也不应该流入 Atlas Package。需要访问受保护系统时，凭据由安全运行环境注入给 provider，并保持最小权限、可审计、可撤销。

## Configuration Scenario 中的秘密处理

场景属性使用三字段：

~~~yaml
properties:
  payment.gateway:
    provenance: "deployment config revision 2026-08"
    value: "remote"
    redacted: false
  payment.api-token:
    provenance: "secret manager reference"
    value: ""
    redacted: true
~~~

规则如下：

- 每个 property 必须显式有 provenance 和 redacted；
- redacted 为 false 时，value 必须是非空文本；
- redacted 为 true 时，领域对象构造阶段会将 value 清空，即使配置文件里意外带入了值；
- Package 序列化、HTTP、Web、日志和后续读取只会看到空值与 redacted 标记；
- 如果该秘密影响某个条件，场景解析应给出 UNRESOLVED，而不是尝试猜测或泄露秘密。

provenance 是“值从哪里来”的标签，例如 deployment config revision、secret manager reference、CI variable。它不是秘密值，也不应写入敏感 URL、账户名或 token。

## EvidenceVisibility 与角色化输出

每条 Evidence 有来源、声明/观察状态、定位、source revision、可见性、分析器 id 和说明。可见性用于避免同一份 Package 被不同读者看到不该看到的细节。

推荐原则：

| 受众 | 可以看到 | 不应该看到 |
| --- | --- | --- |
| 业务读者 | 概念、规则、用例目的和安全摘要。 | 私有文件路径、专家 locator、秘密条件。 |
| 运维读者 | 健康摘要、采集时间、影响范围、建议动作。 | 原始 payload、凭据、异常全文。 |
| 专家读者 | 允许范围内的源码定位、分析器、关系与诊断。 | Workspace 任意路径、未授权 source JAR、秘密。 |
| AI | 任务所需且其权限允许的视图/证据。 | 任何比调用者权限更高的原始数据。 |

角色化 View Query 是强制边界。不要为了“方便前端”暴露 AtlasPackage 原始 JSON；不要在客户端用 asset id 反推出本机路径；不要让模型输出中复述 expert-only 信息。

## Source JAR 与源码查看

专家源码功能默认关闭。启用时必须同时满足：

1. 服务以 enable-expert-source 显式启动；
2. Workspace 声明至少一个 sourceArchive；
3. 请求通过 Package id 与 asset id 定位，不能传入任意文件路径；
4. SourceArchiveReader 只从被允许的 archive 中读取与该资产对应的源；
5. UI/HTTP 只返回必要片段和受控定位。

这可以防止“架构浏览器”变成远程文件浏览器。source JAR 也应与 Package 的 sourceRevision 对齐；不匹配时应显示诊断，而不是展示可能属于另一个版本的代码。

## 运行态观测的最小化原则

Runtime Overlay 不是设计图的替代。它是某个时间、某个范围、某个环境下的观察，必须保持：

- 时间戳；
- 采集来源和 evidence；
- 脱敏/丢弃属性计数；
- 采样范围、事件/处理器/目标标识；
- 与静态图成功关联或未关联的诊断；
- 覆盖边界（没有看到不代表没有发生）。

不要采集：

- 事件/HTTP 的完整业务 payload；
- 用户个人信息；
- access token、cookie、Authorization header；
- 数据库 URL、密码、JVM 全部系统属性；
- 未过滤异常 stack trace 和日志正文。

如果某项调试必须临时采集更敏感的信息，应放在 Atlas Package 之外的受专门审批和保留期控制的排障渠道中。

## 发布 Atlas Package 前的分级

| 发布级别 | 可包含 | 适合场景 |
| --- | --- | --- |
| 内部设计包 | 受限源码定位、完整意图、静态事实、脱敏场景。 | 团队内部开发/AI 辅助。 |
| 受控运维包 | 内部设计包加脱敏 Runtime Overlay。 | 内网运维、审计与故障协作。 |
| 外部/开源摘要 | 明确允许的业务/架构概览，移除私有定位、内部模块、场景、运行态。 | 对外文档。 |

不要假设“Package 是 JSON，所以天然安全”。发布前应执行 content/locator/attribute 审查、红队关键词扫描、路径检查和访问控制确认。

## 发布与可复现性清单

每份可交付 Atlas Package 至少记录：

- packageId、projectId、schema 版本；
- sourceRevision 和构建时间；
- 使用的分析器 id/版本及 Coverage；
- Intent Manifest 构建状态；
- Convention Profile 的版本/摘要；
- 命名 Scenario 的 id、provenance 与红脱敏状态（但不含秘密）；
- Runtime Overlay 的采集时间、范围与 provider（若存在）；
- 存储位置、访问级别、保留期和责任人。

这份清单的目的不是增加手续，而是让未来的人能够回答：“这是哪个版本的解释？依据是什么？谁有权看到？它缺什么？” 当 Atlas 面向 AI 时，这四个问题尤为重要。
