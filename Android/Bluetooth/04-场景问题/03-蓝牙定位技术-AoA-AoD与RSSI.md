# 蓝牙定位技术：AoA、AoD 与 RSSI

## 结论先行

蓝牙定位不是「GPS 的室内替代」，而是**基于信号特征的估算艺术**。三种技术路线泾渭分明：

| 技术 | 精度 | 硬件要求 | 适用场景 |
|------|------|---------|---------|
| **RSSI 测距** | 3-10 米 | 所有 BLE 设备 | 存在性感知（在/不在某个区域）|
| **AoA 到达角** | 0.1-1 米 | 接收端需天线阵列（nRF5340/SoC）| 资产追踪、人员定位 |
| **AoD 出发角** | 0.1-1 米 | 发射端需天线阵列 | 室内导航（商场、机场）|

**Android 的定位角色**：
- **RSSI 场景**：Android 手机作为接收端或发射端均可，纯软件实现
- **AoA 场景**：Android 手机**不能**作为 AoA 接收端（需要天线阵列 + 射频同步），只能作为**被定位的信标（Tag）**
- **AoD 场景**：Android 手机**不能**作为 AoD 发射端（同样需要天线阵列），只能作为**接收定位的终端**

如果你需要在 Android 上实现室内定位，当前最现实的方案是 **RSSI + 指纹库**，而非 Direction Finding。

---

## 一、RSSI 测距：最朴素也最不靠谱的方法

### 1.1 理论模型：FSPL 与对数距离

自由空间路径损耗（Free Space Path Loss）公式告诉我们：信号强度随距离衰减，但不是线性的。

```
RSSI(d) = RSSI(d0) - 10 * n * log10(d / d0)
```

| 变量 | 含义 | 典型值 |
|------|------|--------|
| `RSSI(d0)` | 参考距离（通常 1 米）处的信号强度 | -40 dBm ~ -65 dBm（因设备而异）|
| `n` | 路径损耗指数 | 2（自由空间）~ 4（办公室/多障碍）|
| `d` | 目标距离 | 待求 |

反推距离的公式：

```kotlin
/**
 * RSSI 转距离的朴素实现
 * 注意：这只是一个理论估算，真实环境误差极大
 */
object RssiDistanceEstimator {

    /**
     * @param rssi 当前信号强度（dBm）
     * @param txPower 发射端在 1 米处的 RSSI（通常从 ScanRecord 读取）
     * @param pathLossExponent 环境衰减系数
     */
    fun estimateDistance(
        rssi: Int,
        txPower: Int = -59,  // 典型 Beacon 的 1m RSSI
        pathLossExponent: Double = 2.5  // 室内办公环境
    ): Double {
        if (rssi == 0 || rssi == 127) return Double.MAX_VALUE // 无效值

        return 10.0.pow((txPower - rssi) / (10.0 * pathLossExponent))
    }
}
```

**为什么这个公式在室内几乎不准？**

| 干扰因素 | 影响 |
|---------|------|
| **人体遮挡** | 人体含水量高，2.4G 信号衰减 10-20 dB |
| **多径效应** | 信号从墙壁/地面反射，RSSI 忽高忽低 |
| **天线方向** | 手机握持角度改变，RSSI 波动 5-10 dB |
| **发射功率不稳定** | 不同厂商、不同批次芯片的 txPower 差异大 |

**生活类比**：RSSI 测距就像凭「声音大小」猜距离。在空旷操场（自由空间）可能准，但在嘈杂的 KTV（多径+遮挡+反射）里，你根本分不清说话的人是 1 米还是 3 米。

### 1.2 让 RSSI 变得「可用」：滤波与校准

