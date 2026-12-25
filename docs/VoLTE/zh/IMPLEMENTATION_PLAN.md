# LG SDM845 (G7 / V35 / V40) crDroid VoLTE 源码集成实施计划

本文档提供了将 LG Velvet 4G (LM-G910EMW) 的 Android 12 IMS 协议栈原生集成至 crDroid 源码树（AOSP）的端到端实施指南。

---

## 阶段一：环境搭建与固件物料提取

### 1.1 主机构建依赖
- **操作系统与编译环境**：已配置完整的 crDroid / AOSP Android 编译工具链（OpenJDK, Python 3, Android Build Tools, GCC/Clang）。
- **逆向与修补工具**：`smali`/`baksmali` 3.0.9（适配 Android 12+ Dex）。
- **固件解包工具**：`kdztools`（用于解包 LG KDZ 格式）。

### 1.2 固件源物料提取
1. **下载 Velvet 4G 官方固件**：
   - 获取官方固件：`LM-G910EMW` 的 Android 12 KDZ 文件（推荐版本 `G910EMW30L`）。
   - 使用 `kdztools` 提取出 `system.img` 与 `system_ext.img`。
2. **提取原生组件与配置文件**：
   - **Native 守护进程**：
     - `/bin/imsipsecclient`
     - `/bin/imsipsecstarter`
     - `/bin/ipsecd`
     - `/bin/starter`, `/bin/charon`, `/bin/ipsec`, `/bin/stroke`
   - **共享库**：
     - `/lib64/libcharon.so`, `/lib64/libstrongswan.so`, `/lib64/libsimaka.so`
     - `/lib64/LGDataFeature.so`, `/lib64/libLgeProductProperties.so`, `/lib64/libpatchcodeid.so`
     - `/lib64/vendor.lge.hardware.property@2.0.so`
     - `/lib64/libims.lge.so`, `/lib64/libimsmmpf.lge.so`, `/lib64/libimswms.lge.so`
   - **应用层与框架**：
     - `system_ext/priv-app/Ims6/Ims6.apk`
     - `system_ext/priv-app/lgdataservice/lgdataservice.apk`
     - `system_ext/framework/lgdataservice-manager.jar`
     - `system_ext/framework/com.lge.ims.httpTxn.jar`
     - `system_ext/framework/com.lge.wfcsupport.jar`
     - `system_ext/etc/permissions/lgdataservice-manager.xml`
     - `system_ext/etc/permissions/com.lge.ims.httpTxn.xml`
     - `system_ext/etc/permissions/com.lge.wfcsupport.xml`
     - `system_ext/etc/permissions/privapp-permissions-lge-caymanslm-system_ext.xml`
   - **初始化与配置**：
     - `system_ext/etc/init/init.lge.ims.rc`
     - `system_ext/etc/init/init.lge.iwlan.rc`
     - `system_ext/etc/ipsec/` 目录结构及配置（`ipsec.conf`, `strongswan.conf`, `updown_script`）
     - `system_ext/etc/selinux/system_ext_sepolicy.cil` 及对应的 `*_contexts` 文件

---

## 阶段二：应用与 Native 二进制预构建处理

在将物料放入源码树前，需先完成必要的二进制修补与字节码调整。

### 2.1 `ipsecd` 机器码热修补
LG 原厂 `ipsecd` 运行时调用了 LineageOS/crDroid 中未实现的 `vendor.lge.hardware.property@2.0`。执行 Python 脚本对提取出的 `bin/ipsecd` 进行原位机器码替换：
1. 属性 Setter：将函数序言首条指令修改为 `ret`（`c0 03 5f d6`）；
2. 属性 Getter：修改序言指令，直接尾调用 `property_get@plt`。
3. 修补后的二进制保存为 `staging/ipsecd`。

### 2.2 `Ims6.apk` 字节码调整
解包 `Ims6.apk` 并使用 `baksmali` 反汇编：
1. **状态栏图标屏蔽**：
   - 定位 `NotificationService.showVoLTEIndicator()` 方法；
   - 禁用状态栏 VoLTE 图标注册与显示逻辑，仅保留隐藏与状态清理，确保在状态栏不显示 VoLTEIndicator。
2. **来电显示号码保留**：
   - 定位 `ImsCallSessionImpl.setCallInfo()` 方法；
   - 移除关于 `isGoogleNativeCompliant` 的条件跳转，确保来电振铃时的号码属性（`oir`, `cnap`, `oi`, `cna`）在会话更新时不被置空。
