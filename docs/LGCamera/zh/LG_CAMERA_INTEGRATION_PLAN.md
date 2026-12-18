# LG G7 ThinQ (judyln-common) LG 原生相机集成实施方案

本文档详细说明为 LG G7 ThinQ (`judyln` / `judyln-common`，高通骁龙 845 平台) 集成 LG 原生相机（LG Camera App 及配套 LG Camera Solution 算法栈）的系统架构与具体实施方案。

---

## 1. 架构分析与核心策略

### 1.1 硬件与系统特性
- **平台与架构**：Qualcomm Snapdragon 845 (SDM845)。
- **Camera HAL**：32 位动态库 (`vendor/lib/hw/camera.sdm845.so`)。
- **Qualcomm 管道架构**：CamX + Chi Node 架构（`com.lge.node.*` 与 `com.qti.node.*`），组件均为 32 位二进制。
- **传感器拓扑**：
  - 后置主摄：Sony IMX351 (16MP, 71°, f/1.6)，对应物理 ID 0。
  - 前置单摄：SK Hynix Hi-846 (8MP, 80°, f/1.9)，对应物理 ID 1。
  - 后置广角：Sony IMX351 (16MP, 107°, f/1.9)，对应物理 ID 2。
  - 逻辑相机：ID 0（支持多摄平滑变焦与双摄人像背景虚化）。

### 1.2 跨代平台差异与适配对策
由于骁龙 845 与后续平台（如 SM7250 / SM8250）在 HAL 位数与架构上存在显著差异，实施方案需遵循以下原则：
1. **HAL 与 Provider 位数匹配**：
   SDM845 上的 Camera HAL 仅提供 32 位版本，因此 AIDL Camera Provider 必须采用 32 位服务 `android.hardware.camera.provider-service_32.lge`。
2. **应用层 64 位算法胶水层**：
   在 Android 14+ 64 位纯运行时环境中，`LGCameraApp` 和 `LGCameraSolution` 均运行在 64 位进程中。因此，供应用层调用的 JNI 算法库（ArcSoft、Morpho、SNPE、JNI 胶水层）必须使用 64 位库，并安装至 `system_ext/lib64/`。
3. **逻辑相机元数据修补设计**：
   Android 14+ 的 AIDL Camera Provider 在启动和枚举阶段会对逻辑相机（Logical Multi-Camera）进行静态特性校验，严格要求返回有效的 `ANDROID_LOGICAL_MULTI_CAMERA_PHYSICAL_IDS` 元数据。SDM845 的 HAL 返回该元数据存在缺失情况。系统支持两种解耦修复架构：
   - **架构一（HAL Shim 代理方案 - 默认实施）**：在 `device/lge/sdm845-common/shims/camera.sdm845.cpp` 建立 32 位 Shim 代理库，拦截 `get_camera_info` 并读取 `ro.vendor.camera.logical.physical_ids` 属性补全元数据，`hardware/lge` 公共库无需修改。
   - **架构二（AIDL Provider 适配方案 - 源码备选）**：在 `hardware/lge/aidl/camera/device/CameraDevice.cpp` 源码层拦截并补齐缺失的物理 ID。
4. **设备参数解耦与定制**：
   相机的分辨率列表、预览尺寸、支持模式及算法配置必须精确对齐 G7 的 16MP + 8MP 传感器规格，建立专门针对 `judyln` 的 `camera_config.xml` 与 `solution_config.xml`。

---

## 2. 模块清单与部署路径

### 2.1 应用与框架层 (Apps & Frameworks)
| 组件名称 | 来源/用途 | 目标安装路径 |
| :--- | :--- | :--- |
| `LGCameraApp.apk` | 适配 AOSP 的 LG 原生相机应用 | `product/priv-app/LGCameraApp/LGCameraApp.apk` |
| `LgeResourcesPort.apk` | LG 原生 UI 主题与基础资源支持库 | `system/priv-app/LgeResourcesPort/LgeResourcesPort.apk` |
| `LGCameraSolution.apk` | LG 影像后处理算法核心服务 | `system_ext/priv-app/LGCameraSolution/LGCameraSolution.apk` |
| `Cineshot.apk` | 动态剧场照片（Cinemagraph）组件 | `product/priv-app/Cineshot/Cineshot.apk` |
| `com.lge.camerasolution.jar`| 算法接口 Framework 库 | `system_ext/framework/com.lge.camerasolution.jar` |

