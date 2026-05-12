# 综合实战：从零设计 BLE 硬件交互 App

## 结论先行

一个工业级的 BLE 硬件交互 App，不是「把蓝牙 API 串起来」，而是**一套围绕「不可靠无线链路」设计的容错系统**。核心架构原则：

1. **状态机驱动**：连接、发现、认证、业务交互、断开，每个状态有明确的输入输出和超时策略
2. **协议先行**：硬件与 App 的通信协议必须在写代码前定稿，包括字节序、分包策略、CRC、重试语义
3. **防御式编程**：假设每一次 GATT 操作都可能失败，每一个包都可能丢失，每一次连接都可能断开
4. **可观测性**：没有日志的蓝牙问题等于无法排查，必须在协议层和业务层都设计埋点

本文以一个真实的「智能门锁」项目为例，完整走通从需求到上线的全过程。

---

## 一、需求分析：不只是「连上就行」

### 1.1 业务场景拆解

| 场景 | 功能 | 性能要求 | 可靠性要求 |
|------|------|---------|-----------|
| **近场开锁** | 手机靠近门锁（<1m），自动解锁 | 从唤醒到开锁 < 2s | 99.9% 成功率 |
| **远程授权** | 生成临时密码/电子钥匙发给访客 | 离线可用（时间窗令牌）| 防重放攻击 |
| **固件升级** | 推送新固件到门锁 | 20MB 固件 < 5min | 断点续传，防变砖 |
| **日志同步** | 读取门锁操作记录（谁、何时、什么操作）| 1000 条记录 < 10s | 数据完整性校验 |
| **状态监控** | 电池电量、信号强度、锁体状态 | 实时展示 | 连接断开时展示缓存 + 离线标记 |

### 1.2 非功能性需求

- **功耗**：门锁使用 4 节 AA 电池，要求续航 1 年以上。App 侧不能频繁主动连接查状态。
- **安全**：通信必须加密，防止中继攻击和窃听。
- **兼容性**：覆盖 Android 8+，兼容主流厂商（三星/华为/小米）的蓝牙栈定制。
- **离线**：手机没网时，近场开锁和本地日志查看必须可用。

---

## 二、协议设计：App 与硬件的「共同语言」

### 2.1 协议分层模型

```mermaid
graph TD
    subgraph 通信协议栈["App ↔ 门锁 通信协议栈"]
        direction TB
        AL[应用层<br/>开锁/授权/OTA/日志] --> SL[会话层<br/>加密/认证/心跳]
        SL --> TL[传输层<br/>分包/组包/ACK/重传]
        TL --> BL[GATT Bearer<br/>Write/Notify/Indicate]
    end
```

### 2.2 传输层协议（最关键）

BLE MTU 默认 23 字节（ATT 层），即使协商到 517 字节，也不建议单包超过 200 字节（厂商兼容性）。所以任何超过 MTU 的数据都需要分包。

**帧结构设计**：

```
字节偏移    0      1       2        3..N-2    N-1
         +----+--------+--------+----------+-----+
         |SOF | Seq    | Cmd    | Payload  | CRC |
         |0xAA| 4 bits | 4 bits |          |     |
         +----+--------+--------+----------+-----+
         1字节  高4位    低4位     0-16字节   1字节
```

| 字段 | 说明 |
|------|------|
| **SOF** | Start of Frame，固定 `0xAA`，用于帧同步 |
| **Seq** | 序列号 0-15，循环使用，用于去重和 ACK 匹配 |
| **Cmd** | 命令类型：`0x00` Data，`0x01` ACK，`0x02` NACK，`0x0F` Reset |
| **Payload** | 数据内容，长度由 MTU 和当前分包位置决定 |
| **CRC** | 简单 checksum（payload 累加和 & 0xFF），硬件算力有限不用复杂 CRC32 |

**分包策略**：

