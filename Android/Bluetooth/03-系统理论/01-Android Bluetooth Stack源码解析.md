# Android Bluetooth Stack 源码解析

## 结论先行

Android 蓝牙协议栈采用**严格分层架构**：App 层的 `BluetoothGatt.connect()` 并非直接操作硬件，而是经过 **Java Framework → JNI → Native Stack (Fluoride) → HAL → 内核驱动** 五层转发，最终通过 HCI 命令送达蓝牙芯片。排查蓝牙问题必须先看调用链卡在哪一层——上层没日志是 Framework 截断了，下层没响应是芯片 Firmware 没回事件。

---

## 一、架构全景：从 App 到芯片的五层跃迁

想象你去餐厅点餐：你是 App，服务员是 Framework，传菜口是 JNI，后厨领班是 btif，厨师长是 bta，采购/安保是 btm，供货商是 HCI，农场是蓝牙芯片。每一层只和上下相邻层说话，不能越级。

### 1.1 五层架构图

```mermaid
flowchart TD
    subgraph App["App 层 (你的代码)"]
        A[BluetoothGatt.connect]
    end

    subgraph Framework["Java Framework 层"]
        B[BluetoothGattService<br/>IBluetoothGatt.aidl]
    end

    subgraph JNI["JNI 层"]
        C[android_bluetooth_Gatt.cpp]
    end

    subgraph Native["Fluoride Native Stack"]
        D[btif<br/>蓝牙接口层]
        E[bta<br/>蓝牙应用层]
        F[btm + btcore<br/>设备管理与核心协议]
        G[HCI 层]
    end

    subgraph HAL["HAL / 内核"]
        H[android.hardware.bluetooth]
        I[内核驱动 hci_uart / hci_usb]
    end

    subgraph Chip["蓝牙芯片"]
        J[Controller Firmware<br/>Qualcomm / Broadcom]
    end

    A -->|AIDL IPC| B
    B -->|JNI 调用| C
    C -->|函数指针| D
    D -->|BTA_API| E
    E -->|BTM API| F
    F -->|HCI 命令/事件| G
    G -->|HAL 接口| H
    H -->|ioctl / 串口| I
    I -->|UART/USB| J
```

### 1.2 各层职责对照表

| 层级 | 关键模块 | 核心职责 | 排查线索 |
|------|---------|---------|---------|
| **App** | `BluetoothGatt`, `BluetoothAdapter` | 调用 API、处理回调 | `onConnectionStateChange` 状态 |
| **Framework** | `BluetoothGattService`, `BluetoothManagerService` | AIDL IPC、权限校验、多 App 仲裁 | `adb shell dumpsys bluetooth_manager` |
| **JNI** | `android_bluetooth_*.cpp` | Java ↔ Native 类型转换、线程切换 | `/system/lib64/libbluetooth_jni.so` |
| **btif** | `btif_gatt_client.cc`, `btif_storage.cc` | 适配 Android HAL 接口、持久化 Bond 数据 | `btif_transfer_context` 消息队列 |
| **bta** | `bta_gattc_*.cc`, `bta_dm_*.cc` | Profile 状态机（GATT/A2DP/HFP） | `bta_sys_sendmsg` 状态流转 |
| **btm/btc** | `btm_sec.cc`, `btm_ble.cc` | 设备发现、连接管理、安全配对 | `btm_ble_start_scan` |
| **btcore** | `l2c_ble.cc`, `smp_api.cc`, `att_protocol.cc` | 核心协议：L2CAP、SMP、ATT | 抓包看 ATT PDU |
| **HCI** | `hci_layer.cc` | 命令/事件/ACL 数据分包与组包 | `hcidump -X` 或 snoop log |
| **HAL** | `BluetoothHci.hal` | 标准化硬件接口 | `lshal` 查看服务 |
| **内核** | `hci_uart`, `hci_usb` | 驱动芯片、管理 UART/USB 传输 | `dmesg \| grep -i hci` |
| **芯片** | Qualcomm BT SoC / Broadcom BCM | 物理层 + Link Layer | Firmware 版本号 |

---

## 二、Native Stack 核心：Fluoride 的分层哲学

### 2.1 为什么叫 Fluoride？

Android 4.2 之前用的是 BlueZ（Linux 社区开源栈），但 GPL 许可证与 Apache 许可证冲突，且 Google 对蓝牙迭代速度不满。于是 Google 从 Android 4.2 起自研了 **Fluoride**（氟化物，寓意比 BlueZ 更"活泼"、迭代更快）。Fluoride 架构设计哲学可以用一句话概括：**"bta 管业务，btm 管设备，btcore 管协议，btif 管接口"**。

