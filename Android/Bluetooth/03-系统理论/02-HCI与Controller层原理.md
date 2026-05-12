# HCI 与 Controller 层原理

## 结论先行

**HCI（Host Controller Interface）是 Android 手机与蓝牙芯片之间的"官方语言"**。无论你在 Java 层调用的是 `startScan()` 还是 `connectGatt()`，最终都被 Framework 翻译成一串十六进制 HCI 命令，通过 UART/USB/SDIO 总线发送给蓝牙芯片；芯片执行完后，再以 HCI 事件的形式回传结果。排查兼容性 Bug（比如某款手机连不上某款手环），**Java 日志只能告诉你"连不上"，HCI snoop log 才能告诉你"卡在哪一步"**。

---

## 一、HCI 的本质：Host 与 Controller 的外交协议

### 1.1 为什么需要 HCI？

想象你（Host，运行 Android 的 SoC）和一位只会说法语的外籍厨师（Controller，蓝牙芯片）在一间餐厅共事。你们不能直接对话，于是约定了一套**固定格式的点菜单（HCI 命令）**和**上菜通知单（HCI 事件）**。不管厨师换谁（Qualcomm、Broadcom、Nordic），只要菜单格式不变，你就能下单。

HCI 的核心价值就是**解耦**：Google 控制 Host 层的 Fluoride 协议栈，芯片厂商控制 Controller 的 Firmware，两边通过 HCI 这个标准化接口协作。

### 1.2 架构位置

```mermaid
flowchart LR
    subgraph Host["Host（Android SoC）"]
        A[App]
        B[Fluoride Stack]
        C[HCI 驱动层<br/>hci_layer.cc]
    end

    subgraph Transport["传输层（物理总线）"]
        D[UART / USB / SDIO]
    end

    subgraph Controller["Controller（蓝牙芯片）"]
        E[Link Layer]
        F[PHY 射频层]
    end

    A --> B
    B -->|封装 HCI 包| C
    C -->|H4/H5/BCSP 协议| D
    D -->|串行数据流| E
    E --> F
```

### 1.3 HCI 的三种数据类型

| 类型 | 方向 | 作用 | 典型场景 |
|------|------|------|---------|
| **Command** | Host → Controller | 下指令 | `LE Create Connection` |
| **Event** | Controller → Host | 汇报结果 | `LE Connection Complete` |
| **ACL Data** | 双向 | 传输应用数据 | ATT PDU（Read/Write/Notify） |

> **边界认知**：SCO/eSCO 数据（语音通话）走同步通道，不经过 HCI ACL；这也是为什么蓝牙耳机通话走单独路径，App 层无法直接拦截音频数据。

---

## 二、HCI 数据包格式：读懂十六进制报文

### 2.1 Command 包结构

```
+--------+--------+--------+--------+
| 0x01   | Opcode | Length | Param  |
| (Type) | 2 bytes| 1 byte | N bytes|
+--------+--------+--------+--------+
```

- **Type = 0x01**：固定表示 Command
- **Opcode**：命令标识，由 OGF（Opcode Group Field，高 6 位）和 OCF（Opcode Command Field，低 10 位）组成
- **Length**：后续参数的字节数
- **Param**：命令参数

### 2.2 Event 包结构

```
+--------+--------+--------+--------+
| 0x04   | Event  | Length | Param  |
| (Type) | 1 byte | 1 byte | N bytes|
+--------+--------+--------+--------+
```

- **Type = 0x04**：固定表示 Event
- **Event Code**：事件码，如 `0x3E` = LE Meta Event

### 2.3 ACL Data 包结构

```
+--------+----------+--------+--------+
| 0x02   | Handle+ | Length | Data   |
| (Type) | Flags    | 2 bytes| N bytes|
+--------+----------+--------+--------+
```

- **Type = 0x02**：ACL 数据
- **Handle**：连接句柄（Connection Handle），标识是哪条链路的数据
- **Flags**：包边界标记（PB=0 表示首包，PB=1 表示续包）

### 2.4 实战：解析一次扫描命令

