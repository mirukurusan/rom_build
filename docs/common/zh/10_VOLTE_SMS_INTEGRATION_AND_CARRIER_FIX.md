# LG SDM845 (judyln) VoLTE 短信（SMS）收发架构与多运营商兼容分析与解决方案

- 状态：已实现
- 涉及模块：
  - `vendor/lge/sdm845-common`
  - `device/lge/sdm845-common`
  - `frameworks/opt/telephony`
- 涉及核心文件：
  - `vendor/lge/sdm845-common/proprietary/vendor/bin/hw/vendor.lge.hardware.soi@1.0-service`
  - `device/lge/sdm845-common/manifest.xml`
  - `device/lge/sdm845-common/sdm845.mk`
  - `frameworks/opt/telephony/src/java/com/android/internal/telephony/RadioMessagingProxy.java`
  - `frameworks/opt/telephony/src/java/com/android/internal/telephony/RIL.java`
  - `frameworks/opt/telephony/src/java/com/android/internal/telephony/SmsDispatchersController.java`

---

## 1. 现象描述

在基于骁龙 845（SDM845）平台的 LG 设备（如 LG G7 ThinQ `judyln`）运行 Android 16 类原生系统（如 crDroid）并集成 VoLTE 协议栈后，短信收发表现出以下特征：

1. **下行短信接收受阻（全运营商）**：
   - 在开启 VoLTE 状态下，外部设备向本机发送短消息，本机无任何通知及广播；将 SIM 卡拔出插入其他手机后积压短信立即收到。
   - 抓取系统日志显示 LG IMS 收到 SIP 消息，但转发底层失败：
     ```text
     I/LGIMS ( 3575): CoreService_PageMessageReceived :: SMS message has been received
     I/ImsWms ( 3575): Relaying a received SMS to WMS, SMS Format (3GPP), SMS Length (37)
     E/ImsWms ( 3575): ReportMtSMS :: SOI HAL is null return IMSWMS_FAILURE
     I/LGIMS ( 3575): Failed to deliver the received SMS to WMS, some error
     ```
2. **上行短信发送表现不一致（运营商分化）**：
   - **中国联通、中国移动**：向任意号码发送短信均可正常送达。
   - **中国电信**：在短信应用中发送短信长时间显示“发送中...”，约 25 秒后超时报错（错误码 10）。日志记录显示底层基带拒绝处理 GSM 格式 PDU：
     ```text
     D/RILJ    ( 3584): [1426]> SEND_SMS [PHONE0]
     D/QMI_FW  ( 1715): ServiceId 0x5 : Tx 40 bytes ... format 0x06
     D/QMI_FW  ( 1715): ServiceId 0x5 : Rx 23 bytes ... Error 0x0038
     D/RILJ    ( 3584): [1426]< SEND_SMS error 10 [PHONE0]
     ```

---

## 2. 核心架构与机制分析

### 2.1 现代设备（如小米 13 `fuxi`）与 LG G7 的 MMTel SMS 能力对比

在系统终端执行服务状态查询：
```bash
dumpsys activity service com.android.phone | grep MmTelCapab
```
对比结果如下：
- **小米 13 (`fuxi`) 官方 ROM**：
  ```text
  mMmTelCapabilities=MmTel Capabilities - [Voice: true Video: true UT: true SMS: true CALL_COMPOSER: false BUSINESS_COMPOSER_ONLY: false]
  ```
- **LG G7 (`judyln`) 官方原厂 ROM 及类原生 ROM**：
  ```text
  mMmTelCapabilities=MmTel Capabilities - [Voice: true Video: true UT: true SMS: false CALL_COMPOSER: false BUSINESS_COMPOSER_ONLY: false]
  ```

#### 机制差异解析：
1. **现代标准架构（`fuxi`）**：
   - 小米 13 等现代高通设备使用标准 QTI IMS（`org.codeaurora.ims`），完整实现了 AOSP 的标准接口 `android.telephony.ims.stub.ImsSmsImplBase`。
   - IMS 成功注册后，协议栈向上层 Android Telephony 上报 `MmTelCapabilities.CAPABILITY_TYPE_SMS`（IR.92 SMS over IP 能力），使得 `SMS: true`。
   - 当应用发送短信时，框架层的 `ImsSmsDispatcher.isAvailable()` 返回 `true`，短信直接打包为 SIP `MESSAGE` 数据报文，通过 IPsec 隧道与 IMS APN 发往运营商核心网。**整个过程完全在 IP 数据层完成，不调用蜂窝 RIL 层的任何短信接口**。
