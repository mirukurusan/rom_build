# LG SDM845 (G7 / V35 / V40) crDroid VoLTE 源码集成架构

## 1. 概述与核心痛点

### 1.1 目标平台与环境
- **芯片平台**：高通骁龙 845 (SDM845, Snapdragon X20 LTE 基带)
- **目标设备**：
  - LG G7 ThinQ (`judyln`, `judyp`, `judypn`)
  - LG V35 ThinQ (`judyp`)
  - LG V40 ThinQ (`judypn`)
- **系统环境**：crDroid 源码树（基于 LineageOS / AOSP 体系）

### 1.2 核心痛点
LineageOS 与 crDroid 等开源 AOSP 系统仅携带通用开源 Telephony 框架，不具备 LG 专有的 IMS/MmTel 协议栈。原厂 G7 / V35 / V40 固件最高止步于 Android 10，其旧版 `Ims.apk` 与现代 AOSP（Android 13+）Telephony Framework 存在 AIDL 接口断代。在缺少 VoLTE 支持的情况下，蜂窝语音只能回落至 2G/3G 电路交换域（CSFB），无法适应全球主流运营商全面退网 2G/3G 的现状。

---

## 2. 固件源选型：LG Velvet 4G (LM-G910EMW)

本项目选用 **LG Velvet 4G (LM-G910 / G910EMW)** 的官方固件作为提取源（Donor）：

| 特性维度 | 原机官方固件 (G7 / V35 / V40) | LG Velvet 4G 固件 (LM-G910EMW) |
| :--- | :--- | :--- |
| **SoC 芯片组** | Qualcomm Snapdragon 845 (SDM845) | Qualcomm Snapdragon 845 (SDM845) |
| **基带芯片** | Snapdragon X20 LTE | Snapdragon X20 LTE |
| **官方系统基准** | Android 10 (LG UX 9.0) | **Android 12 (SKQ1 / G910EMW30L)** |
| **AOSP ImsService 兼容性** | 存在旧版接口断代，高版本系统直接崩溃 | **原生兼容现代 AOSP ImsService AIDL 架构** |
| **既有开源树状态** | `sdm845-common` 底层已使用其 Vendor Blobs | 硬件抽象层与 RIL 已经验证通过 |

### 选型优势：
1. **硬件与基带完全同构**：Velvet 4G 同样搭载高通骁龙 845，其基带通信机制（QMI / QIPCRTR）、RIL、VSS IMS 硬件服务与 G7/V35/V40 完全一致。
2. **Framework 接口天然对齐**：Velvet 4G 的 `Ims6.apk` 和框架库基于 Android 12 构建，与现代 crDroid 的 Telephony 抽象接口保持高度一致。
3. **驱动生态无缝衔接**：crDroid / LineageOS 的 `vendor/lge/sdm845-common` 已经导入 Velvet 4G 的 Vendor Blobs（包含 `ims_rtp_daemon`, `imsqmidaemon`, `vendor.lge.hardware.vss_ims@1.0-service` 等），证明了硬件底层通道的可用性。

---

## 3. 源码级原生集成架构模型

本方案直接在 crDroid 源码构建体系中实现原生集成，系统打包后开箱即用，具备完整的平台签名与原生 SELinux 策略，无需依赖 Root 权限或运行时挂载。

```
+-----------------------------------------------------------------------------------+
|                        Frameworks 源码修补 (frameworks/opt/telephony)              |
|  - ImsPhoneCallTracker.java: 原生修复挂断处于振铃中来电的状态机清理问题              |
+-----------------------------------------------------------------------------------+
|                         内核源码修补 (kernel/lge/sdm845)                          |
|  - tcp_ipv6.c: 修正 IPv6 TCP 接收查找函数 (__inet6_lookup_skb) 传参顺序             |
+-----------------------------------------------------------------------------------+
|                         设备树与系统策略 (device/lge/sdm845-common)                |
|  - RRO Overlays: 静态声明 config_ims_package 为 com.lge.ims                       |
|  - CarrierConfig Overlay: 默认配置 editable_enhanced_4g_lte_bool = true          |
|  - sepolicy: 原生编译 LG IMS 域规则与上下文映射 (file/service/property contexts)   |
|  - sdm845.mk: 将所有 IMS 守护进程与服务打包进最终系统镜像 (PRODUCT_PACKAGES)       |
+-----------------------------------------------------------------------------------+
|                     供应商预编译组件 (vendor/lge/sdm845-common)                    |
|  - Prebuilt APKs: Ims6, lgdataservice (统一采用 platform 证书签名)                 |
|  - Native 守护进程: imsipsecclient, imsipsecstarter, ipsecd (机器码热修补),      |
|                    starter, charon, ipsec, stroke                                 |
|  - 共享库: libcharon.so, libstrongswan.so, LGDataFeature.so 等                    |
|  - 初始化脚本: init.lge.ims.rc, init.lge.iwlan.rc                                 |
+-----------------------------------------------------------------------------------+
|                           硬件抽象与基带 (Hardware & RIL)                         |
|  - vendor/bin/hw/vendor.lge.hardware.vss_ims@1.0-service                          |
|  - vendor/bin/imsqmidaemon, imsdatadaemon, ims_rtp_daemon                         |
|  - Qualcomm SDM845 X20 LTE Modem                                                  |
+-----------------------------------------------------------------------------------+
```

---

## 4. 关键技术卡点与原生处理机制