3. 重新汇编 `classes.dex`，使用 `zipalign -p 4` 对齐，保存为 `staging/Ims6.apk`（无需手动签名，后续由构建系统完成签名）。

### 2.3 `lgdataservice.apk` 字节码调整
解包 `lgdataservice.apk` 并反汇编：
1. **`PropertyUtils` 桩注入**：
   - 检查 secondary dex 中是否缺失 `com.lge.os.PropertyUtils`；若缺失，注入 Passthrough 桩类以避免 `NoClassDefFoundError`。
2. **QoS 承载通知激活**：
   - 定位 `LGDataRuntimeFeature.<clinit>`；
   - 将 `LGP_DATA_DATACONNECTION_QOS_NOTIFY` 实例化参数强制设为 `true`（`const/4 v1, 0x1`）。
3. 重新对齐并保存为 `staging/lgdataservice.apk`。

---

## 阶段三：Vendor 仓库预编译规则配置

将阶段二处理完毕的组件放置在 `vendor/lge/sdm845-common/proprietary/` 对应子目录下，并在 `vendor/lge/sdm845-common/Android.bp`（或 `Android.mk`）中声明编译构建目标：

### 3.1 声明 Prebuilt APK
```bp
android_app_import {
    name: "Ims6",
    apk: "proprietary/system_ext/priv-app/Ims6/Ims6.apk",
    certificate: "platform",
    privileged: true,
    system_ext_specific: true,
}

android_app_import {
    name: "lgdataservice",
    apk: "proprietary/system_ext/priv-app/lgdataservice/lgdataservice.apk",
    certificate: "platform",
    privileged: true,
    system_ext_specific: true,
}
```

### 3.2 声明 Prebuilt Framework 共享库
```bp
java_import {
    name: "lgdataservice-manager",
    jars: ["proprietary/system_ext/framework/lgdataservice-manager.jar"],
    system_ext_specific: true,
}

java_import {
    name: "com.lge.ims.httpTxn",
    jars: ["proprietary/system_ext/framework/com.lge.ims.httpTxn.jar"],
    system_ext_specific: true,
}
```

### 3.3 声明 Native 二进制与共享库
```bp
cc_prebuilt_binary {
    name: "ipsecd",
    srcs: ["proprietary/system_ext/bin/ipsecd"], // 包含机器码补丁的版本
    system_ext_specific: true,
    strip: { none: true },
}

cc_prebuilt_binary {
    name: "imsipsecclient",
    srcs: ["proprietary/system_ext/bin/imsipsecclient"],
    system_ext_specific: true,
    strip: { none: true },
}

cc_prebuilt_binary {
    name: "imsipsecstarter",
    srcs: ["proprietary/system_ext/bin/imsipsecstarter"],
    system_ext_specific: true,
    strip: { none: true },
}

cc_prebuilt_library_shared {
    name: "LGDataFeature",
    srcs: ["proprietary/system_ext/lib64/LGDataFeature.so"],
    system_ext_specific: true,
    strip: { none: true },
    check_elf_files: false,
}

cc_prebuilt_library_shared {
    name: "libcharon",
    srcs: ["proprietary/system_ext/lib64/libcharon.so"],
    system_ext_specific: true,
    strip: { none: true },
    check_elf_files: false,
}

cc_prebuilt_library_shared {
    name: "libstrongswan",
    srcs: ["proprietary/system_ext/lib64/libstrongswan.so"],
    system_ext_specific: true,
    strip: { none: true },
    check_elf_files: false,
}
```

---

## 阶段四：Device 设备树配置与 SELinux 策略集成

在 `device/lge/sdm845-common/` 中配置集成参数与系统安全规则。

### 4.1 Makefile 打包目标追加
在 `device/lge/sdm845-common/sdm845.mk` 中，将上述组件加入到编译输出列表中：
```makefile
# LG IMS & VoLTE Stack
PRODUCT_PACKAGES += \
    Ims6 \
    lgdataservice \
    lgdataservice-manager \
    com.lge.ims.httpTxn \
    ipsecd \
    imsipsecclient \
    imsipsecstarter \
    LGDataFeature \
    libcharon \
    libstrongswan \
    libshim_lge_ims

# Init scripts and config files
PRODUCT_COPY_FILES += \
    $(LOCAL_PATH)/rootdir/etc/init.lge.ims.rc:$(TARGET_COPY_OUT_SYSTEM_EXT)/etc/init/init.lge.ims.rc \
    $(LOCAL_PATH)/rootdir/etc/init.lge.iwlan.rc:$(TARGET_COPY_OUT_SYSTEM_EXT)/etc/init/init.lge.iwlan.rc
```

