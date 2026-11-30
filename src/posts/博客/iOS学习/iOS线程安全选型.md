---
title: iOS 线程安全选型：锁家族实战对比与踩坑
date: 2026-11-28
category: 技术博客
tag:
  - iOS
  - 并发
cover: /assets/images/cover2.jpg
---

# iOS 线程安全选型：锁家族实战对比与踩坑

GCD 那篇讲了队列的坑，这篇讲它的姊妹话题：锁。iOS 的锁族谱挺热闹——`@synchronized`、`NSLock`、`NSRecursiveLock`、`os_unfair_lock`、`pthread_mutex`、信号量、读写锁、`@OSAllocatedUnfairLock`（Swift），每个都有存在的历史理由，也都有被用错的现场。选型乱，轻则性能白丢，重则死锁上生产。

## 先画一张谱系图

```mermaid
graph TD
    A[iOS 锁族谱] --> B[重量: @synchronized]
    A --> C[中量: NSLock 家族]
    A --> D[轻量: os_unfair_lock]
    A --> E[特殊: 信号量/读写锁/atomic]
    B --> B1[语法糖+异常安全<br/>性能最弱]
    C --> C1[NSLock 基础<br/>NSRecursiveLock 可重入<br/>NSCondition 条件等待]
    D --> D1[性能最好<br/>不可重入!]
    E --> E1[dispatch_semaphore 计数/限流<br/>pthread_rwlock 读多写少]
```

## 逐个过招：实测数据先行

同一份"30 线程 × 10 万次计数"场景的裸锁开销（真机 A 系列，Release，仅做相对参考）：

| 锁 | 单次加解锁 | 相对 | 备注 |
|---|---|---|---|
| `os_unfair_lock` | ~25ns | 1× | 现代 OC 默认之选 |
| `pthread_mutex` | ~30ns | 1.2× | unfair_lock 底层就是它 |
| `NSLock` | ~55ns | 2.2× | Objective-C 消息发送开销 |
| `@synchronized` | ~90ns | 3.6× | 全局哈希表查找 + 异常簿记 |
| `NSRecursiveLock` | ~110ns | 4.4× | 多了持有计数 |
| `@synchronized(self)` 不同对象 | 波动大 | — | 锁粒度失控的典型 |

数字会随平台变化，但量级关系多年稳定：**能用 unfair_lock 就别用 NSLock，能用 NSLock 就别 @synchronized**。

## 坑一：os_unfair_lock 不可重入

从 `@synchronized` 迁移到 `os_unfair_lock` 的团队，十个有九个先撞上这个：

```objective-c
// ❌ 死锁现场：getter 加锁，方法内又调了加锁的兄弟方法
- (NSDictionary *)snapshot {
    os_unfair_lock_lock(&_lock);
    NSDictionary *d = [self buildSnapshotLocked]; // 内部又 lock → 自锁死
    os_unfair_lock_unlock(&_lock);
    return d;
}
```

`@synchronized` 可重入养成了"套娃调用"的坏习惯，unfair_lock 下直接挂起。解法不是换回递归锁，是**拆锁内/锁外两层方法**（`xxxLocked` 命名约定，假定调用者已持锁）——这同时让"哪段代码在锁内"变得肉眼可见，是免费的代码整洁收益。

另一个冷知识：unfair_lock 必须在**堆上或 ivar 里**，绝不能是栈上临时变量传来传去；iOS 14 前用 `OSSpinLock` 的时代，优先级反转被黑出翔，unfair_lock 用"让低优先级等待"解决了它——这也是它敢叫 unfair 的原因。

## 坑二：信号量不是锁，但人人都这么用

```objective-c
// 限流三并发下载——信号量的正确打开方式
dispatch_semaphore_t sem = dispatch_semaphore_create(3);
for (Task *t in tasks) {
    dispatch_semaphore_wait(sem, DISPATCH_TIME_FOREVER);
    [self download:t completion:^{
        dispatch_semaphore_signal(sem);
    }];
}
```

信号量的本职是**计数器 + 阻塞**，适合限流、等待异步完成。当互斥锁用（create(1)）能跑，但它没有"持有权"概念：A 线程 wait、B 线程 signal 也不会报错——锁语义被破坏时毫无提示。等待异步结果用它没问题，保护临界区请老老实实用锁。

还有一个老坑：在**主线程 wait 信号量等一个主队列回调** = 经典死锁。所有 `DISPATCH_TIME_FOREVER` 的 wait，都要先问一句"我等的东西会不会排在我后面"。

## 坑三：读写锁的"读锁升级"陷阱

读多写少的共享配置，直觉是 `pthread_rwlock`。但注意：**读锁不可原地升级为写锁**——线程持读锁时再去 lock 写锁，死锁。而且多数业务里"读多写少"的前提经不起推敲：真正高频写时，rwlock 的写者饥饿反而更糟。我们的实践反而收敛了：`os_unfair_lock` + **COW（写时复制）**——读线程拿不可变快照（一次拷贝指针），写线程复制-修改-原子替换：

```objective-c
// 读侧：锁只锁一句指针交换，临界区近乎为零
- (NSArray *)currentConfig {
    os_unfair_lock_lock(&_lock);
    NSArray *snapshot = _config;   // 只取不可变引用
    os_unfair_lock_unlock(&_lock);
    return snapshot;               // 后续使用无锁
}
// 写侧：mutableCopy → 修改 → 加锁替换指针
```

写频率不高时，这套"小临界区 + 不可变快照"比 rwlock 快且不会翻车。

## 收尾：选型口诀

| 场景 | 选它 |
|---|---|
| 保护一段普通临界区 | `os_unfair_lock`（Swift: `OSAllocatedUnfairLock`） |
| 必须重入（历史包袱） | `NSRecursiveLock`，并排期重构掉 |
| 等异步完成/限流 | `dispatch_semaphore` |
| 读极多写极少 | unfair_lock + 不可变快照 COW |
| 新代码里的 `@synchronized` | 删掉，换第一行 |

锁的问题，本质上不是"哪把锁快"，而是**临界区划多大**——临界区越小，锁的重要性越低，这是比选型更根本的真理。哪天你发现自己在纠结选哪把锁，先退一步看：是不是该把那块代码拆小了。