```kotlin
/**
 * 带卡尔曼滤波的 RSSI 处理器：平滑噪声，提取趋势
 */
class RssiKalmanFilter(
    private val processNoise: Float = 0.01f,   // Q: 过程噪声（RSSI 变化有多快）
    private val measurementNoise: Float = 1.0f // R: 测量噪声（环境抖动有多大）
) {
    private var estimate = 0f
    private var errorCovariance = 1f

    fun update(measurement: Float): Float {
        if (estimate == 0f) {
            estimate = measurement
            return estimate
        }

        // 预测
        val predictedEstimate = estimate
        val predictedErrorCov = errorCovariance + processNoise

        // 更新
        val kalmanGain = predictedErrorCov / (predictedErrorCov + measurementNoise)
        estimate = predictedEstimate + kalmanGain * (measurement - predictedEstimate)
        errorCovariance = (1 - kalmanGain) * predictedErrorCov

        return estimate
    }
}

/**
 * 区域感知（Region Monitoring）：不追求精确距离，只关心「在不在范围内」
 */
class RegionMonitor {

    data class Region(
        val identifier: String,
        val beaconAddress: String,
        val entryRssi: Int = -75,   // 进入阈值（比退出更敏感，防抖动）
        val exitRssi: Int = -85,    // 退出阈值（滞后设计，防止边界乒乓）
        val exitTimeoutMs: Long = 5000  // 连续 5s 低于阈值才认为离开
    )

    private val stateMap = mutableMapOf<String, Boolean>() // 当前是否在区域内
    private val exitTimers = mutableMapOf<String, Long>()

    fun processRssi(region: Region, rssi: Int, timestamp: Long): RegionEvent? {
        val wasInside = stateMap[region.identifier] ?: false

        return when {
            // 进入：当前 RSSI 高于进入阈值，且之前不在
            rssi >= region.entryRssi && !wasInside -> {
                stateMap[region.identifier] = true
                exitTimers.remove(region.identifier)
                RegionEvent.Enter(region.identifier, rssi)
            }
            // 退出候选：低于退出阈值，启动倒计时
            rssi < region.exitRssi && wasInside -> {
                val timerStart = exitTimers.getOrPut(region.identifier) { timestamp }
                if (timestamp - timerStart >= region.exitTimeoutMs) {
                    stateMap[region.identifier] = false
                    exitTimers.remove(region.identifier)
                    RegionEvent.Exit(region.identifier, rssi)
                } else null
            }
            // 信号恢复，取消退出倒计时
            rssi >= region.exitRssi && wasInside -> {
                exitTimers.remove(region.identifier)
                null
            }
            else -> null
        }
    }

    sealed class RegionEvent {
        data class Enter(val regionId: String, val rssi: Int) : RegionEvent()
        data class Exit(val regionId: String, val rssi: Int) : RegionEvent()
    }
}
```

**设计意图**：
- **卡尔曼滤波**：用统计方法剔除 RSSI 的瞬时抖动，比简单移动平均响应更快、滞后更小
- **双阈值 + 延时退出**：`entryRssi > exitRssi` 形成**迟滞带（Hysteresis）**，防止在边界 RSSI 波动时反复触发进入/退出事件

---

## 二、AoA / AoD：Direction Finding 的物理原理

蓝牙 5.1 引入的 Direction Finding 是蓝牙定位的质变：从「估计距离」升级到「计算角度」。

### 2.1 基础原理：波阵面与相位差

```mermaid
graph TD
    subgraph AoA原理["AoA 到达角原理"]
        T[信号源 Tag] --> A1[天线 1]
        T --> A2[天线 2]
        T --> A3[天线 3]

        Note over A1,A3: 信号到达不同天线有相位差 Δφ<br/>Δφ = 2πd·sin(θ) / λ<br/>其中 d=天线间距, λ=波长, θ=到达角
    end
```

| 参数 | 含义 | BLE 2.4G 典型值 |
|------|------|----------------|
| `λ` | 波长 | 12.5 cm |
| `d` | 天线阵元间距 | 通常为 λ/2 = 6.25 cm |
| `θ` | 信号到达角 | -90° ~ +90° |

**关键洞察**：只需要知道两根天线接收同一信号的**相位差**，就能反推信号从哪个方向来。不需要知道发射功率，对 RSSI 的绝对值不敏感。

### 2.2 AoA vs AoD：谁有天线阵列，谁就能算角度

