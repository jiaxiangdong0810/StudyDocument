# 04-经典蓝牙与Profile体系

## 先说结论

经典蓝牙（Classic Bluetooth）和 BLE 不是简单的「新老替代」关系，而是**两把不同用途的钥匙**：Classic 负责传大数据（音频、文件），BLE 负责传小数据且省电。Android 中真正干活的是「Profile」，它是一套预定义的角色和协议组合，App 开发者几乎不可能绕过 Profile 直接操作 Classic 蓝牙的基带层。

---

## 一、经典蓝牙 vs BLE：本质差异

### 1.1 生活类比

想象两个快递员：

- **经典蓝牙** = 开货车的快递小哥。能拉大件（音频流、文件），但车大费油，适合「仓库到仓库」的固定路线。
- **BLE** = 骑电单车的闪送员。只送小件（传感器数据），但启动快、待机几个月不充电，适合「随叫随到」的零散订单。

你不可能用闪送员搬家，也不可能让货车司机在小区门口 standby 半年等一单——这就是两种蓝牙设计的**战略定位差异**。

### 1.2 协议栈对比

```mermaid
graph LR
    subgraph ClassicBluetooth["经典蓝牙 BR/EDR"]
        C1[应用层: Profile]
        C2[协议层: L2CAP / RFCOMM / SDP]
        C3[基带层: HCI + Controller]
        C1 --> C2 --> C3
    end

    subgraph BLE["BLE"]
        B1[应用层: GATT Profile]
        B2[协议层: ATT / L2CAP / SMP]
        B3[基带层: HCI + Link Layer]
        B1 --> B2 --> B3
    end
```

| 维度 | Classic Bluetooth | BLE |
|------|-------------------|-----|
| 起源 | Bluetooth 1.0 (2002) | Bluetooth 4.0 (2010) |
| 设计目标 | 连续数据流（音频/文件） | 间歇性小数据包（传感器） |
| 功耗 | 较高（~100mW） | 极低（~10-50mW峰值） |
| 吞吐量 | 1-3 Mbps (EDR) | 125Kbps - 2 Mbps |
| 连接方式 | 页扫描/页查询（Page/Inquiry） | 广播/扫描（Advertising/Scanning） |
| 核心协议 | RFCOMM, L2CAP, SDP | ATT, GATT, L2CAP, SMP |
| 在 Android 中 | 通过 `BluetoothSocket` 访问 | 通过 `BluetoothGatt` 访问 |

### 1.3 Android 中的双栈现实

```mermaid
graph TD
    App[应用层]
    App --> BG[BluetoothGatt<br/>BLE 栈]
    App --> BC[BluetoothAdapter<br/>经典蓝牙 + BLE 共用]
    App --> BS[BluetoothSocket<br/>经典蓝牙 RFCOMM]
    App --> BM[BluetoothA2dp<br/>音频 Profile]
    App --> BH[BluetoothHeadset<br/>通话 Profile]

    BC --> BTS[android.bluetooth<br/>Framework 服务]
    BTS --> JNI[JNI 层]
    JNI --> BTIF[btif: Fluoride 栈]
    BTIF --> BTA[bta: 各 Profile 协议实现]
    BTA --> HCI[HCI 层]
```

Android 从 4.2 开始用 Google 自研的 **Fluoride** 蓝牙协议栈替换了 BlueZ。Fluoride 内部同时维护 Classic 和 BLE 两条路径，但对外暴露的 API 是割裂的：

- BLE → `BluetoothDevice.connectGatt()` → `BluetoothGatt`
- Classic SPP → `BluetoothDevice.createRfcommSocketToServiceRecord()` → `BluetoothSocket`
- Classic A2DP/HFP → 通过 `BluetoothProfile` 接口间接访问

---

## 二、Profile 体系：经典蓝牙的灵魂

### 2.1 什么是 Profile？

Profile 翻译为「配置文件」，但这容易误导。更准确的类比是 **「标准化剧本」**：