### 2.2 Fluoride 目录结构速查

```
system/bt/                    # AOSP 蓝牙根目录
├── btif/                     # Bluetooth Interface：面向 HAL 的适配层
│   ├── src/btif_gatt_client.cc
│   ├── src/btif_gatt_server.cc
│   └── src/btif_storage.cc   # Bond/NV 数据持久化
├── bta/                      # Bluetooth Application：Profile 状态机
│   ├── gatt/                 # GATT Client/Server 状态机
│   │   ├── bta_gattc_act.cc
│   │   └── bta_gatts_act.cc
│   └── dm/                   # Device Manager 状态机
│       └── bta_dm_act.cc
├── stack/                    # 核心协议栈 (btcore + btm)
│   ├── btm/                  # Bluetooth Manager
│   │   ├── btm_sec.cc        # 安全与配对
│   │   └── btm_ble.cc        # BLE 连接/扫描管理
│   ├── l2cap/                # L2CAP 层
│   ├── smp/                  # Security Manager Protocol
│   └── gatt/                 # ATT/GATT 协议实现
│       ├── att_protocol.cc
│       └── gatt_main.cc
├── hci/                      # HCI 传输层
│   └── src/hci_layer.cc
└── main/                     # 栈初始化与线程模型
    └── bte_main.cc
```

### 2.3 线程模型：为什么 btif 要做线程切换？

Fluoride 运行在一个独立的 **"BTU 线程"**（Bluetooth Upper Thread）中，所有协议栈操作都是单线程串行执行的，避免竞态。但 HAL 回调可能来自 Binder 线程，因此 btif 层必须通过 `btif_transfer_context` 将外部调用 post 到 BTU 线程：

```cpp
// system/bt/btif/src/btif_gatt_client.cc（简化核心逻辑）

// 来自 HAL/Binder 线程的调用，不能直接操作协议栈
void btif_gattc_open(...) {
    // 为什么切换线程？协议栈是单线程的，防止多线程竞态
    btif_transfer_context(
        btif_gattc_open_impl,  // 实际执行函数
        event_data,            // 拷贝的参数
        ...
    );
}

// 运行在 BTU 线程安全上下文
static void btif_gattc_open_impl(...) {
    // 现在可以安全调用 bta 层了
    BTA_GATTC_Open(bda, ...);
}
```

> **边界认知**：如果你在 Native 日志中看到 `btif_gattc_open` 后立即崩溃，很可能是**没有在 BTU 线程调用协议栈函数**导致的 race condition。

---

## 三、调用链深度追踪：从 connect() 到 bta_gattc_open()

### 3.1 完整调用链概览

```mermaid
sequenceDiagram
    participant App as App<br/>BluetoothGatt
    participant Fw as Framework<br/>BluetoothGattService
    participant JNI as JNI<br/>android_bluetooth_Gatt
    participant Btif as btif<br/>btif_gatt_client
    participant BTA as bta<br/>bta_gattc_act
    participant BTM as btm<br/>btm_ble
    participant HCI as HCI
    participant Chip as 蓝牙芯片

    App->>Fw: connectGatt(this, false, callback)
    Fw->>JNI: clientConnect(...)
    JNI->>Btif: sGattIf->client->connect(...)
    Btif->>Btif: btif_transfer_context(...)
    Btif->>BTA: BTA_GATTC_Open(bda, ...)
    BTA->>BTA: bta_gattc_open(...)
    BTA->>BTA: bta_gattc_sm_execute(OPEN)
    BTA->>BTM: BTM_SecConnect(...)
    BTM->>BTM: btm_ble_start_conn(...)
    BTM->>HCI: btsnd_hcic_ble_create_conn(...)
    HCI->>Chip: HCI_LE_Create_Connection
    Chip-->>HCI: HCI_LE_Connection_Complete
    HCI-->>BTM: hci_evt_process
    BTM-->>BTA: bta_dm_conn_cmpl
    BTA-->>Btif: bta_gattc_conn_cb
    Btif-->>JNI: invokeGattCb(CONNECTED)
    JNI-->>Fw: onClientConnectionState
    Fw-->>App: onConnectionStateChange(STATE_CONNECTED)
```

### 3.2 各层关键源码解析

#### 第一层：Java Framework（BluetoothGatt.java）