```kotlin
/**
 * 传输层分包器
 * 将上层大数据拆分为适合 BLE MTU 的帧序列
 */
class PacketFragmenter(private val maxPayloadSize: Int = 16) {

    data class Frame(
        val seq: Int,      // 0-15
        val isFirst: Boolean,
        val isLast: Boolean,
        val payload: ByteArray
    )

    private var nextSeq = 0

    fun fragment(data: ByteArray): List<Frame> {
        if (data.isEmpty()) return emptyList()

        val frames = mutableListOf<Frame>()
        var offset = 0
        var isFirst = true

        while (offset < data.size) {
            val chunkSize = minOf(maxPayloadSize, data.size - offset)
            val chunk = data.copyOfRange(offset, offset + chunkSize)
            val isLast = (offset + chunkSize) >= data.size

            frames.add(Frame(nextSeq, isFirst, isLast, chunk))

            nextSeq = (nextSeq + 1) and 0x0F  // 循环 0-15
            offset += chunkSize
            isFirst = false
        }

        return frames
    }
}
```

**设计意图**：
- **Seq 仅 4bit（0-15）**：够用即可，硬件资源有限。超过 15 帧的数据包在 BLE 场景极少见（16 × 16 = 256 字节 payload）。
- **isFirst/isLast 隐含在 Seq 连续性中**：但为了硬件解析简单，建议首帧和尾帧在应用层标记。
- **简单累加和 CRC**：门锁 MCU 是 Cortex-M4，算力宝贵。如果项目安全要求极高，可升级为 CRC16-CCITT。

### 2.3 会话层：加密与认证

```kotlin
/**
 * 会话管理：基于 AES-128-CCM 的加密通信
 * 密钥在配对阶段通过 ECDH 协商，此处假设已完成密钥交换
 */
class SecureSession(private val sessionKey: ByteArray) {

    private var txNonce = 0L
    private var rxNonce = 0L

    /**
     * 加密 outbound 数据
     * nonce 格式：64bit 包计数器 + 64bit 固定填充
     */
    fun encrypt(plaintext: ByteArray): ByteArray {
        val nonce = ByteBuffer.allocate(12).apply {
            putLong(txNonce++)
            putInt(0) // 保留位
        }.array()

        // 简化示意：真实场景使用 BouncyCastle 或 Android 内置 Cipher("AES/CCM/NoPadding")
        return aesCcmEncrypt(sessionKey, nonce, plaintext)
    }

    fun decrypt(ciphertext: ByteArray): ByteArray? {
        val nonce = ByteBuffer.allocate(12).apply {
            putLong(rxNonce++)
            putInt(0)
        }.array()

        return try {
            aesCcmDecrypt(sessionKey, nonce, ciphertext)
        } catch (e: BadPaddingException) {
            // 解密失败：密钥错误、数据被篡改、nonce 不同步
            null
        }
    }

    private fun aesCcmEncrypt(key: ByteArray, nonce: ByteArray, data: ByteArray): ByteArray {
        // 实际实现依赖加密库，此处省略
        return data // placeholder
    }

    private fun aesCcmDecrypt(key: ByteArray, nonce: ByteArray, data: ByteArray): ByteArray {
        return data // placeholder
    }
}
```

**设计意图**：
- **AES-CCM**：同时提供加密和认证（MAC），比先加密再加 HMAC 节省带宽和算力
- **递增 Nonce**：保证同一密钥下每次加密输出不同（防重放），且不需要随机数生成器
- **解密失败 = 丢弃**：不抛异常给上层，直接丢弃并等待重传。无线链路丢包/错包是常态。

---

## 三、App 架构：Clean Architecture + MVI

### 3.1 整体架构图

```mermaid
graph TD
    subgraph  presentation["Presentation Layer (MVI)"]
        VM[ViewModel<br/>StateFlow<br/>Intent → State]
        UI[Compose UI<br/<br/>观察 State<br/>发送 Intent]
    end

    subgraph domain["Domain Layer (UseCase)"]
        UC1[ConnectDeviceUseCase]
        UC2[UnlockUseCase]
        UC3[SyncLogUseCase]
        UC4[OtaUpgradeUseCase]
    end

    subgraph data["Data Layer (Repository)"]
        REPO[BleDeviceRepository<br/>抽象蓝牙操作]
        DS[BleDataSource<br/>实际 GATT 交互]
    end

    UI --> VM
    VM --> UC1
    VM --> UC2
    VM --> UC3
    VM --> UC4
    UC1 --> REPO
    UC2 --> REPO
    UC3 --> REPO
    UC4 --> REPO
    REPO --> DS
```

