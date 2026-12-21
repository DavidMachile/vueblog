---
title: iOS 调试功力：LLDB 命令与现场勘查术
date: 2026-12-21
category: 技术博客
tag:
  - iOS
  - 调试
cover: /assets/images/cover2.jpg
---

# iOS 调试功力：LLDB 命令与现场勘查术

排同一个 bug，有人十分钟有人一整天，差距很少在智力，在工具功力。Xcode 的断点面板人人会点，但 LLDB 真正的火力藏在那行 `(lldb)` 提示符后面——一个可以对你进程为所欲为的命令行。这篇把我们组内调试培训的压箱货整理出来：常用命令、断点高级玩法、以及几个"案发现场勘查"的真实案例。

## 先立一个观念：断点是相机，不是陷阱

新手用断点=暂停+肉眼看变量；老手用断点=**在不打断用户流程的前提下采集现场**。差别在三个高级开关（右键断点→Edit Breakpoint）：

**一，Automatically continue after evaluating——只打日志不暂停。** 线上偶现的问题，加十个这种断点，让日志替你看完整条链路：

```plaintext
# 断点 Action 里写表达式, 每次命中打印后自动放行
expr -O -l objc -- (void)NSLog(@"[dbg] order=%@ state=%ld", order, (long)self.state)
```

**二，条件断点——循环一万次，只在第 9999 次停。** `index == 9998 && value < 0`，比"打印一万行再肉眼找"优雅一万倍。Crash 栈指向 for 循环里 `array[i]` 越界，条件断点五分钟定位。

**三，Debugger Command 动作——断点命中直接执行 lldb 命令**，比如命中即 `bt`，给"不知道哪来的调用"装了个自动相机。

## 十二条常备命令

```bash
(lldb) po self.view                    # 打印对象(调 description), 日常之王
(lldb) e (void)[self debugReflow]      # expr 的缩写: 现场调方法, 想调什么调什么
(lldb) bt all                          # 所有线程调用栈(死锁排查第一步)
(lldb) frame variable -G false         # 当前帧全部变量, 关掉十六进制分组
(lldb) image lookup -address 0x1a2b... # 地址是谁? 系统库野指针定位神器
(lldb) memory read -fx -s8 0x1a2b 16   # 读内存, 查结构体被谁踩了
(lldb) breakpoints command move 1.2 "thread list"  # 断点联动
(lldb) thread select 3                 # 多线程现场跳线程
(lldb) e (BOOL)[UIApp setValue:@(YES) forKey:@"hiddenStatusbar"]  # 现场改运行时状态
(lldb) help expression -w              # 忘语法不丢人, help 才是语法书
(lldb) image list                      # 载入了哪些库(动态库没加载的确认)
(lldb) detach                          # 带伤撤离, 保住现场进程
```

`po` 的进阶是 **`po (Class)` 摸类方法列表 + `expr` 现场实例化**——接手老工程时，比翻头文件快得多。`image lookup -address` 是崩溃排查利器：拿到可疑地址先查它是谁，"以为是野指针其实是被优化掉的符号"这种冤案，一查就破。

## 三个勘查现场实录

**案例一：点不动的按钮。** UI 无响应，栈里全是 runloop 空转。`bt all` 发现主线程卡在 `_dai_fsync`——有人往主线程塞了同步写文件。改队列一行代码，结案。教训：**主线程卡死类问题，`bt all` 一梭子比看一百行代码快。**

**案例二：消失的 0.5 秒。** 页面进入偶现卡顿，Instruments 抓不到（偶现）。回到 Xcode，给"页面出现"挂一个自动继续断点打时间戳，给"网络回调"同样挂一个，让线上真机自己记账——三天后日志汇总，0.5 秒花在同步读取一个 300KB 的 UserDefaults（对，又是它，网络层那篇的伏笔）。教训：**偶现问题靠"断点+采样"，不靠"本地复现"。**

**案例三：谁改了我的约束。** 布局错乱，改约束的调用方查不到。给 `setActive:` 加符号断点（`breakpoint set -n "-[NSLayoutConstraint setActive:]"`）+ 条件（约束标识包含可疑字符串），命中即 `bt`——抓到某个基类里"统一清理约束"的神助攻。教训：**"谁调用了我"类问题，符号断点 + 条件是标准答案。**

## 符号断点：系统方法上的伏击圈

`breakpoint set -n` 支持任何符号——不限于你自己的代码：

```bash
(lldb) break set -n "-[UITextField setText:]"     # 谁在改输入框
(lldb) break set -n "objc_exception_throw"          # 异常在抛出瞬间停, 而不是崩溃后
(lldb) break set -n "-[NSNotificationCenter postNotificationName:object:userInfo:]"
```

`objc_exception_throw` 这个断点值得单独圈出来：OC 异常默认崩溃现场在 `@throw` 之后很远，挂上这个符号断点，**异常抛出的瞬间进程就停在案发现场**，`bt` 直接看到肇事调用栈——比读崩溃日志的残骸幸福太多。

## 收尾

LLDB 的功力分层，其实就是问题排查的三层境界：会打 `po` 是查资料层；会条件断点、自动继续、断点联动，是**设计现场**层；会在系统符号上设伏、用 `expr` 现场改状态做实验，是**主动勘查**层。工具都一样，差距在于你把它当"暂停键"还是当"示波器"。下次 bug 来时先问自己：我是要读代码猜，还是让进程自己交代？