```java
// frameworks/base/core/java/android/bluetooth/BluetoothGatt.java

public boolean connect() {
    // 先说结论：connect 不是立即连上，而是发 IPC 请求
    // 为什么加锁？防止多线程重复 connect 导致状态混乱
    synchronized (mStateLock) {
        if (mConnState != STATE_DISCONNECTED) return false;
        mConnState = STATE_CONNECTING;
    }

    try {
        // IBluetoothGatt AIDL IPC → BluetoothGattService
        return mService.clientConnect(
            mClientIf,        // GATT Client ID
            mDevice.getAddress(),
            false,            // isDirect: false = 使用自动连接
            mTransport,       // TRANSPORT_LE
            false,            // opportunistic
            mPhy              // PHY 1M / 2M / CODED
        );
    } catch (RemoteException e) {
        // 边界：服务进程崩溃时回退
        return false;
    }
}
```

> **设计洞察**：`isDirect=false` 并不表示"不直接连接"，而是走 **background connection** 逻辑——协议栈内部会等待下一次扫描到该设备时才发起连接，而不是立刻发 HCI 命令。很多开发者误以为 `connectGatt(..., false)` 会立即失败，实际上它只是"延迟到发现设备后再连"。

#### 第二层：JNI 桥接（android_bluetooth_Gatt.cpp）

```cpp
// frameworks/base/core/jni/android_bluetooth_Gatt.cpp

static jboolean clientConnectNative(...) {
    // 为什么从 JNIEnv 里反复取接口？避免缓存指针导致 so 卸载后野指针
    const bluetooth_gatt_interface_t* gattIf =
        (const bluetooth_gatt_interface_t*)sBluetoothInterface->get_profile_interface(
            BT_PROFILE_GATT_ID
        );

    // 调用 btif 层注册的函数指针
    return gattIf->client->connect(
        clientIf, addr, isDirect, transport, opportunistic, phy
    );
}
```

#### 第三层：btif 适配（btif_gatt_client.cc）

```cpp
// system/bt/btif/src/btif_gatt_client.cc

bt_status_t btif_gattc_connect(...
    bool is_direct, ...) {
    // 参数校验：蓝牙地址必须是 6 字节
    CHECK_BTA_ADV_DATA_SIZE(bda);

    // 关键：post 到 BTU 线程执行，禁止在 Binder 线程直接调用 bta
    btif_transfer_context(
        btif_gattc_open_impl,
        (uint16_t)client_if,
        (char*)bda, sizeof(RawAddress),
        is_direct,
        transport,
        ...
    );
    return BT_STATUS_SUCCESS;
}

static void btif_gattc_open_impl(uint16_t event, char* p_param) {
    btif_gattc_cb_t* p_cb = (btif_gattc_cb_t*)p_param;

    // 调用 bta 层真正的连接 API
    BTA_GATTC_Open(
        p_cb->client_if,
        p_cb->bd_addr,
        p_cb->is_direct,
        p_cb->transport
    );
}
```

> **横向对比**：iOS CoreBluetooth 没有 JNI 和 btif 这一层，因为 Apple 控制硬件到框架的全链路，可以在内核直接回调到用户态 App。Android 的开放生态导致必须经过 HAL + Native Stack 两层适配，这是连接延迟略高于 iOS 的根本原因之一。

#### 第四层：bta 状态机（bta_gattc_act.cc）

```cpp
// system/bt/bta/gatt/bta_gattc_act.cc

void bta_gattc_open(tBTA_GATTC_DATA* p_data) {
    tBTA_GATTC_CB* p_cb = &bta_gattc_cb;
    uint8_t ccb_idx;

    // 分配或复用连接控制块（Connection Control Block）
    ccb_idx = bta_gattc_find_clcb(...);
    if (ccb_idx == GATT_CLCB_INVALID) {
        ccb_idx = bta_gattc_clcb_alloc(...);
    }

    tBTA_GATTC_CLCB* p_clcb = &p_cb->clcb[ccb_idx];

    // 状态机驱动：从 IDLE → OPENING
    // 为什么用状态机？BLE 连接是异步过程，状态机保证每一步可回滚
    p_clcb->state = BTA_GATTC_OPENING_ST;

    // 进入 btm 层建立底层连接
    BTM_SecConnect(p_clcb->bda, ...);
}
```

> **源码洞察**：`GATT_CLCB_MAX` 通常定义为 32 或 64，意味着**单 Profile 栈最多同时管理几十个连接**。如果你的 App 需要连接 50+ 设备，必须自己做连接池轮换，不能让它们同时在 Native 层保持 OPEN 状态。

#### 第五层：btm 连接管理（btm_ble.cc）

