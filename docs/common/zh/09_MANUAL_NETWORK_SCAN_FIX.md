# judyln (LG G7) 手动搜网失败（Couldn't find networks）分析与解决方案

- 状态：已实现
- 涉及模块：`hardware/lge/hidl/radio`
- 涉及文件：
  - `hardware/lge/hidl/radio/Radio.h`
  - `hardware/lge/hidl/radio/Radio.cpp`
  - `hardware/lge/hidl/radio/RadioResponse.h`
  - `hardware/lge/hidl/radio/RadioResponse.cpp`

---

## 1. 现象描述

在 judyln 上进入系统设置：
1. 打开 **设置 -> 网络和互联网 -> SIM 卡**。
2. 关闭 **自动选择网络（Automatically select network）** 开关。
3. 弹出 **选择网络（Choose network）** 界面，下方列表区域无法扫描出可用移动运营商，在数毫秒内直接提示：
   > **Couldn't find networks. Try again.**

---

## 2. 根因分析

### 2.1 Android 框架层调用机制

在较新 Android 版本中，设置应用（`NetworkScanRepository` / `NetworkSelectRepository`）进行手动选网时，通过 `TelephonyManager.requestNetworkScan()` 发起异步搜网请求：

```text
Settings (NetworkScanRepository)
  └─► TelephonyManager.requestNetworkScan()
        └─► PhoneInterfaceManager
              └─► NetworkScanRequestTracker
                    └─► RadioNetworkProxy
                          └─► Radio.startNetworkScan_1_5 / startNetworkScan_1_4
```

请求中包含 `NetworkScanRequest` 参数（指定支持的网络频段，且 `incrementalResults` 默认设为 `true`，期望 Radio HAL 分批增量回传扫描到的基站信息）。

### 2.2 厂商 RIL (`qcrild`) 与 Modem 行为

在 SDM845 平台上，请求传递至高通专有 RIL 守护进程 `qcrild`（`libril-qc-hal-qmi.so`）：

1. `NasModule::handleStartNetworkScan` 解析请求参数。当 `incrementalResults == true` 时，调用 `qcril_qmi_nas_perform_incremental_network_scan`。
2. 该函数向基带下发 QMI NAS 消息 `0x0085`（`QMI_NAS_PERFORM_INCREMENTAL_NETWORK_SCAN_REQ`）。
3. **SDM845 基带固件未支持增量搜网 QMI 消息 `0x0085`**，Modem 直接向 `qcrild` 返回请求不支持错误。
4. `qcrild` 将底层错误映射为 `RadioError::REQUEST_NOT_SUPPORTED`（错误码 6），并通过 `startNetworkScanResponse_1_5` 返回给 Telephony 框架。
5. Telephony 框架在收到 1.5 接口的 `REQUEST_NOT_SUPPORTED` 后，尝试向 HAL 降级请求 1.4 版本的 `startNetworkScan_1_4`。
6. 但 `qcrild` 对 1.4 请求依然执行相同的 QMI NAS `0x0085` 增量扫描流程，再次返回 `REQUEST_NOT_SUPPORTED`。
7. Telephony 框架终止扫描流程并回调 Settings，整个过程在 6ms 内结束，UI 界面触发 `R.string.network_query_error`（"Couldn't find networks. Try again."）。

### 2.3 可用能力与协议差异

SDM845 基带完整支持传统的同步搜网接口 `RIL_REQUEST_QUERY_AVAILABLE_NETWORKS`（对应 HIDL `IRadio.getAvailableNetworks`）：
- 该接口在底层使用 QMI NAS 消息 `0x0021`（`QMI_NAS_PERFORM_NETWORK_SCAN_REQ`），基带固件完全支持该消息并能正常完成全频段扫描，返回 `OperatorInfo` 列表。
- 然而 Android 上层设置界面已全面转向 `requestNetworkScan` 接口，不再向下调用 `getAvailableNetworks`。

---

## 3. 解决方案

在设备的 Radio HIDL 封装层（`hardware/lge/hidl/radio`）实现协议适配与模拟转换：向上层呈现完整的 `startNetworkScan` 能力，并在底层透明对接 `getAvailableNetworks` 同步搜网，实现结果的格式转换与主动推送。

```text
 Telephony Framework (NetworkScanRequestTracker)
       │                         ▲
       │ startNetworkScan_1_5    │ networkScanResult_1_5 (UNSOLICITED)
       ▼                         │
┌────────────────────────────────────────────────────────┐
│ hardware/lge/hidl/radio (Radio & RadioResponse Wrapper)│
│                                                        │
│ 1. 立即应答 startNetworkScanResponse(NONE)             │
│ 2. 桥接调用 getAvailableNetworks(serial)               │
│ 3. 拦截 getAvailableNetworksResponse                   │
│ 4. 将 OperatorInfo 映射为 CellInfo (PLMN/Alpha)        │
│ 5. 封装 NetworkScanResult(COMPLETE) 并上报             │
└────────────────────────────────────────────────────────┘
       │                         ▲
       │ getAvailableNetworks    │ getAvailableNetworksResponse
       ▼                         │
   Real Radio HAL (qcrild / libril-qc-hal-qmi)
       │                         ▲
       │ QMI NAS 0x0021          │ QMI NAS 0x0021 Resp
       ▼                         │
   SDM845 Modem Firmware
```