```kotlin
// 用 Kotlin 模拟解析一个真实的 HCI 命令
// 场景：App 调用 bluetoothLeScanner.startScan()

fun parseHciCommand(raw: ByteArray) {
    val packetType = raw[0]  // 应该是 0x01
    val opcode = (raw[2].toInt() and 0xFF) shl 8 or (raw[1].toInt() and 0xFF)
    val paramLen = raw[3].toInt() and 0xFF

    // 0x200C = OGF(0x08, LE Controller) + OCF(0x000C, LE Set Scan Parameters)
    when (opcode) {
        0x200C -> println("LE Set Scan Parameters")
        0x200B -> println("LE Set Scan Enable")     // 开启/关闭扫描
        0x200D -> println("LE Create Connection")   // 发起连接
        0x200E -> println("LE Create Connection Cancel")
        else -> println("Unknown Opcode: 0x${opcode.toString(16)}")
    }
}

// 示例数据（开启 LE 扫描）
// 01 0B 20 02 01 00
// 01 = Command, 0B 20 = Opcode 0x200B, 02 = 2 字节参数, 01 00 = Enable=1, Filter=0
```

> **设计哲学**：HCI 的定长包头设计让解析器可以用**状态机**逐字节解析，不需要回溯。这对于 UART 这种串行流式传输至关重要——芯片发过来的数据是一股字节流，Host 必须能在任意时刻断点续解析。

---

## 三、核心 HCI 流程全景

### 3.1 BLE 扫描到连接的完整 HCI 对话

```mermaid
sequenceDiagram
    participant Host as Android Host
    participant HCI as HCI 层
    participant Ctrl as 蓝牙芯片
    participant Air as 空中射频

    Host->>HCI: Command: LE Set Scan Parameters
    HCI->>Ctrl: 0x200C
    Ctrl-->>HCI: Event: Command Complete
    HCI-->>Host: 0x0E

    Host->>HCI: Command: LE Set Scan Enable (Enable=1)
    HCI->>Ctrl: 0x200B
    Ctrl-->>HCI: Event: Command Complete

    Note over Air: 芯片开始监听广播信道

    Air->>Ctrl: 收到 ADV_IND 广播包
    Ctrl-->>HCI: Event: LE Advertising Report (0x3E, SubEvent=0x02)
    HCI-->>Host: 上报扫描结果

    Host->>HCI: Command: LE Create Connection
    HCI->>Ctrl: 0x200D
    Ctrl-->>HCI: Event: Command Status (0x0F, Status=Pending)

    Note over Air: 芯片在 37/38/39 信道发送 CONNECT_IND

    Air->>Ctrl: 对端回复
    Ctrl-->>HCI: Event: LE Connection Complete (0x3E, SubEvent=0x01)
    HCI-->>Host: Handle=0x0040, Interval=7.5ms
```

### 3.2 关键 HCI 命令速查表

#### 扫描阶段

| HCI 命令 | Opcode | 参数核心 | Android 触发源 |
|---------|--------|---------|---------------|
| LE Set Scan Parameters | 0x200C | Scan Type / Interval / Window | `startScan()` |
| LE Set Scan Enable | 0x200B | Enable / Filter Duplicates | `startScan()` / `stopScan()` |
| LE Set Extended Scan Parameters | 0x2041 | PHY (1M/Coded) + 多组参数 | Android 12+ 扩展扫描 |

#### 连接阶段

| HCI 命令 | Opcode | 参数核心 | Android 触发源 |
|---------|--------|---------|---------------|
| LE Create Connection | 0x200D | Peer Addr / Conn Interval / Latency | `connectGatt()` |
| LE Create Connection Cancel | 0x200E | - | `disconnect()`（未连上时） |
| LE Extended Create Connection | 0x2043 | Initiator PHY 偏好 | Android 12+ |
| LE Connection Update | 0x2013 | 新 Interval / Latency / Timeout | 系统功耗策略调整 |

#### 数据传输阶段

| HCI 命令 | Opcode | 参数核心 | Android 触发源 |
|---------|--------|---------|---------------|
| LE Read Remote Used Features | 0x2016 | - | 连接成功后自动执行 |
| LE Set Data Length | 0x2022 | TxOctets / TxTime | MTU 协商后触发 |
| LE Read PHY | 0x2030 | - | `readPhy()` |
| LE Set PHY | 0x2031 | TX_PHY / RX_PHY | `setPreferredPhy()` |

> **横向对比**：经典蓝牙（BR/EDR）和 BLE 的 HCI 命令是**两套命名空间**：BR/EDR 扫描用 `Inquiry`（0x0401），BLE 用 `LE Set Scan Enable`（0x200B）。底层芯片 Firmware 可能同时支持两套，但 Host 层会按场景选择，不会混用。

---