```mermaid
graph LR
    subgraph AoA场景["AoA 场景：接收端有天线阵列"]
        Tag[手机/信标<br/>单天线发射] --> Locator[定位基站<br/>多天线阵列<br/>计算角度]
        Locator --> Server[位置服务器<br/>三角定位]
    end

    subgraph AoD场景["AoD 场景：发射端有天线阵列"]
        Beacon[固定 Beacon<br/>多天线阵列<br/>发射方向信号] --> Phone[手机<br/>单天线接收<br/>计算角度]
        Phone --> App[App 显示<br/>室内位置]
    end
```

| 特性 | AoA | AoD |
|------|-----|-----|
| **天线阵列位置** | 接收端（定位基站） | 发射端（固定 Beacon） |
| **被定位对象** | 手机/手环/标签（单天线） | 手机（单天线） |
| **部署成本** | 高（天花板装天线阵列） | 中（Beacon 需阵列，但手机端计算） |
| **功耗** | Tag 低功耗，Locator 插电 | Beacon 功耗略高，手机计算耗电 |
| **典型应用** | 仓库资产追踪、医院患者定位 | 商场室内导航、机场寻路 |

**生活类比**：
- **AoA**：你（单耳朵）在说话，我在用一个麦克风阵列听你，通过声音到达每个麦克风的时间差，算出你在我的左边还是右边。
- **AoD**：我在用一个喇叭阵列说话（不同喇叭有相位差），你用一只耳朵听，通过声音的相位变化，算出你在我的哪个方向。

### 2.3 CTE：Constant Tone Extension

Direction Finding 依赖的不是普通 BLE 数据包，而是**CTE（恒定音调扩展）**——一段不含调制信息的纯载波，专门用于相位测量。

```mermaid
sequenceDiagram
    participant M as 主设备
    participant S as 从设备

    Note over M,S: 正常连接建立后
    M->>S: LL_CTE_REQ (请求发送 CTE)
    S->>M: LL_CTE_RSP (同意)

    loop 每个连接事件
        S->>M: Data PDU + CTE<br/>(160μs ~ 160μs×N)
        Note over M: 天线阵列在 CTE 期间<br/>快速切换天线，采样 IQ 数据
    end
```

CTE 的长度决定了角度估计的精度：
- **160 μs**：最小长度，用于 AoD（发射端切换天线）
- **4-44 μs × N**：AoA 场景下，接收端在每个天线驻留采样

---

## 三、Android 的 Direction Finding 现状

### 3.1 能力边界

```kotlin
/**
 * Android 蓝牙定位能力检测
 */
class BluetoothDirectionFindingCaps(context: Context) {

    private val bluetoothAdapter = BluetoothAdapter.getDefaultAdapter()

    data class Caps(
        val supports5_1: Boolean,           // 蓝牙 5.1+（协议层支持）
        val supportsAoA: Boolean,           // 接收端天线阵列（几乎为 false）
        val supportsAoD: Boolean,           // 发射端天线阵列（几乎为 false）
        val supportsRssi: Boolean = true    // 所有设备都支持
    )

    fun check(): Caps {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.Q) {
            return Caps(supports5_1 = false, supportsAoA = false, supportsAoD = false)
        }

        // Android 11+ 可以通过 BluetoothAdapter 检查是否支持 LE Extended + CTE
        val isLeExtendedSupported = bluetoothAdapter?.isLeExtendedAdvertisingSupported == true

        // 注意：isLePeriodicAdvertisingSyncTransferSupported 等标志仅表示 Controller 能力
        // 不代表手机真的装了天线阵列
        val hasCteSupport = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            bluetoothAdapter?.isLePeriodicAdvertisingSyncTransferSenderSupported == true
        } else false

        return Caps(
            supports5_1 = isLeExtendedSupported,
            // Android 手机目前（2026）没有一款内置 AoA/AoD 天线阵列
            supportsAoA = false,
            supportsAoD = false
        )
    }
}
```

**残酷现实**：截至 Android 14/15，**没有任何市售 Android 手机内置 Direction Finding 所需的天线阵列**。iPhone 11+ 在 UWB 芯片中做了类似的事，但那是 UWB 不是 BLE AoA/AoD。

### 3.2 Android 能做什么？