### 3.1 详细处理流程

1. **请求拦截与即时响应**
   - 上层调用 `startNetworkScan_1_5`（或 1.4、1.2、1.1）时，`Radio::startNetworkScanInternal` 拦截请求。
   - 在 `RadioResponse` 中记录本次搜网会话（标记 `mIsScanEmulated = true`，记录请求 `serial` 和请求版本 `halVersion`）。
   - 立即向上层 Telephony 框架回复 `startNetworkScanResponse_1_5`（错误码 `RadioError::NONE`），通知框架搜网会话已正常启动。

2. **下发兼容底层指令**
   - 通过 `mRealRadio->getAvailableNetworks(serial)` 向底层实际的 `qcrild` 下发受支持的传统搜网指令。

3. **结果拦截与格式重构**
   - 底层 `qcrild` 完成网络扫描后，通过 `RadioResponse::getAvailableNetworksResponse` 返回 `hidl_vec<OperatorInfo>`。
   - `RadioResponse` 检查 `serial` 匹配当前模拟搜网会话后，拦截该响应并进入 `handleEmulatedNetworkScanResult`。
   - 解析 `OperatorInfo` 中的运营商名称（`alphaLong` / `alphaShort`）、PLMN 号码（拆分为 MCC 与 MNC）及驻留状态（`CURRENT` 对应 `registered = true`）。
   - 将运营商信息构造封装为符合规范的 `CellInfo`（`CellInfoLte` 包含 `CellIdentityLte` 与占位信号强度）。
   - 构造 `NetworkScanResult`，将状态标记为 `ScanStatus::COMPLETE`，错误码标记为 `RadioError::NONE`。

4. **主动推送 Indication**
   - 调用 `mRadioIndication->mRealRadioIndication->networkScanResult_1_5`（或 1.4），以 `RadioIndicationType::UNSOLICITED` 形式将组装后的网络列表回传给 Telephony 框架。
   - 框架收到完整结果后通知 Settings，界面正常列出周边运营商名称与网络制式供用户手动选择。

5. **取消搜网流程**
   - 当用户在扫描过程中退出界面或手动取消时，上层调用 `stopNetworkScan`。
   - `Radio` 接收请求后调用 `RadioResponse::stopEmulatedNetworkScan`，重置内部状态机并向上层确认停止。

---

## 4. 涉及文件与修改内容

### 4.1 `hardware/lge/hidl/radio/RadioResponse.h`
- 引入 `mRadioIndication` 引用，用于向 Telephony 框架主动推送 `networkScanResult`。
- 声明 `beginEmulatedNetworkScan`、`stopEmulatedNetworkScan` 和 `handleEmulatedNetworkScanResult` 接口。
- 增加互斥锁 `mScanMutex` 与状态变量（`mIsScanEmulated`、`mEmulatedScanSerial`、`mEmulatedScanHalVersion`）。

### 4.2 `hardware/lge/hidl/radio/RadioResponse.cpp`
- 在 `getAvailableNetworksResponse` 中增加模拟搜网判断：若为模拟搜网会话且 `serial` 匹配，拦截结果并转入 `handleEmulatedNetworkScanResult` 处理。
- 实现 `handleEmulatedNetworkScanResult`：将 `hidl_vec<OperatorInfo>` 转换为 `CellInfo` 集合，并构造 `NetworkScanResult`（状态为 `COMPLETE`），调用 `networkScanResult_1_5` 或 `networkScanResult_1_4` 推送给系统框架。
- 实现 `beginEmulatedNetworkScan` 与 `stopEmulatedNetworkScan` 状态管理。

### 4.3 `hardware/lge/hidl/radio/Radio.h`
- 声明私有辅助方法 `Return<void> startNetworkScanInternal(int32_t serial, int halVersion)`。

### 4.4 `hardware/lge/hidl/radio/Radio.cpp`
- 在 `setResponseFunctions` 中将 `mRadioIndication` 实例传递关联至 `mRadioResponse->mRadioIndication`。
- 实现 `startNetworkScanInternal`：向上层立即应答 `RadioError::NONE`，登记模拟事务，并向底层 `mRealRadio` 调用 `getAvailableNetworks(serial)`。
- 将 `startNetworkScan`、`startNetworkScan_1_2`、`startNetworkScan_1_4`、`startNetworkScan_1_5` 统一路由至 `startNetworkScanInternal`。
- 更新 `stopNetworkScan`，通知 `RadioResponse` 结束模拟状态，并同步转发底层。