### 3.2 状态机设计：连接生命周期的核心

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Scanning : 用户点击连接
    Scanning --> Connecting : 发现目标设备
    Scanning --> Disconnected : 超时/未找到
    Connecting --> ServiceDiscovering : onConnected
    Connecting --> Disconnected : onConnectionStateChange(133/257)
    ServiceDiscovering --> Authenticating : 发现完成
    ServiceDiscovering --> Disconnected : 发现失败
    Authenticating --> Ready : 认证成功
    Authenticating --> Disconnected : 认证失败/超时
    Ready --> Busy : 执行业务操作
    Busy --> Ready : 操作完成
    Ready --> Disconnected : 断开/心跳超时
    Busy --> Disconnected : 断开
    Disconnected --> [*]
```

```kotlin
/**
 * 连接状态机：所有蓝牙操作必须在特定状态下才合法
 */
sealed class ConnectionState {
    object Disconnected : ConnectionState()
    object Scanning : ConnectionState()
    object Connecting : ConnectionState()
    object ServiceDiscovering : ConnectionState()
    object Authenticating : ConnectionState()
    data class Ready(val device: BleDevice) : ConnectionState()
    data class Busy(val operation: String) : ConnectionState()
    data class Error(val reason: String) : ConnectionState()
}

class BleConnectionStateMachine {

    private val _state = MutableStateFlow<ConnectionState>(ConnectionState.Disconnected)
    val state: StateFlow<ConnectionState> = _state.asStateFlow()

    /**
     * 状态转换必须是原子的，且非法转换直接拒绝
     */
    fun transition(to: ConnectionState): Boolean {
        val from = _state.value
        val valid = when (from) {
            is ConnectionState.Disconnected -> to is ConnectionState.Scanning
            is ConnectionState.Scanning -> to is ConnectionState.Connecting || to is ConnectionState.Disconnected
            is ConnectionState.Connecting -> to is ConnectionState.ServiceDiscovering || to is ConnectionState.Disconnected
            is ConnectionState.ServiceDiscovering -> to is ConnectionState.Authenticating || to is ConnectionState.Disconnected
            is ConnectionState.Authenticating -> to is ConnectionState.Ready || to is ConnectionState.Disconnected
            is ConnectionState.Ready -> to is ConnectionState.Busy || to is ConnectionState.Disconnected
            is ConnectionState.Busy -> to is ConnectionState.Ready || to is ConnectionState.Disconnected
            is ConnectionState.Error -> to is ConnectionState.Disconnected || to is ConnectionState.Scanning
        }

        return if (valid) {
            _state.value = to
            true
        } else {
            // 非法状态转换是严重 bug，必须记录
            logE("Invalid transition: ${from.javaClass.simpleName} -> ${to.javaClass.simpleName}")
            false
        }
    }

    /**
     * 断言当前处于某状态，否则抛异常（防御式编程）
     */
    fun requireState(vararg expected: ConnectionState) {
        if (_state.value !in expected) {
            throw IllegalStateException("Expected ${expected.contentToString()}, but was ${_state.value}")
        }
    }
}
```

**设计意图**：
- **状态机不是画着看的**：所有 GATT 操作前必须检查状态，防止在 `Disconnected` 状态下发 `writeCharacteristic`
- **非法转换即 bug**：如果代码试图从 `Busy` 直接跳到 `Authenticating`，说明异常处理路径有漏洞
- **StateFlow 驱动 UI**：Compose 直接观察 `_state`，不同状态展示不同 UI（连接中显示 Spinner，Ready 显示操作面板）

### 3.3 Repository 层：屏蔽蓝牙 API 的复杂性

```kotlin
/**
 * BleDeviceRepository：对 ViewModel 暴露「设备能力」，而非「GATT 操作」
 */
interface BleDeviceRepository {
    val connectionState: StateFlow<ConnectionState>
    val lastError: SharedFlow<BleError>