2. **LG G7 专有架构（`judyln`）**：
   - LG 官方的 `com.lge.ims` 属于早期自研闭源架构，**未实现 AOSP 标准的 `ImsSmsImplBase` 规范**，向上层声明的能力集中 `SMS` 始终为 `false`。
   - Android Telephony 框架在 `ImsSmsDispatcher` 中判定“当前设备的 IMS 栈不支持短消息业务”，因此**强制回退（Fallback）至蜂窝网络，调用底层 RIL 接口发送**。

---

### 2.2 下行接收机制：LG 专有 SOI HAL（SMS Over IP）

虽然 LG G7 的上行短信未走 IMS 标准接口，但运营商核心网在 VoLTE 注册状态下仍会将下行短信封装为 SIP `MESSAGE` 推送至手机。LG 通过专有的硬件抽象层服务闭环该链路：

```text
  [运营商 IMS 核心网]
         │ (SIP MESSAGE 报文)
         ▼
  [com.lge.ims 进程 / libimswms.lge.so]
         │ (HIDL IPC: vendor.lge.hardware.soi@1.0::ISoi)
         ▼
  [vendor.lge.hardware.soi@1.0-service]
         │ (调用 libqmi_wms_client_helper.so)
         ▼
  [高通 SDM845 Modem (QMI WMS 队列)]
         │ (生成空中接口来信事件)
         ▼
  [RIL Daemon (rild)]
         │ (RIL_UNSOL_RESPONSE_NEW_SMS / IRadioIndication.newSms)
         ▼
  [AOSP Telephony: GsmInboundSmsHandler]
         │
         ▼
  [系统收件箱 (SMS Provider)]
```

- 当系统中缺失 `vendor.lge.hardware.soi@1.0-service` 服务时，`libimswms.lge.so` 无法与基带 QMI 通信（`ReportMtSMS :: SOI HAL is null`），导致全运营商的下行短信在 IMS 层直接被丢弃。
- 部署该服务后，下行短信被注入基带并伪装为普通空中来信，触发标准 RIL 上报。

---

### 2.3 上行发送机制：运营商制式分化与基带策略

由于 LG G7 上行短信强制回退至蜂窝 RIL，由此引发了不同运营商在 Android 16 上的兼容性差异：

#### 1. 中国联通与中国移动（3GPP GSM 家族）
- 联通与移动采用标准的 3GPP 协议体系。
- 框架回退后，`SmsDispatchersController` 选择标准的 `GsmSMSDispatcher`，将内容编码为 3GPP GSM 格式 PDU（TS 23.040）。
- 系统调用通用的 `RIL.sendSms()`（`RIL_REQUEST_SEND_SMS`，QMI 格式 `0x06`）。
- Android 16 完整保留了 GSM 短信链路；SDM845 基带通过 LTE SGs 接口（或 LTE NAS 信令面）向运营商核心网发送，发信成功。

#### 2. 中国电信（3GPP2 CDMA 历史遗留）
- 中国电信历史上属于 3GPP2 CDMA 体系。虽然 LTE 网络是 4G 架构，但高通 SDM845（X20 基带）针对中国电信的固件策略严格要求短消息使用 3GPP2（CDMA C.S0015）编码（QMI 格式 `0x00`）。
- **Android 16 框架层的变更**：Google 在 Android 16 中对 CDMA 代码进行了大幅度裁剪，清空了 `RadioMessagingProxy` 中的 `sendCdmaSms` 与 `acknowledgeLastIncomingCdmaSms` 调用体，并将手机类型默认判定为 GSM。
- **故障链条**：系统将电信短信错误地交给 `GsmSMSDispatcher` 生成 GSM 格式 PDU 下发给基带；X20 基带检测到电信 SIM 卡却收到了 GSM PDU，抛出 `0x0038` 错误（Error 56: `WMS_MESSAGE_DELIVERY_FAILURE`），导致发送超时失败。

---

## 3. 解决方案与实施明细

针对上述两处架构断层，实施了以下系统级修复：

### 3.1 补全 Vendor 分区 SOI HAL 服务与权限规则

为打通下行短信链路，在 Vendor 分区与设备树中完整集成专有服务组件：

1. **部署服务与预编译共享库 ([vendor/lge/sdm845-common/Android.bp](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/Android.bp))**：
   - 二进制服务：`vendor.lge.hardware.soi@1.0-service`
   - 初始化脚本：`vendor.lge.hardware.soi@1.0-service.rc`
   - 依赖库：`vendor.lge.hardware.soi@1.0-impl.so`、`liblgesoi-impl.so`、`libqmi_wms_client_helper.so`、`vendor.lge.hardware.soi@1.0.so`