## 四、Link Layer 状态机：芯片内部的"小内核"

### 4.1 状态机模型

蓝牙芯片的 Link Layer（链路层）维护着一个有限状态机。BLE 设备有五种核心状态：

```mermaid
stateDiagram-v2
    [*] --> Standby: 上电 / 断开连接
    Standby --> Advertising: 开始广播
    Standby --> Scanning: 开始扫描
    Standby --> Initiating: 发起连接

    Advertising --> Connection: 收到 CONNECT_IND
    Initiating --> Connection: 收到 ADV_IND 后发送 CONNECT_IND
    Scanning --> Standby: 停止扫描
    Advertising --> Standby: 停止广播
    Connection --> Standby: 连接断开

    note right of Connection
        进入 Connection 后，
        分为主机（Master/Central）
        和从机（Slave/Peripheral）
        两种角色
    end note
```

### 4.2 为什么状态不能并存？

BLE 射频硬件只有**一套收发机（Transceiver）**，同一时刻只能做一件事：

| 状态 | 在做什么 | 能否同时进行 |
|------|---------|------------|
| **Standby** | 什么都不做，最低功耗 | - |
| **Advertising** | 在 37/38/39 信道周期性发广播包 | 不能与 Scanning 并行 |
| **Scanning** | 在三个广播信道轮流监听 | 不能与 Advertising 并行 |
| **Initiating** | 扫描 + 发 CONNECT_IND | 不能与 Scanning 并行 |
| **Connection** | 在数据信道收发数据包 | 不能与 Advertising 并行（Slave 角色除外） |

> **设计洞察**：这就是 Android 不允许"一边作为 Peripheral 广播，一边作为 Central 扫描"的根本原因——不是软件限制，是**物理硬件限制**。部分高端芯片支持"Advertising + Scanning"并发，靠的是内部时分复用（TDM），但标准 BLE 规范不要求支持。

### 4.3 Connection State 的时序细节

进入 Connection 状态后，Master 和 Slave 按照 **Connection Event** 节奏通信：

```
时间轴 ->

Master:  |--TX--|        |--TX--|        |--TX--|        |--TX--|
Slave:   |      |--RX/TX--|      |--RX/TX--|      |--RX/TX--|
         <----------- connInterval ----------->
```

- **connInterval**：Connection Event 间隔（7.5ms ~ 4s）
- **connSlaveLatency**：Slave 可以跳过的 Connection Event 数（省电）
- **supervisionTimeout**：如果连续丢包超过此时长，认为连接断开

```kotlin
// Android 14 中获取连接参数的方法（System API）
@SuppressLint("MissingPermission")
fun printConnectionParameters(gatt: BluetoothGatt) {
    // 注意：这些不是 public API，需要反射或系统签名
    // 但底层 HCI 确实在协商这些值
    val interval = gatt::class.java
        .getDeclaredMethod("getConnectionInterval")
        .apply { isAccessible = true }
        .invoke(gatt) as Int

    // interval 的单位是 1.25ms，比如 6 = 7.5ms
    println("Connection Interval: ${interval * 1.25}ms")
}
```

> **实战经验**：如果手环通知延迟很高（比如抬腕亮屏后 2 秒才有反应），先别怀疑 App，用 `adb shell dumpsys bluetooth_manager` 看连接参数。如果 `interval=400`（500ms），说明系统把连接压得很低，可能是 Doze 模式或系统电量策略导致。

---

## 五、Android 主流芯片差异：Qualcomm vs Broadcom

### 5.1 芯片市场格局

Android 手机的蓝牙芯片通常不是独立的，而是**集成在 WiFi/BT Combo 芯片**中，由 Qualcomm（WCN 系列）、Broadcom（BCM 系列）、MediaTek（MT 系列）等厂商提供。

```mermaid
flowchart TD
    subgraph Phones["主流 Android 手机"]
        A[小米/OPPO/vivo 旗舰]
        B[三星 Galaxy]
        C[Google Pixel]
        D[华为 Mate/P 系列]
    end

    subgraph Chips["蓝牙芯片方案"]
        Q[Qualcomm WCN399x<br/>WCN6750]
        Bc[Broadcom BCM4375<br/>BCM4398]
        M[MediaTek MT79xx]
        H[海思 Hi110x]
    end

    A -->|骁龙平台| Q
    B -->|Exynos/骁龙混用| Q
    B -->|部分机型| Bc
    C -->|Tensor+Broadcom| Bc
    D -->|麒麟+海思| H
    D -->|骁龙版| Q
```