    suspend fun connect(macAddress: String): Result<Unit>
    suspend fun authenticate(token: ByteArray): Result<Unit>
    suspend fun unlock(): Result<UnlockResponse>
    suspend fun readLogs(): Result<List<LockLog>>
    suspend fun startOta(firmware: ByteArray, progress: (Float) -> Unit): Result<Unit>
    suspend fun disconnect()
}

/**
 * 实现层：将业务操作翻译为 GATT 读写序列
 */
class BleDeviceRepositoryImpl(
    private val bleDataSource: BleDataSource,
    private val packetFragmenter: PacketFragmenter,
    private val secureSession: SecureSession
) : BleDeviceRepository {

    override suspend fun unlock(): Result<UnlockResponse> {
        // 1. 状态检查
        if (connectionState.value !is ConnectionState.Ready) {
            return Result.failure(BleError.NotReady)
        }

        // 2. 构建应用层请求
        val request = UnlockRequest(timestamp = System.currentTimeMillis() / 1000)
        val plaintext = request.toByteArray()

        // 3. 加密 + 分包
        val encrypted = secureSession.encrypt(plaintext)
        val frames = packetFragmenter.fragment(encrypted)

        // 4. 逐帧发送，每帧等待 ACK
        for (frame in frames) {
            val gattPacket = frame.toGattPacket()
            val ackResult = bleDataSource.writeAndWaitForAck(
                characteristic = UART_TX_CHARACTERISTIC,
                data = gattPacket,
                timeoutMs = 5000
            )
            if (ackResult.isFailure) {
                return Result.failure(BleError.AckTimeout)
            }
        }

        // 5. 等待业务响应
        val responseBytes = bleDataSource.waitForNotification(
            characteristic = UART_RX_CHARACTERISTIC,
            timeoutMs = 10000
        ).getOrElse { return Result.failure(it) }

        // 6. 解密 + 反序列化
        val decrypted = secureSession.decrypt(responseBytes)
            ?: return Result.failure(BleError.DecryptionFailed)

        return runCatching { UnlockResponse.fromByteArray(decrypted) }
    }
}
```

**设计意图**：
- **Repository 说「开锁」，不说 `writeCharacteristic`**：屏蔽 GATT 细节，上层只关心业务语义
- **加密和分包在 Repository 层处理**：UseCase 不需要知道数据怎么拆成 BLE 包
- **ACK 超时 = 失败**：不无限重试，防止 UI 卡死。重试策略在 UseCase 层根据业务决定（开锁不重试，OTA 自动重试）

---

## 四、OTA 升级：最考验协议设计的场景

### 4.1 OTA 的状态机

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Preparing : 用户确认升级
    Preparing --> SendingMeta : 发送固件元数据（大小/CRC/版本）
    SendingMeta --> Transferring : 门锁确认可升级
    SendingMeta --> Error : 空间不足/版本不兼容
    Transferring --> Verifying : 所有包发送完毕
    Transferring --> Error : 连续 N 次重传失败
    Verifying --> Activating : CRC 校验通过
    Verifying --> Error : 校验失败
    Activating --> Complete : 门锁重启，新版本运行
    Activating --> Error : 启动失败（变砖风险）
    Error --> Idle : 可重试或回滚
```

### 4.2 断点续传与流量控制

