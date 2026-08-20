# Atlas 要解决的协作断层

## 一套系统，为什么每个人看到的都不一样？

业务人员看到的是“订单提交后应该受理”；运维看到的是“投影延迟、处理器失败、重试”；开发者看到的是 `Controller → Service → Gateway → Handler → Repository`。三种视角都没有错，但它们经常无法互相翻译。

最危险的情况并不是系统没有文档，而是文档、代码、配置和运行态各自正确，却无法说明它们之间的关系：

- 需求写着“客户编号必须合法”，但不知道规则在 DTO 校验、领域构造器还是数据库约束中执行；
- 接口文档写着“提交订单”，却不能说明返回值代表同步成功、已受理还是仅进入异步流程；
- 调用图看见 `gateway.charge()`，却无法回答不同 Profile 下真正活动的 Bean；
- 运维看见 Projection 成功，却无法知道它更新了什么业务视图、用户为何仍看不到数据；
- 新同事看到 `CommonUtils.require...`，却无法辨别它是普通工具还是整个领域层共同依赖的业务约束语言。

这些不是“少画一张图”的问题，而是知识没有以可验证的方式连接。

## Atlas 的回答：把“能证明什么”放在解释之前

Atlas 从多个来源接收信息，但对每一种信息保持不同态度：

| 来源 | Atlas 能可靠说什么 | Atlas 不会擅自说什么 |
| --- | --- | --- |
| Java AST | 类型、方法、参数、返回、调用、继承、可识别的值流和 guard 调用 | 某个 `String` 的真实业务含义。 |
| Maven POM | Reactor、依赖、构建声明 | Effective POM、远程仓库最终解析结果，除非另有证据。 |
| Spring 源码 | Bean、注入点、条件、配置属性、声明的 Advisor | 任意自定义 `Condition` 的真实运行结果。 |
| Atlas 注解 | 开发者明确赋予的名称、责任、规则、边界 | 与源码矛盾时覆盖源码。 |
| 运行态观测 | 某时某实例的实际处理结果 | 没有采集到即一定不存在。 |

这会让 Atlas 的答案有时看起来比“智能总结”更克制。但当系统进入生产、审计、迁移或故障处置阶段，可解释且可追溯的克制比流畅的猜测更重要。

## 一个贯穿 Wiki 的例子

后续页面会反复使用这个简化例子：

```java
@Service
class PaymentService {
    private final PaymentGateway gateway;

    PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    Receipt pay(OrderId orderId) {
        return gateway.charge(orderId);
    }
}
```

如果只画静态调用图，结论止步于：

```text
PaymentService.pay → PaymentGateway.charge
```

而现实问题是：`PaymentGateway` 的哪个实现会被注入？`OrderId` 是否已经验证？`Receipt` 是否代表最终支付成功？调用是否受事务、重试、配置、代理或异步边界影响？

Atlas 的做法是增加必要、但不越界的解释层：

1. `OrderId` 可被声明/识别为领域原语，附带规则和构造证据；
2. `pay` 被建模为操作契约，拥有输入、返回和副作用；
3. `gateway` 是一个注入点，不只是字段；
4. Spring adapter 读取各 Bean 的条件；
5. Workspace 中的场景选择 Profile、属性与 capability；
6. 场景解析器计算活动 Bean 与唯一候选；
7. 只有在调用接收者、注入点、活动 Bean 和本地方法都能唯一对应时，才输出“有效调用实现”；
8. 任意一步无法证明时，保留候选和 `UNRESOLVED` 原因。

## Atlas 最终希望改变什么

Atlas 不试图取消专业分工。它希望让不同角色可以围绕同一份证据说话：

- 业务人员不必先学习 Java 才能理解为什么规则阻止了某项操作；
- 运维不必靠猜测类名来定位投影的业务影响；
- 开发者不必靠口口相传理解私有 guard、迁移对应关系或框架包装；
- AI 不必把仓库当成一团没有语义边界的 token，而能先读取显式意图、证据等级和依赖规则。

下一页会解释，实现这一目标为什么需要 Explicit Architecture，而不是再增加一层“自动文档”。