### 2.2 配置文件与系统权限 (Configs & Permissions)
| 文件名称 | 作用 | 目标路径 |
| :--- | :--- | :--- |
| `camera_config.xml` | G7 分辨率、帧率、拍照与录像模式配置 | `system_ext/etc/camera_config.xml` |
| `solution_config.xml` | SuperZoom、夜景多帧合成等算法触发规则 | `system_ext/etc/solution_config.xml` |
| `auxpackagelist.txt` | 允许访问辅摄的软件包白名单 | `vendor/etc/camera/auxpackagelist.txt` |
| `privapp-permissions-lg-camera.xml` | 相机特权权限声明 | `product/etc/permissions/privapp-permissions-lg-camera.xml` |
| `com.lge.cinemagraph.xml` | Cineshot 特权权限声明 | `product/etc/permissions/com.lge.cinemagraph.xml` |
| `com.lge.camerasolution.xml` | 相机算法服务特权权限声明 | `system_ext/etc/permissions/com.lge.camerasolution.xml` |
| `lge_camera_hiddenapi_whitelist.xml` | 隐藏 API 白名单豁免配置 | `system_ext/etc/sysconfig/lge_camera_hiddenapi_whitelist.xml` |

### 2.3 专有算法库与模型文件 (Proprietary Algorithms)
| 类别 | 模块名称 | 目标路径 |
| :--- | :--- | :--- |
| **JNI 胶水层** | `libLGCameraSolution-jni.so`<br>`libAutoContrast-jni.so`<br>`libmorpho_wdr2-jni.so`<br>`libSRIyuv-jni.so`<br>`liblghdri-jni.so` | `system_ext/lib64/` |
| **虹软算法 (ArcSoft)** | `libarcsoft_beauty_picselfie.so`<br>`libarcsoft_dualcam_portraitlighting.so`<br>`libarcsoft_dualcam_refocus.so`<br>`libarcsoft_dualcam_refocus_front.so`<br>`libarcsoft_dualcam_refocus_rear_t.so`<br>`libarcsoft_makeup.so`<br>`libarcsoft_picselfie_algorithm.so`<br>`libarcsoft_singlecam_portrait_lighting.so`<br>`libdepthmapdecoder.arcsoft.so` | `system_ext/lib64/`<br>*(Module Suffix: `_system_ext`)* |
| **Morpho 算法** | `libmorpho_deflicker_image.so`<br>`libmorpho_image_stab31.so`<br>`libmorpho_wdr2.so` | `system_ext/lib64/` |
| **神经网络与平台算法** | `libSNPE_G.so`<br>`libcvp2.so`<br>`libcvp2_hfi.so`<br>`libcvp_common.so`<br>`liblgsnpedeflickerclassifier.so`<br>`liblgsnpewsunet.so` | `system_ext/lib64/` |
| **AI 识别模型** | `smartcam/*.dat` (AI CAM 场景识别权重) | `vendor/etc/camera/smartcam/` |
| **电影调色数据** | `cinema/*.dat` (Cine Video LUT 滤镜与暗角数据) | `vendor/etc/camera/cinema/` |
| **视频降噪** | `SJ_VideoNR_LUT.bin` | `vendor/etc/camera/vnr/` |

---

## 3. 详细实施步骤

### 阶段一：集成预编译应用与框架

1. **导入 APK 与 Framework 二进制**：
   将 `LGCameraApp.apk`、`LgeResourcesPort.apk`、`LGCameraSolution.apk`、`Cineshot.apk` 和 `com.lge.camerasolution.jar` 放置在 `vendor/lge/judyln-common/proprietary/` 对应子目录中。