> 两个素未谋面的蓝牙设备，只要宣称自己支持同一个 Profile，就能像两个按同一剧本演戏的演员，无需任何彩排直接搭戏。

Profile 定义了三个要素：
1. **角色（Role）**：谁主动（Initiator）、谁被动（Acceptor），或谁是源（Source）、谁是 sink（Sink）。
2. **协议栈组合**：在 L2CAP/RFCOMM/SDP 之上搭几层积木。
3. **数据格式与行为**：比如音频用什么编解码、按键事件怎么映射。

### 2.2 核心 Profile 全景

```mermaid
mindmap
  root((经典蓝牙<br/>Profile 体系))
    数据传输
      SPP[Serial Port Profile<br/>串口透传]
      OPP[Object Push Profile<br/>文件推送]
      FTP[File Transfer Profile<br/>文件传输]
    音频
      A2DP[Advanced Audio<br/>Distribution Profile]
      HFP[Hands-Free Profile<br/>免提通话]
      HSP[Headset Profile<br/>单声道耳机]
      AVRCP[Audio/Video<br/>Remote Control Profile]
    人机交互
      HID[Human Interface<br/>Device Profile]
      PBAP[Phone Book<br/>Access Profile]
    网络
      PAN[Personal Area<br/>Networking Profile]
      DUN[Dial-Up<br/>Networking Profile]
```

### 2.3 SPP（Serial Port Profile）：工业开发的常客

#### 设计哲学

SPP 是经典蓝牙里最像「裸 TCP 连接」的存在。它把蓝牙链路模拟成一个串口（COM Port），让两个设备像连了一根看不见的 RS-232 线一样收发字节流。

**为什么需要 SPP？** 在 BLE 出现之前，蓝牙没有原生「透传字节流」的通道。RFCOMM 提供了面向流的可靠传输，SPP 则在 RFCOMM 之上规定了如何协商参数、如何暴露虚拟串口。

#### Android SPP 连接模型

```mermaid
sequenceDiagram
    participant Client as 手机 (Client)
    participant Server as 设备 (Server)

    Client->>Server: Inquiry / Discovery
    Server-->>Client: 返回设备信息 + UUID
    Client->>Server: createRfcommSocketToServiceRecord(UUID)
    Server->>Server: accept()
    Client->>Server: connect()
    Note over Client,Server: RFCOMM 链路建立
    loop 数据透传
        Client->>Server: OutputStream.write(bytes)
        Server-->>Client: InputStream.read(bytes)
    end
    Client->>Server: close()
```

#### 实战代码：SPP 客户端

```kotlin
class ClassicSerialClient(
    private val adapter: BluetoothAdapter
) {
    // SPP 的标准 UUID，绝大部分蓝牙串口模块都用它
    private val SPP_UUID = UUID.fromString("00001101-0000-1000-8000-00805F9B34FB")

    private var socket: BluetoothSocket? = null

    fun connect(device: BluetoothDevice): Result<Unit> = runCatching {
        // 为什么用 createRfcommSocketToServiceRecord 而非反射？
        // 因为这是 Android SDK 的公开 API，反射虽能绕过一些问题，但属于不得已的 hack。
        val s = device.createRfcommSocketToServiceRecord(SPP_UUID)
        // 必须先取消发现，否则 connect() 极慢（Inquiry 和 Page 会冲突）
        adapter.cancelDiscovery()
        s.connect()
        socket = s
    }

    fun send(data: ByteArray): Result<Unit> = runCatching {
        socket?.outputStream?.write(data) ?: error("Socket not connected")
    }

    fun receive(bufferSize: Int = 1024): Result<ByteArray> = runCatching {
        val buf = ByteArray(bufferSize)
        val len = socket?.inputStream?.read(buf) ?: error("Socket not connected")
        buf.copyOf(len)
    }

    fun disconnect() {
        // 必须先关输入流，否则某些芯片会挂死
        runCatching { socket?.inputStream?.close() }
        runCatching { socket?.outputStream?.close() }
        runCatching { socket?.close() }
        socket = null
    }
}
```

