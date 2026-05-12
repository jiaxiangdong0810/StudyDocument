# 测试策略与 CI/CD

测试不是写完代码再补的负担，而是确保代码可维护、可重构的基础设施。Flutter 提供完整的测试能力栈，配合 CI/CD 自动化才能形成完整闭环。

---

## 1. Flutter 测试金字塔

```
         ┌──────────────────┐
         │   E2E (集成测试) │  ← 少量、慢、覆盖关键路径
         │      ~10%        │     integration_test
         ├──────────────────┤
         │  Widget Tests    │  ← 适量、中速、UI 行为
         │      ~30%        │     flutter_test
         ├──────────────────┤
         │   Unit Tests     │  ← 大量、快、纯逻辑
         │      ~60%        │     test 包
         └──────────────────┘
```

**为什么是这个比例**：
- 单元测试运行最快、最稳定，适合覆盖业务逻辑
- Widget 测试验证 UI 交互，但运行较慢
- 集成测试启动真实环境，最慢、最不稳定，只覆盖核心流程

---

## 2. 单元测试

### 纯函数/类测试

```dart
// pubspec.yaml: dev_dependencies: test, mocktail

// lib/utils/calculator.dart
class Calculator {
  double calculateDiscount(double price, double rate) {
    if (rate < 0 || rate > 1) {
      throw ArgumentError('Rate must be between 0 and 1');
    }
    return price * (1 - rate);
  }
}

// test/utils/calculator_test.dart
import 'package:test/test.dart';

void main() {
  group('Calculator', () {
    late Calculator calculator;
    
    setUp(() {
      calculator = Calculator();
    });
    
    group('calculateDiscount', () {
      test('正常计算折扣', () {
        expect(calculator.calculateDiscount(100, 0.2), 80);
      });
      
      test('边界值：rate = 0', () {
        expect(calculator.calculateDiscount(100, 0), 100);
      });
      
      test('边界值：rate = 1', () {
        expect(calculator.calculateDiscount(100, 1), 0);
      });
      
      test('非法 rate 抛异常', () {
        expect(
          () => calculator.calculateDiscount(100, 1.5),
          throwsArgumentError,
        );
      });
    });
  });
}
```

### Mock 依赖

```dart
// 使用 mocktail：无需代码生成
import 'package:mocktail/mocktail.dart';

class MockApiService extends Mock implements ApiService {}
class MockCacheManager extends Mock implements CacheManager {}

void main() {
  late UserRepository repository;
  late MockApiService mockApi;
  late MockCacheManager mockCache;
  
  setUp(() {
    mockApi = MockApiService();
    mockCache = MockCacheManager();
    repository = UserRepository(mockApi, mockCache);
  });
  
  test('getUser：缓存命中时不调用 API', () async {
    final user = User(id: '1', name: 'Tom');
    
    // Arrange
    when(() => mockCache.getUser('1'))
        .thenAnswer((_) async => user);
    
    // Act
    final result = await repository.getUser('1');
    
    // Assert
    expect(result, user);
    verifyNever(() => mockApi.getUser(any())); // 验证未调用
  });
  
  test('getUser：缓存未命中时调用 API 并写缓存', () async {
    final user = User(id: '1', name: 'Tom');
    
    when(() => mockCache.getUser('1')).thenAnswer((_) async => null);
    when(() => mockApi.getUser('1')).thenAnswer((_) async => user);
    when(() => mockCache.setUser(any())).thenAnswer((_) async {});
    
    final result = await repository.getUser('1');
    
    expect(result, user);
    verify(() => mockApi.getUser('1')).called(1);
    verify(() => mockCache.setUser(user)).called(1);
  });
}
```

### 异步测试

```dart
test('Stream 数据流测试', () async {
  final controller = StreamController<int>();
  final results = <int>[];
  
  controller.stream.listen(results.add);
  
  controller.add(1);
  controller.add(2);
  controller.add(3);
  
  // 等待 microtask 执行
  await Future.delayed(Duration.zero);
  
  expect(results, [1, 2, 3]);
  await controller.close();
});

// 使用 expectLater 测试异步行为
test('使用 emitsInOrder 验证 Stream', () {
  final stream = Stream.fromIterable([1, 2, 3]);
  
  expectLater(
    stream,
    emitsInOrder([1, 2, 3, emitsDone]),
  );
});
```

---

## 3. Widget 测试

### 基础 Widget 测试

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:flutter/material.dart';