2. **编写 Soong 预编译规则 (`vendor/lge/judyln-common/Android.bp`)**：
   ```blueprint
   android_app_import {
       name: "LGCameraApp",
       owner: "lge",
       apk: "proprietary/product/priv-app/LGCameraApp/LGCameraApp.apk",
       certificate: "platform",
       dex_preopt: {
           enabled: false,
       },
       privileged: true,
       product_specific: true,
   }

   android_app_import {
       name: "LgeResourcesPort",
       owner: "lge",
       apk: "proprietary/system/priv-app/LgeResourcesPort/LgeResourcesPort.apk",
       certificate: "platform",
       dex_preopt: {
           enabled: false,
       },
       privileged: true,
   }

   android_app_import {
       name: "LGCameraSolution",
       owner: "lge",
       apk: "proprietary/system_ext/priv-app/LGCameraSolution/LGCameraSolution.apk",
       certificate: "platform",
       dex_preopt: {
           enabled: false,
       },
       privileged: true,
       system_ext_specific: true,
   }

   android_app_import {
       name: "Cineshot",
       owner: "lge",
       apk: "proprietary/product/priv-app/Cineshot/Cineshot.apk",
       certificate: "platform",
       dex_preopt: {
           enabled: false,
       },
       privileged: true,
       product_specific: true,
   }

   java_import {
       name: "com.lge.camerasolution",
       owner: "lge",
       jars: ["proprietary/system_ext/framework/com.lge.camerasolution.jar"],
       system_ext_specific: true,
   }
   ```
3. **注册系统包**：
   在 `vendor/lge/judyln-common/judyln-common-vendor.mk` 中将上述模块加入 `PRODUCT_PACKAGES`。

---

### 阶段二：生成与配置 G7 设备专有参数 (XMLs)

1. **定制 `system_ext/etc/camera_config.xml`**：
   以 LG G7 官方 Android 10 镜像中的参数为基准，配置以下字段：
   - `camera_pictureSize_rear_supported`: 4656x3492, 4656x2619, 4656x2205, 3492x3492, 2848x2136, 1920x1080。
   - `camera_pictureSize_rear_default`: 4656x3492。
   - `camera_pictureSize_front_supported`: 3264x2448, 3264x1836, 3264x1546, 2448x2448, 1920x1080。
   - `camera_pictureSize_front_default`: 3264x2448。
   - `video_size_rear_supported`: 3840x2160, 1920x1080, 1280x720 (支持 60fps / 30fps 及 HDR10)。
   - `mode_usp_supported_model`: 开启 `mode_normal`, `mode_rear_outfocus`, `mode_front_outfocus`, `mode_manual_camera`, `mode_manual_video`, `mode_cineshot`, `mode_panorama_lg_raw`, `mode_slow_motion` 等。
2. **定制 `system_ext/etc/solution_config.xml`**：
   - 保持 G7 所需的 SuperZoom、Outfocus、AutoContrast、Deflicker 配置，将图像尺寸阈值统一匹配到 16MP。
3. **配置 Aux 辅摄白名单**：
   - 在 `vendor/lge/judyln-common/proprietary/vendor/etc/camera/auxpackagelist.txt` 中添加 `com.lge.camera`。
   - 在 `device/lge/sdm845-common/system.prop` 中设置：
     ```properties
     vendor.camera.aux.packagelist=org.codeaurora.snapcam,com.android.camera,org.lineageos.aperture,org.lineageos.aperture.dev,com.lge.camera
     ```

---

### 阶段三：部署 64 位算法与 JNI 动态库

1. **更新 `extract-files.py`**：
   为避免 system_ext 分区下的虹软与 Morpho 算法库与 vendor 分区下的 32 位 HAL 库产生符号或模块名冲突，在 `device/lge/judyln-common/extract-files.py` 中引入 `lib_fixup_system_ext_suffix`：
   ```python
   def lib_fixup_system_ext_suffix(lib: str, partition: str, *args, **kwargs):
       return f'{lib}_system_ext' if partition in ['system_ext'] else None

   lib_fixups: lib_fixups_user_type = {
       **lib_fixups,
       (
           'libarcsoft_beauty_picselfie',
           'libarcsoft_dualcam_portraitlighting',
           'libarcsoft_dualcam_refocus',
           'libarcsoft_dualcam_refocus_front',
           'libarcsoft_dualcam_refocus_rear_t',
           'libarcsoft_makeup',
           'libarcsoft_picselfie_algorithm',
           'libarcsoft_singlecam_portrait_lighting',
           'libcvp2',
           'libcvp2_hfi',
           'libcvp_common',
           'libdepthmapdecoder.arcsoft',
           'liblghdri',
           'libmorpho_image_stab31',
           'libmpbase',
           'libSRIyuv',
       ): lib_fixup_system_ext_suffix,
   }
   ```
2. **同步模型数据文件**：
   将 AI CAM 权重模型（`vendor/etc/camera/smartcam/*.dat`）与电影滤镜数据（`vendor/etc/camera/cinema/*.dat`）补充至 `proprietary-files.txt`，确保被打包至 vendor 分区对应路径。