### 4.2 Framework 与 CarrierConfig RRO Overlay
1. **指定默认 IMS 服务包**：
   在 `device/lge/sdm845-common/overlay/frameworks/base/core/res/res/values/config.xml` 中配置：
   ```xml
   <resources>
       <!-- 指定 LG IMS 为系统首选 IMS 协议栈提供包 -->
       <string name="config_ims_package" translatable="false">com.lge.ims</string>
   </resources>
   ```
2. **启用 VoLTE 开关可见性**：
   在 `device/lge/sdm845-common/rro_overlays/CarrierConfigOverlay/res/xml/vendor.xml` 中配置：
   ```xml
   <carrier_config>
       <boolean name="editable_enhanced_4g_lte_bool" value="true" />
   </carrier_config>
   ```

### 4.3 SELinux 策略静态编译配置
在 `device/lge/sdm845-common/sepolicy/` 目录下新增 LG IMS 专属策略文件：
1. **类型定义与规则 (`lge_ims.te`)**：
   - 声明 `vendor_dataservice_app`、`imsipsecclient`、`imsipsecstarter`、`ipsecd` 等域类型；
   - 赋予 `imsipsecclient` 与 `vendor_qtelephony` 之间的套接字通讯权限；
   - 赋予 `imsipsecclient` 访问跨 MLS 级别通讯的属性（`mlstrustedsubject`），由于处于源码构建树中，该属性直接参与全局静态编译。
2. **上下文映射文件**：
   - 在 `file_contexts` 中为 `/system_ext/bin/ipsecd`、`/system_ext/bin/imsipsec*` 标记对应执行标签；
   - 在 `service_contexts` 中添加：
     ```text
     com.lge.ims.phone    u:object_r:ims_service:s0
     ```
   - 在 `property_contexts` 中映射 `persist.net.wo.*` 与 `product.lge.data.*` 属性前缀至 `lge_ims_*_prop`。

### 4.4 Native 运行时符号垫片适配 (`libshim_lge_ims`)
在 `device/lge/sdm845-common/shims/` 中实现兼容垫片库：
1. **源码实现 ([libshim_lge_ims.cpp](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/shims/libshim_lge_ims.cpp))**：
   - 导出 `_ZNK7android7String811getPathLeafEv`，提供 `android::String8::getPathLeaf()` 实现。
   - 导出 `_ZN7android19GraphicBufferMapper4lockEPK13native_handlejRKNS_4RectEPPvPiS9_` 及 `_ZN7android19GraphicBufferMapper6unlockEPK13native_handle`，提供 6 参数 `lock` 与单参数 `unlock` 实现。
2. **构建规则 ([Android.bp](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/shims/Android.bp))**：
   - 将 `libshim_lge_ims` 作为 `system_ext` 共享库编译并打包入系统镜像。
3. **注入动态依赖**：
   - 使用 `patchelf --add-needed libshim_lge_ims.so` 为 `libims.lge.so` 与 `libimsmmpf.lge.so` 注入动态链接项，实现无需修改平台系统库的模块级解耦。

---

## 阶段五：Telephony Framework 与内核源码修补

通过修改系统与内核源码，解决状态机挂起与底层 TCP 握手异常问题。

### 5.1 修改 `ImsPhoneCallTracker.java`
- **文件路径**：`frameworks/opt/telephony/src/java/com/android/internal/telephony/imsphone/ImsPhoneCallTracker.java`
- **源码修补**：
  在 `onCallStartFailed()` 回调方法入口处加入来电检测与挂断清理：
  ```java
  // frameworks/opt/telephony/src/java/com/android/internal/telephony/imsphone/ImsPhoneCallTracker.java
  public void onCallStartFailed(ImsCall imsCall, ImsReasonInfo reasonInfo) {
      if (imsCall != null) {
          ImsPhoneConnection conn = findConnection(imsCall);
          // 检测到处于振铃中被主动拒接的来电，执行断开与状态机清理
          if (conn != null && conn.isIncoming()) {
              conn.onDisconnect(DisconnectCause.INCOMING_REJECTED);
              removeConnection(conn);
              updatePhoneState();
              return;
          }
      }
      // 保留原有 MO 呼出失败的处理逻辑...
  }
  ```