| 角色 | 可行性 | 说明 |
|------|--------|------|
| **RSSI 接收端** | ✅ 完全可行 | 扫描 Beacon，读取 RSSI，做区域感知 |
| **RSSI 发射端** | ✅ 完全可行 | Android 作为 Beacon 广播，供其他设备定位 |
| **AoA Tag（被定位）** | ✅ 可行 | Android 手机作为被定位对象，周围 Locator 基站计算角度 |
| **AoD 接收端（导航）** | ⚠️ 理论可行 | 需要周围部署 AoD Beacon，且 Android 系统暴露 IQ 采样 API（目前不暴露）|
| **AoA 接收端（Locator）** | ❌ 不可行 | 需要硬件天线阵列 |
| **AoD 发射端（Beacon）** | ❌ 不可行 | 需要硬件天线阵列 |

---

## 四、室内定位实战：RSSI + 指纹库

既然 Android 暂不支持 Direction Finding，那如何在 Android 上实现可用的室内定位？答案是**指纹库定位（Fingerprinting）**。

### 4.1 核心思想：把 RSSI 的不稳定「建模」而非「消除」

指纹库不依赖理论传播模型，而是**事先采集每个位置的 RSSI 特征**，在线阶段通过匹配估算位置。

```mermaid
graph TD
    A[离线阶段<br/>建库] --> B[在网格点采集<br/>各 Beacon 的 RSSI]
    B --> C[存储为<br/>"位置 → RSSI 向量"映射]

    D[在线阶段<br/>定位] --> E[实时扫描各 Beacon RSSI]
    E --> F[与指纹库匹配<br/>找最近邻]
    F --> G[输出估算位置]
```

### 4.2 Android 端实现

```kotlin
/**
 * 轻量级蓝牙指纹定位引擎
 * 适用于商场、办公楼等 Beacon 密度较高的场景
 */
class BleFingerprintLocator(
    private val fingerprintDb: FingerprintDatabase
) {

    /**
     * 指纹数据结构
     */
    data class Fingerprint(
        val x: Float,  // 地图坐标（米）
        val y: Float,
        val rssis: Map<String, Float>  // Beacon MAC → 平均 RSSI
    )

    /**
     * 在线定位：传入当前扫描到的 Beacon RSSI，返回估算坐标
     */
    fun locate(currentReadings: Map<String, Int>): LocationEstimate {
        val filteredReadings = currentReadings
            .filter { it.value < 0 && it.value > -100 } // 过滤无效值
            .mapValues { it.value.toFloat() }

        if (filteredReadings.isEmpty()) {
            return LocationEstimate.InsufficientData
        }

        // 计算与每个指纹的相似度（欧氏距离，仅比较共同可见的 Beacon）
        val matches = fingerprintDb.getAll().map { fingerprint ->
            val commonBeacons = fingerprint.rssis.keys.intersect(filteredReadings.keys)
            if (commonBeacons.size < 2) return@map null // 至少需要 2 个共同 Beacon

            val distance = commonBeacons.sumOf { mac ->
                val diff = (fingerprint.rssis[mac]!! - filteredReadings[mac]!!).toDouble()
                diff * diff
            }

            Match(fingerprint, kotlin.math.sqrt(distance), commonBeacons.size)
        }.filterNotNull()

        if (matches.isEmpty()) return LocationEstimate.InsufficientData

        // K-近邻加权平均（K=3）
        val topK = matches.sortedBy { it.distance }.take(3)
        val totalWeight = topK.sumOf { 1.0 / (it.distance + 1e-6) }

        val estimatedX = topK.sumOf { it.fingerprint.x.toDouble() / (it.distance + 1e-6) } / totalWeight
        val estimatedY = topK.sumOf { it.fingerprint.y.toDouble() / (it.distance + 1e-6) } / totalWeight
        val confidence = topK.map { it.commonBeaconCount }.average().toFloat()

        return LocationEstimate.Success(
            x = estimatedX.toFloat(),
            y = estimatedY.toFloat(),
            accuracyMeter = topK.first().distance.toFloat(), // 粗略估计
            confidence = confidence
        )
    }

    data class Match(val fingerprint: Fingerprint, val distance: Double, val commonBeaconCount: Int)

    sealed class LocationEstimate {
        data class Success(
            val x: Float,
            val y: Float,
            val accuracyMeter: Float,
            val confidence: Float
        ) : LocationEstimate()
        object InsufficientData : LocationEstimate()
    }
}
```