void main() {
  testWidgets('CounterPage：点击按钮计数器递增', (tester) async {
    // 1. 构建 Widget
    await tester.pumpWidget(
      const MaterialApp(home: CounterPage()),
    );
    
    // 2. 验证初始状态
    expect(find.text('0'), findsOneWidget);
    
    // 3. 触发交互
    await tester.tap(find.byIcon(Icons.add));
    await tester.pump(); // 触发重建
    
    // 4. 验证结果
    expect(find.text('1'), findsOneWidget);
    expect(find.text('0'), findsNothing);
  });
}
```

### 查找 Widget 的方式

```dart
// 按文本查找
find.text('Login')

// 按 Icon 查找
find.byIcon(Icons.search)

// 按 Type 查找
find.byType(ElevatedButton)

// 按 Key 查找（推荐：稳定）
find.byKey(const Key('submit_button'))

// 按 Widget 谓词
find.byWidgetPredicate((w) => w is Text && w.data?.startsWith('Hi') == true)

// 组合查找
find.descendant(
  of: find.byType(ListView),
  matching: find.text('Item 1'),
)
```

### 测试带依赖的 Widget

```dart
testWidgets('UserList 显示来自 Provider 的用户', (tester) async {
  final mockRepository = MockUserRepository();
  when(() => mockRepository.getUsers()).thenAnswer((_) async => [
    User(id: '1', name: 'Alice'),
    User(id: '2', name: 'Bob'),
  ]);
  
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        userRepositoryProvider.overrideWithValue(mockRepository),
      ],
      child: const MaterialApp(home: UserListPage()),
    ),
  );
  
  // 等待异步完成
  await tester.pumpAndSettle();
  
  expect(find.text('Alice'), findsOneWidget);
  expect(find.text('Bob'), findsOneWidget);
});
```

### pump vs pumpAndSettle

```dart
// pump：触发一次重建
await tester.pump();

// pump(duration)：模拟时间流逝
await tester.pump(const Duration(seconds: 1));

// pumpAndSettle：持续 pump 直到无新动画
// 但有动画循环时会死循环！
await tester.pumpAndSettle();
```

### 测试手势

```dart
testWidgets('滑动加载更多', (tester) async {
  await tester.pumpWidget(MyApp());
  
  // 滑动操作
  await tester.drag(
    find.byType(ListView),
    const Offset(0, -300), // 向上滑 300
  );
  await tester.pumpAndSettle();
  
  expect(find.text('Item 20'), findsOneWidget);
  
  // 长按
  await tester.longPress(find.byType(ListTile).first);
  await tester.pumpAndSettle();
  
  // 输入文本
  await tester.enterText(find.byType(TextField), 'hello');
  expect(find.text('hello'), findsOneWidget);
});
```

---

## 4. 集成测试（E2E）

集成测试启动完整应用，模拟真实用户操作。

```dart
// integration_test/app_test.dart
import 'package:integration_test/integration_test.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  
  group('完整登录流程', () {
    testWidgets('用户能成功登录并看到主页', (tester) async {
      // 启动应用
      app.main();
      await tester.pumpAndSettle();
      
      // 输入凭证
      await tester.enterText(
        find.byKey(const Key('email')),
        'test@example.com',
      );
      await tester.enterText(
        find.byKey(const Key('password')),
        'password123',
      );
      
      // 点击登录
      await tester.tap(find.byKey(const Key('login_button')));
      await tester.pumpAndSettle(const Duration(seconds: 5));
      
      // 验证跳转到主页
      expect(find.byKey(const Key('home_screen')), findsOneWidget);
    });
  });
}
```

### 运行集成测试

```bash
# 在真机/模拟器运行
flutter test integration_test/

# 在 CI 上运行（headless）
flutter drive \
  --driver=test_driver/integration_test.dart \
  --target=integration_test/app_test.dart
```

---

## 5. Golden 测试（视觉回归）

```dart
testWidgets('Button 视觉回归', (tester) async {
  await tester.pumpWidget(
    MaterialApp(
      home: Scaffold(
        body: Center(
          child: ElevatedButton(
            onPressed: () {},
            child: const Text('Click Me'),
          ),
        ),
      ),
    ),
  );
  
  // 第一次运行生成基准图片
  // 后续运行对比像素差异
  await expectLater(
    find.byType(ElevatedButton),
    matchesGoldenFile('button_default.png'),
  );
});
```

```bash
# 生成基准图片
flutter test --update-goldens

# 验证视觉一致性
flutter test
```

---

## 6. 测试覆盖率

```bash
# 生成覆盖率报告
flutter test --coverage

# 转换为 HTML（需要 lcov）
genhtml coverage/lcov.info -o coverage/html

# 打开报告
open coverage/html/index.html
```

### 排除不需测试的代码

```yaml
# 创建 .lcov_excludes 文件
**/*.g.dart
**/*.freezed.dart
**/main.dart
**/generated/
```

```bash
# 过滤后再生成报告
lcov --remove coverage/lcov.info \
  '**/*.g.dart' \
  '**/*.freezed.dart' \
  -o coverage/lcov.cleaned.info