### 5.2 Qualcomm vs Broadcom 的 Firmware 差异

| 维度 | Qualcomm WCN 系列 | Broadcom BCM 系列 |
|------|-------------------|-------------------|
| **Firmware 格式** | `.mbn` 文件，由 Modem 加载 | `.hcd` 文件，由 btattach 加载 |
| **初始化流程** | 随 WiFi 固件一起加载 | 独立加载，需发送 HCI 下载命令 |
| **LE Audio 支持** | WCN6750 起原生支持 LC3 | BCM4398 支持，需固件 ≥ v24 |
| **2M PHY 稳定性** | 早期 WCN399x 偶发掉包 | BCM4375 较稳 |
| **Coded PHY** | WCN3998+ 支持 S=2/S=8 | BCM4389+ 支持 |
| **A2DP Offload** | 支持 A2DP Hardware Offload | 支持，但部分旧机型需软件解码 |
| **调试工具** | QXDM + QPST | 无官方工具，靠 hci snoop |
| **Bug 典型表现** | 扫描不到特定厂商广播 | 连接后 MTU 协商失败 |

### 5.3 Firmware 差异导致的实际 Bug 案例

#### 案例一：Qualcomm 芯片的扫描窗口 Bug

```
现象：小米 11（骁龙 888 + WCN3991）在 Android 13 上
      扫描不到 Nordic nRF52832 的广播包

HCI Snoop 分析：
- Host 下发了 LE Set Scan Parameters (Interval=30ms, Window=15ms)
- Controller 回复 Command Complete (Status=Success)
- 但空中没有扫描请求发出

根因：WCN3991 某版本 Firmware 在处理 Active Scan + 0 dBm Tx Power 时
      内部状态机异常，导致扫描窗口未真正开启。
      更新到 Firmware v2.0.1.17 后解决。

排查启示：Host 层日志全绿，不代表 Controller 真的执行了。
          必须看 HCI snoop + 空中抓包（需要专业设备）。
```

#### 案例二：Broadcom 芯片的 MTU 协商失败

```kotlin
// 复现场景：Pixel 6（BCM4398）连接某款手环
gatt.requestMtu(517)

// 期望：onMtuChanged callback 返回 517
// 实际：直接断开连接，HCI log 显示：
//       ACL Data: ATT_ERROR_RSP (Invalid PDU)

// 根因：该手环 Firmware 实现的 ATT 层不标准，
//       在收到 MTU Request 时返回了错误的 Response。
//       但 BCM4398 的 Firmware 校验严格，
//       发现 ATT 格式异常后直接上报 Disconnection Complete。
//       而高通芯片的 Firmware 会宽容地忽略错误格式，
//       让 Host 层去处理。

// 兼容性 workaround：
@SuppressLint("MissingPermission")
fun safeRequestMtu(gatt: BluetoothGatt, preferredMtu: Int) {
    // 先试探 185（兼容大部分 Broadcom 芯片的默认限制）
    val safeInitial = min(preferredMtu, 185)
    gatt.requestMtu(safeInitial)
}
```

> **边界认知**："同样的代码在小米上正常，在 Pixel 上闪断"——这类问题**90% 是芯片 Firmware 差异导致**，不是 App 代码问题。遇到这种情况，应第一时间抓 HCI snoop 对比两机的差异。

---

## 六、HCI 在 Android 中的传输路径

### 6.1 三种物理传输方式

```mermaid
flowchart LR
    subgraph Android["Android SoC"]
        H[Fluoride Stack]
    end

    subgraph Transport["传输层"]
        U[UART<br/>3-wire H4/H5]
        US[USB<br/>hci_usb]
        S[SDIO<br/>Qualcomm 常用]
    end

    subgraph Chip["蓝牙芯片"]
        C[Controller]
    end

    H -->|ttyHS0 / ttyS1| U
    H -->|usb1-1| US
    H -->|mmc| S
    U --> C
    US --> C
    S --> C
```

| 传输方式 | 适用场景 | Android 实例 |
|---------|---------|-------------|
| **UART + H4** | 大多数手机，简单可靠 | `hci_tty` 驱动，设备节点 `/dev/ttyHS0` |
| **UART + H5** | 需要流控和重传的场景 | 部分 MTK 平台 |
| **USB** | 外置蓝牙 Dongle | Android TV / 车机 |
| **SDIO** | 高性能 WiFi+BT Combo | Qualcomm 高端平台 |