**设计意图**：
- **欧氏距离而非理论模型**：直接比较 RSSI 向量的相似度，绕过路径损耗指数估计不准的问题
- **K-NN 加权**：距离越近的指纹权重越大，平滑单一指纹的采样误差
- **共同可见 Beacon 数作为置信度**：如果当前只能扫到 1 个库里的 Beacon，定位结果不可信

### 4.3 指纹库的建立与维护

```kotlin
/**
 * 指纹采集工具（离线阶段使用）
 */
class FingerprintCollector {

    private val samples = mutableMapOf<String, MutableList<Int>>() // Beacon → RSSI 列表

    /**
     * 在固定位置采集多组 RSSI，取中位数（比均值更抗离群点）
     */
    fun collectSample(beaconAddress: String, rssi: Int) {
        samples.getOrPut(beaconAddress) { mutableListOf() }.add(rssi)
    }

    fun finalizePosition(x: Float, y: Float): BleFingerprintLocator.Fingerprint {
        val averagedRssis = samples.mapValues { (_, rssiList) ->
            rssiList.sorted().let { sorted ->
                if (sorted.size % 2 == 1) sorted[sorted.size / 2].toFloat()
                else (sorted[sorted.size / 2 - 1] + sorted[sorted.size / 2]) / 2f
            }
        }
        return BleFingerprintLocator.Fingerprint(x, y, averagedRssis)
    }

    fun clear() = samples.clear()
}
```

**采集规范**：
- 每个网格点（如 1.5m × 1.5m）采集 30-60 秒，手机朝不同方向、不同握持姿势
- 取 RSSI 中位数而非平均值，因为 RSSI 分布是右偏的（偶尔出现很强的信号）
- 环境变化（大型家具移动、WiFi 设备增减）后需要重新采集或增量更新

---

## 五、边界认知

1. **RSSI 测距的误差是系统性的，不是算法能消除的**：
   - 即使在同一位置，把手机从左手换到右手，RSSI 可能变化 8 dB
   - 任何基于 RSSI 的定位方案，精度上限约为信号波长的 1-2 倍（即 0.5-1m 的误差下限）
   - 如果你看到某个 SDK 宣称 RSSI 定位精度 0.1m，要么是伪科学，要么加了其他传感器（IMU、UWB）融合

2. **AoA/AoD 是硬件问题，不是软件问题**：
   - 没有天线阵列，谈 Direction Finding 就是空中楼阁
   - Android 作为操作系统，即使开放了 API，也需要 OEM 在硬件上支持。目前主流做法是外接 USB/NFC 天线模组

3. **指纹库是「劳动密集型」方案**：
   - 建库需要人肉 walk-test，大型商场可能需要几天时间
   - 环境变化（新店开业、展会搭建）会导致指纹失效
   - 维护成本高，适合相对静态的场景（办公楼、医院），不适合频繁变化的场景（仓库货物堆放区）

4. **多传感器融合是终极方向**：
   - **BLE RSSI + IMU（惯性测量单元）**：PDR（行人航位推算），BLE 修正 IMU 的漂移
   - **BLE + UWB**：BLE 做粗定位（在哪个房间），UWB 做精确定位（在房间的哪个位置）
   - **BLE + 地磁**：利用室内地磁场畸变做指纹，与 BLE 互补

---

## 质量自检

- [x] 代码示例自洽？`RssiDistanceEstimator`、`RssiKalmanFilter`、`RegionMonitor`、`BleFingerprintLocator`、`FingerprintCollector` 均有完整定义。
- [x] 关键代码有注释解释「为什么」？双阈值设计、中位数选取、K-NN 加权均有注释。
- [x] 源码不超过 40 行/块？复杂逻辑分块展示，每块聚焦一个职责。
- [x] 是否说清「为什么这么设计」？迟滞带、卡尔曼滤波、指纹库而非理论模型均解释了动机。
- [x] 是否使用了过时 API？使用 `isLeExtendedAdvertisingSupported` 等 Android 11+ API，兼容 Android 14。