2. **设备清单与构建规则配置 ([device/lge/sdm845-common](https://github.com/mirukurusan/android_device_lge_sdm845-common/tree/lineage-23.2))**：
   - 在 `manifest.xml` 中声明 `vendor.lge.hardware.soi@1.0::ISoi` HIDL 接口。
   - 在 `sdm845.mk` 与 `proprietary-files.txt` 中加入打包与目标拷贝规则。
3. **SELinux 策略集成**：
   - 在 `sepolicy/vendor/` 中分配 `hal_soi` 策略域，并赋予 `radio` 进程访问 `hal_soi_hwservice` 的客户端通信权限。

---

### 3.2 恢复 AOSP Telephony 框架层的 CDMA 短信链路

在 [`frameworks/opt/telephony`](https://github.com/crdroidandroid/android_frameworks_opt_telephony/tree/16.0) 中恢复对 3GPP2 短信调度、发送与应答的支持：

1. **运营商订阅格式识别 ([SmsDispatchersController.java](https://github.com/crdroidandroid/android_frameworks_opt_telephony/blob/16.0/src/java/com/android/internal/telephony/SmsDispatchersController.java))**：
   - 增加 `isCdmaSubscription()` 方法，识别卡槽中包含 3GPP2 应用或归属于中国电信（MCC 460, MNC 03/05/11）的 SIM 卡：
     ```java
     private boolean isCdmaSubscription() {
         if (PhoneConstants.PHONE_TYPE_CDMA == mPhone.getPhoneType()) {
             return true;
         }
         UiccController uiccController = UiccController.getInstance();
         if (uiccController != null && uiccController.getUiccCardApplication(
                 mPhone.getPhoneId(), UiccController.APP_FAM_3GPP2) != null) {
             return true;
         }
         String operator = mPhone.getOperatorNumeric();
         if (operator != null && (operator.startsWith("46003") || operator.startsWith("46011")
                 || operator.startsWith("46005"))) {
             return true;
         }
         return false;
     }
     ```
   - 在 `isCdmaMo()` 判定中调用 `isCdmaSubscription()`，确保电信短信被分发至 `CdmaSMSDispatcher` 进行 3GPP2 格式编码。
2. **底层 RIL 请求构建与代理转发 ([RIL.java](https://github.com/crdroidandroid/android_frameworks_opt_telephony/blob/16.0/src/java/com/android/internal/telephony/RIL.java) / [RadioMessagingProxy.java](https://github.com/crdroidandroid/android_frameworks_opt_telephony/blob/16.0/src/java/com/android/internal/telephony/RadioMessagingProxy.java))**：
   - 恢复 `sendCdmaSms`、`sendCdmaSmsExpectMore` 及 `acknowledgeLastIncomingCdmaSms` 的实现，向 Radio HAL 派发 `RIL_REQUEST_CDMA_SEND_SMS` 请求与应答，闭环发送流程。

---

## 4. 三大运营商短消息处理矩阵汇总

| 业务方向 | 中国联通 / 中国移动 | 中国电信（未修补） | 中国电信（修补后） |
| :--- | :--- | :--- | :--- |
| **MMTel 声明能力** | `SMS: false` | `SMS: false` | `SMS: false` |
| **下行接收路径** | SIP `MESSAGE` ➔ **SOI HAL** ➔ 基带 QMI ➔ RIL 上报 | SIP `MESSAGE` ➔ **SOI HAL** ➔ 基带 QMI ➔ RIL 上报 | SIP `MESSAGE` ➔ **SOI HAL** ➔ 基带 QMI ➔ RIL 上报 |
| **上行处理模式** | 蜂窝 Fallback ➔ `GsmSMSDispatcher` | 蜂窝 Fallback ➔ `GsmSMSDispatcher`（误判） | 蜂窝 Fallback ➔ `CdmaSMSDispatcher` |
| **下发 PDU 格式** | 3GPP GSM 格式 (`0x06`) | 3GPP GSM 格式 (`0x06`) | 3GPP2 CDMA 格式 (`0x00`) |
| **基带与网络交互** | LTE SGs / NAS 信令 | 基带拒绝 (Error 56) | LTE SGs / CDMA 信令 |
| **最终业务状态** | **正常收发** | **接收正常，发送失败** | **正常收发** |