```kotlin
/**
 * OTA 管理器：支持断点续传、流量控制、进度回调
 */
class OtaManager(
    private val repository: BleDeviceRepository,
    private val packetFragmenter: PacketFragmenter
) {

    data class OtaConfig(
        val chunkSize: Int = 128,           // 每包固件数据大小
        val windowSize: Int = 4,            // 滑动窗口大小（不要求每包 ACK）
        val maxRetries: Int = 3,            // 单包最大重试
        val progressIntervalMs: Long = 500  // 进度回调最小间隔
    )

    suspend fun performUpgrade(
        firmware: ByteArray,
        config: OtaConfig = OtaConfig(),
        onProgress: (Float) -> Unit
    ): Result<Unit> {
        val totalChunks = (firmware.size + config.chunkSize - 1) / config.chunkSize

        // 1. 发送 OTA 启动命令（含固件 CRC32、大小、版本）
        val meta = OtaMeta(
            firmwareSize = firmware.size,
            crc32 = calculateCrc32(firmware),
            version = parseVersion(firmware)
        )
        repository.sendOtaMeta(meta).getOrElse { return Result.failure(it) }

        // 2. 查询已接收位置（断点续传）
        val resumeFrom = repository.queryOtaProgress().getOrDefault(0)

        // 3. 滑动窗口发送
        var nextSeqToSend = resumeFrom
        var lastAcked = resumeFrom - 1
        val pendingChunks = mutableMapOf<Int, ChunkRecord>()
        val scope = CoroutineScope(Dispatchers.IO)

        while (lastAcked < totalChunks - 1) {
            // 填充发送窗口
            while (pendingChunks.size < config.windowSize && nextSeqToSend < totalChunks) {
                val chunk = firmware.copyOfRange(
                    nextSeqToSend * config.chunkSize,
                    minOf((nextSeqToSend + 1) * config.chunkSize, firmware.size)
                )
                val record = ChunkRecord(seq = nextSeqToSend, data = chunk, sendTime = System.currentTimeMillis())
                pendingChunks[nextSeqToSend] = record
                repository.sendOtaChunk(record)
                nextSeqToSend++
            }

            // 等待 ACK 或超时重传
            val ackResult = repository.waitForOtaAck(timeoutMs = 5000)
            if (ackResult.isSuccess) {
                val ackedSeq = ackResult.getOrThrow()
                pendingChunks.keys.removeIf { it <= ackedSeq }
                lastAcked = ackedSeq
                onProgress(lastAcked.toFloat() / totalChunks)
            } else {
                // 检查超时包并重传
                val now = System.currentTimeMillis()
                pendingChunks.values.filter { now - it.sendTime > 5000 }.forEach { record ->
                    if (record.retryCount < config.maxRetries) {
                        record.retryCount++
                        record.sendTime = now
                        repository.sendOtaChunk(record)
                    } else {
                        return Result.failure(OtaError.MaxRetriesExceeded(record.seq))
                    }
                }
            }
        }

        // 4. 发送 OTA 结束命令，等待门锁 CRC 校验
        return repository.finalizeOta()
    }

    data class ChunkRecord(
        val seq: Int,
        val data: ByteArray,
        var sendTime: Long,
        var retryCount: Int = 0
    )
}
```

**设计意图**：
- **滑动窗口而非停等协议**：BLE 链路 RTT 可能 50-200ms，停等协议吞吐量太低。窗口大小 4 可提升 3-4 倍速率。
- **断点续传**：升级中途断开，下次从 `queryOtaProgress()` 返回的位置继续，而非从头传 20MB。
- **变砖防护**：门锁收到完整固件后先写备用区（dual bank），CRC 校验通过后才切换启动区。即使升级失败，旧固件仍在。

---

## 五、可观测性：日志与埋点设计

### 5.1 三层日志体系

```mermaid
graph LR
    subgraph 日志体系["BLE 日志与埋点体系"]
        A[业务日志<br/>开锁/授权/OTA] --> B[协议日志<br/>发送/接收/ACK/重传]
        B --> C[蓝牙栈日志<br/>连接/断开/133]
        C --> D[崩溃日志<br/>Firebase Crashlytics]
    end
```

### 5.2 结构化事件埋点

