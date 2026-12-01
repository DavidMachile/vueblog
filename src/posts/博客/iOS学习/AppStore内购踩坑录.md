---
title: App Store 内购踩坑录：掉单、票据与状态机
date: 2026-12-01
category: 技术博客
tag:
  - iOS
  - 内购
cover: /assets/images/cover2.jpg
---

# App Store 内购踩坑录：掉单、票据与状态机

内购（IAP）是 iOS 业务里"逻辑最简单、事故最贵"的模块：流程无非"买-付-发货"，但每一步都可能出钱货两空的事——用户付了钱没到账是客诉，重复发货是资损，审核季来个支付 bug 是版本被拒。这篇把我们内购模块踩过的坑和最终的状态机设计记录下来。

## 流程全景与"最坑的一步"

```mermaid
graph LR
    A[SKPayment 发起] --> B[StoreKit 弹支付]
    B --> C[扣款成功]
    C --> D[拿到票据 receipt]
    D --> E{校验方式}
    E --> F[客户端直连 Apple 校验]
    E --> G[自研服务端校验/监听]
    F & G --> H[发货]
    H --> I[finishTransaction 完结]
```

老代码的常见死法是按这条直线顺序写。但 StoreKit 的真实行为是**异步且可能乱序**：支付回调可能迟到几分钟，App 可能被电话打断在"扣款后、发货前"，事务在 `finishTransaction` 之前**不会消失**——下次启动它会再来。记住这条铁律：**苹果会把没完结的事务重新推给你，这是特性，掉单问题一半靠它解决。**

## 状态机：把"重新推来的事务"当主流程

正确的架构是把 StoreKit 的 `paymentQueue:updatedTransactions:` 当作唯一入口，按状态分发：

```objective-c
- (void)paymentQueue:(SKPaymentQueue *)queue
    updatedTransactions:(NSArray<SKPaymentTransaction *> *)transactions {
    for (SKPaymentTransaction *t in transactions) {
        switch (t.transactionState) {
            case SKPaymentTransactionStatePurchasing:
                [self showPendingUI]; break;              // 等待中，别发货
            case SKPaymentTransactionStatePurchased:
            case SKPaymentTransactionStateRestored:
                [self verifyAndDeliver:t]; break;         // 校验+发货
            case SKPaymentTransactionStateFailed:
                [self handleFailure:t]; break;            // 用户取消≠故障
            case SKPaymentTransactionStateDeferred:
                [self showDeferredUI]; break;             // 家长审批/待确认
            default: break;
        }
    }
}
// 只有 verifyAndDeliver 成功之后才允许:
// [queue finishTransaction:t];  —— 发货失败就让它再来
```

三个反直觉但值钱的细节：

**一，发货成功才能 finish，失败宁可不 finish。** 校验服务超时，别 finish 也别报错弹窗——事务留在队列里，下次启动自动重试，用户什么都不用做。我们的掉单客诉，九成是"客户端先 finish 后发货，发货失败没钱退"造成的；改成"先发货后 finish"后掉单归零。

**二，Deferred 状态必须做 UI。** 儿童账户的家长审批、支付方式待确认都会进 Deferred，不处理的话用户对着转圈界面以为卡死。给个"等待确认中"的专属状态，苹果审核甚至专门看这个。

**三，restoreCompletedTransactions 不等于恢复会员。** 消耗型商品恢复是空转，非消耗型才该恢复；自动续期订阅的正确姿势是启动时直接拉服务端状态，恢复流程只做兜底。

## 票据校验：三条路线的取舍

| 路线 | 做法 | 问题 |
|---|---|---|
| 客户端直连 verifyReceipt | App 里 POST Apple 校验接口 | 校验结果由客户端上报，可被重放伪造；弱网校验失败率高 |
| 服务端代校验 | App 传票据，服务端验 Apple 后发货 | 安全，主流方案；注意沙盒/生产双环境探测 |
| App Store Server Notifications V2 | Apple 主动推服务端（购买/续期/退款） | 覆盖续期和退款，订阅业务必接 |

我们的最终形态是后两条组合：首次购买走服务端代校验，续订和退款全部信任 S2S 通知（退款通知延迟可到 30 分钟，客户端方案根本感知不到退款）。这里埋一条冷知识：**票据的环境要自动探测**——沙盒票据 POST 到生产校验接口会返回 21007，收到这个码就自动重发沙盒地址。别把校验地址写死，测试环境与生产环境的切换事故，几乎每次内测都要炸一回。

## 掉单自救：对账任务

状态机 + S2S 之外，留一道笨防线：服务端每天跑对账任务，拿"有票据未发货"的记录重新走发货逻辑。笨，但资损敏感的系统里，**简单可靠的笨办法是最后的体面**。

## 审核季的三条经验

1. **删除"绕过 IAP"的一切痕迹**：跳转外部支付的 H5、引导"去官网买更便宜"的文案，被拒是必然（2.3.1 条款），别赌审核员没看到；
2. **恢复购买入口要显眼**：有消耗型以外的商品，App 内必须有 Restore 按钮，缺了就是 2.5.x 被拒，我们真实挨过一发；
3. **沙盒账号回归要测"中断矩阵"**：支付中途杀 App、切后台接电话、系统弹窗拒权限、Apple ID 切账号——每个格子都有历史 bug，审核员恰好就喜欢点这些。

内购模块写到最后，你会发现它的本质是一个**分布式事务**：客户端、Apple、你的服务端三方状态要最终一致。承认它的异步性，用状态机兜住乱序，用"先发货后完结"守住钱，用 S2S 和对账兜住边界——这四句话就是内购工程的全部心法。
