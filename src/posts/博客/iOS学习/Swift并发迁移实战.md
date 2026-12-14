---
title: Swift Concurrency 迁移实战：async/await 进老工程的那场手术
date: 2026-12-13
category: 技术博客
tag:
  - iOS
  - Swift
cover: /assets/images/cover3.jpg
---

# Swift Concurrency 迁移实战：async/await 进老工程的那场手术

"回调地狱"的老病灶，Swift Concurrency（async/await + Actor + TaskGroup）给出了官方解法。但从 2021 年发布到今天，把这套东西**接进一个存量 OC/Swift 混合老工程**，依然是少数人走完的路——文档教你语法，不教你怎么在回调、GCD、Operation 三种时代遗产共存的地基上动刀。这篇记录我们迁移的全过程，包括那些 Xcode 不告诉你的坑。

## 地基检查：迁移前必须立的三块碑

**第一碑：最低版本决策。** async/await 全功能要求 iOS 15+（`Task`/Actor 是 13/14 部分可用）。我们当时最低支持 iOS 13，方案是**新代码全用、老代码不强制**——用 `@available` 划出并发安全区。这决定了后面所有策略，没有共识就开迁，必翻车。

**第二碑：Warning 即错误。** `StrictConcurrency` 编译标记（Swift 6 语言模式）一步到位不现实，正确姿势是从 `minimal` 开始，把新增 warning 挡在 CI：

```bash
# 逐步加码: minimal -> targeted -> full
# 阶段目标不是清零, 是"不新增"
swift_flags += -strict-concurrency=minimal
```

**第三碑：约定线程边界。** 老代码靠"记得切主线程"，新代码靠 `@MainActor`。迁移期两套规则并行，最容易出的事故是"以为在后台"——所以立规则：**UI 相关类统一标 `@MainActor`，标不了的视为待改造对象**。

## 手术刀一：回调 API 的桥接模板

老工程里最多的存量是 completion handler。逐个重写不现实，先包一层 `withCheckedThrowingContinuation`：

```swift
// 老: func request(_ req: URLRequest, completion: @escaping (Result<Data, Error>) -> Void)
// 包一层, 立刻获得 async 接口:
func request(_ req: URLRequest) async throws -> Data {
    try await withCheckedThrowingContinuation { cont in
        legacySession.request(req) { result in
            switch result {
            case .success(let data): cont.resume(returning: data)
            case .failure(let err):  cont.resume(throwing: err)
            }
        }
    }
}

// 业务代码瞬间变清爽:
func loadOrderDetail(_ id: String) async throws -> Order {
    let data = try await request(.orderDetail(id))
    return try JSONDecoder().decode(Order.self, from: data)
}
```

这个模板有个著名的死法：**continuation 被 resume 两次**（老 API 的 completion 意外回调两次，比如下方那个三方 SDK）——线上表现为诡异的 crash。防御写法是加 `resumeOnce` 包装（用一个 flag 保证只 resume 一次，多余的回调打日志丢弃）。我们真踩中过：某支付 SDK 超时后回调、成功又回调，包了三个月的桥接层一夜之间全炸。

## 手术刀二：GCD 的退役顺序

不是所有 `DispatchQueue` 都要换。我们的退役优先级：

| 老写法 | 新归宿 | 说明 |
|---|---|---|
| `async(main)` 刷 UI | `@MainActor` 标注 | 根治型改造 |
| `group.notify` 并行聚合 | `withTaskGroup` | 收益最大的一类 |
| `queue.sync` 保护共享状态 | Actor | 最疼但最值得 |
| `after(deadline)` 延迟 | `Task.sleep` | 顺手换 |
| 高 IO 串行队列（日志落盘） | 保留 GCD | Actor 不擅长这个 |

TaskGroup 的示例——老代码里三个接口串行回调嵌套，改完：

```swift
func loadHomePage() async throws -> HomeData {
    try await withThrowingTaskGroup(of: PageModule.self) { group in
        group.addTask { try await self.api.banners() }
        group.addTask { try await self.api.recommends() }
        group.addTask { try await self.api.categories() }
        // 任一失败全部自动取消; 想容错就在子任务里 catch 成占位模块
        var modules: [PageModule] = []
        for try await m in group { modules.append(m) }
        return HomeData(modules: modules)
    }
}
```

冷知识一条：Task 的取消是**协作式**的——你的代码要主动检查 `try Task.checkCancellation()`，不然子任务里的大循环根本停不下来。从 `Operation` 迁过来的同学尤其注意，那边有 `isCancelled` 自动检查点，这边没有。

## 手术刀三：Actor 与"数据竞争"的真相

`queue.sync` 保护的共享状态换成 Actor 后，会遇到最反直觉的坑：**Actor 隔离在 await 处会"让出"**——

```swift
actor CartStore {
    private var items: [Item] = []
    func add(_ item: Item) { items.append(item) }
    func total() async -> Decimal {
        let snapshot = items          // 此刻快照安全
        let prices = try? await api.batchPrice(snapshot.map(\.id))
        // 但 await 之后 items 可能已经被别的调用改过了!
        return merge(snapshot, prices) // 用快照算, 别回头读 items —— 这是纪律
    }
}
```

Actor 不是"魔法锁"，它只是保证"方法内同步代码段"互斥。凡跨过 `await` 的临界区，语义全靠快照纪律。这条吃透了，Actor 才算会用；没吃透就大规模上，等于把数据竞争从"随机崩"改成了"稳定算错"。

## 迁移账单与没做的事

六个月，桥接层 40+ 个 API，TaskGroup 化并行链路 9 条，核心状态类 Actor 化 6 个。收益：网络层代码行 -18%，"回调嵌套超过三层"的文件清零，主线程卡顿监控里"锁等待"类堆栈显著减少。

没做的：Swift 6 完整语言模式（`Sendable` 全面合规的成本，对混编工程还是太高，老 OC 类型天然不 Sendable，硬上就是 `@unchecked` 满天飞，自欺欺人）；`AsyncSequence` 全面替换旧事件总线（评估下来旧总线用得好好的，收益撑不起改造面）。**迁移的终点不是"全用上"，是"每一处新并发特性都消灭了一类真实的旧问题"。**