---

### 阶段四：Camera Provider 与 HAL 兼容性处理

1. **迁移至 LGE 32 位 AIDL Camera Provider**：
   在 `device/lge/sdm845-common/sdm845.mk` 中，将当前的 Lineage Camera Provider 切换为 LGE 专有 32 位 Provider：
   ```makefile
   # Camera
   PRODUCT_PACKAGES += \
       android.hardware.camera.provider-service_32.lge \
       camera.sdm845 \
       vendor.qti.hardware.camera.device@1.0
   ```
2. **逻辑相机元数据修补实施**：
   - **方案一（HAL Shim 代理方案 - 默认实施）**：
     在 `device/lge/sdm845-common/shims/camera.sdm845.cpp` 中编译 32 位 `camera.sdm845.so` 代理层，原厂闭源库作为 `camera.sdm845.orig.so` 部署。代理层拦截 `get_camera_info`，当相机具备 `LOGICAL_MULTI_CAMERA` 特性时，从 `ro.vendor.camera.logical.physical_ids` 属性读取子相机 ID 列表并自动追加 `ANDROID_LOGICAL_MULTI_CAMERA_PHYSICAL_IDS` 元数据条目。
   - **方案二（AIDL Provider 适配层方案 - 有效备选）**：
     在 `hardware/lge/aidl/camera/device/CameraDevice.cpp` 的 `CameraDevice::getCameraCharacteristics` 函数中，对逻辑相机元数据进行检查：
     - 当检测到当前设备属于逻辑多摄（Logical Multi-Camera）且元数据中缺失 `ANDROID_LOGICAL_MULTI_CAMERA_PHYSICAL_IDS` 字段时，构建对应的物理相机 ID 字节序列（主摄与广角镜头 ID，如 `'0', '\0', '2', '\0'`）。
     - 通过 `update_camera_metadata_entry` 写入修复后的条目。

---

### 阶段五：系统属性配置与 SELinux 策略调整

1. **系统属性核对与设定**：
   - `device/lge/judyln-common/vendor.prop`：
     ```properties
     # 保持物理相机与逻辑相机计数
     ro.vendor.lge.logical.camera=1
     ro.vendor.lge.physical.camera=3
     ro.vendor.lge.aux.camera=1
     ```
   - 确保未设置阻断 ID 0、1、2 访问的 `vendor.camera.provider.blacklist_ids` 属性。
2. **SELinux 策略补充**：
   在 `hardware/lge/sepolicy/` 或 `device/lge/sdm845-common/sepolicy/` 中增加对相机应用及算法服务访问必要节点与服务的规则：
   - 允许 `LGCameraApp` 与 `LGCameraSolution` 访问 `hal_camera`、ashmem 及 ion 设备。
   - 允许 `hal_camera_default` 读取 persist 目录中的相机校准数据。

---

## 4. 实施工作检查矩阵

| 序号 | 任务模块 | 涉及工程路径 | 验收标准 |
| :---: | :--- | :--- | :--- |
| 1 | 应用层组件导入 | `vendor/lge/judyln-common/proprietary/` | `LGCameraApp`、`LGCameraSolution`、`LgeResourcesPort` 成功安装至对应分区的 priv-app |
| 2 | 设备配置文件 | `vendor/lge/judyln-common/proprietary/system_ext/etc/` | `camera_config.xml` 分辨率正确识别为 16MP，模式完整显示 |
| 3 | 64 位算法库配置 | `vendor/lge/judyln-common/Android.bp`<br>`device/lge/judyln-common/extract-files.py` | 虹软及 JNI 算法库无命名冲突，应用启动时 JNI 正确加载 |
| 4 | 32 位 Provider 适配 | `device/lge/sdm845-common/sdm845.mk`<br>`hardware/lge/aidl/camera/` | `android.hardware.camera.provider-service_32.lge` 正常启动，无物理 ID 校验崩溃 |
| 5 | 白名单与属性配置 | `device/lge/sdm845-common/system.prop`<br>`vendor/etc/camera/auxpackagelist.txt` | LG Camera 应用可正常切换后置主摄、广角与前置镜头 |
| 6 | SELinux 审计与适配 | `device/lge/sdm845-common/sepolicy/` | 系统在 Enforcing 模式下相机取景、拍照、录像、虚化无 avc 拒绝日志 |