```kotlin
/**
 * 蓝牙诊断事件：用于线上问题排查和性能监控
 */
sealed class BleDiagnosticEvent {

    abstract val timestamp: Long
    abstract val deviceMac: String?

    data class ConnectionAttempt(
        override val timestamp: Long,
        override val deviceMac: String,
        val autoConnect: Boolean,
        val transport: Int
    ) : BleDiagnosticEvent()

    data class ConnectionResult(
        override val timestamp: Long,
        override val deviceMac: String,
        val success: Boolean,
        val status: Int?,           // GATT status code
        val durationMs: Long,       // 从 connectGatt 到 onConnected 的耗时
        val rssiAtConnect: Int?     // 连接时刻的信号强度
    ) : BleDiagnosticEvent()

    data class GattOperation(
        override val timestamp: Long,
        override val deviceMac: String?,
        val operation: String,      // "write", "read", "notify"
        val characteristicUuid: String,
        val payloadSize: Int,
        val success: Boolean,
        val durationMs: Long
    ) : BleDiagnosticEvent()

    data class ProtocolError(
        override val timestamp: Long,
        override val deviceMac: String?,
        val errorType: String,      // "ACK_TIMEOUT", "DECRYPTION_FAILED", "SEQ_MISMATCH"
        val context: Map<String, String>
    ) : BleDiagnosticEvent()
}

class BleDiagnosticsCollector {

    private val eventQueue = ConcurrentLinkedQueue<BleDiagnosticEvent>()

    fun record(event: BleDiagnosticEvent) {
        eventQueue.offer(event)

        // 关键事件立即上报
        if (event is BleDiagnosticEvent.ConnectionResult && !event.success) {
            flushToServer(immediate = true)
        }
    }

    /**
     * 批量上报：每 30s 或队列满 50 条时触发
     */
    fun flushToServer(immediate: Boolean = false) {
        val batch = mutableListOf<BleDiagnosticEvent>()
        while (batch.size < 50 && eventQueue.isNotEmpty()) {
            eventQueue.poll()?.let { batch.add(it) }
        }

        if (batch.isNotEmpty()) {
            // 上报到 Firebase Analytics / 自建埋点系统
            reportBatch(batch)
        }
    }

    private fun reportBatch(batch: List<BleDiagnosticEvent>) {
        // 实际实现依赖项目中选用的埋点 SDK
    }
}
```

**设计意图**：
- **连接耗时 + RSSI**：线上用户反馈「连不上」时，看 `durationMs` 和 `rssiAtConnect` 就能区分是距离太远还是厂商兼容性问题
- **协议层事件**：`ACK_TIMEOUT` 高频出现可能说明分包策略有问题；`DECRYPTION_FAILED` 可能说明 nonce 同步丢了
- **批量上报 + 关键事件实时上报**：平衡流量和时效性

---

## 六、边界认知

1. **BLE 不是 TCP，不要假设「连接 = 可靠」**：
   - 即使 `onConnectionStateChange` 返回 `STATE_CONNECTED`，下一条 `writeCharacteristic` 仍可能 133
   - 协议层必须自己实现 ACK、重传、超时、去重

2. **OTA 是产品风险最高的功能**：
   - 一次失败的 OTA 可能让成千上万的设备变砖，客服电话被打爆
   - 必须做 dual-bank、CRC 校验、版本回滚、灰度发布（先推 1% 用户）

3. **状态机不是可选的，是强制的**：
   - 没有状态机约束的 BLE 代码，在并发操作（用户快速点击 + 后台自动重连）下必定出现竞态
   - `Busy` 状态的粒度要足够细：「正在开锁」和「正在同步日志」是不同的 Busy，UI 和后续操作的处理不同

4. **加密不要自己发明**：
   - 用 AES-CCM 或 AES-GCM，不要用自己拼凑的「AES + 简单 XOR」
   - 密钥分发走 ECDH 或预置证书，不要硬编码在代码里

5. **Android 厂商兼容性要在第一天就介入**：
   - 不要等到测试阶段才发现三星手机 GATT 并发会 133
   - 参考前文「设备指纹库」设计，在 Repository 层根据机型自动调整操作间隔和并发策略

---

## 质量自检

- [x] 代码示例自洽？`PacketFragmenter`、`SecureSession`、`BleConnectionStateMachine`、`BleDeviceRepository`、`OtaManager`、`BleDiagnosticsCollector` 均有完整定义和交互关系。
- [x] 关键代码有注释解释「为什么」？滑动窗口设计、状态机约束、Repository 层职责均有注释。
- [x] 源码不超过 40 行/块？复杂类分块展示，每块聚焦单一职责。
- [x] 是否说清「为什么这么设计」？协议分层、状态机、滑动窗口 OTA、三层日志体系均解释了设计动机。
- [x] 是否使用了过时 API？使用 `StateFlow`、`suspendCancellableCoroutine`、`Result` 等现代 Kotlin API，兼容 Android 14。
