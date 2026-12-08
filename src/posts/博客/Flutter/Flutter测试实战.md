---
title: Flutter 测试实战：从"没法测"到测试金字塔落地
date: 2026-12-08
category: 技术博客
tag:
  - Flutter
  - 测试
cover: /assets/images/cover3.jpg
---

# Flutter 测试实战：从"没法测"到测试金字塔落地

Flutter 项目的测试现状，多数团队卡在同一个位置："都说 Flutter 好测试，可我们一行测试都没有。"难点不在 API——`flutter test` 跑起来很简单——在于**从 0 到 1 那一步该测什么**，以及**怎么让测试活过第一个迭代**（大部分团队的测试死于"改代码就红一片"）。这篇按落地顺序写，从第一个测试到回归防线。

## 第一步：从"计算函数"开始，别碰 UI

新测试的第一原则：**挑一个最不可能失败的点开张**。UI 测试脆弱、依赖多，第一次就啃它是错的。业务里的纯计算逻辑——价格计算、状态机、格式化——才是完美起点：

```dart
// lib/domain/price_calculator.dart 的伴生测试
void main() {
  group('PriceCalculator', () {
    test('会员折扣叠加优惠券, 顺序影响结果', () {
      // 真实规则: 先会员折扣, 后满减。这个用例锁住顺序
      final r = PriceCalculator().calc(
        items: [OrderItem(price: 10000, count: 2)],
        isMember: true,
        coupon: Coupon.fullMinus(threshold: 15000, minus: 2000),
      );
      expect(r.finalPrice, 16400); // 10000*2*0.92 - 2000
    });

    test('优惠券门槛按折后价判断', () {
      final r = PriceCalculator().calc(
        items: [OrderItem(price: 16000, count: 1)],
        isMember: true,
        coupon: Coupon.fullMinus(threshold: 15000, minus: 2000),
      );
      // 折后 14720 < 15000, 券不生效 —— 曾线上算错过一次
      expect(r.couponApplied, isFalse);
    });
  });
}
```

注意用例注释的写法：**每条测试讲一个人话规则，最好是一个"曾经错过的规则"**。测试的可维护性就靠这个——三个月后它红了，你能从测试名直接看懂"业务规则变了还是代码写坏了"。

## 第二步：Widget 测试，测交互不测像素

计算层有底之后，进入 Widget 测试。定位要准：它不是截图对比（那是 golden test 的事），是**"用户操作 → 界面反应"的最小回路**：

```dart
testWidgets('数量步进器: 到上限禁用加号并提示', (tester) async {
  await tester.pumpWidget(MaterialApp(
    home: QtyPicker(max: 3, onChanged: (_) {}),
  ));

  await tester.tap(find.byIcon(Icons.add));
  await tester.pump();
  await tester.tap(find.byIcon(Icons.add));
  await tester.pump();
  await tester.tap(find.byIcon(Icons.add));
  await tester.pumpAndSettle();

  expect(find.text('已达到上限'), findsOneWidget);
  // 用 widget 状态断言, 不用坐标 —— 抗 UI 微调
  final btn = tester.widget<IconButton>(
      find.widgetWithIcon(IconButton, Icons.add).first);
  expect(btn.onPressed, isNull);
});
```

三条纪律：**断言优先找语义（text/icon/key）不找坐标**；`pump` 与 `pumpAndSettle` 分清（动画没停稳就断言是"偶发红"的头号来源）；每个 `pumpWidget` 只装一个被测组件，依赖靠构造注入——组件测起来费劲，多半在设计上就该拆了。

## 第三步：依赖注入是测试的地基

"没法测"九成是"没法伪造"：Repository 直接 new、单例满天飞、时间取 `DateTime.now()`。改造三板斧：

```dart
// 1. 构造注入 + 面向接口
class OrderService {
  OrderService({required this.api, required this.clock});
  final OrderApi api;      // 测试传 fake
  final Clock clock;       // 测试传固定时钟
}

// 2. fake 手写优先于 mock 库 —— 可读可调试, 改版即报错
class FakeOrderApi implements OrderApi {
  final queue = <Order>[];
  @override
  Future<Order> fetch(String id) async => queue.removeAt(0);
}

// 3. 时间相关的逻辑必须走注入的 clock, 禁止裸 DateTime.now()
```

这里补一句集成测试：真机上的关键链路（登录→下单→支付）用 `integration_test` 包跑，但**数量要克制**——集成测试一条 2 分钟起，金字塔倒着建，CI 就废了。

## 第四步：CI 门禁，让测试活着

测试不接 CI 等于没写。接入方式对齐移动端流水线现状：

```yaml
# .github/workflows/flutter-ci.yml (片段)
- uses: subosito/flutter-action@v2
  with: { channel: stable }
- run: flutter pub get
- run: flutter analyze --fatal-infos      # 静态闸门
- run: flutter test --coverage            # 单元+widget
- run: |
    lcov --summary coverage/lcov.info | grep -E "lines\.*: [0-8][0-9]\." \
    && { echo "coverage < 90% on changed modules"; exit 1; } || true
```

门禁指标建议只卡两条：**新代码覆盖率**（老代码的历史债慢慢还，增量必须干净）和**flaky 清单**（连续偶发红的测试 48 小时内修或降级，不过夜——flaky 测试是狼来了，会杀死全团队对测试的信任）。

## 落地节奏与真实收益

给"零测试起步"团队的九十天节奏：第 1-2 周挑 3 个核心计算模块补单元（收益最快，上面价格计算那种）；第 3-6 周核心页面的关键交互进 Widget 测试（每次 2~3 条，随需求带）；第 7-12 周接 CI 门禁 + 还 fake 依赖的技术债。我们的真实账单：回归阶段的手工测试时间降了四成；最直接的——上面第二条优惠券用例上线前红过一次，测出运营改规则没同步开发，**一次拦截回本全部维护成本**。

测试的价值从来不是覆盖率数字，是"改得动"这三个字：有测试的模块，重构敢下手；没测试的模块，所有人都在绕着走。这半年最大体会是：**测试不是质量部门，是团队的胆量。**