**边界认知**：
- `connect()` 是阻塞调用，必须在子线程执行，超时约 12 秒。
- Android 12+ 需要 `BLUETOOTH_CONNECT` 权限。
- SPP 没有内建「帧边界」，如果业务需要传结构化数据，必须在应用层自己设计粘包拆包协议（如固定头部长度 + 长度字段 + CRC）。

### 2.4 A2DP（Advanced Audio Distribution Profile）：高品质音频

#### 设计哲学

A2DP 解决的是**单向高品质音频传输**问题。它只定义了「Source → Sink」一个方向：手机是 Source，耳机/音箱是 Sink。

为什么不用 SPP 传音频？因为 SPP 是可靠流，重传机制会导致音频抖动；A2DP 底层走 **L2CAP 无连接通道**，允许丢包，优先保障时序连续性。

#### 编解码协商

A2DP 启动时，Source 和 Sink 会交换 **Codec Capability**，决定用哪种编码：

| 编解码 | 特点 | Android 支持 |
|--------|------|-------------|
| SBC | 强制默认，所有设备必须支持；效率一般 | 全版本 |
| AAC | 音质优于 SBC，苹果生态主推 | API 21+ |
| aptX | 低延迟、高码率，高通芯片独占 | 需 OEM 授权 |
| LDAC | 索尼方案，Hi-Res 无线传输 | Android 8.0+（需硬件支持） |
| LC3 / LC3plus | LE Audio 时代的新标准，替代 SBC | Android 14+（BLE only） |

#### Android A2DP 接入方式

App 通常不直接操作 A2DP 音频流（那是 MediaFramework 的活），而是查询连接状态和控制路由：

```kotlin
class A2dpMonitor(context: Context) {
    private val bluetoothManager = context.getSystemService(Context.BLUETOOTH_SERVICE) as BluetoothManager
    private val adapter = bluetoothManager.adapter

    fun registerA2dpProfile(callback: (BluetoothA2dp, List<BluetoothDevice>) -> Unit) {
        adapter.getProfileProxy(context, object : BluetoothProfile.ServiceListener {
            override fun onServiceConnected(profile: Int, proxy: BluetoothProfile) {
                if (profile == BluetoothProfile.A2DP) {
                    val a2dp = proxy as BluetoothA2dp
                    // 获取已连接的 A2DP 设备
                    val connectedDevices = a2dp.connectedDevices
                    callback(a2dp, connectedDevices)
                }
            }

            override fun onServiceDisconnected(profile: Int) {
                // Profile 服务断开，通常是蓝牙关闭或崩溃
            }
        }, BluetoothProfile.A2DP)
    }

    fun isA2dpConnected(device: BluetoothDevice, a2dp: BluetoothA2dp): Boolean {
        // connectionState 返回 STATE_CONNECTED / STATE_CONNECTING / STATE_DISCONNECTED
        return a2dp.getConnectionState(device) == BluetoothProfile.STATE_CONNECTED
    }
}
```

### 2.5 HFP（Hands-Free Profile）：通话链路

#### 设计哲学

HFP 和 A2DP 是互补关系：
- **A2DP** = 只听歌不说话（单向高质量音频）。
- **HFP** = 打电话（双向窄带音频 + 控制信令）。

HFP 承载两类数据：
1. **SCO/eSCO 同步链路**：双向 8kHz/16kHz 语音，时延敏感，允许轻微丢包。
2. **AT 命令通道**：RFCOMM 上走文本 AT 指令，控制接听、挂断、音量、来电显示等。

```mermaid
sequenceDiagram
    participant Phone as 手机 (AG)
    participant Headset as 耳机 (HF)

    Note over Phone,Headset: SLC (Service Level Connection) 建立
    Phone->>Headset: RFCOMM 连接 + AT+BRSF 交换特性
    Headset-->>Phone: OK

    Note over Phone,Headset: 来电场景
    Phone->>Headset: +CIEV: 1,1 (来电指示)
    Phone->>Headset: +CLIP: "13800138000" (来电号码)
    Headset->>Phone: AT+ATA (接听)
    Phone-->>Headset: OK
    Note over Phone,Headset: SCO 音频链路建立，开始通话
```

