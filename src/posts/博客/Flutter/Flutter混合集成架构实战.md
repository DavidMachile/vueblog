---
title: Flutter add-to-app 混合集成实战：工程架构与三条路线
date: 2026-12-04
category: 技术博客
tag:
  - Flutter
  - 混合开发
cover: /assets/images/cover3.jpg
---

# Flutter add-to-app 混合集成实战：工程架构与三条路线

"App 全部重写成本太高，但新功能想用 Flutter 做"——这是 add-to-app（混合集成）存在的意义，也是它所有麻烦的来源：Flutter 从"一个独立的世界"降级成"宿主的客人"，引擎生命周期、路由栈、构建流水线、发版节奏，全部要重想一遍。这篇把我们半年混合架构的工程决策记下来，尤其是三条集成路线的取舍。

## 集成前先定三件事

动手写代码之前，有三个决策决定后面所有工程的形状：

**1. Flutter 代码放哪？** 独立仓库（宿主通过产物依赖）还是同仓子目录（源码依赖）？我们最终选了**同仓 + Flutter 模块独立目录**：混合项目最怕"Flutter 改了宿主不知道"，同仓让一次 MR 同时改两侧，CI 一起跑。独立仓库适合平台组成熟的团队，不成熟的团队用它只会制造版本地狱。

**2. 引擎怎么活？** 每次进 Flutter 页面创建一个 `FlutterEngine` 再销毁，还是全局单例常驻？前者首进快退快但每次冷启引擎 300ms+，后者内存常驻 100MB+ 但进出无感。我们的答案：**单引擎常驻 + 预热**——App 启动后空闲期就 `warmUp`，第一个 Flutter 页面打开时间从 480ms 降到 90ms。

**3. 页面栈谁管？** Flutter 内部路由（Navigator）和原生路由栈（UINavigationController）的交互，是混合架构最大的坑位，下面单说。

## 三条路线的取舍

| 路线 | 做法 | 适合 | 代价 |
|---|---|---|---|
| A. 整页级 | 一个 FlutterEngine + FlutterViewController 对应一个原生页面 | 新增独立页面（活动页、设置中心） | 页面内跳原生、原生跳 Flutter 全靠路由表 |
| B. 视图级 | FlutterView 作为子视图嵌入原生页面（PlatformView 反向） | 局部区块（推荐流卡片） | 手势冲突、生命周期同步繁琐 |
| C. 栈管理级 | flutter_boost 类框架接管双侧路由栈 | Flutter 页面间互相跳转多、需要保栈 | 框架学习成本、版本跟进成本 |

我们的选择是 **A 起步，C 收口**：第一阶段只有 3 个活动页用整页级，两周跑通； Flutter 页面超过 10 个后跳转关系爆炸，切到 boost 类栈管理。教训是：**页面数没到量级就引框架，是在为想象中的问题付真实的债**；但到了量级还手写路由表对账，是在为现实的灾难裸奔。切换时机就是"双端路由表开始靠人肉同步"的那天。

## iOS 侧集成的四个具体坑

```ruby
# 宿主 Podfile 集成 flutter module（路线 A 典型形态）
install! 'cocoapods', :warn_for_unused_master_specs_repo => false
flutter_application_path = '../flutter_module'
load File.join(flutter_application_path, '.ios', 'Flutter', 'podhelper.rb')

target 'MyApp' do
  install_all_flutter_pods(flutter_application_path)
  # ... 原生依赖
end

post_install do |installer|
  flutter_post_install(installer)   # 关键: 修 pod 的 deployment target 与 bitcode
end
```

**坑一：deployment target 不一致。** Flutter 要求的最低 iOS 版本和宿主不同，podhelper 没生效时表现为链接期符号缺失。`flutter_post_install` 必须挂，挂了还要确认生效（podspec 里 min version 检查）。

**坑二：产物模式的版本号对不上。** CI 上 Flutter 以产物（framework + 资源）形式进仓时，`Flutter.xcframework` 的架构切片要按打包目标选（模拟器还是真机），选错的表现诡异：本地好、CI 崩，或 TestFlight 好、App Store 拒。

**坑三：内存告警时谁让路。** 混合 App 的内存大头在 Flutter 侧纹理缓存，原生收到 `didReceiveMemoryWarning` 不会帮你清。要在原生告警回调里经通道通知 Flutter 侧执行 `binding.caches` 清理与图片缓存压缩，我们这条通道把 OOM 率压掉了四成（配合 OOM 那篇的监控闭环）。

**坑四：启动链路的隐式依赖。** `FlutterEngine` 的 dart VM 初始化会抢占启动 CPU，冷启动优化里它是新面孔。我们把 warmUp 从"启动空闲期"再往后压到"首屏可交互后"，冷启动指标恢复，第一个 Flutter 页面用户平均 30 秒后才访问，预热完全来得及。

## 发版节奏：混合架构的终极问题

Flutter 的价值是双端一次开发，add-to-app 的现实是**发版要两侧对齐**。我们最后立了"双时钟"规矩：原生按双周车发版；Flutter 侧业务赶不上车就不等——活动类页面全走"原生壳 + Flutter 页面产物随 CDN 下发"（热更新思路，注意 iOS 侧只能下发资源级，代码级 JIT 红线不能碰）；功能类页面必须跟车，MR 里 Flutter 与宿主改动绑定评审。规矩立完，协作摩擦的锅从"架构"移到了"流程"，剩下的就是人类的问题了。

## 收尾

add-to-app 不是"过渡方案"的贬义词，对合适的团队它是终态：原生体验的壳 + 跨平台的业务增量。但它要求你把三个问题在第一天想清楚——代码放哪、引擎怎么活、路由谁管。这三个想清楚了，Flutter 就是最好用的客人；想不清楚，它就是你系统里最难缠的房客。