```

---

## 7. CI/CD 流水线

### GitHub Actions 完整配置

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.19.0'
          channel: 'stable'
          cache: true
      
      - name: 缓存依赖
        uses: actions/cache@v3
        with:
          path: ~/.pub-cache
          key: ${{ runner.os }}-pub-${{ hashFiles('**/pubspec.lock') }}
      
      - run: flutter pub get
      
      - name: 代码规范检查
        run: flutter analyze --fatal-infos
      
      - name: 格式化检查
        run: dart format --set-exit-if-changed .
      
      - name: 单元测试 + 覆盖率
        run: flutter test --coverage
      
      - name: 上传覆盖率
        uses: codecov/codecov-action@v3
        with:
          file: coverage/lcov.info

  build_android:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.19.0' }
      - uses: actions/setup-java@v3
        with: { distribution: 'zulu', java-version: '17' }
      
      - run: flutter pub get
      
      - name: 构建 APK
        run: |
          flutter build apk --release \
            --obfuscate \
            --split-debug-info=build/symbols
      
      - uses: actions/upload-artifact@v3
        with:
          name: app-release
          path: build/app/outputs/flutter-apk/app-release.apk

  build_ios:
    needs: test
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.19.0' }
      
      - run: flutter pub get
      - run: flutter build ios --release --no-codesign
```

### 自动化签名与发布

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags: ['v*']

jobs:
  release_android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # 解码签名密钥
      - name: 解码 keystore
        run: |
          echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 -d > android/app/key.jks
      
      - name: 创建 key.properties
        run: |
          cat > android/key.properties <<EOF
          storePassword=${{ secrets.STORE_PASSWORD }}
          keyPassword=${{ secrets.KEY_PASSWORD }}
          keyAlias=${{ secrets.KEY_ALIAS }}
          storeFile=key.jks
          EOF
      
      - run: flutter build appbundle --release
      
      # 上传到 Google Play
      - uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.PLAY_STORE_SERVICE_ACCOUNT }}
          packageName: com.example.app
          releaseFiles: build/app/outputs/bundle/release/app-release.aab
          track: internal
```

---

## 8. 测试最佳实践

### 测试命名

```dart
// ❌ 模糊不清
test('test1', () {});
test('login works', () {});

// ✅ 描述行为：场景 → 操作 → 预期
test('登录页：输入正确凭证后，跳转到主页', () {});
test('购物车：添加重复商品时，数量递增而非新增', () {});
```

### AAA 模式

```dart
test('订单总价计算', () {
  // Arrange：准备数据
  final cart = Cart()
    ..addItem(Item(name: 'A', price: 10, quantity: 2))
    ..addItem(Item(name: 'B', price: 20, quantity: 1));
  
  // Act：执行操作
  final total = cart.calculateTotal();
  
  // Assert：验证结果
  expect(total, 40);
});
```

### 测试分层

```
test/
├── unit/                    # 单元测试
│   ├── models/             # 数据模型
│   ├── repositories/       # 数据层
│   └── services/           # 业务逻辑
├── widget/                  # Widget 测试
│   ├── pages/              # 页面级
│   └── components/         # 组件级
├── integration/             # 集成测试
│   └── flows/              # 业务流程
└── golden/                  # 视觉回归
```

---

## 9. 测试速查表

| 场景 | 工具 | 关键 API |
|------|------|----------|
| 业务逻辑测试 | test | `expect`, `group`, `setUp` |
| Mock 对象 | mocktail | `Mock`, `when`, `verify` |
| Widget 渲染 | flutter_test | `pumpWidget`, `find`, `tap` |
| Provider/Riverpod | ProviderScope | `overrides`, `overrideWithValue` |
| 异步操作 | test/flutter_test | `expectLater`, `emitsInOrder` |
| 视觉回归 | flutter_test | `matchesGoldenFile` |
| 端到端流程 | integration_test | `IntegrationTestWidgetsFlutterBinding` |

### 测试覆盖率目标

| 层级 | 目标覆盖率 | 重点 |
|------|------------|------|
| Models/Utils | > 90% | 纯逻辑必须高覆盖 |
| Repositories | > 80% | 业务逻辑核心 |
| BLoCs/Notifiers | > 80% | 状态管理逻辑 |
| Widgets | > 50% | 关键交互行为 |
| 整体 | > 70% | 综合指标 |

**核心原则**：
- 测试是文档：好的测试用例就是最好的使用说明
- 测试驱动重构：有测试才敢大胆改代码
- CI 即门禁：测试不通过不允许合并
- 覆盖率不是目标：质量比数字重要，关键路径必须覆盖