#### Android HFP 状态监听

```kotlin
class HfpStateMonitor(context: Context) {
    private val audioManager = context.getSystemService(Context.AUDIO_SERVICE) as AudioManager

    fun observeHfpRoute(): Flow<Boolean> = callbackFlow {
        val listener = AudioDeviceCallback() {
            override fun onAudioDevicesAdded(addedDevices: Array<out AudioDeviceInfo>?) {
                trySend(hasActiveHfpDevice())
            }

            override fun onAudioDevicesRemoved(removedDevices: Array<out AudioDeviceInfo>?) {
                trySend(hasActiveHfpDevice())
            }
        }

        audioManager.registerAudioDeviceCallback(listener, null)
        trySend(hasActiveHfpDevice())

        awaitClose { audioManager.unregisterAudioDeviceCallback(listener) }
    }

    private fun hasActiveHfpDevice(): Boolean {
        return audioManager.getDevices(AudioManager.GET_DEVICES_OUTPUTS)
            .any { it.type == AudioDeviceInfo.TYPE_BLUETOOTH_SCO }
    }
}
```

### 2.6 HID（Human Interface Device Profile）：键鼠与游戏手柄

#### 设计哲学

HID 把蓝牙设备抽象成 USB HID 规范的上位替代。鼠标、键盘、游戏手柄不再走 RFCOMM，而是直接走 **L2CAP 的 Interrupt 和 Control 通道**，延迟极低。

Android 的角色通常是 **HID Host**（接收输入），但 Android 9+ 开始支持 **HID Device**（模拟键盘/鼠标发送输入），这背后是蓝牙芯片需要支持 **Device 模式**。

```mermaid
graph LR
    subgraph HIDHost["HID Host (手机/电脑)"]
        HC[Control Channel<br/>L2CAP PSM=0x11]
        HI[Interrupt Channel<br/>L2CAP PSM=0x13]
    end

    subgraph HIDDevice["HID Device (键鼠/手柄)"]
        DC[Control Channel]
        DI[Interrupt Channel<br/>报告描述符 + 输入报告]
    end

    HC <---> DC
    HI <---> DI
```

---

## 三、Classic vs BLE：选型决策树

### 3.1 决策流程图

```mermaid
flowchart TD
    A[需要蓝牙通信？] --> B{数据类型}
    B -->|音频流<br/>文件传输| C[经典蓝牙]
    B -->|传感器数据<br/>控制指令| D{数据量}

    D -->|> 100KB/s<br/>持续吞吐| E[经典蓝牙 SPP]
    D -->|< 100KB/s<br/>间歇性上报| F[BLE]

    C --> G{A2DP/HFP/AVRCP<br/>已有 Profile 覆盖？}
    G -->|是| H[直接用 Profile API]
    G -->|否| I[SPP / 自定义协议]

    F --> J{功耗要求}
    J -->|极低功耗<br/>纽扣电池数月| K[GATT 自定义服务]
    J -->|可接受稍高功耗| L[BLE 也可，考虑 Connection Interval]
```

### 3.2 选型速查表

| 场景 | 推荐方案 | 理由 |
|------|----------|------|
| 蓝牙耳机听歌 | A2DP | 音频质量、编解码协商成熟 |
| 蓝牙耳机通话 | HFP | 双向语音 + 通话控制信令 |
| 蓝牙串口模块透传 | SPP | 模拟串口，兼容旧设备 |
| 蓝牙键鼠/手柄 | HID | 低延迟，系统级驱动支持 |
| 手环/血压计数据同步 | BLE GATT | 超低功耗，协议原生支持 |
| 蓝牙打印机 | SPP / BPP | 字节流透传，或走专用打印 Profile |
| OTA 固件升级（大文件）| BLE + 分包 / SPP | BLE 需设计分包；SPP 直接传 |

---