### 4.1 签名与系统权限体系
系统特权应用（Privileged Apps）需要归属于 `platform` 域。在 `vendor/lge/sdm845-common/Android.bp` 中将预编译的 `Ims6.apk` 和 `lgdataservice.apk` 声明为：
```bp
certificate: "platform",
privileged: true,
system_ext_specific: true,
```
在 ROM 构建阶段，编译系统会自动使用当前 crDroid 源码树的 platform 密钥对其签名，天然获取 `seinfo=platform` 及系统特权权限。

### 4.2 编译期 SELinux 策略闭包
将 LG 专有的 SELinux 规则（包括 `ipsecd`, `imsipsecclient`, `imsipsecstarter`, `vendor_dataservice_app` 的类型转换与访问权限）整合至 `device/lge/sdm845-common/sepolicy/` 中。由构建系统的 `secilc` 直接静态编译生成系统安全策略，消除运行时动态注入策略的需求。

### 4.3 Telecom 来电拒接卡死修复（Java 源码修补）
LG IMS 在用户主动拒接来电时，通过 `onCallStartFailed()` 回调向 Framework 报告。AOSP 默认在该回调中只清理呼出（MO）连接，导致被拒接的来电（MT）连接滞留在 Telecom 状态机中引起界面卡死。
在源码集成模式下，直接修改 `frameworks/opt/telephony/src/java/com/android/internal/telephony/imsphone/ImsPhoneCallTracker.java`：在回调入口增加对振铃中 incoming 连接的检测与断开逻辑，实现原生级状态同步。

### 4.4 缺失 HAL 的机器码热修补
LG 原厂 `ipsecd` 进程在 IPsec 连通时调用 `vendor.lge.hardware.property@2.0`。开源 ROM 仅有该接口 Stub 而无实现服务，导致 `IProperty::getService()` 返回空指针引发崩溃。
在预构建阶段，使用 Python 脚本对从 Velvet 4G 提取的 `bin/ipsecd`（ARM64 ELF）进行指令热修补：
- 属性 Setter 入口指令修改为 `ret`（`c0 03 5f d6`），忽略写入；
- 属性 Getter 序言指令修改为直接尾调用 `libcutils` 导出的 `property_get` 函数。
修补后的二进制直接作为 Prebuilt 放入 Vendor 仓库参与系统打包。

### 4.5 启动时序与 IMS 服务绑定
- **静态配置绑定**：通过 Framework RRO Overlay 将系统核心资源 `config_ims_package` 设为 `com.lge.ims`，系统启动时 Telephony Framework 会自动绑定 LG IMS 服务，无需外部脚本介入。
- **配置持久化**：通过 CarrierConfig Overlay 将 VoLTE 开关属性 `editable_enhanced_4g_lte_bool` 声明为 `true`，系统设置菜单中的“增强型 4G LTE”开关默认可见可用。

### 4.6 内核 IPv6 TCP 握手套接字匹配修正
在 IPsec SA/SP 协商完成后，`com.lge.ims` 发起基于 IPv6 ESP 的 TCP 握手。针对 Linux 内核 `tcp_v6_rcv` 中套接字查找函数 `__inet6_lookup_skb` 参数顺序错位问题，修正 [kernel/lge/sdm845/net/ipv6/tcp_ipv6.c](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/net/ipv6/tcp_ipv6.c#L1458-L1464) 中的实参顺序，确保入站 `[SYN,ACK]` 报文能正确匹配本地套接字，消除 TCP 握手阶段的异常 RST，保障 IPsec 隧道上 SIP 鉴权注册成功完成。

### 4.7 通话 QoS 承载协同与前置条件（Preconditions）闭环
VoLTE 呼叫遵循 RFC 3312 / 3GPP QoS 前置条件协商。在建立通话时，底层 modem 创建 QCI 1 语音专用承载并通过 QMI QOS 指示上报，由 HIDL `vendor.lge.hardware.lgdata@1.1-service`（`lgdatavendorlib.so`、`lge_qcci_data.so`）接收，经 `ILgDataCallback::dataQosChangedInd` 转发至 `lgdataservice` (`product.lge.data.server`)，再由其广播 `com.lge.internal.telephony.qos-changed` 通知 IMS 协议栈的 `QoSInfoAgent`，驱动 `QoSPreconditionManager` 更新本地 QoS 状态。
通过以下调整保障 QoS 链路闭环：
- 在 `lgdataservice.apk` 的 `classes2.dex` 中恒定开启 `LGP_DATA_DATACONNECTION_QOS_NOTIFY` 运行时特性；
- 引入安全属性读写包裹，规避 `MapconPolicyController` 初始化时因 `SystemProperties.set` 触发异常导致进程崩溃；
- 在 `hardware/lge/sepolicy/vendor/hal_lgdata_default.te` 中为 `hal_lgdata_default` 授予 QMI IPC Router 套接字权限（`qipcrtr_socket` 与 `socket` 的 `create_socket_perms_no_ioctl`、`socket ioctl` 及 `allowxperm ... ioctl msm_sock_ipc_ioctls`），保证 `vendor.lge.hardware.lgdata@1.1-service` 的 QMI QOS 客户端可完成 `IPC_ROUTER_IOCTL_LOOKUP_SERVER` / `IPC_ROUTER_IOCTL_BIND_CONTROL_PORT` 并接收 modem 的 QOS 指示；
- 在 SELinux 策略中为 `vendor_dataservice_app` 补充 `app_domain` 属性以及对 `hal_lgdata_hwservice` 的访问与 Binder 通信权限，保障承载事件顺利上报，避免 QoS 预留定时器超时引发通话挂断或 MT 来电不进入振铃流程。