### 5.2 修改内核 IPv6 TCP 套接字查找传参 (`tcp_ipv6.c`)
- **文件路径**：`kernel/lge/sdm845/net/ipv6/tcp_ipv6.c`
- **源码修补**：
  在 `tcp_v6_rcv` 函数中将调用 `__inet6_lookup_skb` 的实参顺序中错位的 `sdif` 调整至第 7 个参数：
  ```c
  lookup:
      sk = __inet6_lookup_skb(&tcp_hashinfo, skb, __tcp_hdrlen(th),
                              th->source, th->dest, inet6_iif(skb), sdif,
                              &refcounted);
  ```
  保证 IPsec 封装的入站 TCP `[SYN,ACK]` 报文能正确匹配发起连接的本地 socket，完成三次握手。

### 5.3 通话 QoS 承载协同与 `lgdataservice.apk` 补丁
- **目标组件**：`lgdataservice.apk`、`hardware/lge/sepolicy`、`device/lge/sdm845-common/sepolicy`
- **实施要点**：
  1. **运行时特性启用 (`classes2.dex`)**：在 `com.lge.lgdata.LGDataRuntimeFeature.smali` 的 `isEnabled()` 与 `isEnabled(int)` 中，当特性为 `LGP_DATA_DATACONNECTION_QOS_NOTIFY` 时恒定返回 `true` (`0x1`)。
  2. **系统属性安全封装 (`classes.dex` / `classes2.dex`)**：引入 `com.lge.lgdata.SafeProperties` 安全包裹类，捕获 `SystemProperties.set` 抛出的所有异常，规避应用在 `MapconPolicyController.<init>` 阶段崩溃。
  3. **SELinux 策略适配**：
     - 在 `device/lge/sdm845-common/sepolicy/system_ext/private/seapp_contexts` 中配置 `type=radio_data_file`。
     - 在 `hardware/lge/sepolicy/vendor/hal_lgdata_default.te` 中为 `hal_lgdata_default` 配置 QMI IPC Router 套接字权限：
       ```te
       allow hal_lgdata_default self:qipcrtr_socket create_socket_perms_no_ioctl;
       allow hal_lgdata_default self:socket create_socket_perms_no_ioctl;
       allow hal_lgdata_default self:socket ioctl;
       allowxperm hal_lgdata_default self:socket ioctl msm_sock_ipc_ioctls;
       ```
     - 在 `device/lge/sdm845-common/sepolicy/vendor/hal_lgdata_default.te` 中允许 `vendor_dataservice_app` 查询 `hal_lgdata_hwservice` 并与 `hal_lgdata_default` 执行双向 Binder 通信。
  4. **重构签名**：使用 platform 私钥签名重新打包 `lgdataservice.apk` 并同步至 `staging/` 与 `vendor/lge/` 仓库。


---

## 阶段六：ROM 编译、部署与调试验证

### 6.1 系统整包构建
在 crDroid 源码根目录下初始化编译环境并构建目标包：
```sh
source build/envsetup.sh
lunch lineage_judyln-userdebug   # 以 LG G7 单卡为例，或选择对应设备的 target
m crdroid
```
编译完成后，生成包含完整 VoLTE 协议栈的系统安装包（如 `out/target/product/judyln/crDroidAndroid-*.zip`）。

### 6.2 设备刷入与开机验证
1. 在 Recovery 环境（TWRP 或 crDroid Recovery）下正常刷入生成的 ROM 包；
2. 重启进入系统（无需安装任何外挂模块或获取 Root）。

### 6.3 验证命令与状态检查
1. **检查 MmTel 服务注册状态**：
   ```sh
   adb shell dumpsys activity service com.android.phone | grep MmTelCapab
   ```
   输出包含 `[Voice: true Video: ...]`，代表 VoLTE 特征注册成功。
2. **检查守护进程与服务存活**：
   ```sh
   adb shell ps -eZ | grep -E "ims|lgdata"
   ```
   确认 `com.lge.ims`、`product.lge.data.server` 正常处于运行状态。
3. **通话实测与音频通道验证**：
   - 拨打测试电话，确认状态栏显示 HD/VoLTE 标识，蜂窝网络保持在 LTE/4G 未掉落至 2G/3G；
   - 验证接听方与发起方的**双向语音通话（听筒与麦克风）**是否正常；
   - 拨入电话并在振铃状态下主动挂断，验证来电界面是否立即正常退出、Telecom 状态是否恢复空闲。