```cpp
// system/bt/stack/btm/btm_ble.cc

bool btm_ble_start_conn(
    bool use_whitelist,
    const RawAddress& bda,
    uint16_t scan_int,
    uint16_t scan_win
) {
    // 创建 HCI LE Create Connection 命令参数
    // scan_int / scan_win：发起者扫描窗口，决定连接建立速度
    // Android 14 默认值：scan_int=60ms, scan_win=30ms

    btsnd_hcic_ble_create_conn(
        scan_int,           // LE Scan Interval
        scan_win,           // LE Scan Window
        use_whitelist ? 0x01 : 0x00,
        bda,
        BLE_ADDR_PUBLIC,
        conn_int_min,       // 7.5ms
        conn_int_max,       // 7.5ms
        ...
    );
}
```

> **边界认知**：`conn_int_min` 和 `conn_int_max` 在首次连接时通常都填 7.5ms（最小值），这是为了**让连接尽快建立**。建立成功后再通过 `Connection Parameter Update` 调整到目标 interval。这个"先快后慢"的策略是蓝牙芯片功耗优化的关键。

---

## 四、Fluoride 状态机设计：为什么 bta 层全是 State Machine？

### 4.1 GATT Client 状态机

```mermaid
stateDiagram-v2
    [*] --> IDLE: 初始化完成
    IDLE --> OPENING: BTA_GATTC_Open()
    OPENING --> OPEN: HCI_Connection_Complete
    OPENING --> IDLE: 连接超时 / 被拒绝
    OPENING --> CLOSING: BTA_GATTC_Close()
    OPEN --> CLOSING: BTA_GATTC_Close()
    OPEN --> IDLE: 对端断开 / Link Loss
    CLOSING --> IDLE: HCI_Disconnection_Complete

    note right of OPENING
        为什么有 OPENING 中间态？
        防止重复 connect() 调用
        以及支持 cancelOpen()
    end note
```

### 4.2 状态机设计的工业级考量

在 Native 层处理硬件连接，必须面对三个现实问题：

1. **异步性**：HCI 命令发下去，芯片几十毫秒后才回事件，期间不能阻塞线程
2. **可取消性**：用户在连接过程中点了"取消配对"，必须能从 OPENING 回退到 IDLE
3. **异常恢复**：Link Layer 报 `Connection Timeout`，状态机要能自动清理资源

因此 bta 层每个 Profile 都维护自己的状态机表（`bta_gattc_st_tbl`），用函数指针数组实现：

```cpp
// system/bt/bta/gatt/bta_gattc_main.cc

// 状态 × 事件 的二维跳转表
static const tBTA_GATTC_ST_TBL bta_gattc_st_tbl[] = {
    bta_gattc_idle_st,      // IDLE 状态的处理函数数组
    bta_gattc_opening_st,   // OPENING 状态
    bta_gattc_open_st,      // OPEN 状态
    bta_gattc_closing_st    // CLOSING 状态
};

void bta_gattc_sm_execute(tBTA_GATTC_CLCB* p_clcb, uint16_t event, void* p_data) {
    // 通过状态查表，找到当前状态对应的事件处理器
    // 避免巨大的 switch-case，这是 C 语言实现多态的经典手法
    (*bta_gattc_st_tbl[p_clcb->state][event])(p_clcb, p_data);
}
```

> **实战经验**：如果你在 Native 崩溃日志（tombstone）中看到 `bta_gattc_sm_execute` 的 SIGSEGV，大概率是**状态机数组越界**——某个事件在非法状态下被触发。通常是上层 Java 在 CLOSING 状态时又发了 connect，导致 `p_clcb->state` 超出预期。

---

## 五、Service Discovery 在 Native 层的实现

### 5.1 发现流程的分层协作

当 `BluetoothGatt.discoverServices()` 被调用时，Native 层经历了什么？

```mermaid
sequenceDiagram
    participant App as App
    participant Fw as Framework
    participant JNI as JNI
    participant BTA as bta_gattc
    participant GATT as gatt_main.cc
    participant ATT as att_protocol.cc
    participant HCI as HCI

    App->>Fw: discoverServices()
    Fw->>JNI: discoverServicesNative()
    JNI->>BTA: BTA_GATTC_ServiceSearchRequest()
    BTA->>GATT: GATTC_Discover()
    GATT->>ATT: attp_send_cl_msg(READ_BY_GROUP_TYPE_REQ)
    ATT->>HCI: 封装 ATT PDU 进 L2CAP
    HCI->>HCI: ACL Data Packet
    Note over HCI: MTU 限制下分包发送
```

### 5.2 Native 层发现缓存机制