### 6.2 H4 协议：最简单的 HCI 传输封装

H4 是 Android 中最常用的 HCI 传输协议，它只在 HCI 包前加一个 **1 字节的 Type 头**：

```
+----------+----------------------------+
| Type(1B) | HCI Packet (Command/Event/ACL) |
+----------+----------------------------+

Type 取值：
0x01 = HCI Command
0x02 = HCI ACL Data
0x04 = HCI Event
```

> **设计洞察**：H4 没有校验和、没有重传、没有流控。它假设 UART 硬件本身可靠（有硬件 CRC 和流控）。如果 UART 线路受干扰（比如老旧车机的长线缆），可能出现字节丢失导致 HCI 包解析错位，表现为"蓝牙无缘无故断开"。H5/BCSP 协议增加了 CRC 和 ARQ 重传，就是为了解决这类物理层不可靠问题。

---

## 七、实战：用 HCI Snoop Log 排查问题

### 7.1 开启和抓取

```bash
# 1. 开启 HCI snoop（不需要 root，但需要开发者选项中打开"启用蓝牙 HCI 信息收集日志"）
adb shell dumpsys bluetooth_manager | grep -i snoop

# 2. 复现问题后，拉取日志
adb pull /data/misc/bluetooth/logs/btsnoop_hci.log ./

# 3. 用 Wireshark 分析
# 过滤条件示例：
# bthci.cmd.opcode == 0x200d    # 只看 LE Create Connection
# bthci.evt.code == 0x3e        # 只看 LE Meta Event
# btatt                         # 只看 ATT 层数据
```

### 7.2 经典问题排查流程

```mermaid
flowchart TD
    A[App 报蓝牙连接失败] --> B{看 Framework 日志}
    B -->|BluetoothGatt 报 133| C[打开 HCI snoop]
    B -->|BluetoothGatt 报 257| D[通常是权限问题，先查权限]

    C --> E{搜 LE Create Connection}
    E -->|命令没发| F[Framework/Native 层卡住<br/>看 btif 线程是否阻塞]
    E -->|命令发了，没回 Event| G[Controller Firmware 问题<br/>或芯片未上电]
    E -->|发了，回 Status=Unknown Connection| H[连接参数非法<br/>比如 Interval 超出芯片支持范围]
    E -->|发了，回 Connection Complete| I{Status 字段}
    I -->|Status=0x00| J[连接成功，问题在后续 ATT/Service Discovery]
    I -->|Status=0x3E| K[Advertising Timeout，对端没响应]
    I -->|Status=0x08| L[Connection Timeout，射频环境差或距离远]
```

### 7.3 常见 HCI Error Code 速查

| Error Code | 含义 | 典型场景 |
|-----------|------|---------|
| 0x00 | Success | - |
| 0x01 | Unknown HCI Command | 芯片 Firmware 不支持该命令 |
| 0x02 | Unknown Connection Identifier | 句柄无效，可能已断开 |
| 0x08 | Connection Timeout | 信号差、距离远、2.4G 干扰 |
| 0x3A | Unsupported Remote Feature | 对端不支持某项功能（如 2M PHY） |
| 0x3E | Advertising Timeout |  directed advertising 未收到响应 |
| 0x3F | Connection Failed to be Established | 对端拒绝连接（如白名单过滤） |

---

## 八、总结：HCI 层的三个核心认知

1. **HCI 是"合同"不是"建议"**：Host 发命令，Controller 要么照做并回 Complete，要么回 Error。如果日志里命令发了但事件没回，**问题一定在芯片 Firmware 或物理层**。

2. **Link Layer 状态机是硬件约束**：理解 Standby/Advertising/Scanning/Initiating/Connection 五个状态的互斥性，就能理解为什么 Android API 有各种看似"不合理"的限制。

3. **芯片差异是兼容性的最大变量**：同样的 HCI 命令，Qualcomm 和 Broadcom 的内部实现可能不同。遇到"这台手机正常、那台闪断"的问题，不要改 App 逻辑，先抓 HCI snoop 看 Controller 行为差异。

> **最后心法**：读 HCI log 时，不要试图读懂每一个字节。抓住三个要素——**Opcode（干了什么）、Status（结果如何）、Handle（影响哪条连接）**，就能定位 90% 的蓝牙兼容性问题。
