# 第一次生成 Atlas Package

## 你将得到什么

完成本页后，你会在一个私有 Workspace 中生成一份 `.atlas.json` Package。它不是业务工程的新运行时组件；它是对当前源码版本的可审计解释快照。

## 前置条件

- JDK 21 或更高；
- Maven 3.9 或更高；
- 已构建或从 Maven 仓库获得 Atlas CLI；
- 一个可以读取的 Java 项目目录；
- 一个**不提交到业务仓库**的 Workspace 文件。

先在 Atlas 仓库根执行：

```powershell
mvn -B verify
```

若要验证 Web：

```powershell
npm --prefix ui-layer/atlas-web run check
```

## 创建私有 Workspace

从 Atlas 仓库的 `workspace/atlas-workspace.example.yaml` 复制一份到被 Git 忽略的位置，例如：

```text
workspace/local/atlas-workspace.yaml
```

基础示例：

```yaml
schemaVersion: "1.0"
workspaceId: "workspace:billing-local"
project:
  id: "project:billing"
  displayName: "计费系统"
sources:
  projectRoot: "C:/work/billing"
  sourceRoots:
    - "C:/work/billing/service/src/main/java"
  excludedPaths:
    - "C:/work/billing/.tmp"
  sourceArchives: []
  intentManifests:
    - "C:/work/billing/target/classes/META-INF/explicit-architecture-atlas/atlas-intent.json"
runtime:
  enabled: false
scenarios:
  - id: "scenario:production"
    name: "生产静态场景"
    activeProfiles: ["prod"]
    classpathCapabilities:
      - "com.example.RemotePaymentClient"
    properties:
      payment.gateway:
        provenance: "application-prod.yml"
        value: "remote"
        redacted: false
      payment.token:
        provenance: "vault:payment/token"
        redacted: true
```

### 每个字段为什么存在

| 字段 | 意图 | 注意事项 |
| --- | --- | --- |
| `workspaceId` | Workspace 的稳定身份 | 不等于项目 ID。 |
| `project.id` | 被解释项目的稳定身份 | 一次项目生命周期内应保持稳定。 |
| `projectRoot` | 源码、POM 解析的边界 | 可以是绝对路径；它只存在 Workspace。 |
| `sourceRoots` | 精确限定生产源码根 | 不填时 JVM 分析器发现各模块 `src/main/java`。 |
| `excludedPaths` | 排除迁移镜像、临时目录、旧代码 | 必须在 `projectRoot` 内。 |
| `intentManifests` | 注解处理器生成的显式意图 | 不存在会明确报错，不会静默忽略。 |
| `scenarios` | 可复现的配置解释输入 | 不能让 HTTP 客户端临时覆盖。 |
| `redacted` | 防止秘密进入 Package | 为 `true` 时 `value` 会被删除。 |

默认生产扫描不会把 `target`、`build`、`out`、`.git`、`.tmp`、`node_modules`、测试目录混入架构图。遗留迁移目录若没有显式排除，仍可能制造虚假的类型、Bean 或调用候选，因此请认真填写 `excludedPaths`。

## 使用普通 CLI 生成 Package

先构建 CLI：

```powershell
mvn -B -pl infra-driving/atlas-cli -am package
```

然后执行：

```powershell
java -jar infra-driving/atlas-cli/target/explicit-architecture-atlas-cli-0.0.1-all.jar extract `
  --workspace workspace/local/atlas-workspace.yaml `
  --package-id package:billing:working-tree `
  --source-revision working-tree
```

输出会说明 Package 路径、节点/关系/事实数量和每个实际运行分析器的覆盖状态。普通 CLI 自带 JVM/Maven 分析；若期望 Spring、Axon、JPA 事实，请使用带相应 adapter 的 classpath 或 full CLI，而不是假设普通 CLI 会自动安装它们。

## 读取一个命名配置场景

在 `extract` 生成 Package 后：

```powershell
java -jar infra-driving/atlas-cli/target/explicit-architecture-atlas-cli-0.0.1-all.jar scenario `
  --workspace workspace/local/atlas-workspace.yaml `
  --package-id package:billing:working-tree `
  --scenario-id scenario:production
```

它会输出活动/排除/未决组件、注入候选和选择结果，以及场景调用分派。不要把它理解成“启动生产系统”；它只使用 Workspace 中明确声明、允许导出的场景输入。

## 接下来应该看什么

1. 先打开 Package Manifest 的 coverage，确认期望 adapter 真正运行；
2. 查看 diagnostics，而不是只看节点数量；
3. 对关键领域概念补充少量 [Atlas 注解](06-注解的边界与使用策略.md)；
4. 若使用 Spring，建立至少 `development` / `production` 两个场景，验证同一调用在不同配置下的差异；
5. 使用 HTTP/Web 或 CLI 展开业务、运维和专家视图。