```cpp
// system/bt/bta/gatt/bta_gattc_cache.cc

// 为什么要有缓存？避免每次连接都重新发现服务，省电
void bta_gattc_cache_write(const RawAddress& bda, tBTA_GATTC_SERV* p_srvc) {
    // 存储路径：/data/misc/bluetooth/gatt_cache_<bdaddr>
    // 格式：Flatten 后的 Service/Characteristic/Descriptor 三元组

    btif_storage_add_gattsrv_to_cache(bda, p_srvc);
}
```

> **边界认知**：这个缓存由 `com.android.bluetooth` 系统服务维护，App 卸载后缓存不会消失。但如果蓝牙芯片更换了（比如用户换了块蓝牙手环），旧缓存会导致 `getService(UUID)` 返回已不存在的 Service，表现为**连接成功但特征值读写失败**。这也是 Android 蓝牙开发中"清缓存重试"玄学操作的根源。

---

## 六、日志分层排查指南

### 6.1 各层日志标签速查

| 层级 | Logcat 标签 | 关键日志样例 |
|------|------------|-------------|
| Framework | `BluetoothGatt` | `connect()` - `mClientIf:5`
| Framework | `BtGatt.Debug` | `clientConnect()` - `address=XX:XX...`
| btif | `bt_btif_gattc` | `btif_gattc_open` - `client_if=5`
| bta | `bt_bta_gattc` | `bta_gattc_open` - `state=0(IDLE)`
| btm | `bt_btm_ble` | `btm_ble_start_conn` - `scan_int=60`
| HCI | `bt_hci` | `HCI Command: LE Create Connection`
| 内核 | `Bluetooth` | `hci0: Frame: HCI_LE_Create_Connection`

### 6.2 完整排查命令

```bash
# 抓取全链路蓝牙日志（需要 root 或 debug 版本）
adb shell dumpsys bluetooth_manager > bt_dumpsys.txt
adb shell logcat -d -b main | grep -E "BluetoothGatt|bt_bta|bt_btm|bt_hci" > bt_log.txt

# 抓取 HCI snoop log（分析 ATT PDU 必备）
adb shell dumpsys bluetooth_manager | grep -i snoop
# 开启后复现问题，再 pull 出来用 Wireshark 分析
adb pull /data/misc/bluetooth/logs/btsnoop_hci.log
```

---

## 七、Android 14 源码层的新变化

### 7.1 GATT API 的 AIDL 迁移

Android 14 开始，Framework 与系统服务之间的通信从 HIDL 全面迁移到 **AIDL**（`IBluetoothGatt.aidl`）。这是 Google 在 Android 13/14 推行的"AIDL 优先"政策的一部分：

```aidl
// frameworks/base/core/java/android/bluetooth/IBluetoothGatt.aidl

interface IBluetoothGatt {
    // Android 14 新增 opportunistic 和 phy 参数
    boolean clientConnect(
        int clientIf,
        in String address,
        boolean isDirect,
        int transport,
        boolean opportunistic,  // 新增： opportunistic 连接（不持有 wakelock）
        int phy                 // 新增：指定 PHY（1M / 2M / CODED）
    );
}
```

> **演进视角**：`opportunistic` 参数的引入是为了支持 Android 14 的**并发多连接场景**——当 App 只想"顺便"连一下设备（比如读取已配对设备的历史数据），而不想因为持有一个活跃的 GATT 连接导致系统拒绝休眠。这是 Google 在解决 IoT 时代"蓝牙连接过多拖垮续航"的系统性设计。

### 7.2 Profile 的动态加载

Android 14 的 `com.android.bluetooth` 系统服务支持 **Profile 动态注册**：

```java
// packages/modules/Bluetooth/android/app/src/com/android/bluetooth/btservice/AdapterService.java

// 为什么动态加载？减少系统服务启动时的内存占用
// 只有当 App 首次请求 GATT 时，才加载 GattService
private void enableProfile(int profileId) {
    if (profileId == BluetoothProfile.GATT) {
        mGattService = new GattService(this);
        mGattService.start();
    }
}
```

---

## 八、总结：源码阅读的三层心法

1. **找入口**：从 App API（`connect/discoverServices/writeCharacteristic`）出发，通过 AIDL 找到 Framework Service，再通过 JNI 函数名映射到 Native 层
2. **跟调用链**：Native 层重点看 `btif_xxx` → `BTA_xxx` → `BTM_xxx` → `btsnd_hcic_xxx` 的递进关系，不要陷入每一行代码的实现细节
3. **抓状态机**：bta 和 btm 层的核心逻辑都是状态机驱动，画出 `状态 × 事件 → 动作` 的表格，比读 1000 行代码更管用

源码不是目的，**建立"哪层出问题、该看什么日志"的排查直觉**才是读 Fluoride 栈的真正价值。
