# LG SDM845 VoLTE 源码集成改动与问题排查手册

本手册记录在基于高通骁龙 845（SDM845）平台的 LG 设备（如 LG G7 ThinQ `LM-G710EMW` / `judyln`）上运行 Android 16（API 36）时，集成 LG 原生 VoLTE / IMS 协议栈所实施的具体配置、遇到的关键问题及其根因和最终解决方式。

---


## 1. 整体架构与改动分布

VoLTE 协议栈包含应用层（[`com.lge.ims`](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6)）、Telephony Framework 交互层、底层硬件抽象层（HAL）以及支撑 Native 库。相关改动分布在以下仓库中：

| 仓库/路径 | 核心修改点 | 说明 |
| :--- | :--- | :--- |
| [`device/lge/sdm845-common`](https://github.com/mirukurusan/android_device_lge_sdm845-common/tree/lineage-23.2) | `sdm845.mk`, `BoardConfigCommon.mk`, `vendor.prop`, Overlay 配置, 垫片库 `shims/` | 声明系统 IMS 包名、网络配置属性、SELinux 路径、预编译包与库拷贝规则，提供 native 兼容垫片库 `libshim_lge_ims` |
| [`vendor/lge/sdm845-common`](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2) | `Android.bp`, `sdm845-common-vendor.mk`, `proprietary/system_ext` | 引入 `Ims6.apk`、`lgdataservice`、IPsec 工具、相关 HAL 客户端库及注入垫片依赖的专有动态库 |
| [`system/core/libutils`](https://github.com/crdroidandroid/android_system_core/tree/16.0/libutils) | `binder/String8.cpp`, `binder/include/utils/String8.h`, `Android.bp` | 导出缺失的 [`android::String8::getPathLeaf()`](https://github.com/crdroidandroid/android_system_core/blob/16.0/libutils/binder/String8.cpp#L438-L448) 符号并允许 ABI 扩展（可选系统级修补方案） |
| [`frameworks/native/libs/ui`](https://github.com/crdroidandroid/android_frameworks_native/tree/16.0/libs/ui) | `GraphicBufferMapper.cpp`, `include/ui/GraphicBufferMapper.h` | 导出兼容旧版闭源库的 [`GraphicBufferMapper::lock`](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/ui/GraphicBufferMapper.cpp#L192-L203) 及 [`unlock`](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/ui/GraphicBufferMapper.cpp#L182-L184) 符号（可选系统级修补方案） |
| [`frameworks/opt/telephony`](https://github.com/crdroidandroid/android_frameworks_opt_telephony/tree/16.0) | `RIL.java`, `RadioMessagingProxy.java`, `SmsDispatchersController.java` | 提供 3GPP2/CDMA 短信发送及格式调度链路 |
| [`kernel/lge/sdm845`](https://github.com/mirukurusan/android_kernel_lge_sdm845/tree/lineage-23.2) | `net/ipv6/tcp_ipv6.c` | 修正 IPv6 TCP 接收路径中套接字查找函数（`__inet6_lookup_skb`）的参数顺序 |

---


## 2. 实施改动明细

### 2.1 设备树与系统属性配置

1. **框架配置 Overlay (`device/lge/sdm845-common/overlay/`)**
   - **[frameworks/base/core/res/res/values/config.xml](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/overlay/frameworks/base/core/res/res/values/config.xml)**:
     - 设置 `config_ims_package` 为 `com.lge.ims`。
     - 启用 `config_device_volte_available`、`config_carrier_volte_available`、`config_carrier_volte_tty_supported` 等特性。
   - **[packages/services/Telephony/res/values/config.xml](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/overlay/packages/services/Telephony/res/values/config.xml)**:
     - 将 `config_ims_mmtel_package` 指定为 `com.lge.ims`，使系统 `ImsResolver` 绑定 LG IMS 服务作为 MMTel 提供方。
   - **[packages/apps/CarrierConfig/res/xml/vendor.xml](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/overlay/packages/apps/CarrierConfig/res/xml/vendor.xml)**:
     - 配置 `carrier_volte_available_bool` 为 `true`，`editable_enhanced_4g_lte_bool` 为 `true`，`enhanced_4g_lte_on_by_default_bool` 为 `true`。

2. **系统属性配置 ([device/lge/sdm845-common/vendor.prop](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/vendor.prop))**
   - 启用 IMS 电话覆盖标志与默认承载配置：
     ```properties
     persist.dbg.volte_avail_ovr=1
     persist.dbg.vt_avail_ovr=1
     persist.dbg.wfc_avail_ovr=1
     persist.vendor.radio.calls.on.ims=1
     ```

3. **构建与打包规则 ([device/lge/sdm845-common/sdm845.mk](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/sdm845.mk))**
   - 在 `PRODUCT_PACKAGES` 中加入 `Ims6`、`lgdataservice`、`lgdataservice-manager`、`com.lge.ims.httpTxn`、`com.lge.wfcsupport`、`lgsvcitems`、`LGDataFeature`、`libhidltransport` 等核心组件与库。
   - 拷贝服务自启动脚本：
     - `init.lge.ims.rc` -> `system_ext/etc/init/init.lge.ims.rc`
     - `init.lge.iwlan.rc` -> `system_ext/etc/init/init.lge.iwlan.rc`
   - 通过 `PRODUCT_COPY_FILES` 拷贝跨分区 HAL 与传输层动态库至 `system_ext/lib/` 和 `system_ext/lib64/`。

---


### 2.2 核心运行时库兼容（`libshim_lge_ims` 垫片库与框架兼容）

#### 方案一：设备树隔离垫片库适配（推荐方案）

为了避免直接侵入修改通用 AOSP 系统仓库（`system/core` 与 `frameworks/native`），在设备树中实现专用的符号兼容垫片库：

1. **编写垫片库实现 ([device/lge/sdm845-common/shims/libshim_lge_ims.cpp](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/shims/libshim_lge_ims.cpp))**
   - 导出 `_ZNK7android7String811getPathLeafEv`（满足 `libims.lge.so` 运行依赖）。
   - 导出 `_ZN7android19GraphicBufferMapper4lockEPK13native_handlejRKNS_4RectEPPvPiS9_` 及 `_ZN7android19GraphicBufferMapper6unlockEPK13native_handle`（满足 `libimsmmpf.lge.so` 运行依赖）：
     ```cpp
     #include <stddef.h>
     #include <stdint.h>
     #include <string.h>

     #include <ui/GraphicBufferMapper.h>
     #include <ui/Rect.h>
     #include <utils/Errors.h>
     #include <utils/String8.h>

     namespace fake_utils {
     class String8Shim {
     public:
         const char* mString;
         android::String8 getPathLeaf() const asm("_ZNK7android7String811getPathLeafEv");
     };

     android::String8 String8Shim::getPathLeaf() const {
         const char* cp = strrchr(mString, '/');
         return cp ? android::String8(cp + 1) : android::String8(mString);
     }
     }  // namespace fake_utils

     namespace fake_ui {
     class GraphicBufferMapperShim {
     public:
         android::status_t lock(buffer_handle_t handle, uint32_t usage, const android::Rect& bounds,
                                void** vaddr, int32_t* outBytesPerPixel, int32_t* outBytesPerStride)
                 asm("_ZN7android19GraphicBufferMapper4lockEPK13native_handlejRKNS_4RectEPPvPiS9_");

         android::status_t unlock(buffer_handle_t handle)
                 asm("_ZN7android19GraphicBufferMapper6unlockEPK13native_handle");
     };

     android::status_t GraphicBufferMapperShim::lock(buffer_handle_t handle, uint32_t usage,
                                                    const android::Rect& bounds, void** vaddr,
                                                    int32_t* outBytesPerPixel,
                                                    int32_t* outBytesPerStride) {
         auto* self = reinterpret_cast<android::GraphicBufferMapper*>(this);
         auto result = self->lock(handle, static_cast<int64_t>(usage), bounds);
         if (!result.has_value()) return result.asStatus();
         auto val = result.value();
         *vaddr = val.address;
         if (outBytesPerPixel) *outBytesPerPixel = val.bytesPerPixel;
         if (outBytesPerStride) *outBytesPerStride = val.bytesPerStride;
         return android::OK;
     }

     android::status_t GraphicBufferMapperShim::unlock(buffer_handle_t handle) {
         auto* self = reinterpret_cast<android::GraphicBufferMapper*>(this);
         return self->unlock(handle);
     }
     }  // namespace fake_ui
     ```
2. **构建与打包规则配置 ([device/lge/sdm845-common/shims/Android.bp](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/shims/Android.bp))**
   - 声明 `libshim_lge_ims` 并设置 `system_ext_specific: true`，在 `sdm845.mk` 的 `PRODUCT_PACKAGES` 中引入。
3. **注入动态依赖**
   - 通过 `patchelf --add-needed libshim_lge_ims.so` 将垫片库分别写入 `libims.lge.so` 与 `libimsmmpf.lge.so` 的 `DT_NEEDED` 列表中，确保同分区无缝加载。

#### 方案二：系统通用源码直接补丁（可选方案）

- **声明与实现 [`android::String8::getPathLeaf() const`](https://github.com/crdroidandroid/android_system_core/blob/16.0/libutils/binder/String8.cpp#L438-L448)**
  - 在 **[system/core/libutils/binder/include/utils/String8.h](https://github.com/crdroidandroid/android_system_core/blob/16.0/libutils/binder/include/utils/String8.h#L144-L148)** 私有兼容接口区声明。
  - 在 **[system/core/libutils/binder/String8.cpp](https://github.com/crdroidandroid/android_system_core/blob/16.0/libutils/binder/String8.cpp#L438-L448)** 中实现路径末段提取逻辑。
- **配置 ABI 兼容检查 ([system/core/libutils/Android.bp](https://github.com/crdroidandroid/android_system_core/blob/16.0/libutils/Android.bp#L190-L210))**
  - 为 `product` 与 `vendor` 目标的 `header_abi_checker.diff_flags` 增加 `"-allow-extensions"`。
- **导出兼容 `GraphicBufferMapper` 符号 ([frameworks/native/libs/ui](https://github.com/crdroidandroid/android_frameworks_native/tree/16.0/libs/ui))**
  - 在 `include/ui/GraphicBufferMapper.h` 与 `GraphicBufferMapper.cpp` 中定义 6 参数 `lock` 与单参数 `unlock` 重载实现。


---


### 2.3 应用适配与 AIDL 实现（`Ims6.apk`）

- **绑定接口适配 ([LGImsService.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**
  - 在 `LGImsService` 的 `onBind(Intent)` 方法中返回基类内部的 `mImsServiceController`（即 AOSP 标准 `ImsService$1` AIDL 实例），保证框架层与服务间通信契约一致。
- **AIDL 扩展方法桩实现 ([LGImsServiceBinder.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**
  - 在 AIDL 绑定存根中为 Android 16 新增的 `createEmergencyOnlyMmTelFeature(int)` 等方法提供兼容实现桩。
- **VoPS 状态自决与解耦 ([DCSettings.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**
  - `DCSettings.isImsOverPsChecked()` 恒定返回 `false`，使 IMS 栈解耦对 AOSP 中缺失的 `LGImsPhoneService` 专有系统服务的依赖，自主就绪 VoPS 条件并激活底层 Native AoS 引擎。
- **单卡机型基站监听兼容 ([CellInfoAgent.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**
  - 单卡设备与多卡设备统一调用内部代理路由方法 `setCellInfoListRate`，规避框架层已移除的 `TelephonyManager.setCellInfoListRate(int)` 方法调用异常。
- **全网通用运营商策略与白名单解禁 ([SIMOperatorDetector.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**
  - 移除对未知运营商的黑名单判定，使 `isProhibited` 恒定返回 `false`；未在数据库显式预置的未知运营商在 `setUnknownPolicy` 中自动回退绑定通用 3GPP 开放配置（`OPEN` / `NA`），通过重构后的标准 3GPP 模板动态生成域名与建立 PCO 通道，并在 `SmartConfiguration.xml` 中为已知国际运营商提供精准映射。
- **签名与特权级**
  - 使用平台证书对 `Ims6.apk` 进行重新签名，并放置于 `/system/system_ext/priv-app/Ims6/` 获得特权应用权限。

---


## 3. 问题排查与解决方案汇总

### 问题 1：缺少 LG 专有框架类导致 `NoClassDefFoundError`

- **现象**：
  ```text
  java.lang.NoClassDefFoundError: Failed resolution of: Lcom/lge/config/Features2;
  java.lang.NoClassDefFoundError: Failed resolution of: Lcom/android/ims/LGImsFeature;
  java.lang.NoClassDefFoundError: Failed resolution of: Lcom/lge/sysprop/ExportedVendorProperties;
  java.lang.NoClassDefFoundError: Failed resolution of: Lcom/android/ims/ImsFeatureProvider;
  ```
- **根因分析**：
  LG 官方原厂 ROM 中，系统 Framework 包含了定制类（如 `com.lge.config.Features2`、`ExportedVendorProperties` 以及注入在 `ims-common` 中的 `LGImsFeature` 等）。在原生 AOSP / crDroid 环境下无此类定义，`com.lge.ims` 进程启动加载 ContentProvider 或 Application 时抛出类加载异常。
- **解决方式**：
  引入适配桩库，提供与原生 `android.os.SystemProperties` 对接的 API 实现，确保类加载器能完整解析所需符号。

---


### 问题 2：`IImsServiceController` 抽象方法未实现导致 `AbstractMethodError`

- **现象**：
  ```text
  java.lang.AbstractMethodError: abstract method "android.telephony.ims.aidl.IImsMmTelFeature android.telephony.ims.aidl.IImsServiceController.createEmergencyOnlyMmTelFeature(int)" on receiver java.lang.Class<com.lge.ims.server.ims.LGImsServiceBinder>
  	at android.telephony.ims.aidl.IImsServiceController$Stub.onTransact(IImsServiceController.java:227)
  	at android.os.Binder.execTransactInternal(Binder.java:1473)
  ```
- **根因分析**：
  Android 16 扩展了 Telephony IMS AIDL 接口，新增了 `createEmergencyOnlyMmTelFeature(int)` 等方法。旧版本 LG 专有 Binder 存根未定义该接口，且 `LGImsService.onBind()` 直接返回了旧版 Binder 实例，导致系统服务通过 Binder 调用时触发未实现抽象方法异常。
- **解决方式**：
  1. 修改 `LGImsService.onBind()`，使其返回 AOSP 标准实现 `mImsServiceController`。
  2. 在 `LGImsServiceBinder` 中补齐 `createEmergencyOnlyMmTelFeature` 等新增方法的空实现桩，满足运行时 AIDL 协议一致性。

---


### 问题 3：SELinux 规则冲突导致开机卡在动画界面

- **现象**：
  系统刷机开机后停留在 Boot Animation，无法进入系统。
- **根因分析**：
  在 `device/lge/sdm845-common/sepolicy/system_ext/private/seapp_contexts` 中配置了不一致或冲突的 `user=radio name=com.lge.ims` 域规则，导致 `init` 与 `installd` 在解析并应用 SELinux context 时发生策略冲突死锁。
- **解决方式**：
  清理 `seapp_contexts` 中的冲突规则，由系统内置标准特权 radio 策略统一对 `com.lge.ims` 进行域绑定。

---


### 问题 4：跨分区命名空间隔离导致底层 HAL 库加载失败

- **现象**：
  ```text
  java.lang.UnsatisfiedLinkError: dlopen failed: library "vendor.lge.hardware.vss_ims@1.0.so" not found
  java.lang.UnsatisfiedLinkError: dlopen failed: library "vendor.lge.hardware.soi@1.0.so" not found
  ```
- **根因分析**：
  `com.lge.ims` 与 `libims.lge.so` 运行于 `system_ext` 分区。Android 动态链接器（Linker Namespace）对系统与 Vendor 分区施加了隔离保护，`system_ext` 命名空间默认无法跨越隔离层动态 dlopen 加载 `/vendor/lib*` 下的专有库。
- **解决方式**：
  将 `vendor.lge.hardware.vss_ims@1.0.so` 和 `vendor.lge.hardware.soi@1.0.so` 的 32 位与 64 位版本复制至 `$(TARGET_COPY_OUT_SYSTEM_EXT)/lib` 和 `$(TARGET_COPY_OUT_SYSTEM_EXT)/lib64`，并在 `sdm845.mk` 的 `PRODUCT_COPY_FILES` 中声明拷贝，使其同分区直接可达。

---


### 问题 5：缺少 `libhidltransport.so` 运行时库

- **现象**：
  ```text
  java.lang.UnsatisfiedLinkError: dlopen failed: library "libhidltransport.so" not found
  ```
- **根因分析**：
  新版 AOSP 已逐步弃用 Passthrough HIDL，默认系统镜像不再自动包含独立 `libhidltransport.so`，导致旧版依赖该库进行 IPC 传输的底层 SO 无法完成链接。
- **解决方式**：
  在 `device/lge/sdm845-common/sdm845.mk` 中将 `libhidltransport` 加入 `PRODUCT_PACKAGES`，并通过 `PRODUCT_COPY_FILES` 明确将其 32 位与 64 位库部署至 `system_ext` 对应目录。

---


### 问题 6：`libutils` 缺失符号 `_ZNK7android7String811getPathLeafEv`

- **现象**：
  ```text
  nativeloader: Load /system/system_ext/lib64/libims.lge.so using ns default for caller /system/system_ext/priv-app/Ims6/Ims6.apk in same partition (is_bridged=0): dlopen failed: cannot locate symbol "_ZNK7android7String811getPathLeafEv" referenced by "/system/system_ext/lib64/libims.lge.so"...
  java.lang.UnsatisfiedLinkError: dlopen failed: cannot locate symbol "_ZNK7android7String811getPathLeafEv" referenced by "/system/system_ext/lib64/libims.lge.so"...
  ```
- **根因分析**：
  LG 专有 Native 库 `libims.lge.so` 编译依赖了 [`android::String8::getPathLeaf() const`](https://github.com/crdroidandroid/android_system_core/blob/16.0/libutils/binder/include/utils/String8.h#L145)。AOSP 在清理 `String8` 的路径操作方法时移除了该函数，导致运行时动态重定位符号缺失。
- **解决方式**：
  1. **方案一：专属垫片库隔离适配（推荐）**：
     - 在 [`device/lge/sdm845-common/shims/libshim_lge_ims.cpp`](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/shims/libshim_lge_ims.cpp) 中通过 `String8Shim` 声明并导出 `_ZNK7android7String811getPathLeafEv` 符号，内部基于字符串末段解析实现。
     - 使用 `patchelf --add-needed libshim_lge_ims.so` 为 `libims.lge.so` 注入动态依赖，保持系统通用仓库 `system/core` 纯净。
  2. **方案二：系统源码直接补丁（可选）**：
     - 在 [`system/core/libutils/binder/include/utils/String8.h`](https://github.com/crdroidandroid/android_system_core/blob/16.0/libutils/binder/include/utils/String8.h) 与 [`system/core/libutils/binder/String8.cpp`](https://github.com/crdroidandroid/android_system_core/blob/16.0/libutils/binder/String8.cpp) 中重新定义并导出 `getPathLeaf()` 成员函数。

---


### 问题 7：Soong `header_abi_checker` 校验失败中断编译

- **现象**：
  ```text
  FAILED: out/soong/.intermediates/system/core/libutils/libutils/android_vendor_arm64_armv8-2a_shared/libutils.so.opt0.abidiff
  error: libutils's ABI has EXTENDING CHANGES. Please check compatibility report at: ...
  compatibility_status: EXTENSION
  functions_added: android::String8::getPathLeaf
  ```
- **根因分析**：
  若采用系统源码直接补丁方式向 `system/core/libutils` 增加导出函数，`system/core/libutils/Android.bp` 为 `libutils` 的 `vendor` 与 `product` 目标配置的源码级 ABI 校验器会将新增符号识别为扩展（`EXTENSION`），触发构建中断。
- **解决方式**：
  1. **采用垫片库方案**：
     - 使用 `libshim_lge_ims` 提供缺失符号，不修改 `system/core`，`libutils` 的 ABI 无变动，天然规避此问题。
  2. **系统源码直接补丁方案**：
     - 在 [`system/core/libutils/Android.bp`](https://github.com/crdroidandroid/android_system_core/blob/16.0/libutils/Android.bp#L190-L208) 中向 `product` 与 `vendor` 的 `header_abi_checker.diff_flags` 添加 `"-allow-extensions"`，允许非破坏性新增导出符号顺利通过构建期 ABI 检查。

---


### 问题 8：`libui` 缺失 `GraphicBufferMapper::lock` 导致 `JNIIms` 加载失败

- **现象**：
  ```text
  E LGIMS_J : [JNIIms::<clinit>:201] Loading fail : libims.so
  W System.err: java.lang.UnsatisfiedLinkError: dlopen failed: cannot locate symbol "_ZN7android19GraphicBufferMapper4lockEPK13native_handlejRKNS_4RectEPPvPiS9_" referenced by "/system/system_ext/lib64/libimsmmpf.lge.so"...
  E AndroidRuntime: java.lang.UnsatisfiedLinkError: No implementation found for long com.lge.ims.common.jni.JNIIms.getInterface(int, int) (tried Java_com_lge_ims_common_jni_JNIIms_getInterface and Java_com_lge_ims_common_jni_JNIIms_getInterface__II) - is the library loaded, e.g. System.loadLibrary?
  	at com.lge.ims.common.jni.JNIIms.getInterface(Native Method)
  	at com.lge.ims.common.system.SystemInterface.init(SystemInterface.java:64)
  ```
- **根因分析**：
  `libims.lge.so` 依赖底层多媒体封包处理库 `libimsmmpf.lge.so`，而 `libimsmmpf.lge.so` 编译依赖系统图形库 [`libui.so`](https://github.com/crdroidandroid/android_frameworks_native/tree/16.0/libs/ui) 导出的 6 参数版本 `GraphicBufferMapper::lock(native_handle const*, unsigned int, Rect const&, void**, int*, int*)` 及单参数版本 `GraphicBufferMapper::unlock(native_handle const*)`。新版 AOSP 重构了该接口，导致旧版闭源动态库在动态链接加载时找不到对应符号。
- **解决方式**：
  1. **方案一：专属垫片库隔离适配（推荐）**：
     - 在 [`device/lge/sdm845-common/shims/libshim_lge_ims.cpp`](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/shims/libshim_lge_ims.cpp) 中实现 `GraphicBufferMapperShim`，导出对应 mangled 符号并转调标准 `libui.so` 的现代化接口。
     - 使用 `patchelf --add-needed libshim_lge_ims.so` 为 `libimsmmpf.lge.so` 注入动态依赖，保持系统通用仓库 `frameworks/native` 纯净。
  2. **方案二：系统源码直接补丁（可选）**：
     - 在 [`frameworks/native/libs/ui/include/ui/GraphicBufferMapper.h`](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/ui/include/ui/GraphicBufferMapper.h) 与 [`frameworks/native/libs/ui/GraphicBufferMapper.cpp`](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/ui/GraphicBufferMapper.cpp) 中补齐 6 参数 `lock` 与单参数 `unlock` 的向后兼容重载实现。


---


### 问题 9：缺失 `vendor.lge.hardware.touch.V1_0.ITouch` 导致 `NoClassDefFoundError`

- **现象**：
  ```text
  java.lang.NoClassDefFoundError: Failed resolution of: Lvendor/lge/hardware/touch/V1_0/ITouch;
  	at com.lge.ims.common.util.LGExtApi$TouchService.connect(LGExtApi.java:346)
  	at com.lge.ims.volte.service.CallInfoService.start(CallInfoService.java:187)
  	at com.lge.ims.volte.service.volteservices.VoLteService.startServices(VoLteService.java:225)
  	at com.lge.ims.volte.service.volteservices.VoLteService.start(VoLteService.java:88)
  	at com.lge.ims.volte.VoLteFactory.startService(VoLteFactory.java:98)
  	at com.lge.ims.app.IMSManager.startVoLTEService(IMSManager.java:1352)
  Caused by: java.lang.ClassNotFoundException: vendor.lge.hardware.touch.V1_0.ITouch
  ```
- **根因分析**：
  `Ims6.apk` 在启动 VoLTE 服务流程（`CallInfoService.start`）中，通过 `LGExtApi$TouchService.connect()` 尝试获取 LG 原厂专有触摸屏硬件服务 `vendor.lge.hardware.touch@1.0::ITouch` 以联动通话防误触状态。该 HIDL Java 接口类未打包于 `Ims6.apk` 内部，亦未在 `Ims6.apk` 的 AndroidManifest 中声明 `<uses-library>`，脱离原厂 bootclasspath 环境后引发类加载失败。
- **解决方式**：
  将 Velvet 4G 原厂导出的 `vendor.lge.hardware.touch-V1.0-java.jar` 与系统服务桩库 [`lgsvcitems.jar`](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/framework/lgsvcitems.jar) 完成 Dex 合并。由于 `Ims6.apk` 预先声明了对 `com.android.lge.lgsvcitems` 库的依赖，合并后类加载器可顺利解析 `ITouch` 接口定义；即使底层未运行 LG 原厂 Touch HAL 服务，`TouchService.connect()` 内部已存在的 `NoSuchElementException` 捕获机制亦能安全兜底，确保通话服务平稳启动。

---


### 问题 10：AOSP 缺少 LG 专有电话服务导致 VoPS 阻塞与 CSFB 回落 3G

- **现象**：
  拨打或接听电话时回落至 3G（CSFB 回落），无法建立 VoLTE 高清通话；`dumpsys activity service com.android.phone | grep MmTelCapab` 显示语音能力未激活：
  ```text
  mMmTelCapabilities=MmTel Capabilities - [Voice: false Video: false UT: true SMS: false CALL_COMPOSER: false BUSINESS_COMPOSER_ONLY: false]
  ```
  在系统日志中，`ApnImsGlobal` 打印的前置条件中 `vops=off` 与 `aos=not-ready`：
  ```text
  [ApnImsGlobal::printCondition:652] [0] volte=[ setting=on, rat=available, vops=off ] vowifi=[ setting=off, wifi=connected, rove=in, pref=supported ] other=[ roaming=off, apm=off, esm=not-received, aos=not-ready ]
  ```
- **根因分析**：
  1. `ApnImsGlobal` 的 VoLTE 可用性掩码为 `0xf07`，要求 VoPS（Bit 2，`0x4`）与底层 Native AoS（Bit 11，`0x800`）同时就绪。
  2. 运营商配置（如中国联通、中国移动等）中声明了 `<param name="common_ps_supported" type="TEXT" value="true"/>`。当 `DCSettings.isImsOverPsChecked()` 为 `true` 时，`DCNetWatcher` 依赖 LG 原厂定制 Telephony 服务 `LGImsPhoneService`（Binder 服务名 `com.lge.ims.phone`）通过 Binder 回调上报基带 VoPS 网络指示。
  3. AOSP / crDroid 缺少该 LG 专有电话服务，`ImsPhoneProxy` 无法建立服务连接，VoPS 状态始终判定为 `false`，进而触发 `ApnImsGlobal.removeCondition(4)` 将 VoPS 条件置为 `off`。
  4. VoPS 处于 `off` 导致 LG IMS 无法向底层 `libims.lge.so` 投递 VoPS 激活事件（Event `0x800`），底层 AoS 引擎无法进入启动流程，使 `aos` 条件维持 `not-ready`。两者未就绪导致 `isVoLTEAvailable()` 判定失败，未触发建立 IMS APN 承载连接及后续 SIP 注册。
- **解决方式**：
  1. 在 `Ims6.apk` 中将 `com.lge.ims.common.agents.dcm.DCSettings` 的 `isImsOverPsChecked()Z` 调整为恒定返回 `false`。
  2. 当 `isImsOverPsChecked()` 返回 `false` 时：
     - `VoLteService` 自动判定 VoPS 就绪并调用 `notifyVOPSState(true)` 向底层 Native 库投递 Event `0x800`。
     - 底层 `libims.lge.so` 的 AoS 引擎接收到就绪信号后正常运转并回调触发 Event `0x701`（`SERVICE_CHECKED_AVAILABLE`），赋予 `aos` 就绪条件位（`0x800`）。
     - `ApnImsGlobal` 默认激活 VoPS 条件位（`0x4`）且跳过向缺失服务的注册监听，保持 `vops=on`。
     - VoLTE 条件满足后触发 `ApnImsGlobal.connect()`，建立 IMS APN 承载连接并启动 SIP 注册。
  3. 将运营商配置（如 `configuration.CU.CN.xml`、`configuration.CMCC.CN.xml`）中的 `common_ps_supported` 参数值同步配置为 `false`，并重新对齐与签名 `Ims6.apk`。

---


### 问题 11：运营商识别失败与 Native AoS 死锁导致 `aos=not-ready` 及 VoLTE 承载未建立

- **现象**：
  在 `vops=on` 后，状态栏仍未显示 VoLTE 图标，且拨打电话依然 CSFB 回落 3G。日志显示：
  ```text
  [ApnImsGlobal::printCondition:652] [0] volte=[ setting=on, rat=available, vops=on ] vowifi=[ setting=off, wifi=disconnected, rove=in, pref=supported ] other=[ roaming=off, apm=off, esm=not-received, aos=not-ready ]
  ```
  `dumpsys activity service com.android.phone | grep MmTelCapab` 仍为 `Voice: false`。且日志中存在：
  ```text
  W libc    : Access denied finding property "persist.vendor.lge.sim.operator"
  W libc    : Access denied finding property "ro.vendor.lge.build.target_country"
  W LGIMS_SIMOperatorDetector: updateOperatorBasedOn :: operator for / is not existed...
  I LGIMS_SIMOperatorDetector: setUnknownPolicy(0///target/operator)
  ```
- **根因分析**：
  1. **运营商检测受阻**：`ImsProperties.isLaopSimOperatorUsed()` 因 LG G7 出厂版本判定为 `true`，触发对 `persist.vendor.lge.sim.operator` 的读取；同时 `TARGET_OPERATOR` 与 `TARGET_COUNTRY` 系统属性读取受限返回空值。这导致 `SIMOperatorDetector.operatorDecision` 无法匹配任何目标运营商，直接退化为 `setUnknownPolicy(0///target/operator)`，未进入读取 SIM 卡 MCC/MNC（如 `46001`）的分支，加载了缺少运营商专属 AoS 配置的全局兜底配置。
  2. **Native Boot 状态死锁**：`VoLteService.setImsBootCompleted()` 依赖 `SharedStateAgent.isNativeBootCompleted()`，底层未上报启动完成事件导致 `setImsBootCompleted()` 未执行，未向底层 Native 投递 VoPS 状态事件（Event `0x800`），亦未触发 `DCApn.setIMSBootComplete()` 调度连接。
  3. **AoS 前置掩码阻塞**：`ApnImsGlobal` 的 VoLTE 可用性掩码 `mMaskForVoLTE` 预设为 `0xf07`，要求 Bit 11（`0x800`，`aos=ready`），且连接前置检查 `isIMSServiceBlockChecked()` 同样检验 `isEnabled(0x800)`。因 `aos=not-ready`，`isVoLTEAvailable()` 判定为 `false`，阻止了 `ApnImsGlobal.connect()` 的调用。
- **解决方式**：
  1. **运营商自适应识别解耦 ([ImsProperties.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 将 `isLaopSimOperatorUsed()Z` 调整为恒定返回 `false`，跳过 LAOP 专有属性读取。
     - 将静态块中的 `TARGET_OPERATOR`、`TARGET_COUNTRY` 与 `TARGET_REGION` 默认配置为 `OPEN` 与 `EU`，使 `operatorDecision` 正确判定为 SIM 导向（`operator_based_on="sim"`），进入 `setSIMPolicy` 自动依据 SIM 卡 MCC/MNC 匹配运营商专属配置（如 `CU`/`CMCC`）。
  2. **解除 Native 启动依赖 ([SharedStateAgent.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 将 `SharedStateAgent.isNativeBootCompleted()Z` 调整为恒定返回 `true`，唤醒 `VoLteService.setImsBootCompleted()` 及 `DCApn.setIMSBootComplete()` 调度。
  3. **自主就绪 AoS 条件位 ([ApnImsGlobal.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 在 `initCondition()` 中将 `mMaskForVoLTE` 调整为 `0x707`。
     - 在初始化流程中注入 `addCondition(0x800)` 自主就绪 AoS 条件位。
     - 将 `isIMSServiceBlockChecked()Z` 调整为恒定返回 `true`，解除对 AoS 专有状态机的阻断。
  4. **兜底配置同步**：
     - 在 `assets/Configuration/configuration.xml` 中将 `common_ps_supported` 同步配置为 `false`。

---


### 问题 12：IMS PDN 建立后 P-CSCF 地址缺失导致 AoS 销毁与 SIP 注册失败

- **现象**：
  IMS PDN（`network 103` / `rmnet_data1`）已成功建立且分配到网络连接及 DNS 服务器（如 `2408:876c::8888`），但随后立即销毁注册并停用蜂窝服务，设置与状态栏无 VoLTE 标识，电话回落 3G。日志关键特征：
  ```text
  DCApn::getLocalAddress:377 [0] cache is required
  E libbinder.Parcel: Reading a NULL string not supported here.
  AoSPCSCF.cpp:1227 [*] GetFromPCO :: IPv(*)
  DCApn::getValidAddresses:989 [0] Addresses is null
  AoSPCSCF.cpp:1264 [*] no pcscf count
  AoSConnector.cpp:947 [*] p-cscf is not configured
  AoSServiceAvailableCellular.cpp:321 [*] services over cellular is not available
  AoSConnector.cpp:152 [*] Stop
  AoSRegistration.cpp:1837 [*] DestroyRegistration
  ApnImsGlobal::printCondition:652 [0] volte=[ setting=on, rat=available, vops=on ] ... aos=not-ready
  ```
- **根因分析**：
  1. **专有 Telephony 代理调用失效**：在双卡/多卡设备（如 LM-G710EMW）上，`DCApn.getPcscfAddress(int apnType)` 会分流至 `LGExtApi.Data.getPcscfAddress(slotId, apnType)`，后者通过 Binder 远程调用 LG 专有的 `LGImsPhoneService` (`com.lge.ims.phone`)。AOSP / crDroid 缺少该专有服务，导致 Binder 调用抛出异常并返回 `null`。
  2. **缺少标准 AOSP 获取机制与降级回退**：`DCApn` 未从已连接的 IMS 专用网络 `LinkProperties`（即 `linkProperties.getPcscfServers()`）中读取经由 PCO 协议协商下发的 P-CSCF 服务器列表；同时在 PCO 为空时缺少基于 3GPP 规范的 DNS 域名（`ims.mnc<MNC>.mcc<MCC>.3gppnetwork.org`）动态解析及降级机制。
  3. **P-CSCF 缺失触发连锁停机**：Native AoS 层的 `AoSPCSCF` 在 `GetFromPCO` 无法取得有效 P-CSCF 地址后，判定 `p-cscf is not configured`，触发 `AoSServiceAvailableCellular` 判定蜂窝 IMS 服务不可用，执行 `DestroyRegistration` 并向 Java 层派发事件 `0x7b`，移除条件掩码位 `0x800`（`aos=not-ready`）。
- **解决方式**：
  1. **构建标准化 P-CSCF 解析调度器 ([PcscfHelper.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 新增标准化 P-CSCF 检索与解析辅助类 `PcscfHelper`。
     - 优先自 `LinkProperties.getPcscfServers()` 提取经由底层网络协商获得的 P-CSCF 地址并格式化为 IP 字符串数组。
     - 若 `LinkProperties` 无 P-CSCF 地址，自动读取 SIM 卡运营商 MCC/MNC 生成符合 3GPP 规范的标准 FQDN（如 `ims.mnc001.mcc460.3gppnetwork.org`），并调用 IMS 专属网络的 `Network.getAllByName()` 经由运营商 DNS 服务器动态解析获得 IP 地址；DNS 解析不可达时返回 FQDN 域名供协议栈解析。
  2. **重构 `DCApn.getPcscfAddress()` 链路 ([DCApn.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 将专有 `LGExtApi` / `TelephonyManager` 调用置于异常防护块内。
     - 接入 `PcscfHelper.getPcscfAddress()` 桥接已分配的 IMS `Network` 实例，提供可靠的 P-CSCF 地址输出。
  3. **重新打包与对齐发布**：
     - 使用 smali 将修改重构组装至 `classes.dex`，经 `zipalign -p 4` 对齐后部署至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。

---


### 问题 13：AoS 服务可用性检查判定蜂窝不可用导致 IMS 注册被销毁与呼叫回落 3G

- **现象**：
  在 P-CSCF 地址成功获取、IMS PDN 激活后，Native 层 `AoSServiceCouncil` 调用 `AoSServiceAvailableCellular::CheckServiceAvailable()` 时输出 `services over cellular is not available`，立即触发 `AoSApplication CleanAll`、连接解绑并执行 `DestroyRegistration` 销毁注册。状态栏无 VoLTE 标识，`dumpsys` 中 `MmTelCapabilities` 的 `Voice` 为 `false`，拨打电话时回落至 3G（CSFB）。日志关键特征：
  ```text
  LGIMS_PcscfHelper: [0] getPcscfAddress: found in LinkProperties: [...]
  AoSPCSCF.cpp:169 IsConfigured :: (*)
  AoSPCSCF.cpp:460 GetFirstPCSCF :: (*, *)
  AoSApplication.cpp:3182 Connection_Activated
  AoSServiceAvailableCellular.cpp:321 [*] services over cellular is not available
  AoSServiceCouncil.cpp:411 [*] Notify :: cellular(*) , wifi(*)
  GlobalAoSApplication.cpp:363 [*] Condition_RequestCmd :: cmd(*), reason(*)
  AoSApplication.cpp:959 [*] CleanAll
  AoSConnection.cpp:211 [*] Deactivate :: state(*)
  AoSRegistration.cpp:1837 [*] DestroyRegistration
  ```
- **根因分析**：
  1. **Native 业务特性可用性阻断**：`AoSServiceAvailableCellular::CheckServiceAvailable()` 通过 `IMSLgeFeature_IsFeatureEnabled(13, slotId)`（特性 13 即 VoLTE）检验当前蜂窝特性状态。底层 `IMSLgeFeature::SetServiceFeatureAvailability` 将特性 13 与 `SystemConfig.mServiceFeatures` 的 Bit 0 进行按位校验；若未置位，则向不可用原因掩码设置 `0x10` (`VOLTE_FEATURE_OFF`)，导致 `IsUnavailableReasonEmpty()` 返回 `false`，判定蜂窝服务不可用并销毁注册。
  2. **Java 层运营商业务特性映射过滤**：`OperatorInfo.setSystemConfig()` 依赖 `OperatorInfo.getSupportServices(slotId)`。非 LG 官方出厂配置下，`isSlotAvailable()` 判定为不可用，导致 `getSupportServices()` 返回 0，未将特性加入 `serviceFeatures`；遍历 `FeatureTable.getServiceFeatures()` 时，`FeatureConfig.isEnabled(slotId, "VOLTE")` 从数据库 `lgims.db` 读取缺失的行并返回 `false`，进一步剔除 VoLTE 掩码位（Bit 0）。
  3. **MmTel 状态同步闭环阻断**：`ImsServiceManager.getServiceFeatures()` 依赖同样的特性判定逻辑，导致向 Android Telephony 同步的 `MmTelCapabilities` 缺少 `CAPABILITY_TYPE_VOICE`（显示为 `Voice: false`），系统无法将呼叫路由至 IMS。
- **解决方式**：
  1. **特性配置使能拦截 ([FeatureConfig.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 在 `FeatureConfig.isEnabled(ILjava/lang/String;)Z` 中，匹配到 `"VOLTE"` 特性请求时直接返回 `true`，解除对外部数据库配置的依赖。
  2. **运营商业务特性强制赋能 ([OperatorInfo.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 在 `OperatorInfo.getSupportServices(I)I` 中，确保有效插槽始终返回包含 `SERVICES_VOLTE`（`1`）的掩码。
     - 在 `OperatorInfo.isSupportVolte(I)Z` 中，对有效插槽统一返回 `true`。
     - 在 `OperatorInfo.setSystemConfig()` 构造 `SystemConfig` 实例时，确保 `serviceFeatures` 的 Bit 0（`0x1`）处于置位状态，驱动底层 Native `IMSLgeFeature` 判定 VoLTE 可用。
  3. **MmTel 服务特性同步保障 ([ImsServiceManager.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 在 `ImsServiceManager.getServiceFeatures(I)I` 返回时确保 Bit 0 置位，确保 `MmTelCapabilities` 正常包含语音能力。
  4. **日志诊断使能 ([ImsLog.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6), [Log.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 使能 `ImsLog.isLogEnabled()` 与 `Log.isDebuggable()`，解除隐私日志屏蔽，便于持续追踪状态机流转。
  5. **构建重封与同步发布**：
     - 将修改重构组装至 `classes.dex` 并对齐发布至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。

---

### 问题 14：Native 层 AoSServiceAvailableCellular 条件阻断导致 IMS 注册销毁

- **现象**：
  在 P-CSCF 地址成功获取、IMS PDN 激活后，Native 协议栈 `AoSServiceAvailableCellular::CheckServiceAvailable()` 输出 `services over cellular is not available`。随之向控制器广播可用性为 `false`，触发 `Condition_RequestCmd(cmd=1)`（`CMD_DEACTIVATE`），导致 `AoSApplication CleanAll` 销毁 IMS 注册，呼叫回落至 3G（CSFB）：
  ```text
  Connection_Activated
  AoSServiceAvailableCellular.cpp:321 [*] services over cellular is not available
  AoSServiceCouncil.cpp:411 [*] Notify :: cellular(0) , wifi(0)
  GlobalAoSApplication.cpp:363 [*] Condition_RequestCmd :: cmd(1), reason(0)
  AoSApplication.cpp:959 [*] CleanAll
  AoSRegistration.cpp:1837 [*] DestroyRegistration
  ```
- **根因分析**：
  1. **AoS 基础条件阻断累积**：`AoSServiceAvailableCellular::CheckServiceAvailable()` 在检查蜂窝特性前调用父类 `AoSServiceAvailable::CheckServiceAvailable()`，遍历 `AoSCondition` 阻断原因。当缺少 LG 专有订阅数据库驱动时，订阅状态阻断掩码（如 `SUBSCRIBERINCOMPLETED`，Reason 5）被写入 `mUnavailableReasons` 哈希映射表。
  2. **不可用原因非空阻断状态流转**：Native 逻辑调用 `IsUnavailableReasonEmpty()` 检验哈希表。非空时直接将返回标志置 0，并跳转至错误日志分支，使函数返回 `false`，驱动 `AoSServiceCouncil` 发出停机命令。
- **解决方式**：
  1. **Native 阻断列表重置与状态使能 ([libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 在 `AoSServiceAvailableCellular::CheckServiceAvailable()` 判定末尾（偏移量 `0xa7f260`）调用 `AoSServiceAvailable::InitUnavailableReasons()`，清理阻断原因映射表 `mUnavailableReasons`。
     - 强制设置返回寄存器 `w20` 为 `1`（`mov w20, #0x1`），确保条件判定始终返回蜂窝服务可用，阻止触发注册注销与网络断开。
  2. **发布与部署**：
     - 修改应用至 `vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so`。

---

### 问题 15：AoSRegistration SetAoR 因缺少 Public User ID（Puids）导致注册销毁

- **现象**：
  在蜂窝服务状态判定可用（`services over cellular is available`）、网络连接激活后，协议栈进入 `AoSRegistration::PrepareRegistration()` 阶段。但在执行 `SetAoR()` 时输出 `SetAoR :: No Puids`，直接触发 `DestroyRegistration` 销毁注册，流程中断并注销承载，呼叫回落至 3G（CSFB）：
  ```text
  Connection_Activated
  AoSRegistration.cpp:186 [*] Start :: state(*)
  AoSRegistration.cpp:1697 [*] PrepareRegistration
  AoSRegistration.cpp:2521 [*] SetAoR :: No Puids
  AoSRegistration.cpp:1837 [*] DestroyRegistration
  AoSApplication.cpp:959 [*] CleanAll
  ```
- **根因分析**：
  1. **USIM / 临时身份使能标志位缺失**：`AoSSubscriber::Init()` 与 `SubscriberConfig` 通过检查 `admin_features` 掩码判断是否支持 USIM（`IsUSIMSupported()`，Bit 2）。在 AOSP 环境中该配置缺失，导致 `mIsUSIM` 为 0。
  2. **缺少临时 IMPU 动态派生回退**：`AoSSubscriber::ConfigureAsNormal()` 在 `mIsUSIM` 为 0 时直接跳转至数据库配置解析逻辑。由于数据库中未固化运营商专属 Puid，配置列表 `mConfiguredIMPUs` 为空，且 `mIsReady` 未置位；当 `AoSRegistration::SetAoR()` 调用 `GetConfiguredIMPUs()` 时得到空列表，直接判定为 `No Puids` 并终止注册。
- **解决方式**：
  1. **支持 USIM 临时标识生成特性 ([libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 在 `SubscriberConfig::IsUSIMSupported()`（`0x71c1bc` 与 `0x71c1cc`）中强制返回 `1`。
     - 在 `AoSSubscriber::Init()`（`0xa84378`）中强制初始化 `mIsUSIM = 1`。
  2. **临时 IMPU 派生流程贯通 ([libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 在 `AoSSubscriber::ConfigureAsNormal()`（`0xa84e68`）将分支指令置为 `nop`，避免跳过临时身份派生；并在 `0xa84e90` 传入参数 0，调用 `GetTemporaryIMPU()` 依据 SIM 卡 IMSI/MCC/MNC 生成符合 3GPP 规范的临时 IMPU（`sip:<IMSI>@ims.mnc<MNC>.mcc<MCC>.3gppnetwork.org`）与相关域名参数，并将 `mIsReady` 置 1。
  3. **AoSRegistration 兜底生成保障 ([libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 在 `AoSRegistration::SetAoR()`（`0xac8c18`）的空列表分支中，接入 `ImsIdentity::CreateTemporaryPublicUserId(slotId)` 直接向 `mAoR` 写入生成的临时公有身份并返回成功，彻底避免因 Puids 为空销毁注册。
  4. **发布与部署**：
     - 修改应用至 `vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so`。

---

### 问题 16：RegParameter::UpdateProfile 查找预置订阅者信息失败导致注册中断

- **现象**：
  在临时公有身份（IMPU）成功设置后，`AoSRegistration::PrepareRegistration()` 调用 `AoSRegistration::CreateRegistration()` 进入 SIP 注册初始化。但在 `RegParameter::UpdateProfile()` 执行时输出 `Subscriber (sip:460097xxx) info. is not found` 与 `Updating a profile failed`，直接触发 `create reg is failed` 与 `DestroyRegistration` 销毁注册，呼叫回落至 3G（CSFB）：
  ```text
  AoSRegistration.cpp:1697 [*] PrepareRegistration
  RegParameter.cpp:1055 Subscriber (sip:460097xxx) info. is not found
  RegParameter.cpp:1055 E_CODE (0) AT (UpdateProfile, *)
  Registration.cpp:252 Updating a profile failed
  Registration.cpp:252 E_CODE (0) AT (Create, *)
  AoSRegistration.cpp:1753 [*] create reg is failed
  AoSRegistration.cpp:1837 [*] DestroyRegistration
  AoSApplication.cpp:959 [*] CleanAll
  ```
- **根因分析**：
  1. **AOSP / 第三方 SIM 卡缺少运营商固化配置**：`RegParameter::GetImsSubscriberInfo()` 在运行时尝试通过 `ConfigurationManager::GetSubscriberConfig()` 从本地配置数据库（`lgims.db`）按身份匹配预置的 `ImsSubscriberInfo`。在 AOSP / 动态派生场景下，数据库中未固化当前 SIM 卡的临时公有身份（`sip:<IMSI>@ims.mnc<MNC>.mcc<MCC>.3gppnetwork.org`），导致 `GetImsSubscriberInfo()` 返回空指针（NULL）。
  2. **UpdateProfile 空指针直接判定失败**：`RegParameter::UpdateProfile()` 校验 `ImsSubscriberInfo*`，若为空则直接记录 1055 号错误并返回 0（`false`），导致上层 `Registration::Create` 与 `AoSRegistration::CreateRegistration` 均返回失败，终止 SIP 协议栈启动。
  3. **Java 层 TelephonySubscriberAgent 返回 NULL 字符串**：`TelephonySubscriberAgent.getSubscriberId4Sys()` 在多卡适配或 subId 未绑定默认数据通道时获取失败返回 `null`，写入 Binder Parcel 导致底层 `libbinder` 抛出 `Reading a NULL string not supported here` 警告。
- **解决方式**：
  1. **Native 层 RegParameter 动态自适应解析派生 ([libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 在 `RegParameter::UpdateProfile()` 遇到空指针的分支（偏移量 `0x88dcc8`）中植入自适应合成逻辑：
       - 从传入的 `SIPAddress`（`aor`）提取 Home Domain（`aor.GetHost()`），调用 `AString::Sprintf` 格式化赋值至 `this->mServingCSCF`（`"sip:%s"`）。
       - 从 `aor` 提取 Username 与 Domain，调用 `AString::Sprintf` 格式化派生 IMPI 私有身份（`"%s@%s"`）并写入 `this->mCredential.mUsername`。
       - 强制使能认证宽容标志 `this->mIsAuthRealmLenient = 1`。
       - 设置状态并跳转至函数退出校验分支（`0x88de2c`），确保函数始终成功返回 `1`。
  2. **Java 层 TelephonySubscriberAgent 增强容灾 ([TelephonySubscriberAgent.smali](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/tree/lineage-23.2/proprietary/system_ext/priv-app/Ims6))**：
     - 在 `TelephonySubscriberAgent.getSubscriberId()` 中引入多级回退：优先从当前 SIM 配置获取，空时回退至系统默认 `TelephonyManager`，再回退至 `getDefaultDataSubscriptionId()`。
     - 在 `getSubscriberId4Sys()` 中确保若仍未获取到值则安全返回空字符串 `""`，规避底层 Binder NULL 读取异常。
  3. **发布与部署**：
     - 重新生成 `classes.dex`，对齐签署发布至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。
     - 二进制修补同步至 `vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so`。

---

### 问题 17：SIP 协议栈通信日志脱敏掩码导致报文截断与运营商拒绝诊断受限

- **现象**：
  在临时公有身份（IMPU）派生与配置文件补全后，`com.lge.ims` 成功建立 TCP 连接并向中国联通 P-CSCF 发送 `REGISTER` 报文（1739 字节）。P-CSCF 随即返回 `403 Forbidden`（446 字节），导致注册流程中止。
  然而在 logcat 日志中，无论是发出的 `REGISTER` 请求还是接收到的 `403` 响应，其报文体均被强行截断为 11 字节，路由 IP 也被掩码为 `*.*.*.*`：
  ```text
  10-24 14:15:35.340 3762 4353 I LGIMS : [RegConnection.cpp:189] SendMsg :: len(11) to (*.*.*.*:5060)
  10-24 14:15:35.340 3762 4353 I LGIMS : REGISTER si
  10-24 14:15:35.378 3762 4353 I LGIMS : [RegConnection.cpp:322] ReceivedMsg :: len(11) from (*.*.*.*:5060)
  10-24 14:15:35.378 3762 4353 I LGIMS : SIP/2.0 403
  ```
  截断导致无法直接观测发出的 SIP 头字段（`From`, `To`, `Contact`, `Authorization`）以及运营商返回的诊断信息（如 `Warning`, `Reason` 等字段），阻碍了 403 根因的定位。
- **根因分析**：
  1. **SIP 报文打印掩码判定限制**：`RegConnection.cpp` 在输出日志前调用 `IsSIPMsgHiddenInLog` 判定是否启用日志脱敏。当返回值为 1 时，将传给日志输出服务的报文字符串长度硬编码限制为 11 字节，并抹除目标 IP 地址。
  2. **配置辅助类多级脱敏开关**：底层 `AoSAppSession`, `SIPCallLog`, `ImsConfigHelper` 等函数在默认镜像中均默认读取掩码配置开启日志隐匿保护。
- **解决方式**：
  1. **全链路解除 SIP 与路由日志掩码 ([libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 在以下脱敏判定函数入口处直接置零返回（`mov w0, #0; ret`，机器码 `00 00 80 52 c0 03 5f d6`），使日志打印逻辑始终进入明文全量输出分支：
       - `AoSAppSession::IsSIPMsgHiddenInLog`（`0x88fef8`）
       - `SIPCallLog::IsSIPMsgHiddenInLog` (`0x71bc20`)
       - `ImsConfigHelper::IsSIPMsgHiddenInLog` (`0x71bc54`)
       - `ImsConfigHelper::IsSIPLogMaskingEnabled` (`0x71bc04`)
       - `ImsConfigHelper::IsRouteHiddenInLog` (`0x71bc70`)
       - `ImsConfigHelper::IsSigRouteHiddenInLog` (`0x71bc8c`)
       - `ImsConfigHelper::IsRegRouteHiddenInLog` (`0x71bca8`)
  2. **发布与部署**：
     - 将修改应用至 `vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so`。

---

### 问题 18：Authorization Digest 头部私有身份（IMPI）格式字符串尾随分号导致运营商拒绝（403 Forbidden - 6034）

- **现象**：
  在协议栈全量日志解密生效后，logcat 完整捕获到发往中国联通 P-CSCF 的 SIP `REGISTER` 报文与收到的响应：
  ```text
  Authorization: Digest username="460097123456789@ims.mnc009.mcc460.3gppnetwork.org;",realm="ims.mnc009.mcc460.3gppnetwork.org",...
  ...
  SIP/2.0 403 Forbidden
  Warning: 399 46001.ims.mnc009.mcc460.3gppnetwork.org "HSS Return 6034: User identity not known or unregistered"
  ```
  运营商核心网 HSS 在校验鉴权头时返回错误码 6034（用户身份未知/未开通），导致注册失败回落。
- **根因分析**：
  在 `RegParameter::UpdateProfile` 动态派生 IMPI 私有身份时，调用 `AString::Sprintf` 引用了位于 `0x88dd00` 的格式化字符串模板 `"%s@%s;%s"`，导致合成的 IMPI 尾部带有额外分号：`username="...3gppnetwork.org;"`。中国联通 HSS 无法匹配带有尾随分号的私有身份，判定为未知用户并返回 6034 错误。
- **解决方式**：
  1. **修正 IMPI 格式化字符串引用 ([libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 将 `0x88dd00` 处的字符串模板内容修补为 `"%s@%s\0"`（消除尾随分号）。
     - 派生出的 IMPI 严格符合 3GPP 规范：`username="460097123456789@ims.mnc009.mcc460.3gppnetwork.org"`。
  2. **发布与部署**：
     - 将修改应用至 `vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so`。

---

### 问题 19：收到 401 Unauthorized 鉴权质询后因错选 ISIM 客户端导致鉴权失败中断（state=0）

- **现象**：
  在 IMPI 格式修正后，中国联通核心网成功识别用户私有身份，并按规范下发 `401 Unauthorized` 鉴权质询（携带 `WWW-Authenticate: Digest nonce=...` 及 AKA 算法参数）。协议栈进入鉴权计算处理流程，但在执行 `Registration::CreateDigestAKA` 时输出 `CreateDigestAKA :: failed` 与错误代码，导致注册状态直接置为失败（`state=0`）并关闭套接字，呼叫回落至 3G：
  ```text
  10-24 16:10:02.123 3569 4357 E LGIMS : [Registration.cpp:520] CreateDigestAKA :: failed
  10-24 16:10:02.123 3569 4357 I LGIMS : [AoSRegistration.cpp:1837] [*] DestroyRegistration
  ```
- **根因分析**：
  1. **ISIM 特性标志使能导致错误路由**：在协议栈初始化时，调用 `SubscriberConfig::IsISIMSupported()` 判定鉴权实体类型。若该接口返回 1，协议栈将优先创建基于 QMI UIM 专有接口的 `ISIMDigestAKA` 实例。在 AOSP 环境中，高通专有 QMI UIM 客户端未就绪，导致调用 `Init()` 时状态校验失败直接返回空指针。
  2. **缺少回退至 USIM 通道**：标准 SIM 卡支持通过 Android 通用框架接口 `TelephonyManager.getIccAuthentication()` 执行 USIM AKA 鉴权。`USIMDigestAKA` 已完整接入该机制并通过 JNI 向上层请求鉴权计算，无需依赖未就绪的专有 ISIM 守护进程。
- **解决方式**：
  1. **禁用 ISIM 强制切换至标准 USIM 鉴权实体 ([libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 在 `SubscriberConfig::IsISIMSupported`（`0x71c1ac`）与 `AoSSubscriber::IsISIMSupported`（`0xa841ac`）中强制返回 `0`（`mov w0, #0; ret`）。
     - 在 `Registration::CreateDigestAKA`（`0x889858`）中插入跳转指令（`nop; b 0x88987c`），绕过 ISIM 鉴权对象创建分支，直接进入 USIM 鉴权对象创建分支。
     - 协议栈直接实例化 `USIMDigestAKA`，并通过 JNI 调用 Android Telephony 框架在底层 SIM 卡上执行 AKA 计算并获取响应。
  2. **发布与部署**：
     - 将修改应用至 `vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so`。

---

### 问题 20：SELinux 策略缺失套接字 IPC 与 netlink_xfrm_socket 消息读写权限导致 IPsec SA/SP 激活失败（Permission denied）

- **现象**：
  在切换至 USIM AKA 鉴权通道后，底层通过 `TelephonyManager.getIccAuthentication()` 成功完成 SIM 卡鉴权计算，并向中国联通核心网发送携带 AKA `response` 与 `auts` 的二次 `REGISTER` 报文。联通核心网完成鉴权同步后下发二次 401 质询，协议栈提取计算出最终 `response` 并开始配置 IPsec 安全关联（`AoSIPSec::Add Policy to IPSEC lib`）。
  但在 Enforcing 模式下，IPsec 安全关联协商与建立失败，导致 `CreateSP` 报错并销毁注册。日志分析显示以下 SELinux 拦截：
  1. `com.lge.ims`（运行在 `radio` 域）通过抽象数据报套接字（`\0/tmp/ims/socket/ipsec_controller`）向守护进程 `imsipsecstarter` 发送控制报文时发生拒绝（`avc: denied { sendto } ... tclass=unix_dgram_socket`）。
  2. `imsipsecclient` 向内核 Netlink XFRM 套接字下发安全策略报文时发生拒绝（`avc: denied { nlmsg_write } ... tclass=netlink_xfrm_socket`），导致 SP/SA 配置失败并销毁注册：
  ```text
  10-24 19:04:05.771  2168  2168 D IMSIPSECS: Controller(Read) :: read bytes (4)
  10-24 19:04:05.792     0     0 I init    : ... started service 'product.imsipsecclient' has pid 11218
  10-24 19:04:05.812 11218 11218 I imsipsecclient: type=1400 audit(0.0:1204): avc: denied { nlmsg_write } for scontext=u:r:imsipsecclient:s0 tcontext=u:r:imsipsecclient:s0 tclass=netlink_xfrm_socket
  ```
- **根因分析**：
  1. **抽象数据报套接字 IPC 授权缺失**：`radio` 与 `imsipsecstarter` / `imsipsecclient` 之间使用抽象数据报套接字进行控制与状态同步，需要双向声明 `unix_dgram_socket sendto`。
  2. **Netlink XFRM 套接字消息读写权限缺失**：`imsipsecclient` 与 `ipsecd` 通过 Netlink XFRM 向 Linux 内核下发安全策略（`XFRM_MSG_NEWPOLICY`）和安全关联（`XFRM_MSG_NEWSA`）。SELinux 宏 `create_socket_perms_no_ioctl` 仅包含基础 socket 访问控制，不包含 netlink 类的消息级控制位（`nlmsg_read` 和 `nlmsg_write`）。内核在 Enforcing 模式下拦截 Netlink 消息写操作返回 `EACCES`，导致策略配置失败。
  3. **VSS IMS HAL 与 SOI 接口上下文缺失**：`radio`（`com.lge.ims`）调用 `vendor.lge.hardware.vss_ims::IVssIms` 需要加入 `hal_vssims_client` 域；`vendor.lge.hardware.soi::ISoi` 需要绑定有效 hwservice 上下文以消除 find 拒绝。
- **解决方式**：
  1. **完善 IPsec 守护进程 SELinux 策略 ([device/lge/sdm845-common/sepolicy/system_ext/private/lge_ims.te](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/sepolicy/system_ext/private/lge_ims.te))**：
     - 为 `radio` 与 `imsipsecstarter` / `imsipsecclient` 赋予双向数据报套接字发送权限：
       ```te
       allow radio imsipsecstarter:unix_dgram_socket sendto;
       allow imsipsecstarter radio:unix_dgram_socket sendto;
       allow radio imsipsecclient:unix_dgram_socket sendto;
       allow imsipsecclient radio:unix_dgram_socket sendto;
       ```
     - 为 `imsipsecclient` 与 `ipsecd` 赋予内核 Netlink XFRM 套接字的消息读写权限：
       ```te
       allow imsipsecclient self:netlink_xfrm_socket { create_socket_perms_no_ioctl nlmsg_read nlmsg_write };
       allow ipsecd self:netlink_xfrm_socket { create_socket_perms_no_ioctl nlmsg_read nlmsg_write };
       allow ipsecd self:netlink_route_socket { nlmsg_read nlmsg_write };
       dontaudit imsipsecclient vendor_default_prop:file read;
       ```
  2. **完善 VSS IMS 与相关 HAL 策略**：
     - 在 [device/lge/sdm845-common/sepolicy/vendor/radio.te](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/sepolicy/vendor/radio.te) 中授予 `radio` 访问 VSS HAL 权限：
       ```te
       hal_client_domain(radio, hal_vssims)
       ```
     - 在 [hardware/lge/sepolicy/vendor/hal_vssims_default.te](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/sepolicy/vendor/hal_vssims_default.te) 中补齐 `hal_vssims_default` 套接字操作权限：
       ```te
       allow hal_vssims_default self:qipcrtr_socket create_socket_perms_no_ioctl;
       allow hal_vssims_default self:socket create_socket_perms_no_ioctl;
       allow hal_vssims_default self:socket ioctl;
       allowxperm hal_vssims_default self:socket ioctl msm_sock_ipc_ioctls;
       ```
     - 在 [device/lge/sdm845-common/sepolicy/vendor/hwservice_contexts](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/sepolicy/vendor/hwservice_contexts) 中注册 `vendor.lge.hardware.soi::ISoi`：
       ```contexts
       vendor.lge.hardware.soi::ISoi u:object_r:hal_telephony_hwservice:s0
       ```

---

### 问题 21：内核 IPv6 TCP 接收套接字查找传参错位导致握手报文被误判为未监听并直接回复 TCP RST

- **现象**：
  在 IPsec SA/SP 协商成功建立（`AoSIPSec.cpp: Sa is established`）后，`com.lge.ims` 向运营商 P-CSCF（`[2408:8143:2001:100::5]:20080`）发起 TCP 连接握手，发出第 1 个 TCP SYN 报文（经 ESP 封装加密）。运营商核心网随即回复合法的 TCP SYN,ACK 报文（经 ESP 加密，校验和完全正确）。
  但抓包（`tcpdump`）显示，手机 Linux 内核在将 ESP 报文解密并通过 XFRM 策略校验后，未将 SYN,ACK 递交给处于连接中状态的本地 socket，而是在 1.1ms 内向核心网回发了 TCP RST 报文断开连接：
  ```text
  17:23:26.647876 rmnet_data0 Out ESP(spi=0x00455558,seq=0x1) -> TCP 38004 > 20080 [SYN]
  17:23:26.682267 rmnet_data0 In  ESP(spi=0x000b496b,seq=0x1) -> TCP 20080 > 38004 [SYN, ACK]
  17:23:26.683377 rmnet_data0 Out ESP(spi=0x00455558,seq=0x2) -> TCP 38004 > 20080 [RST]
  ```
  上层 `com.lge.ims` 套接字持续处于 `EINPROGRESS`，直至 64 秒后触发超时报错 `TCP_CONNECT_FAIL`，导致三次 `REGISTER` 报文无法发出，IMS 注册中断。
- **根因分析**：
  在 Linux 内核 `net/ipv6/tcp_ipv6.c` 的 `tcp_v6_rcv` 函数中，入站 IPv6 TCP 报文在经由 XFRM 解密通过安全策略校验后，调用 `__inet6_lookup_skb` 检索哈希表以定位匹配的 `struct sock *`。
  `__inet6_lookup_skb` 在 `include/net/inet6_hashtables.h` 中的参数签名顺序为：
  ```c
  static inline struct sock *__inet6_lookup_skb(struct inet_hashinfo *hashinfo,
					        struct sk_buff *skb, int doff,
					        const __be16 sport,
					        const __be16 dport,
					        int iif, int sdif,
					        bool *refcounted)
  ```
  而在 `kernel/lge/sdm845/net/ipv6/tcp_ipv6.c` 的调用点中，`sdif` 被错误地插入在第 4 个参数位置：
  ```c
  lookup:
	sk = __inet6_lookup_skb(&tcp_hashinfo, skb, __tcp_hdrlen(th), sdif,
				th->source, th->dest, inet6_iif(skb),
				&refcounted);
  ```
  导致实参发生严重错位：
  - `sport` 被传入 `sdif`（值为 0）
  - `dport` 被传入 `th->source`（运营商端口 20080）
  - `iif` 被传入 `th->dest`（本地端口 38004）
  - `sdif` 被传入 `inet6_iif(skb)`

  内核据此在哈希表中检索远端端口为 0、本地端口为 20080 的套接字，永远无法匹配正在发起连接的本地 socket（本地端口 38004，远端 20080）。查找返回 `NULL` 后内核进入 `no_tcp_socket` 分支，执行 `tcp_v6_send_reset(NULL, skb)` 强制向运营商回发了 TCP RST。
- **解决方式**：
  1. **修正内核 TCP IPv6 套接字查找实参顺序 ([kernel/lge/sdm845/net/ipv6/tcp_ipv6.c](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/net/ipv6/tcp_ipv6.c#L1458-L1464))**：
     - 将 `sdif` 调整至第 7 个实参位置：
       ```c
       lookup:
	       sk = __inet6_lookup_skb(&tcp_hashinfo, skb, __tcp_hdrlen(th),
				       th->source, th->dest, inet6_iif(skb), sdif,
				       &refcounted);
       ```
  2. **验证结果**：
     - 内核接收到对端 `[SYN,ACK]` 报文后精确命中发起端套接字，顺利完成 TCP 三次握手进入 `TCP_ESTABLISHED` 状态。
     - 协议栈成功通过 IPsec 安全通道发出携带鉴权响应的第三次 `REGISTER` 报文，运营商核心网返回 `200 OK`。
     - 系统状态栏正式点亮 HD / VoLTE 图标，`MmTelCapabilities` 成功激活 `[Voice: true]`。

---


### 问题 22：通话接通 ~6 秒后自动挂断（或呼叫触发 3G CSFB 回落），报错 `CODE_LOCAL_CALL_RESOURCE_RESERVATION_FAILED` (145)

- **现象**：
  - 拨打 10010（中国联通客服）：状态栏全程保持 LTE 与 HD 图标，通话接通约 5~6 秒后被本地强制挂断。
  - 拨打外部号码（如中国电信号码）：发起呼叫时状态栏显示 LTE 与 HD 并听到提示音，但对端未收到来电振铃；约 6 秒后本地主动撤回呼叫，状态栏降级至 3G 并转走 CSFB 线路后才收到来电。
  - 日志记录：
    ```text
    markCallAsDisconnected: call=[Call id=TC@1, state=ACTIVE... Reason: (ERROR_UNSPECIFIED) Tone: (27)  TelephonyCause: 36/-1 ImsReasonInfo: ImsReasonInfo :: {145 : CODE_LOCAL_CALL_RESOURCE_RESERVATION_FAILED, 0, }]
    ```
- **根因分析**：
  1. **QoS Precondition 资源预留依赖机制**：
     运营商配置文件中开启了 `LGE_FEATURE_SDP_PRECONDITION`（值为 1）与 `nLocalFeature` 预留特性掩码（值为 15，其中 bit 2 代表会话 Precondition 特性），促使 IMS 协议栈在初始 `INVITE` 中强行添加 `Require: precondition` 头部以及 `a=curr:qos local none` / `a=des:qos mandatory local sendrecv` 属性行。
  2. **协议栈 QoS 资源等待超时**：
     在发起呼叫及收到 `183 Session Progress` 时，协议栈启动 `QoSTimer` 等待本地 QCI 1 语音专用承载就绪通知（`nUETIMER_QOS_WAIT = 6` 秒）。当 QoS 承载状态通知未到达或网络未完成 precondition 资源预留时，`QoSTimer` 超时（QoS 通知链路的 SELinux 策略说明见问题 36）。
  3. **超时触发本地挂断或 CSFB 回落**：
     `nUETIMER_QOS_WAIT` 达到 6 秒上限后，`BaseSession::QoSTimerExpired` 触发会话失败流程：已接通呼叫（如 10010）本地强制终止并上报 145 错误码；未接通呼叫则向网络发出 `CANCEL` 取消 VoLTE 呼叫并触发 CSFB 回落至 3G。
  4. **配置数据库版本校验与覆盖机制**：
     `com.lge.ims` 运行时由 `ConfigXMLLoader` 将 XML 配置写入 SQLite 数据库（`ims.db`）。`ConfigXMLLoader.isConfigChanged()` 校验 `config_xml_modified_time` 版本号，若版本号未提升则判定配置未变化（`DB will not be updated`），导致运行时依然读取旧数据库中的预留与超时配置。
- **解决方式**：
  1. **运营商配置去预留化与假就绪保护 ([Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 修改 `assets/Configuration/CU/CN/configuration.CU.CN.xml`、`assets/Configuration/CMCC/CN/configuration.CMCC.CN.xml` 与 `assets/Configuration/CT/CN/configuration.CT.CN.xml`：
       - `config_xml_modified_time` 设为 `100`：递增版本号，确保 `ConfigXMLLoader` 触发数据库全量更新。
       - `LGE_FEATURE_SDP_PRECONDITION` 设为 `0`：关闭 SDP Precondition 特性，初始 `INVITE` 不再携带 `Require: precondition` 约束。
       - `nLocalFeature` 设为 `11`：清除 bit 2（预留特性位），消除会话建立阶段对 QoS 预留流程的触发。
       - `nUETIMER_QOS_WAIT` 设为 `0`：禁用 QoS 等待定时器（`QoSTimer::StartQoSTimer` 在时长为 0 时跳过定时器创建与启动），彻底防止超时挂断或回落。
       - `nUETIMER_QOS_FORCE_FAKE` 设为 `2`：使能 QoS 假就绪定时器兜底保护。
       - `bPreconditionSupportWithoutQoS` 设为 `0`，`bUseFastStopTimerWaitQoS` 设为 `0`，`nQoSInitOfferDir` 设为 `0`：对齐标准无 Precondition 会话协商模式。
       - `tCustomizedSessionConfig` 中设置 `bIsSendUPDATEWithRequirePrecondition=false;`：避免后续 UPDATE 报文引入 Precondition 约束。
     - 同步更新全局默认配置 `assets/Configuration/configuration.xml` 中的对应参数。
  2. **强制配置数据库更新检测 ([Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 修改 `classes.dex` 中的 `ConfigXMLLoader.isConfigChanged(SQLiteDatabase)`，在数据库有效时恒定返回 `true`，确保开机与服务初始化时始终基于 APK 内最新 XML 覆盖更新 SQLite 数据库。
  3. **CarrierConfig 配置覆盖 ([device/lge/sdm845-common/overlay/packages/apps/CarrierConfig/res/xml/vendor.xml](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/overlay/packages/apps/CarrierConfig/res/xml/vendor.xml))**：
     - 在全局默认配置段及中国运营商配置段（MCC 460）中配置 `ims.voice_qos_precondition_supported_bool` 为 `false`，并显式指定 `carrier_volte_available_bool` 为 `true`。
  4. **发布与部署**：
     - 使用 `zipalign -p 4` 对齐后部署至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。

---

### 问题 23：呼出未接通阶段挂断通话界面卡死在“Calling / Hanging up”，无法退出通话

- **现象**：
  呼叫外部号码时，状态栏正常显示 HD 和 LTE 图标，对端设备正常振铃。本端在对端接听前点击挂断按钮，对端停止振铃，但发起端无论点击多少次挂断按钮均停留在通话界面，界面顶部在“Hanging up”与“Calling”之间交替切换，必须强制结束 `com.lge.ims` 进程后通话界面方能退出。
- **根因分析**：
  1. **IMS 会话早期终结回调重定向机制**：
     在振铃或早期协商阶段发起挂断时，底层协议栈发送 SIP `CANCEL` 并触发会话终结。LG IMS 在早期会话退出流程中通过 `ImsCallSessionImpl.notifyCallStartFailedWithDelay()` 向上层派发 `callSessionStartFailed` 回调（携带 `CODE_USER_TERMINATED = 501`），而非标准会话结束回调 `callSessionTerminated`。
  2. **AOSP Telephony 呼叫跟踪状态机丢弃回调**：
     在呼叫发起后，`ImsPhoneCallTracker` 在 `onCallInitiating()` 与 `onCallProgressing()` 中将 `mPendingMO` 置为 `null`，连接状态进入 `ALERTING`。当收到 `onCallStartFailed` 回调时，由于 `mPendingMO == null` 且非 CSFB 重试错误码，AOSP 状态机未匹配任何处理分支，直接忽略该回调，未调用 `sendCallStartFailedDisconnect()` 执行挂断处理。
  3. **Telecom 事务超时还原状态**：
     `Telecom` 向 `TelephonyConnectionService` 发送断开请求后启动 5 秒监视定时器（`VerifyCallStateChangeTransaction`）。由于 Telephony 连接未上报 `DISCONNECTED`，事务超时失败（`VerifyCallStateChangeTransaction timeout`），Telecom 自动将通话状态回滚至 `DIALING` / `ALERTING`，导致界面反复显示“Calling”。
- **解决方式**：
  1. **LG IMS 终结事件回调规范化 ([Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 在 `classes.dex` 中的 `com.lge.ims.server.ims.ImsCallSessionImpl.notifyCallStartFailedWithDelay(ImsReasonInfo, long)` 进行事件过滤与重定向：对非 CSFB 重试码（`CODE_LOCAL_CALL_CS_RETRY_REQUIRED = 146`）调用 `notifyCallTerminatedWithDelay()`，向 AOSP 派发标准的 `callSessionTerminated` 终结事件，直接触发原生 `ImsPhoneCallTracker.onCallTerminated()` 完成连接清理与断开上报；仅在错误码为 146 时保持原生 `callSessionStartFailed` 回调以支持 CSFB 回落静默重拨。
  2. **发布与部署**：
     - 使用 `zipalign -p 4` 对齐后部署至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。

---

### 问题 24：插入中国电信 SIM 卡无法激活 VoLTE（状态栏未点亮 HD 图标）

- **现象**：
  插入中国电信 SIM 卡（MCC 460, MNC 11）后，移动网络数据连接正常（LTE），但 IMS 无法注册，状态栏未显示 HD 图标。日志显示：
  ```text
  [ApnImsGlobal::printCondition] [0] volte=[ setting=off, rat=available, vops=on ] vowifi=[ setting=off, wifi=disconnected, rove=in, pref=supported ] other=[ roaming=off, apm=off, esm=not-received, aos=ready ]
  [ApnImsGlobal::isVoLTEAvailable] [0] volte unavailable. 2fc6
  ```
  除 `setting=off` 外，无线接入技术（`rat=available`）、网络语音能力（`vops=on`）及协议栈状态（`aos=ready`）等均满足要求。
- **根因分析**：
  1. **CarrierConfig 默认开启配置约束**：
     中国电信配置项中 `enhanced_4g_lte_on_by_default_bool` 预设值为 `false`。
  2. **VoLTE 开关就绪判定路径**：
     `ApnImsGlobal` 通过 `SettingsUtils.isDataNetworkEnhanced4GLteMode()` 查询应用层 VoLTE 使能状态。对于新插入的 SIM 卡，SubscriptionManager 中的 `volte_vt_enabled` 订阅属性为未初始化状态（默认值为 `-1`），导致判定回落到 `SettingsUtils.getDefaultEnhanced4GModeEnabled()`，读取 `enhanced_4g_lte_on_by_default_bool` 配置。当该配置返回 `false` 时，VoLTE 条件掩码判定为 `setting=off`，进而阻断 IMS APN（`ctims`）连接建立与 SIP 注册流程。
  3. **CarrierConfig 本地持久化缓存机制**：
     `CarrierConfigLoader` 会根据应用版本号持久化缓存解析后的配置 XML（路径位于 `/data/user_de/0/com.android.phone/files/carrierconfig-*.xml`）。若 CarrierConfig 应用版本号不变，系统在开机加载时直接从缓存恢复配置。
- **解决方式**：
  1. **补全并使能 CarrierConfig 运营商配置 ([device/lge/sdm845-common/overlay/packages/apps/CarrierConfig/res/xml/vendor.xml](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/overlay/packages/apps/CarrierConfig/res/xml/vendor.xml))**：
     - 在全局默认配置段中将 `carrier_volte_available_bool` 设为 `true`。
     - 在中国电信配置段（MCC 460, MNC 03 / 05 / 11 / 12）以及中国电信澳门配置段（MCC 455, MNC 02 / 07）中：
       - 将 `enhanced_4g_lte_on_by_default_bool` 设为 `true`。
       - 确保配置段中均包含 `carrier_volte_available_bool`（值为 `true`）与 `ims.voice_qos_precondition_supported_bool`（值为 `false`）。
  2. **递增 CarrierConfig 版本号 ([packages/apps/CarrierConfig/AndroidManifest.xml](https://android.googlesource.com/platform/packages/apps/CarrierConfig/+/android-16.0.0_r4/AndroidManifest.xml))**：
     - 将 `android:versionCode` 递增为 `2`，使 `CarrierConfigLoader` 检测到版本变化并自动刷新磁盘缓存配置。
  3. **增强 IMS 应用层默认开关判定 ([Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 在 `com.lge.ims.common.util.SettingsUtils.getDefaultEnhanced4GModeEnabled(int subId)` 中恒定返回 `1`，确保在卡槽配置尚未显式指定时始终以 VoLTE 使能状态运行。
  4. **发布与部署**：
     - 使用 `zipalign -p 4` 对齐后部署至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。

---

### 问题 25：插入漫游 SIM 卡（如 giffgaff）时 `com.lge.ims` 发生 `NoSuchMethodError` 崩溃

- **现象**：
  插入支持 VoWiFi 的漫游 SIM 卡（如英国 giffgaff，在中国大陆漫游至中国移动网络）后，`com.lge.ims` 进程反复崩溃重启（“LG IMS 开始停止工作”）。日志记录：
  ```text
  FATAL EXCEPTION: main
  Process: com.lge.ims, PID: 15383
  java.lang.NoSuchMethodError: No virtual method getGsmDbm_DRA()I in class Landroid/telephony/SignalStrength; or its super classes
      at com.lge.ims.common.util.LGExtApi$PhoneState.getGsmDbm_DRA(LGExtApi.java:330)
      at com.lge.ims.volte.service.dcm.ApnImsGlobal$ApnImsGlobalPhoneStateListener.onSignalStrengthsChanged(ApnImsGlobal.java:2167)
      at com.lge.ims.common.agents.internal.PhoneStateNotifier.onSignalStrengthsChanged(PhoneStateNotifier.java:276)
  ```
- **根因分析**：
  1. **VoWiFi 信号监听触发机制**：
     当插入支持 VoWiFi 的 SIM 卡时，`ApnImsGlobal` 识别到 `isVoWifiSupported() == true`，注册 `ApnImsGlobalPhoneStateListener` 监听无线信号变化以评估蜂窝与 WiFi 之间的切换时机（Rove In / Rove Out）。
  2. **非标框架方法调用异常**：
     在收到 `onSignalStrengthsChanged(SignalStrength)` 回调时，LG IMS 通过 `LGExtApi$PhoneState.getGsmDbm_DRA()` 获取 3G/GSM 信号强度。该方法直接调用 LG 定制系统的专有方法 `SignalStrength.getGsmDbm_DRA()`。该方法在标准 AOSP `android.telephony.SignalStrength` 中并不存在，导致运行时抛出 `NoSuchMethodError` 触发主线程崩溃。
- **解决方式**：
  1. **AOSP 框架层兼容性接口支持 ([frameworks/base/telephony/java/android/telephony/SignalStrength.java](https://github.com/crdroidandroid/android_frameworks_base/blob/16.0/telephony/java/android/telephony/SignalStrength.java))**：
     - 在 `android.telephony.SignalStrength` 中添加隐藏兼容方法 `public int getGsmDbm_DRA()`，直接返回标准的 `getGsmDbm()`。
  2. **LG IMS 扩展接口桥接适配 ([Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 修改 `classes.dex` 中的 `com.lge.ims.common.util.LGExtApi$PhoneState.getGsmDbm_DRA(SignalStrength ss)`：对空指针进行安全保护（返回 `0x7fffffff`），并直接调用标准 AOSP 方法 `SignalStrength.getGsmDbm()`，解除对厂商私有方法签名的依赖。
  3. **发布与部署**：
     - 使用 `zipalign -p 4` 对齐后部署至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。

---

### 问题 26：双 SIM 卡环境下无法同时激活双卡 VoLTE（仅 DDS 数据卡激活 VoLTE）

- **现象**：
  同时插入两张 SIM 卡（例如卡槽 0 为中国电信，卡槽 1 为中国联通）时，两张卡均可正常连接 LTE，但仅有作为默认数据卡（DDS）的卡槽能够激活 VoLTE；另一张卡槽在系统完成 DDS 绑定后断开 IMS 注册，状态栏仅显示单个 HD 图标。日志记录：
  ```text
  [IMSManager::handleDDSChanged] [0] Multi-IMS is disabled
  [IMSManager::stopServices] [0] stopVoLTEService
  [SIMOperatorDetector::setActive] [0] active=false
  [ApnImsGlobal::onReleaseNetwork] [0] releasing NetworkRequest
  [ImsServiceManager::switchImsService] switchImsService from:0 to:1
  ```
- **根因分析**：
  1. **Multi-IMS / Dual VoLTE（DSDV）并发控制逻辑**：
     在双卡环境下，当系统指定或切换默认数据卡（DDS）时，`IMSManager.handleDDSChanged` 检查 `sSOD.isMultiImsEnabled()`。若处于禁用状态，系统判定当前处于单 IMS 模式，遍历所有非 DDS 卡槽并调用 `stopServices(slotId)` 强制停止非 DDS 卡槽的 VoLTE 协议栈服务，释放 IMS 网络请求（NetworkRequest），同时触发 `ImsServiceManager.switchImsService()` 将 IMS 实体唯一绑定到 DDS 卡槽，导致非 DDS 卡槽的 IMS 注册注销并上报 `MMTEL UNAVAILABLE`。
  2. **双 VoLTE 属性配置与基带协议指令下发**：
     LG IMS 通过厂商系统属性 `persist.vendor.lge.ims.dualvolte` 控制双 VoLTE 开关。在设备树与运行时环境中未定义该属性时，`MSimUtils`、`LGImsPhoneProxy` 及 `ImsFeatureProvider` 默认按单 IMS 逻辑运行。此外，`LGImsPhoneProxy` 在检测到该属性有效时向 RIL/Modem 发送 `0xd0072`（`MODEM_RP_DUALVOLTE_SUPPORTED`）指令，指示高通基带开启双卡双 VoLTE 并发支持。
- **解决方式**：
  1. **设备树属性与双卡初始化配置 ([device/lge/sdm845-common/vendor.prop](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/vendor.prop) / [device/lge/sdm845-common/init/init_lge_sdm845.cpp](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/init/init_lge_sdm845.cpp))**：
     - 在 `vendor.prop` 中添加 `persist.vendor.lge.ims.dualvolte=1`。
     - 在 `init_lge_sdm845.cpp` 的双卡环境判定分支中注入 `property_override("persist.vendor.lge.ims.dualvolte", "1");`。
  2. **LG IMS 双卡协议栈能力配置 ([Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 在 `com.lge.ims.common.util.MSimUtils.isMultiImsEnabled()` 中直接联动 `isMultiSimEnabled()` 返回双卡并发状态。
     - 在 `com.lge.ims.common.util.MSimUtils` 的静态初始化块中将 `0x2afa` 缺省属性值设定为 `"1"`。
     - 在 `com.android.internal.telephony.LGImsPhoneProxy` 中将 `ims_dualvolte` 缺省属性值设定为 `"1"`，确保向 Modem 发送 `0xd0072` 指令开启基带 DSDV 支持。
     - 在 `com.lge.ims.common.provider.ImsFeatureProvider` 中将 `mDualVoLte` 初始化值及系统属性缺省值设定为 `"1"`。
  3. **发布与部署**：
     - 使用 `zipalign -p 4` 对齐后部署至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。

---

### 问题 27：非默认数据卡（非 DDS 卡槽）发起 VoLTE 通话无声音且 20 秒后自动挂断

- **现象**：
  双卡均显示 HD 图标后，使用非默认数据卡（非 DDS 卡槽）发起 VoLTE 通话（例如卡 1 为电信数据卡，卡 2 联通呼叫 10010；或卡 2 为联通数据卡，卡 1 电信呼叫 10000），通话可秒接通（收到 SIP 200 OK），但听不到任何声音（静音且无回铃音/语音），通话持续至 20 秒后由基带抛出媒体超时并自动挂断。日志记录：
  ```text
  [AudioAdaptor::SetMMPFNetworkProperty] - bEnableMDM[*], nSlot_ID[*]
  [MMPF_CP_IF::sendNotify] notify [108]
  [UCMediaMngr::HandleMediaDataReceive] HandleMediaDataReceive
  [UCSession::StateCONVERSATION_MediaFailed] StateCONVERSATION_MediaFailed
  [GlobalUCSession::HandleMediaNoData] HandleMediaNoData
  ```
- **根因分析**：
  1. **原生层多卡音频适配器卡槽绑定缺失**：
     在 `libims.lge.so` 中，音频适配器（`AudioAdaptor::SetMMPFNetworkProperty`、`AudioAdaptor::GetIPAddrOfCP`、`AudioAdaptor::IsGettingSocketInterfaceID`）向 MMPF 下发网络属性和套接字接口时，需填充基带媒体卡槽标识 `nSlot_ID`（卡槽 0 对应 1，卡槽 1 对应 2）。该逻辑依赖 `SystemConfig::IsMultiImsEnabled()` 与 `SystemConfig::IsMultiLteEnabled()`。
  2. **应用层特征位下发与属性链路**：
     在原生层中，`SystemConfig::IsMultiImsEnabled()` 检查标志位 `FLAG_DSDV_SV`（特征宏 `0x8`）。应用层 `FeatureUtils.setCommonFeatures` 原先依赖 `MSimUtils.isSingleImsEnabledOnDsdv()` 决定是否使能特征宏 `0x8`，而 `MSimUtils.isSingleImsEnabledOnDsdv()` 仅适用于单 IMS 单卡限制模式，且要求未配置的 `persist.vendor.lge.data.ltedsds`（宏 `0x2afb`），导致特征位 `0x8` 未被置位。
  3. **RTP 媒体流与基带承载失联**：
     当原生层 `SystemConfig::IsMultiImsEnabled()` 判定为 `false` 时，`AudioAdaptor` 下发给 MMPF 的 `nSlot_ID` 被置为 `0`。高通基带无法将该语音 RTP 会话与非 DDS 卡槽的专用 IMS 承载（QCI 1）关联，导致无法收发 RTP 语音数据包。在 20 秒 RTP 无数据定时器（`MMPF_REQUEST_SET_NW_NORTP_NOTI_TIMER`）超时后，基带上报 `MMPF_NOTIFY_NO_RTP`（事件码 108），触发 `HandleMediaNoData` 会话异常挂断。
- **解决方式**：
  1. **设备树属性与 Init 运行属性声明 ([device/lge/sdm845-common/vendor.prop](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/vendor.prop) / [device/lge/sdm845-common/init/init_lge_sdm845.cpp](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/init/init_lge_sdm845.cpp))**：
     - 在 `vendor.prop` 中添加 `persist.vendor.lge.data.ltedsds=1`。
     - 在 `init_lge_sdm845.cpp` 的双卡环境分支中添加 `property_override("persist.vendor.lge.data.ltedsds", "1");`。
  2. **LG IMS 原生多卡多媒体配置 ([libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 修改 `SystemConfig::IsMultiImsEnabled()`（偏移 `0x6d3814`）与 `SystemConfig::IsMultiLteEnabled()`（偏移 `0x6d3858`），直接返回 `1`（`mov w0, #1; ret`），确保正确生成高通基带 1-based 卡槽编号（`slotId + 1`）并传递给 MMPF / CP。
  3. **LG IMS 应用层特征配置与属性适配 ([Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 在 `com.lge.ims.common.util.FeatureUtils.setCommonFeatures` 中，直接根据 `MSimUtils.isMultiSimEnabled()` 置位特征码 `0x8`（`FLAG_DSDV_SV`）。
     - 在 `com.lge.ims.common.util.MSimUtils.isMultiLteEnabled()` 中，直接返回 `isMultiSimEnabled()`。
     - 在 `com.lge.ims.common.util.MSimUtils` 的静态初始化中，将属性 `0x2afb`（`persist.vendor.lge.data.ltedsds`）默认回退值设为 `"1"`。
  4. **发布与部署**：
     - 使用 `zipalign -p 4` 对齐后部署 `Ims6.apk` 与 `libims.lge.so` 至 `vendor/lge/sdm845-common`。

---

### 问题 28：系统设置中关闭 VoLTE 开关后状态栏 HD 图标未消失且 IMS 未注销

- **现象**：
  在系统“设置 -> 网络和互联网 -> SIM 卡”中关闭“4G 通话（VoLTE）”开关后，状态栏 HD 图标持续常亮显示；拨打电话时不再通过 VoLTE 进行呼叫（联通卡回退至 3G CSFB，电信卡因无 2G/3G 网络直接呼叫失败）。
- **根因分析**：
  1. **AOSP 原生设置与厂商专有设置脱节**：
     在标准 AOSP 中，VoLTE 设置开关通过 `SubscriptionManager` 写入数据库键值 `volte_vt_enabled` 并由 `ImsEnablementTracker` 控制 `IImsServiceController.disableIms(slotId)`。`Ims6.apk` 中 `ImsConstants.USE_GOOGLE_NATIVE_APPS` 依赖厂商属性 `ro.vendor.lge.product.type == "aospx"`，未满足时判定为 `false`。
  2. **观察者未监听原生 URI 且查询键不存在**：
     当 `USE_GOOGLE_NATIVE_APPS` 为 `false` 时，`SettingsUtils.registerObserverForCallSettings` 仅监听 LG 私有 URI（`Settings.Secure.getUriFor("data_network_enhanced_4g_lte_mode")`），无法收到 `SubscriptionManager` 的配置变更通知。同时，`SettingsUtils.isDataNetworkEnhanced4GLteMode` 查询该私有键失败时回退至默认值 `1`，导致 `ApnImsGlobal` 持续判定 VoLTE 开关处于使能状态（`VOLTE_SETTING_ON`），未断开 IMS APN 并保持底层 IMS 协议栈运行，`NotificationService` 持续判定注册有效并保持 HD 图标高亮。
  3. **服务控制器与设置服务缺少直接联动**：
     Framework 通过 AIDL 调用 `IImsServiceController.disableIms(slotId)` 时，`LGImsService` 未直接通知 `CallSettingService` 刷新内部开关状态。
- **解决方式**：
  1. **LG IMS 原生设置适配与 AOSP 模式使能 ([Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 在 `com.lge.ims.common.util.ImsConstants` 中，将 `USE_GOOGLE_NATIVE_APPS` 赋值为 `true`，确保全面启用原生 `SubscriptionManager` 适配路径。
     - 在 `com.lge.ims.common.util.SettingsUtils.isDataNetworkEnhanced4GLteMode(Context, int)` 中直接调用 `isEnhanced4GModeEnabled(Context, int)`。
     - 在 `com.lge.ims.common.util.SettingsUtils.isEnhanced4GModeEnabled(Context, int)` 中：
       - 支持空上下文自动回退至全局 `AppContext`。
       - 结合 `ImsServiceManager.getServiceRecord(slotId).isImsOn()` 判断运行状态。
       - 从 `SubscriptionManager.getIntegerSubscriptionProperty(subId, "volte_vt_enabled", -1, context)` 读取配置值；当读取到明确配置 `0` 或 `1` 时直接返回对应状态，避免受 `isEnhanced4GLteModeEditable` 拦截覆盖。
     - 在 `com.lge.ims.volte.service.CallSettingService` 中：
       - 在 `registerVoLTESetObserver` 中使用 `AppContext.getMainHandler()` 绑定 Observer。
       - 确保 `updateForVoLTESetting` 在设置更新时调用 `onVoLTESetChanged()` 广播状态变更。
     - 在 `com.lge.ims.server.ims.LGImsService` 中：
       - 在 `disableIms(int slotId)` 与 `enableIms(int slotId)` 中联动调用 Agent 8（`CallSettingService`）的 `updateForSetting()`，保持 Framework 接口调用与数据库状态同步。
  2. **发布与部署**：
     - 使用 `zipalign -p 4` 对齐后部署至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。

---

### 问题 29：中国电信 SIM 卡下行短信无法接收（被 LG IMS 丢弃）且上行短信发送超时失败

- **现象**：
  1. **下行短信接收受阻**：在开启 VoLTE 状态下，使用外部手机向本机中国电信 SIM 卡发送短信时，手机无任何短信通知及广播，待拆下 SIM 卡插入其他手机后才立即接收到积压短信。日志记录：
     ```text
     10-25 10:00:39.950 I/LGIMS ( 3575): CoreService_PageMessageReceived :: SMS message has been received
     10-25 10:00:39.961 I/ImsWms ( 3575): Relaying a received SMS to WMS, SMS Format (3GPP), SMS Length (37)
     10-25 10:00:39.961 E/ImsWms ( 3575): ReportMtSMS :: SOI HAL is null return IMSWMS_FAILURE
     10-25 10:00:39.961 I/LGIMS ( 3575): Failed to deliver the received SMS to WMS, some error
     ```
  2. **上行短信发送失败挂起**：在 Google Messages 中向 10000 发送短信，界面长时间显示“发送中...”，最终报错。日志记录：
     ```text
     10-25 10:00:19.849 D/RILJ    ( 3584): [1426]> SEND_SMS [PHONE0]
     10-25 10:00:19.851 D/QMI_FW  ( 1715): ServiceId 0x5 : Tx 40 bytes ... format 0x06
     10-25 10:00:44.887 D/QMI_FW  ( 1715): ServiceId 0x5 : Rx 23 bytes ... Error 0x0038
     10-25 10:00:44.896 D/RILJ    ( 3584): [1426]< SEND_SMS error 10 [PHONE0]
     ```
- **根因分析**：
  1. **缺失专有 `vendor.lge.hardware.soi@1.0-service`（SMS Over IP HAL）**：
     - 在 LG 架构中，VoLTE 环境下的下行短信通过 SIP `MESSAGE` 接收后，由 `com.lge.ims` 原生库通过 HIDL 服务 `vendor.lge.hardware.soi@1.0::ISoi` 转交高通基带 QMI WMS 引擎（`libqmi_wms_client_helper.so`），再由基带通过 RIL 向 Android 上报 `RIL_UNSOL_RESPONSE_NEW_SMS`。
     - 由于 Vendor 分区中未包含 `vendor.lge.hardware.soi@1.0-service` 及其依赖库，且设备 VINTF 清单中未声明该接口，`com.lge.ims` 无法连接 SOI HAL（`SOI HAL is null`），导致收到的 IMS 短信直接丢弃并向核心网返回错误响应。
  2. **AOSP Telephony 3GPP2 短信下发与应答链路缺失**：
     - Android 16 清理 CDMA 支持时，将 `RadioMessagingProxy` 与 `RIL` 中的 `sendCdmaSms`、`sendCdmaSMSExpectMore` 以及 `acknowledgeLastIncomingCdmaSms` 置为空实现，同时 `GsmCdmaPhone.getPhoneType()` 硬编码为 `PHONE_TYPE_GSM`。
     - 中国电信网络要求使用 3GPP2（CDMA）格式短消息。当系统因电话类型判定为 GSM 而下发 3GPP GSM 格式 PDU（`RIL_REQUEST_SEND_SMS` / QMI 格式 `0x06`）时，高通基带无法通过电信蜂窝链路下发，等待 25 秒后返回 QMI 错误 56（`WMS_MESSAGE_DELIVERY_FAILURE`），导致 RIL 返回错误码 10（`SMS_FAIL_RETRY`）。
- **解决方式**：
  1. **补全 Vendor SOI HAL 服务与专有库及规则**：
     - 部署 `vendor.lge.hardware.soi@1.0-service`、`vendor.lge.hardware.soi@1.0-service.rc`、`vendor.lge.hardware.soi@1.0-impl.so`、`liblgesoi-impl.so`、`libqmi_wms_client_helper.so` 与 `vendor.lge.hardware.soi@1.0.so`。
     - 在 [device/lge/sdm845-common/sdm845.mk](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/sdm845.mk) 与 [device/lge/sdm845-common/proprietary-files.txt](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/proprietary-files.txt) 中声明打包与拷贝规则。
     - 在 [device/lge/sdm845-common/manifest.xml](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/manifest.xml) 中添加 `vendor.lge.hardware.soi@1.0::ISoi` 的 HIDL 声明。
     - 在 [hardware/lge/sepolicy/vendor](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/sepolicy/vendor) 与 [device/lge/sdm845-common/sepolicy/vendor](https://github.com/mirukurusan/android_device_lge_sdm845-common/tree/lineage-23.2/sepolicy/vendor) 中补齐 `hal_soi` 域定义、hwservice 上下文绑定及 `radio` 客户端权限。
  2. **恢复 AOSP Telephony 3GPP2 短信支持 ([frameworks/opt/telephony](https://github.com/crdroidandroid/android_frameworks_opt_telephony/tree/16.0))**：
     - 在 [RadioMessagingProxy.java](https://github.com/crdroidandroid/android_frameworks_opt_telephony/blob/16.0/src/java/com/android/internal/telephony/RadioMessagingProxy.java) 中恢复 `sendCdmaSms`、`sendCdmaSmsExpectMore`、`acknowledgeLastIncomingCdmaSms` 与 `writeSmsToRuim` 的 AIDL/HIDL 调用。
     - 在 [RIL.java](https://github.com/crdroidandroid/android_frameworks_opt_telephony/blob/16.0/src/java/com/android/internal/telephony/RIL.java) 中恢复 `sendCdmaSms` 与 `sendCdmaSMSExpectMore` 构建 `RIL_REQUEST_CDMA_SEND_SMS` 请求。
     - 在 [SmsDispatchersController.java](https://github.com/crdroidandroid/android_frameworks_opt_telephony/blob/16.0/src/java/com/android/internal/telephony/SmsDispatchersController.java) 中实现 `isCdmaSubscription()`，识别包含 3GPP2 应用或归属中国电信的 SIM 卡，确保上行短信正确路由至 `CdmaSMSDispatcher` 进行 3GPP2 PDU 编码与发送。

---

### 问题 30：运营商视频通话（ViLTE）呼出对端响铃后短时间内自动挂断，`com.lge.ims` 发生崩溃（SIGSEGV / 栈保护溢出 / SIGBUS）

- **现象**：
  VoLTE 语音通话正常。发起运营商视频通话（ViLTE）时，呼出后对端能正常收到振铃，但本端界面很快自动退出并显示挂断，对端随之停止振铃。崩溃表现为四阶段演进：
  1. 第一阶段崩溃（`logcat39.log`）：
     ```text
     10-25 12:51:45.723  3560 11626 D MMPF    : [1043] [MMPF_VideoCodec_OMX(Encode)::CreateGraphicBuffer] createBufferQueue
     10-25 12:51:45.726  3560 11626 F libc    : Fatal signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x11 in tid 11626 (Thread-11), pid 3560 (com.lge.ims)
     10-25 12:51:46.545 11691 11691 F DEBUG   : backtrace:
     10-25 12:51:46.545 11691 11691 F DEBUG   :       #00 pc 000000000010a238  /system/lib64/libgui.so (android::BufferQueueConsumer::getReleasedBuffersExtended(std::__1::vector<bool, std::__1::allocator<bool>>*)+100)
     10-25 12:51:46.545 11691 11691 F DEBUG   :       #01 pc 00000000000b4ef8  /system/system_ext/lib64/libimsmmpf.lge.so (MMPF_VideoCodec_OMX::SetInputSurface()+100)
     ```
  2. 第二阶段崩溃（`logcat41.log`）：
     ```text
     10-27 19:23:30.478 11513 11768 F libc    : Fatal signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x1 in tid 11768 (binder:11513_8), pid 11513 (com.lge.ims)
     10-27 19:23:30.889 12696 12696 F DEBUG   : backtrace:
     10-27 19:23:30.889 12696 12696 F DEBUG   :       #00 pc 0000000000036dc4  /system/lib64/libui.so (android::Region::operator=(android::Region const&)+376)
     10-27 19:23:30.889 12696 12696 F DEBUG   :       #01 pc 00000000000b7f10  /system/system_ext/lib64/libimsmmpf.lge.so (android::BufferItem::operator=(android::BufferItem const&)+436)
     10-27 19:23:30.889 12696 12696 F DEBUG   :       #02 pc 00000000000b1428  /system/system_ext/lib64/libimsmmpf.lge.so (MMPF_VideoCodec_OMX::ProcessBufferQueueFrame(android::BufferItem&)+480)
     10-27 19:23:30.889 12696 12696 F DEBUG   :       #03 pc 00000000000b1208  /system/system_ext/lib64/libimsmmpf.lge.so (MMPF_BufferQueueListener::onFrameAvailable(android::BufferItem const&)+168)
     10-27 19:23:30.889 12696 12696 F DEBUG   :       #04 pc 00000000001104b8  /system/lib64/libgui.so (android::ConsumerBase::onFrameAvailable(android::BufferItem const&)+164)
     ```
  3. 第三阶段崩溃（`logcat42.log`）：
     ```text
     10-27 20:07:44.228 11394 11623 F libc    : Fatal signal 6 (SIGABRT), code -1 (SI_QUEUE) in tid 11623 (binder:11394_9), pid 11394 (com.lge.ims)
     10-27 20:07:44.520 12396 12396 F DEBUG   : Abort message: 'stack corruption detected (-fstack-protector)'
     10-27 20:07:44.520 12396 12396 F DEBUG   : backtrace:
     10-27 20:07:44.520 12396 12396 F DEBUG   :       #00 pc 000000000004f2f0  /apex/com.android.runtime/lib64/bionic/libc.so (abort+168)
     10-27 20:07:44.520 12396 12396 F DEBUG   :       #01 pc 0000000000045d6c  /apex/com.android.runtime/lib64/bionic/libc.so (__stack_chk_fail+28)
     10-27 20:07:44.520 12396 12396 F DEBUG   :       #02 pc 00000000000b1244  /system/system_ext/lib64/libimsmmpf.lge.so (MMPF_BufferQueueListener::onFrameAvailable(android::BufferItem const&)+228)
     10-27 20:07:44.520 12396 12396 F DEBUG   :       #03 pc 000000000010cbf8  /system/lib64/libgui.so (android::ConsumerBase::onFrameAvailable(android::BufferItem const&)+168)
     ```
  4. 第四阶段崩溃（`logcat43.log`）：
     ```text
     10-28 09:20:22.323  3444  4252 F libc    : Fatal signal 7 (SIGBUS), code 1 (BUS_ADRALN), fault addr 0x772a989b in tid 4252 (HwBinder:3444_1), pid 3444 (com.lge.ims)
     10-28 09:20:23.077 27929 27929 F DEBUG   : esr: ffffffff8a000000 (PC Alignment Exception 0x22)
     10-28 09:20:23.077 27929 27929 F DEBUG   : signal 7 (SIGBUS), code 1 (BUS_ADRALN), fault addr 0x00000000772a989b (read)
     10-28 09:20:23.078 27929 27929 F DEBUG   : backtrace:
     10-28 09:20:23.078 27929 27929 F DEBUG   :       #00 pc 00000000772a989b  <unknown>
     10-28 09:20:23.078 27929 27929 F DEBUG   :       #01 pc 00000000000eca54  /system/lib64/libgui.so (android::ConsumerBase::addReleaseFenceLocked(int, android::sp<android::GraphicBuffer>, android::sp<android::Fence> const&)+188)
     10-28 09:20:23.078 27929 27929 F DEBUG   :       #02 pc 00000000000a0ae4  /system/lib64/libgui.so (android::BufferItemConsumer::releaseBufferSlotLocked(int, android::sp<android::GraphicBuffer> const&, android::sp<android::Fence> const&)+88)
     10-28 09:20:23.078 27929 27929 F DEBUG   :       #03 pc 00000000000b81a0  /system/lib64/libgui.so (android::BufferItemConsumer::releaseBuffer(android::BufferItem const&, android::sp<android::Fence> const&)+52)
     10-28 09:20:23.078 27929 27929 F DEBUG   :       #04 pc 00000000000b7714  /system/system_ext/lib64/libimsmmpf.lge.so (MMPF_VideoCodec_OMX::OMX_CB_EmptyBufferDone(unsigned int)+328)
     ```
- **根因分析**：
  1. **`libgui` 中 `IGraphicBufferConsumer` 虚表 ABI 错位**：
     - `libimsmmpf.lge.so` 是基于 Android 10 编译的原厂二进制库。在 ViLTE 视频采集编码初始化流程（`MMPFNode_Camera::StartJavaCamera` -> `MMPF_VideoCodec_OMX::CreateGraphicBuffer`）中，调用 `BufferQueue::createBufferQueue` 获取 `sp<IGraphicBufferConsumer>`，并在 `MMPF_VideoCodec_OMX::SetInputSurface()` 中调用 `mConsumer->setMaxAcquiredBufferCount(...)`。在 Android 10 虚表布局中，该方法位于 `vptr + 0x68`。
     - 在 Android 15 上游中，一方面提交 `6d560d834e` 将 `IGraphicBufferConsumer` 从 `IInterface`（虚继承 `RefBase`）重构为非虚继承 `RefBase`，导致主虚表首部插入了 `RefBase` 的虚方法；另一方面提交 `2e614a493c` 与后续提交在既有虚函数（如 `getReleasedBuffers` 与 `setDefaultBufferSize`）之间直接插入了 `getReleasedBuffersExtended`、`allowUnlimitedSlots` 等新虚函数。
     - 这一系列重构破坏了向后 ABI 兼容性，导致 Android 15 中 `BufferQueueConsumer` 虚表 `vptr + 0x68` 偏移处映射为了 `BufferQueueConsumer::getReleasedBuffersExtended(std::vector<bool>*)`，整型参数被当作向量指针解引用导致崩溃。
  2. **`BufferItem` 结构体内存字段偏移错位**：
     - 视频采集和 BufferQueue 建立成功后，首帧进入 `ConsumerBase::onFrameAvailable` 回调，触发 `MMPF_VideoCodec_OMX::ProcessBufferQueueFrame` 执行内联的 `BufferItem::operator=`。
     - `libimsmmpf.lge.so` 原厂编译时，`BufferItem` 内部的 `Region mSurfaceDamage` 字段位于偏移量 `+0xa8`。
     - 在 Android 15 上游提交 `628cff4cec` 中，在 `mHdrMetadata` 与 `mFrameNumber` 之间插入了新字段 `std::optional<PictureProfileHandle> mPictureProfileHandle`。
     - 该插入导致 `mFrameNumber` 及后续字段全部向后偏移了 16 字节，`mSurfaceDamage` 被推挤到 `+0xb8`。当 `libimsmmpf.lge.so` 按照固化偏移 `+0xa8` 调用 `Region::operator=(const Region&)` 复制损伤区域时，源内存地址并非合法的 `Region` 对象，解引用野指针导致 `Region::operator=` 发生 `SIGSEGV`（`fault addr 0x1`）。
  3. **`BufferItem` 结构体总尺寸溢出导致栈破坏（Stack Corruption）**：
     - 在 Android 10 原厂头文件中，`BufferItem` 结构体尺寸为 280 字节（`0x118`）。
     - `libimsmmpf.lge.so` 的 `MMPF_BufferQueueListener::onFrameAvailable` 函数在栈上分配了 280 字节作为局部 `BufferItem` 对象（栈帧为 `[sp, sp + 0x118]`），栈保护金丝雀（Canary）保存在紧随其后的 `[sp + 0x118]`。
     - 结构体若包含 `mPictureProfileHandle`（16 字节），会使 `sizeof(BufferItem)` 达到 296 字节（`0x128`）。在执行 `BufferItem::BufferItem()` 构造函数清零初始化时，写指针越界写入 `[sp + 0x118]` 和 `[sp + 0x120]`，踩踏了栈保护 Canary 与帧指针。函数退出时 `__stack_chk_fail` 检测到栈破坏，触发 `SIGABRT` 中止。
  4. **`android::Fence` 虚函数引入导致 ABI 内存布局错位与虚表指针踩踏**：
     - 在 Android 10 原厂中，`android::Fence` 继承自 `LightRefBase<Fence>` 与 `Flattenable<Fence>`，没有任何虚函数（`~Fence()` 为普通内联析构），其内存结构仅包含基类引用计数 `mCount`（偏移 `0x0`，4 字节）与文件描述符 `mFenceFd`（偏移 `0x4`，4 字节），总大小为 8 字节，没有虚表指针（`vptr`）。
     - `libimsmmpf.lge.so` 在原厂编译时内联了 `sp<Fence>::operator=`，内联代码直接将 `Fence*` 地址按 Android 10 布局操作：在偏移 `0x0` 处执行原子加减（`ldxr/stxr` 操作 `mCount`），在偏移 `0x4` 处读取 `mFenceFd`。
     - 在 Android 12 上游提交 `d430202b0a` 与 `4d48f9092b` 中，为了单元测试打桩引入 `MockFence`，将 `~Fence()`、`getSignalTime()` 与 `getStatus()` 改为了虚函数。这导致 `Fence` 对象头部（偏移 `0x0`）被插入了 8 字节的虚表指针 `vptr`，`mCount` 被推挤到偏移 `0x8`。
     - 当 `libimsmmpf.lge.so` 对 `Fence` 对象执行内联的 `sp<Fence>::operator=` 时，其原子加减指令实际修改了 `vptr` 的低 32 位（使其增加了 1，变成了非 4 字节对齐的奇数地址 `0x...989b`）。当随后 `libgui.so` 执行 `mSlots[slot].mFence->getStatus()` 虚函数调用时，CPU 试图跳转到未对齐的异常地址，瞬间触发 `SIGBUS (BUS_ADRALN)`。
  5. **级联挂断机制**：
     - 上述崩溃发生后，`com.lge.ims` 进程瞬间终止，AOSP Telephony 监听到 `LGImsService` Binder 断开，`ImsPhoneCallTracker` 执行 `hangupAllOngoingConnections(cause=14)`，将正在振铃的呼叫在短时间内本地强制断开。
- **解决方式**：
  1. **恢复 `IGraphicBufferConsumer` 虚表结构与 Binder 接口声明 ([frameworks/native/libs/gui/include/gui/IGraphicBufferConsumer.h](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/gui/include/gui/IGraphicBufferConsumer.h))**：
     - 恢复 `IGraphicBufferConsumer` 继承自 `IInterface`（`DECLARE_META_INTERFACE(GraphicBufferConsumer)`）以及 `BnGraphicBufferConsumer` 声明，使类的主虚表布局与 Android 10 原厂库预期保持一致。
     - 将 Android 15 新增的 `getReleasedBuffersExtended`、`allowUnlimitedSlots` 与 `setMaxAcquiredBufferCount(int, std::optional<OnBufferReleasedCallback>)` 移至虚函数表末尾（`dumpState` 之后），彻底避免打乱既有虚函数（`setMaxAcquiredBufferCount(int)`、`setConsumerName` 等）的偏移量。
  2. **恢复实现类绑定与构建编译源 ([frameworks/native/libs/gui/include/gui/BufferQueueConsumer.h](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/gui/include/gui/BufferQueueConsumer.h) / [frameworks/native/libs/gui/Android.bp](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/gui/Android.bp) / `frameworks/native/libs/gui/IGraphicBufferConsumer.cpp` / [frameworks/native/libs/gui/include/gui/mock/GraphicBufferConsumer.h](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/gui/include/gui/mock/GraphicBufferConsumer.h))**：
     - `BufferQueueConsumer` 恢复继承自 `BnGraphicBufferConsumer`。
     - 补全 `IGraphicBufferConsumer.cpp`，实现 `IMPLEMENT_META_INTERFACE` 与 `BnGraphicBufferConsumer::onTransact`，并在 `Android.bp` 的 `libgui_sources` 中重新包含该编译文件。
  3. **恢复 `BufferItem` 内存字段布局与尺寸对齐 Android 10 原厂 ABI ([frameworks/native/libs/gui/include/gui/BufferItem.h](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/gui/include/gui/BufferItem.h) / [frameworks/native/libs/gui/BufferItem.cpp](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/gui/BufferItem.cpp) / [frameworks/native/libs/gui/BufferQueueProducer.cpp](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/gui/BufferQueueProducer.cpp) / [frameworks/native/libs/gui/BLASTBufferQueue.cpp](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/gui/BLASTBufferQueue.cpp))**：
     - 移除 `BufferItem` 中的 `mPictureProfileHandle` 扩展成员，确保 64 位下 `sizeof(BufferItem)` 恒等于 280 字节（`0x118`）、32 位下恒等于 232 字节（`0xe8`），并添加条件编译静态断言保护。
     - 结构体内部各字段布局（`mHdrMetadata` 终止于 `+0x98`，`mFrameNumber` 位于 `+0x98`，`mSurfaceDamage` 位于 `+0xa8`，`mApi` 终止于 `+0x118`）完全与 Android 10 二进制对齐，消除栈破坏以及 `Region::operator=` 野指针解引用风险。
  4. **恢复 `android::Fence` 无虚函数的紧凑 POD/LightRefBase 原厂 ABI 布局 ([frameworks/native/libs/ui/include/ui/Fence.h](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/ui/include/ui/Fence.h) / [frameworks/native/libs/ui/include_mock/ui/MockFence.h](https://github.com/crdroidandroid/android_frameworks_native/blob/16.0/libs/ui/include_mock/ui/MockFence.h))**：
     - 移除 `Fence` 类中的 `virtual` 关键字（析构函数、`getSignalTime`、`getStatus` 均恢复为普通成员函数），使 `Fence` 首部（偏移 `0x0`）直接为 `LightRefBase` 的 `mCount`，偏移 `0x4` 为 `mFenceFd`。
     - 添加 `static_assert(sizeof(Fence) == 8, "sizeof(Fence) must be 8 bytes")` 静态断言，确保尺寸与内存布局恒定为 8 字节，彻底消除 `sp<Fence>` 内联引用计数操作对虚表指针的踩踏。

---

### 问题 31：运营商视频通话（ViLTE）呼出接通前（振铃期间）本地预览画面冻结卡住

- **现象**：
  在发起运营商 VoLTE 视频通话（ViLTE）时，呼出后本地摄像头正常启动并显示实时预览；1~2 秒后对端开始响铃，此时本地预览画面瞬间卡死定格在最后一帧。在此状态下持续等待直至对方接听（通话状态变为 ACTIVE），画面瞬间恢复正常动态推流，双方视频通话功能正常；若对方未接听则本地画面一直卡死至挂断。日志记录位于 `logcat44.log`。
- **根因分析**：
  1. **呼叫状态转换与媒体会话分阶段初始化时序**：
     - 呼叫发起初期，Dialer 配置 `setPreviewSurface`，IMS 原生相机服务启动本地预览流（`CAM_START_DEV`，`ctx_id 4`）。
     - 基带与网络完成 SIP 183 Session Progress（SDP 协商），确定视频分辨率（480x640），IMS 媒体引擎创建 OMX 硬件视频编码器实例（`msm_vidc`）并将相机切换为录制推流准备模式（`CAM_START_DEV`，`ctx_id 5`）。
     - 随后网络返回 SIP 180 Ringing（对端振铃），Telecom 触发回铃音播放（`InCallTonePlayer toneType=23`），底层 `VideoMediaSession` 收到状态变更通知。
  2. **`libims.lge.so` 专有平台类型判定与 AOSP 行为分流**：
     - 在 `libims.lge.so` 的 `VideoMediaSession::StatePREVIEW_StopCmd` 与 `StatePREVIEW_StartCmd` 中，针对不同系统平台架构进行了逻辑分流：当 `AndroidUtil::GetPlatformType()` 识别为 `2`（`lamplite`）或 `3`（`lamp_aospx`，专用于 AOSP / Android One 机型的适配路径）时，底层在执行 `StopCmd` 时会检查会话确认状态（`m_bConfirmedSession`）。由于在振铃阶段呼叫尚未被对端接听（`!m_bConfirmedSession`），此时底层会显式跳过 `StopCmd` 操作（日志输出 `VideoMediaSession::StatePREVIEW_StopCmd() - SessionID[%lx] - skip`），维持本地摄像头预览持续运行。
     - 在原生 AOSP / crDroid 环境中，系统并未定义专有厂商属性 `ro.vendor.lge.platform.type` 与 `ro.vendor.lge.product.type`（或原厂属性为 `lamp` / `generic`），且受 SELinux 策略隔离拦截，导致 `AndroidUtil::InitializeReadOnlyProperties` 无法匹配 `lamplite` 或 `aospx`，平台类型回退为 `0`（未识别平台，落入 LG 原生 UX 逻辑分支）。
  3. **非 AOSP 分支误触发相机关闭流程**：
     - 在原生 LG 分支下，振铃状态被当作前台预览中断事件，`VideoMediaSession::StatePREVIEW_StopCmd` 未校验 `m_bConfirmedSession` 即直接调用 `StopCmd`，执行 `CAM_STOP_DEV` 并关闭硬件视频实例（`msm_vidc: Closed video instance`）。
     - 由于相机节点与渲染管线被强制关闭，Dialer 的预览 Surface 保留了最后一帧静态画面，造成本地预览冻结卡死。
     - 当对端接听（SIP 200 OK，Telecom 状态转为 `ACTIVE`）时，Dialer 再次下发 `setCamera` 与 `setPreviewSurface`，触发重新分配相机实例（`ctx_id 6`），画面才恢复动态。
- **解决方式**：
  1. **修补 `libims.lge.so` 平台识别与会话状态处理逻辑 ([vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 在 `AndroidUtil::InitializeReadOnlyProperties`（偏移 `0x6bdc44`）中直接无条件跳转至平台类型设置指令（`b 0x6bdc90`），将内部平台类型字段 `[x19, #0x24]` 置为 `3`（`lamp_aospx`）。
     - 在 `AndroidUtil::GetPlatformType()` 及其非虚 Thunk（偏移 `0x6be050` 与 `0x6be05c`）中将指令替换为 `mov w0, #3; ret`，确保所有外部调用均恒定返回 AOSP 平台类型。
     - 在 `VideoMediaSession::StatePREVIEW_StartCmd`（偏移 `0xbd8fe8`）中配置无条件跳转 `b 0xbd900c`，直接进入会话确认状态检查，在对端接听前不提前切入推流状态。
     - 在 `VideoMediaSession::StatePREVIEW_StopCmd`（偏移 `0xbd9358`）中配置无条件跳转 `b 0xbd937c`，直接进入会话确认状态检查，在呼出振铃阶段（未接通状态下）强制跳过停止预览命令，保持相机传感器与编码推流表面持续工作。
  2. **部署与即时生效**：
     - 同步更新预置动态库至 `vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so`。
     - 无需重新全量编译刷机，可直接使用 ADB 将共享库推送至 `/system_ext/lib64/libims.lge.so`，并杀死 `com.lge.ims` 进程触发重载生效。

---

### 问题 32：单 SIM 卡机型（如 LM-G710ULM）启动 VoLTE 时 `com.lge.ims` 发生 `NoSuchMethodError: setCellInfoListRate(I)V` 崩溃循环导致无法通话

- **现象**：
  单 SIM 卡机型（如北美版 LM-G710ULM，`ro.boot.vendor.lge.sim_num=1`）插入中国电信 SIM 卡后，系统设置中存在 VoLTE 开关，但拨打电话时瞬间呼叫失败（自动挂断）。
  分析用户日志（`volte_logcat.txt`）发现，SIM 卡就绪后 `com.lge.ims` 进程以高频持续发生未捕获异常崩溃与重启（一分钟内崩溃多达 50 余次），异常堆栈为：
  ```
  java.lang.NoSuchMethodError: No virtual method setCellInfoListRate(I)V in class Landroid/telephony/TelephonyManager; or its super classes (declaration of 'android.telephony.TelephonyManager' appears in /system/framework/framework.jar)
      at com.lge.ims.common.agents.CellInfoAgent.setListener(CellInfoAgent.java:362)
      at com.lge.ims.common.agents.CellInfoAgent.startTrackingCellInfo(CellInfoAgent.java:193)
      at com.lge.ims.service.VoLteServiceGlobal.initOperatorSpecificApp(VoLteServiceGlobal.java:1257)
      at com.lge.ims.service.VoLteServiceGlobal.handleSimLoaded(VoLteServiceGlobal.java:1016)
  ```
  由于 `com.lge.ims` 进程陷入崩溃重启循环，IMS 堆栈与 SIP 注册流程始终无法初始化；而中国电信 2G/3G（CDMA 1X/EVDO）网络已清频退网，电路域处于断开状态（`STATE_OUT_OF_SERVICE`），无法回落 CS 域发起呼叫，导致拨号直接失败（`DisconnectCause.OUT_OF_SERVICE`）。
- **根因分析**：
  1. **AOSP 原生隐藏 API 移除**：
     - 在早期 Android 版本中，`TelephonyManager` 包含隐藏 API `setCellInfoListRate(int rateInMillis)`。
     - 在高版本 Android 平台中，该无 `subId` 的单参数版本方法已被从框架层移除。
  2. **LG IMS 架构对单多卡机型调用的不对称分支**：
     - 在 `Ims6.apk` 中的 `com.lge.ims.common.agents.CellInfoAgent` 内，基站信息监听生命周期管理函数（`setListener` 与 `removeListener`）在设置基站刷新率时，会调用 `MSimUtils.isMultiSimEnabled()` 判断是否为多卡设备。
     - 多卡设备分支（`MSimUtils.isMultiSimEnabled() == true`）统一调用内部私有方法 `CellInfoAgent.this.setCellInfoListRate(int rateInMillis)`，该方法通过 `ImsPhoneProxyManager.getInstance().getPhoneProxy(mSlotId).setCellInfoListRate(rateInMillis)` 使用 AIDL `ILGImsPhoneProxy` 代理将调用转发至电话服务，具备完备的 Binder 隔离与容错机制。
     - 单卡设备分支（`MSimUtils.isMultiSimEnabled() == false`）绕过了内部代理机制，直接在 `TelephonyManager` 实例上执行 `invoke-virtual {v0, v3}, Landroid/telephony/TelephonyManager;->setCellInfoListRate:(I)V`。
  3. **单卡设备运行时直接抛出 `NoSuchMethodError` 并引发循环崩溃**：
     - 在单卡机型（`ro.boot.vendor.lge.sim_num=1`）上运行时，`MSimUtils.isMultiSimEnabled()` 返回 `false`，代码走入单卡分支，触发调用 `TelephonyManager.setCellInfoListRate(int)`。
     - 虚拟机因方法缺失抛出 `java.lang.NoSuchMethodError`，导致 `com.lge.ims` 进程立即崩溃。ActivityManager 随后重新拉起该常驻特权服务，服务再次加载 SIM 状态并重试初始化，形成崩溃死循环。
- **解决方式**：
  1. **修补 `Ims6.apk` 字节码指令 ([vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 反编译 `Ims6.apk` 中包含 `CellInfoAgent` 的 `classes.dex`。
     - 在 `com/lge/ims/common/agents/CellInfoAgent.smali` 中定位 `removeListener` 与 `setListener` 两个方法中的单卡调用指令：
       ```smali
       invoke-virtual {v0, v3}, Landroid/telephony/TelephonyManager;->setCellInfoListRate(I)V
       ```
     - 将其统一替换为调用内部代理路由方法：
       ```smali
       invoke-direct {p0, v3}, Lcom/lge/ims/common/agents/CellInfoAgent;->setCellInfoListRate(I)V
       ```
     - 使得单卡设备与多卡设备一致，通过 `ImsPhoneProxyManager.getInstance().getPhoneProxy(mSlotId)`（单卡机型 `mSlotId=0`）借助内部电话代理转发基站刷新率设置，规避对 `TelephonyManager` 不存在的隐藏方法的直接调用。
     - 重新组装并以未压缩存储格式（`stored/uncompressed`）替换 `classes.dex`，使用 `zipalign -p 4` 保证 4 字节边界对齐。
  2. **部署与即时生效**：
     - 更新预置 APK 至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。
     - 无需重新全量编译刷机，可直接使用 ADB 将 `Ims6.apk` 推送至 `/system_ext/priv-app/Ims6/Ims6.apk`，重启运行时或杀死 `com.lge.ims` 进程触发重载生效。

---

### 问题 33：单 SIM 卡机型拨打 VoLTE 电话接通后完全无声音（静音）且状态栏无 VoLTE / HD 图标

- **现象**：
  单 SIM 卡机型（如 LM-G710ULM，`ro.boot.vendor.lge.sim_num=1`）在修复 `Ims6.apk` 崩溃后成功注册 VoLTE 并出现 VoLTE 开关，但用户反馈存在两个问题：
  1. 状态栏未显示 VoLTE / HD 图标（但通话界面 InCallUI 正常显示 HD 高清语音标识）。
  2. 拨打 VoLTE 电话（如电信 10000 号）时，仅能听到一声本地回铃音（“嘀”的一声），通话一旦接通（收到 SIP `200 OK` 协商出 AMR 语音编码），回铃音停止，随后通话全程陷入完全静音，无法听到对端声音且对端也无法听到本地声音。日志确认 Audio HAL 正常开启 `voicemmode1-call`（session 5，`vsid=0x11c05000`）并完成 PCM 通道与听筒（`voice-handset`）路由，但基带与网络之间无 RTP 语音数据交互。
- **根因分析**：
  1. **状态栏 HD 图标机制（AOSP 与 LG 原厂差异）**：
     - LG 原厂固件在系统框架 `config_statusBarIcons` 与 `SystemUI` 中预留了 `"volte"` 专用状态栏图标槽位，由 `com.lge.ims` 通过 `mStatusBarManager.setIcon("volte", ...)` 直接控制图标显隐。
     - 原生 AOSP 规范中，`config_statusBarIcons` 并不包含 `"volte"` 图标槽位，底层 `StatusBarManagerService` 收到厂商应用对未知 slot 的 `setIcon` 请求会直接忽略；原生 AOSP 将 HD 状态展示移至通话应用（Dialer / InCallUI）内（根据 `Call.Details.PROPERTY_HIGH_DEF_AUDIO` 即日志中的 `prop=[ HD]` 显示高清语音徽标）。
     - 第三方 ROM（如 crDroid 等）若提供状态栏 VoLTE 图标开关，其依赖 AOSP 原生 Telephony 框架内部状态或自定义配置，与 LG 闭源 IMS 应用私有的 `StatusBarManager` 调用相互独立。
  2. **高通基带 MMPF 媒体卡槽索引（1-based Indexing）与单卡分支缺陷**：
     - 在 `libims.lge.so` 中，`AudioAdaptor::SetMMPFNetworkProperty`（偏移 `0xb8d698`）和 `AudioAdaptor::IsGettingSocketInterfaceID`（偏移 `0xb8cb34`）负责为高通媒体数据包过滤器（MMPF, Media Packet Filter）配置网络属性与套接字接口。
     - 高通 SDM845 基带芯片固件要求 MMPF 协议中的 SIM 卡槽编号使用 1 基准索引（1-based index：SIM 1 对应卡槽 ID `1`，SIM 2 对应卡槽 ID `2`；卡槽 ID `0` 代表未绑定/无效卡槽）。
     - 在 `AudioAdaptor` 内部，只有当 `SystemConfig::IsMultiImsEnabled()` 返回真值时，才会执行分支计算 `nSlot_ID = slotId + 1`（单卡机型 `slotId = 0`，故计算后为 `1`）；若其返回假值，则 `nSlot_ID` 保留为默认值 `0`。
     - 当 `SystemConfig::IsMultiImsEnabled()` 依赖 `SystemConfig::IsMultiSimEnabled()` 判定时，单 SIM 卡机型上 `IsMultiSimEnabled()` 返回 `0`（`false`），导致单卡机型下发至 MMPF 的 `nSlot_ID` 始终为 `0`。
     - 高通基带收到无效的 `nSlot_ID = 0` 后，无法将该语音 RTP 会话与当前 SIM 1 的 IMS 专用承载（QCI 1）绑定，导致基带 DSP 与网络侧之间的 RTP 数据收发完全中断。拨号初期本地播放的回铃音由 Android Telecom `InCallTonePlayer` 本地合成（用户听到的“嘀”声），一旦收到 SIP `200 OK`，Telecom 停止本地回铃音，而网络侧语音数据又因 MMPF 绑卡失败无法进入 DSP，造成通话接通后彻底静音。
- **解决方式**：
  1. **修补 `libims.lge.so` 卡槽多媒体使能逻辑 ([vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so))**：
     - 修改 `SystemConfig::IsMultiImsEnabled()`（文件偏移 `0x6d3814`）与 `SystemConfig::IsMultiLteEnabled()`（文件偏移 `0x6d3858`）：
       ```arm64
       bti c
       mov w0, #1
       ret
       ```
     - 机器码为 `\x5f\x24\x03\xd5\x20\x00\x80\x52\xc0\x03\x5f\xd6`（剩余空间填充 `nop`）。
     - 使 `IsMultiImsEnabled()` 与 `IsMultiLteEnabled()` 无论在单卡还是双卡机型上均恒定返回 `1`：
       - 单卡机型（`slotId = 0`）：`AudioAdaptor` 统一计算得到 `nSlot_ID = 0 + 1 = 1`，基带 MMPF 成功绑定 SIM 1 媒体承载，语音双向通路恢复；`SendAudioCalTypeInfo` 匹配 `slotId = 0` 正确加载 SIM 1 音频校准参数 `VOICEMMODE1_VSID`（`0x11c05000`）。
       - 双卡机型（`slotId = 0` / `1`）：分别计算得到 `nSlot_ID = 1` 与 `nSlot_ID = 2`，对应加载 `VOICEMMODE1_VSID` 与 `VOICEMMODE2_VSID`，双卡功能保持完备。
  2. **部署与即时生效**：
     - 更新预置动态库至 `vendor/lge/sdm845-common/proprietary/system_ext/lib64/libims.lge.so`。
     - 无需重新全量编译刷机，可直接使用 ADB 将共享库推送至 `/system_ext/lib64/libims.lge.so`，并杀死 `com.lge.ims` 进程触发重载生效。

---

### 问题 34：非内置运营商 SIM 卡（如巴基斯坦 41006、越南 45201 等）因未命中白名单被拦截禁用（`setProhibited`）导致 VoLTE 开关消失与注册中断

- **现象**：
  在插入未预先内置在 LG 运营商数据库中的国际运营商 SIM 卡（例如巴基斯坦 Telenor `41006`、越南 Viettel `45201` 等）时：
  1. 系统“设置 -> 网络和互联网 -> SIM 卡”中完全不显示 VoLTE 开关。
  2. 状态栏与通话界面均无 HD / VoLTE 标识，无法向运营商基站发起 IMS 注册，通话被迫回落至 3G/2G CS 电路域或无法接通。
- **根因分析**：
  1. **运营商匹配与数据库检索缺失**：
     - `Ims6.apk` 内置的 `SmartConfiguration.xml` 维护了出厂受支持运营商的 MCC/MNC、NTCode 以及 TOTC 映射。
     - 当插入未知运营商的 SIM 卡时，`SIMOperatorDetector.decideOperator` 在 `operator_list` 数据表中查询不到对应项。
  2. **白名单阻断惩罚（`checkProhibiting` / `setProhibited`）**：
     - `SIMOperatorDetector` 在运营商未命中时调用 `checkProhibiting2` 方法。
     - 由于未知运营商无法匹配 `service_acceptance_list` 白名单，代码触发 `setProhibited(slotId, true)` 将当前卡槽强行置为受限状态。
     - 随后 `updateServices` 检测到 `isProhibited(slotId) == true`，将 `bVoLTE`、`bVT`、`bVoWiFi` 全部强制置为 `0`，并执行 `disableSupportService` 彻底关闭 IMS 协议栈，导致 Android 框架层判定当前网络不支持 VoLTE 并隐藏设置开关。
  3. **未知策略回退缺失**：
     - 未知运营商在 `setUnknownPolicy` 中未能自动关联有效的 3GPP 标准 VoLTE 策略，导致配置加载中断。
- **解决方式**：
  1. **Smali 字节码解禁与通用策略回退 ([vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - **白名单阻断判定彻底清除**：
       在 `com.lge.ims.app.SIMOperatorDetector` 中：
       - 将 `isProhibited(I)Z` 修改为直接返回 `false`（`const/4 v0, 0x0; return v0;`）。
       - 将 `setProhibited(IZ)V`、`checkProhibiting(I)V`、`checkProhibiting2(I)V` 方法实现均清空为直接返回（`return-void`），彻底移除对未识别 SIM 卡的黑名单拦截。
     - **未识别运营商通用 3GPP OPEN 策略兜底与精准映射**：
       在 `SmartConfiguration.xml` 中为已知国际运营商（如巴基斯坦 Telenor `41006`）配置精准映射指向对应成熟核心网策略（如 `TELE/BG`）。对于未在数据库显式预置的未知运营商，`SIMOperatorDetector.setUnknownPolicy` 自动回退绑定通用开放策略（`operator = "OPEN"`, `country = "NA"`），由 `ConfigXMLLoader` 加载重构后的通用标准 3GPP 模板 `configuration.OPEN.NA.xml` 与 `media.OPEN.NA.xml`。模板内清空硬编码域名与身份参数（`subscriber_0_home_domain_name = ""`），启用动态 3GPP 规范域名拼接（`ims.mnc<MNC>.mcc<MCC>.3gppnetwork.org`），配置 `admin_pcscf = "PCO"` 并采用标准 SIP 特性标志（`0x16080000`）与标准音频编码。针对不支持 SIP Precondition 协商的核心网（如中兴 IMS 核心网），会话参数配置为 `bPR_Answer = 1`、`LGE_FEATURE_SDP_PRECONDITION = 0` 及 `nUETIMER_QOS_FORCE_FAKE = 2`，在收到 PRACK 确认后立即触发 `180 Ringing` 与 Telecom 来电振铃，避免等待网络 UPDATE 超时导致来电回退 2G CSFB。
  2. **CarrierConfig 全局使能配合**：
     - 借助 `device/lge/sdm845-common/overlay/packages/apps/CarrierConfig/res/xml/vendor.xml` 中无限定条件的全局根 `<carrier_config>`，保证 Android 框架对全网所有运营商均默认透传并展示 VoLTE 开关。
  3. **部署与即时生效**：
     - 更新预置 APK 至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。
     - 无需重新全量编译刷机，可直接使用 ADB 将 `Ims6.apk` 推送至 `/system_ext/priv-app/Ims6/Ims6.apk`，重启运行时或杀死 `com.lge.ims` 进程触发重载生效。

---

### 问题 35：双卡机型在 LineageOS 23.2 上 `com.lge.ims` 因 `SubscriptionManager.getSimStateForSlotIndex` 缺失崩溃循环导致 VoLTE 不可用

- **现象**：
  双卡机型（如 `LM-G710EAW`，`ro.boot.vendor.lge.sim_num=2`、`persist.radio.multisim.config=dsds`）在仅插入卡槽 1 SIM 卡的情况下运行 LineageOS 23.2（Android 16），蜂窝网络正常驻留 LTE（`mVopsSupport = 2`），但 `com.lge.ims` 进程持续崩溃并被系统反复拉起，异常堆栈为：
  ```text
  java.lang.NoSuchMethodError: No static method getSimStateForSlotIndex(I)I in class Landroid/telephony/SubscriptionManager; or its super classes (declaration of 'android.telephony.SubscriptionManager' appears in /system/framework/framework.jar!classes4.dex)
      at com.lge.ims.common.util.LGExtApi$Uicc.getSimState(LGExtApi.java:290)
      at com.lge.ims.app.IMSManager.getSimState(IMSManager.java:1721)
      at com.lge.ims.app.IMSManager.doSimStateChangedForOtherSlots(IMSManager.java:1124)
      at com.lge.ims.app.IMSManager.handleSIMChangedInfo(IMSManager.java:292)
  ```
  IMS 协议栈无法完成初始化与 SIP 注册，系统设置中不显示“4G 通话 / VoLTE”开关。
- **根因分析**：
  1. **AOSP 接口迁移与 LineageOS 框架差异**：
     - AOSP 将 `getSimStateForSlotIndex(int)` 从 `android.telephony.SubscriptionManager` 迁移至 `android.telephony.TelephonyManager`，`SubscriptionManager` 中的静态包装方法不再存在。
     - crDroid 的 `frameworks/base` 携带兼容补丁（`Restore getSimStateForSlotIndex in SubscriptionManager`），保留了该静态包装方法，因此共享相同设备树与预置组件的 crDroid 构建不会触发该异常；LineageOS 23.2 的 `frameworks/base` 未包含该包装方法。
     - `TelephonyManager.getSimStateForSlotIndex(int)` 在 AOSP / LineageOS 框架中持续存在，返回的 SIM 状态常量与 LG IMS 期望的原始状态值一致；`Ims6.apk` 使用 platform 证书签名，不受隐藏 API 限制。
  2. **仅双卡硬件触发该调用路径**：
     - LG IMS 在 `IMSManager.doSimStateChangedForOtherSlots` 中遍历其他卡槽并调用 `LGExtApi$Uicc.getSimState`；单卡机型（`ro.boot.vendor.lge.sim_num=1`）没有其他卡槽，不会进入该路径。
     - 双卡机型即使仅插入一张 SIM 卡，`getOtherSlotIds` 仍返回 `[1]` 并查询卡槽 1 状态，因此在 `SIM_LOADED` 等状态变化事件处理时立即抛出 `NoSuchMethodError`。
  3. **SELinux 日志说明**：
     - `com.lge.ims` 读取 `vendor_lge_misc_prop` 的审计拒绝以及 `ipsecd` 对 `/system/bin/ip` 的 `execute_no_trans` 拒绝为既有策略现象，不导致 `NoSuchMethodError` 崩溃，也不阻断 IMS 初始化。
- **解决方式**：
  1. **修补 `Ims6.apk` 字节码调用目标 ([vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk))**：
     - 反编译 `classes.dex`，在 `com/lge/ims/common/util/LGExtApi$Uicc.smali` 的 `getSimState(I)Ljava/lang/String;` 方法中将：
       ```smali
       invoke-static {p0}, Landroid/telephony/SubscriptionManager;->getSimStateForSlotIndex(I)I
       ```
       替换为：
       ```smali
       invoke-static {p0}, Landroid/telephony/TelephonyManager;->getSimStateForSlotIndex(I)I
       ```
     - 直接调用 AOSP 标准迁移后的 `TelephonyManager` 静态方法，使预置 APK 不再依赖框架层的 `SubscriptionManager` 兼容包装方法，兼容 LineageOS 23.2 与 crDroid 两种框架。
     - 重新组装 `classes.dex`，以未压缩存储格式（`stored/uncompressed`）替换原条目，使用 `zipalign -p 4` 对齐后使用 platform 私钥签名。
  2. **部署与即时生效**：
     - 更新预置 APK 至 `vendor/lge/sdm845-common/proprietary/system_ext/priv-app/Ims6/Ims6.apk`。
     - 无需重新全量编译刷机，可直接使用 ADB 将 `Ims6.apk` 推送至 `/system_ext/priv-app/Ims6/Ims6.apk`，重启运行时或杀死 `com.lge.ims` 进程触发重载生效。

---

### 问题 36：VoLTE 来电无振铃/无法接听（MT 呼叫卡在 QoS Precondition 等待，状态机不进入 `ALERTING`）

- **现象**：
  插入印度 Airtel SIM 卡（MCC/MNC `40492` → `SIMOperatorDetector` 识别为 `operator=ARTL, country=IN`）时，VoLTE 去电正常，但 VoLTE 来电无振铃且无法接听：
  - 主叫侧 `INVITE` 正常到达，本机依次回复 `183 Session Progress`、响应 `PRACK` 的 `200 OK`，随后本机不发起 180 Ringing，也不弹出系统来电界面。
  - 主叫等待约 21~28 秒后发送 `CANCEL`，本机回复 `487 Request Terminated`。
  - 本机日志仅出现 `UCSession::SendIncomingCallInfo` → Java `UCApp` `MSG[1104]`（`SendIncomingCallInfo`），全程没有 `SendIncomingSession` / `MSG[1103]`、`getPendingSession`、`ImsCallSessionImpl` 创建或 `IncomingCall :: callId` 日志，也没有 Telecom / InCallUI 活动。
  - 本机原生 IMS 侧关键日志：
    ```text
    GetLocalFeatures : Option[0] [1f]
    IsLocalSupportedFeature : [4][TRUE]
    SDPPreconditionHelper::IsPreconditionIncludedInSDP : FALSE
    GlobalEarlySession::StatePROVISION_SSPrackReceived
    QoSPreconditionManager::IsQoSEnabled : audio[FALSE] video[TRUE] text[TRUE]
    UCSessionCommonConfig::GetTimeQosWait : Option[0] [10]
    QoSTimer::StartQoSTimer : duration[10000]
    ... 10 秒后 ...
    QoSPreconditionManager::NotifyReserveFailedByQoSTimerExpired : audio
    GlobalEarlySession::QoSReserveFailed : [0]
    GlobalUCSession::HandleQoSInactive : ignore inactive
    ```
  - 原厂 `LM-G710EMW 30g` 固件中的 `Ims6.apk` 的 `assets/Configuration/ARTL/IN/configuration.ARTL.IN.xml` 与本项目预置的 `ARTL/IN` 配置在关键参数上一致（`LGE_FEATURE_SDP_PRECONDITION=1`、`nLocalFeature=31`、`nUETIMER_QOS_WAIT=10`、`nUETIMER_QOS_FORCE_FAKE=0`、`bPR_Answer=1`），原厂 Android 10 系统上 VoLTE 来电正常。

- **根因分析**：
  1. **MT 状态机的 QoS Precondition 分支**：
     在 `libims.lge.so` 的 `GlobalEarlySession::StatePROVISION_SSPrackReceived`（偏移 `0xe43e74`）中，收到 PRACK 200 OK 后：
     - 若 `IsLocalSupportedFeature(4)` 为 `false`（本地特性掩码清除 bit 2，即 `nLocalFeature & 4 == 0`），直接调用 `EarlySession::SendAlertingToListn()` 并切换状态至 `ALERTING`，随后触发 `UCSession::StateRINGING_Alerting` → `UCSession::SendIncomingSession()` → Java `UCApp` `MSG[1103]` → 创建 `ImsCallSessionImpl` 并通知 Telephony/Telecom 振铃。
     - 若 `IsLocalSupportedFeature(4)` 为 `true`（如 `ARTL/IN` 的 `nLocalFeature=31`），则必须先满足 `QoSPreconditionManager::IsQoSEnabled()` 才调用 `SendAlertingToListn()`。在远端 INVITE SDP 不含 precondition 属性（`IsPreconditionIncludedInSDP : FALSE`）且本地尚未收到 QoS 就绪状态时，`IsQoSEnabled()` 对音频媒体返回 `false`，`ALERTING` 转换被跳过。
     - 之后 10 秒 `QoSTimer` 超时进入 `QoSReserveFailed` → `Control(1)` → `HandleQoSInactive`；由于 SDP 中无 precondition，`GlobalUCQoSInfoHandler::IsRequired()` 返回 `false`，该超时被 `ignore inactive` 忽略，会话永久停留在 `PROVISION` 状态，直到主叫 `CANCEL`。
  2. **QoS 就绪状态的传递链路**：
     `GlobalEarlySession` 等待的本地 QoS 状态由 LG 专有 QMI/HIDL 通知链路提供：
     ```text
     modem QCI 1 专用承载 QMI QOS indication
       → vendor.lge.hardware.lgdata@1.1-service（lgdatavendorlib.so / lge_qcci_data.so）
       → HIDL ILgDataCallback::dataQosChangedInd
       → lgdataservice (product.lge.data.server)
       → broadcast com.lge.internal.telephony.qos-changed
       → com.lge.ims: QoSInfoAgent
       → 原生 QoS_NotifyStateChanged / QoSPreconditionManager 状态更新
     ```
  3. **`hal_lgdata_default` SELinux 策略缺失 QMI socket 权限**：
     - `hardware/lge/sepolicy/vendor/hal_lgdata_default.te` 仅授予 `allow hal_lgdata_default self:qipcrtr_socket create;`，`device/lge/sdm845-common/sepolicy/vendor/hal_lgdata_default.te` 仅授予 `allow hal_lgdata_default self:socket create;`，缺少 QMI CCI 客户端所需的 socket 读写/绑定/连接权限以及 socket ioctl 扩展权限。
     - 开发机日志 logcat48.log 中记录到 52 条被拒绝的 QMI ioctl：
       ```text
       avc: denied { ioctl } for comm="HwBinder:1252_1" path="socket:[...]" dev="sockfs"
         ioctlcmd=0xc304 scontext=u:r:hal_lgdata_default:s0
         tcontext=u:r:hal_lgdata_default:s0 tclass=socket permissive=0
       avc: denied { ioctl } for comm="HwBinder:1252_1" path="socket:[...]" dev="sockfs"
         ioctlcmd=0xc302 scontext=u:r:hal_lgdata_default:s0
         tcontext=u:r:hal_lgdata_default:s0 tclass=socket permissive=0
       ```
       其中 `0xc302` 为 `IPC_ROUTER_IOCTL_LOOKUP_SERVER`，`0xc304` 为 `IPC_ROUTER_IOCTL_BIND_CONTROL_PORT`。
     - 由于 ioctl 被 SELinux 拒绝，`vendor.lge.hardware.lgdata@1.1-service` 中的 QMI QOS 客户端初始化与 QMI 服务查找均失败，始终无法收到 modem 的 `QMI_QOS_FLOW_ACTIVATED` 指示，也不会触发 `dataQosChangedInd` 回调；`lgdataservice` 因而不广播 `com.lge.internal.telephony.qos-changed`，`QoSInfoAgent` 与原生 precondition 状态始终不更新，`IsQoSEnabled()` 恒为 `false`。
  4. **原厂配置与移植环境差异**：
     原厂 30g `Ims6.apk` 中 `ARTL/IN` 配置与当前预置完全一致，说明该配置本身符合 LG 原厂设计；原厂 Android 10 系统策略放行了 `hal_lgdata_default` 的 QMI socket ioctl，QoS 通知链路正常运行。此前问题 22、34 对全局/中国运营商/`OPEN.NA` 配置关闭 SDP precondition 的改动是在 QoS 通知链路未生效时的兼容兜底；未覆盖的运营商配置（如 `ARTL/IN`）仍保留 `LGE_FEATURE_SDP_PRECONDITION=1` 与 `nLocalFeature` bit 2，因而在 MT 呼叫时触发该问题。
- **解决方式**：
  1. **补全 `hal_lgdata_default` 的 QMI IPC Router 套接字权限 ([hardware/lge/sepolicy/vendor/hal_lgdata_default.te](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/sepolicy/vendor/hal_lgdata_default.te))**：
     ```te
     allow hal_lgdata_default self:qipcrtr_socket create_socket_perms_no_ioctl;
     allow hal_lgdata_default self:socket create_socket_perms_no_ioctl;
     allow hal_lgdata_default self:socket ioctl;
     allowxperm hal_lgdata_default self:socket ioctl msm_sock_ipc_ioctls;
     ```
     - 权限口径与同平台其他 QMI HAL（[hal_soi_default.te](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/sepolicy/vendor/hal_soi_default.te)、[hal_vssims_default.te](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/sepolicy/vendor/hal_vssims_default.te)）保持一致。
     - 移除 [device/lge/sdm845-common/sepolicy/vendor/hal_lgdata_default.te](https://github.com/mirukurusan/android_device_lge_sdm845-common/tree/lineage-23.2/sepolicy/vendor/hal_lgdata_default.te) 中冗余的 `allow hal_lgdata_default self:socket create;`，仅保留 `vendor_dataservice_app` 访问 `hal_lgdata_hwservice` 与双向 Binder 通信规则。
  2. **验证方式**：
     - 重新编译并刷机后，开机日志中不再出现 `scontext=u:r:hal_lgdata_default` 的 `avc: denied { ioctl }`。
     - 来电建立过程中可看到 `QMI_QOS_FLOW_ACTIVATED`（HAL）、`dataQosChangedInd`、`lgdataservice` 的 `Broadcast QoS Information` 以及 `com.lge.ims` 的 `QoSInfoAgent` 状态更新日志。
     - 原厂 `ARTL/IN` 配置下，MT 呼叫在 PRACK 200 OK 后进入 `ALERTING` 并触发 `SendIncomingSession`（MSG 1103）振铃，不再出现 `QoSReserveFailed` / `HandleQoSInactive : ignore inactive`。
  3. **配置维护说明**：
     - 修复该策略后，modem QCI 1 承载通知可正常到达 `com.lge.ims`，各运营商原厂 `configuration.*.xml` 中的 SDP precondition 流程可按原厂语义完成，无需再针对单个运营商修改 `LGE_FEATURE_SDP_PRECONDITION`、`nLocalFeature` 或 QoS 定时器参数。
     - `Ims6.apk` 中此前由问题22、问题34引入的的全局、中国运营商、`OPEN.NA` 与 `TELE.BG` 配置已恢复原厂 SDP precondition 与 QoS 等待参数；未知运营商通用 `OPEN.NA` 模板、运营商映射等非 QoS 兜底改动继续保留。