## 四、源码洞察：Android 如何加载 Profile

在 Fluoride 栈中，每个 Profile 对应一个 **BTA（Bluetooth Application）模块**：

```cpp
// packages/modules/Bluetooth/android/app/jni/com_android_bluetooth_btservice_AdapterService.cpp
// 简化核心逻辑，约 30 行

static void initNative(JNIEnv* env, jobject object) {
    // 初始化 btif 层，加载所有 BTA 模块
    btif_init_bluetooth();

    // 每个 Profile 在这里注册自己的接口
    // BTA_SPP_API_INIT -> SPP 模块
    // BTA_A2DP_API_INIT -> A2DP 模块
    // BTA_HFP_API_INIT -> HFP 模块
    // ...

    // 通过 JNI 回调 Java 层的 Service 和 ProfileProxy
    sJniCallbacksObj = env->NewGlobalRef(object);
}

// Profile 连接请求从 Java 层下来后的路径：
// BluetoothA2dp.connect(device)
//   -> AdapterService.connectProfile(..., BluetoothProfile.A2DP)
//     -> JNI: android_bluetooth_BluetoothA2dp.cpp
//       -> btif_av_src_connect(...)
//         -> BTA_AvOpen(...)
//           -> 通过 HCI 发送 Create Connection 命令到 Controller
```

**设计思想**：Profile 的加载是**按需+预注册**混合模式。系统在开机时初始化所有 BTA 模块的上下文，但真正的协议交互（SDP 查询、L2CAP 通道建立、RFCOMM 会话）只有在 `connect()` 被调用时才启动。这种设计避免了开机时大量空转资源，也保证了连接请求的响应速度。

---

## 五、边界认知与常见误区

### 5.1 误区一：经典蓝牙已死，全面转向 BLE

**事实**：2024 年的 TWS 耳机、车载蓝牙、蓝牙音箱仍在大量使用 Classic 的 A2DP/HFP。LE Audio 是长期替代趋势，但 Classic 在未来 5 年内仍将是主流音频方案。

### 5.2 误区二：SPP 和 BLE GATT 可以互通

**事实**：**完全不能**。Classic 和 BLE 在 Controller 层就是两条独立的物理/链路层路径。一个只支持 BLE 的设备无法和一个只支持 Classic 的设备通信。所谓「双模芯片」是内部有两个 Radio/基带，对外暴露为同一个 MAC 地址，但协议栈完全分离。

### 5.3 误区三：只要配对成功，任何 Profile 都能用

**事实**：配对（Pairing）只交换了链路层的加密密钥。上层 Profile 能否工作取决于**双方是否都实现了该 Profile**。你可以和蓝牙耳机配对，但如果耳机不支持 OPP，你依然无法通过蓝牙给它发文件。

### 5.4 权限与版本陷阱

| Android 版本 | Classic 蓝牙关键权限 | 说明 |
|-------------|---------------------|------|
| < 6.0 | `BLUETOOTH`, `BLUETOOTH_ADMIN` | 运行时不需要定位权限 |
| 6.0 - 11 | 上述 + `ACCESS_FINE_LOCATION` | 扫描需要定位权限（用于解析 MAC 地址做位置推断） |
| 12+ (API 31) | 上述 + `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE` | 细粒度权限；`NEARBY_DEVICES` 权限组 |

---

## 六、总结

经典蓝牙不是过时的技术，而是**在特定领域（音频流、高速字节流）依然不可替代的基础设施**。理解 Profile 体系的关键在于：**不要把它当成配置文件，而要当成「标准化角色剧本」**。SPP 给开发者最接近 TCP 的体验，A2DP/HFP 封装了复杂的音频链路，HID 则让输入设备的延迟降到毫秒级。

在 Android 开发中，如果你在做智能硬件，大概率用 BLE GATT；如果你在做音频相关（如自定义蓝牙耳机 App），必须深入理解 A2DP/HFP 的状态机；如果你在对接工业蓝牙串口模块，SPP 仍是首选。没有最好的技术，只有最合适的技术。
