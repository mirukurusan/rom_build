# LG G7 ThinQ (judyln-common) LG 官方相机集成总结

本文档记录了在 LineageOS 23.2 (Android 16) 环境下为 LG G7 ThinQ (`judyln-common` / `sdm845-common`) 集成 LG 官方相机（LG Camera）的完整实施方案、架构设计、技术实现细节及关键问题解决方案。

---

## 一、集成架构与设计

### 1. 软件组成结构
LG 官方相机采用混合移植架构：
- **核心应用与框架 (AOSP 适配版)**：
  - `LGCameraApp.apk`：相机主程序，作为 `product/priv-app` 部署，使用平台签名编译并赋予特权权限。
  - `LgeResourcesPort.apk`：LG 专属 UI 与资源支持包，作为 `system/priv-app` 部署。
  - `LGCameraSolution.apk`：算法引擎调度服务，作为 `system_ext/priv-app` 部署。
  - `Cineshot.apk`：电影滤镜模式插件，部署于 `product/priv-app`。
  - `com.lge.camerasolution.jar`：相机算法中间件 Java 库，部署于 `system_ext/framework`。
- **设备专属硬件配置与算法模型 (G7 原生提取)**：
  - `camera_config.xml` & `solution_config.xml`：LG G7 专属相机功能项、分辨率表、后置双摄与 AI 场景参数配置。
  - 107 个 SmartCam AI 场景识别模型文件（部署于 `vendor/etc/camera/smartcam/`）。
  - 65 个 Cine LUT 电影色彩分级滤镜文件（部署于 `vendor/etc/camera/cinema/`）。
  - 11 个 Film LUT 胶片色彩滤镜文件（部署于 `vendor/etc/camera/film/`）。
  - `auxpackagelist.txt`：相机辅摄包白名单。
- **64 位算法与 JNI 支撑库 (部署于 `system_ext/lib64/`)**：
  - ArcSoft 虚化/美颜/人像光效系列算法库 (`libarcsoft_*`)。
  - Morpho 防抖与宽动态库 (`libmorpho_*`)。
  - 高通神经网络处理库 (`libSNPE_G.so`)、去频闪与超分辨率库。
  - JNI 胶水层库 (`liblgcamera_jni.so`, `libLGCameraSolution-jni.so`, `libjni_dualcamera.so`, `libdualcameraddm.so`)。

### 2. 相机传感器拓扑与 ID 映射
LG G7 硬件由 3 个物理传感器及 1 个底层逻辑双摄构成：
- Camera 0：后置主摄（物理相机，IMX351，标准视角）
- Camera 1：前置主摄（物理相机，OV8856/Hi846）
- Camera 2：后置广角（物理相机，IMX351，超广角）
- Camera 3：后置双摄（逻辑多摄节点，由主摄与广角融合提供虚化/人像测距）

---

## 二、详细改动清单

### 1. 设备树配置 (`device/lge/judyln-common`)
- **`judyln-common.mk`**：
  - 将 HAL Shim 模块加入构建（专为 G7 启用，不影响 V35/V40）：
    ```make
    PRODUCT_PACKAGES += \
        camera.sdm845
    ```
- **HAL Shim 代理包装层 (`shims/camera.sdm845.cpp`, `Android.bp`)**：
  - 在 `device/lge/judyln-common` 的专属 Soong 命名空间内构建 32 位 `camera.sdm845` 动态库（安装为 `vendor/lib/hw/camera.sdm845.so`），代理闭源 `camera.sdm845.orig.so`：
    - 代理全部原生 HAL 符号与模块接口（`HMI`、`open`、`get_number_of_cameras`、`set_callbacks`、`ChiEntry`、`CamxMem*`）。
    - 拦截 `get_camera_info`：识别具备 `LOGICAL_MULTI_CAMERA` 能力的相机节点，依据 `ro.vendor.camera.logical.physical_ids` 属性（缺省 `0,2`）动态补全缺失的 `ANDROID_LOGICAL_MULTI_CAMERA_PHYSICAL_IDS` 静态元数据，并进行实例缓存。
    - 依托 `judyln-common` 的独立 Soong 命名空间彻底隔绝与其他同平台机型（V35/V40）的符号与模块命名冲突。
- **`extract-files.py`**：
  - 声明 `lib_fixup_system_ext_suffix` 规则，自动为 `system_ext` 分区依赖的 64 位算法模块添加 `_system_ext` 后缀，避免与系统原生符号命名冲突。
- **`proprietary-files.txt`**：
  - 注册相机全部 APK、JAR、64 位 JNI 动态库、XML 配置文件、权限文件、SmartCam 模型文件、Cine LUT 及 Film LUT 数据文件。
  - 将原厂闭源 HAL 库声明为底座文件：`vendor/lib/hw/camera.sdm845.so:vendor/lib/hw/camera.sdm845.orig.so;MODULE_SUFFIX=.orig;DISABLE_CHECKELF`，供 HAL Shim 代理包装库挂载调用。
- **`vendor.prop`**：
  - 配置辅摄、多摄及逻辑物理相机映射属性：
    ```properties
    vendor.lge.faceprint.use.camera=0
    ro.vendor.lge.logical.camera=1
    ro.vendor.lge.aux.camera=1
    ro.vendor.lge.physical.camera=3
    ro.vendor.camera.logical.physical_ids=0,2
    ```

### 2. SDM845 平台支持 (`device/lge/sdm845-common`)
- **`sdm845.mk`**：
  - 将相机 Provider 服务切换为 LGE AIDL 实现：
    ```make
    PRODUCT_PACKAGES += \
        android.hardware.camera.provider-service_32.lge \
        vendor.qti.hardware.camera.device@1.0
    ```
- **`system.prop`**：
  - 将 `com.lge.camera` 加入辅摄包名白名单，并保持在 Android 属性 91 字符长度上限内：
    ```properties
    vendor.camera.aux.packagelist=org.codeaurora.snapcam,org.lineageos.aperture,org.lineageos.aperture.dev,com.lge.camera
    ```
- **SELinux 策略与属性定义**：
  - `sepolicy/vendor/property.te`：声明 `vendor_public_prop(vendor_lge_camera_prop)`。
  - `sepolicy/vendor/property_contexts`：将 `ro.vendor.lge.aux.camera`、`ro.vendor.lge.physical.camera`、`ro.vendor.lge.logical.camera`、`ro.vendor.camera.logical.physical_ids` 关联到 `vendor_lge_camera_prop`，使平台应用具备全局读取权限。
  - `sepolicy/vendor/platform_app.te`：授权 `platform_app` 读取 `vendor_display_notch_prop` 与 `vendor_lge_misc_prop`。
  - `sepolicy/vendor/vendor_init.te`：授权 `vendor_init` 写入 `vendor_lge_camera_prop`。

### 3. Vendor 预编译与模块构建 (`vendor/lge/judyln-common`)
- **`Android.bp`**：
  - 定义 `LGCameraApp`、`LgeResourcesPort`、`LGCameraSolution`、`Cineshot` 模块，配置 `certificate: "platform"`、`privileged: true` 及 `product_specific`/`system_ext_specific` 分区归属。
  - 定义 `com.lge.camerasolution` Java 库及权限 XML 模块。
  - 定义各算法动态库并设置 `check_elf_files: false`，关联 `libc++_shared_system_ext` 及 `libstdc++`。
  - 将原生闭源预编译库重命名为 `camera.sdm845.orig`（`stem: "camera.sdm845.orig"`），安装为 `vendor/lib/hw/camera.sdm845.orig.so`。
- **`judyln-common-vendor.mk`**：
  - 引入各算法库、APK、权限白名单、二进制 LUT/模型文件以及 `camera.sdm845.orig` 到系统构建镜像。
- **`LGCameraApp.apk` Smali 适配与加固**：
  - 修改 `com.lge.camera.constants.FunctionProperties`：
    - `isEnableFrameworkShotSolution`：依照 `ConfigurationUtil.sSHOT_SOLUTION_SUPPORTED` 返回对应状态。在 G7 硬件配置 `shot_solution_supported=0` 场景下关闭额外的框架层全画幅流挂载，保持标准的 3 流配置（Preview、JPEG、PreviewCallback），与底层高通 CamX/CHI HAL 拍照用例模板精确匹配。
  - 修改 `com.lge.camera.app.shotMode.RearVideoMode`：
    - 在 `isLiveSnapShotAvailable` 中增加对 UHD（4K 分辨率）与 60fps 帧率的判定，在相应录像规格下禁用 LiveSnapshot 边录边拍能力，隐藏界面快门按键，匹配 SDM845 Spectra 280 ISP 硬件吞吐能力。
  - 修改 `com.lge.camera.device.api2.OutputManager`：
    - 在 `isSupportLiveSnapShot` 中对 4K 及以上分辨率增加防护，拦截 4K JPEG 输出流挂载，确保 4K 录像保持标准的双流配置（Preview + Video），驱动底层高通 CHI HAL 准确进入专用硬件录像用例。
  - 修改 `com.lge.camera.device.angle.CameraIdProperties`：
    - 将 `loadCameraIds` 中读取 `ro.vendor.lge.physical.camera` 的后备值由 `5` 调整为 `3`，契合 G7 实际硬件拓扑。
    - 在 `setDualCamera` 中将双摄初始化查询的捕获异常由 `CameraAccessException` 扩展至 `java.lang.Exception`，拦截高版本 Android 相机服务可能返回的 `IllegalArgumentException`，保证初始化健壮性。

### 4. 基础库与 SELinux 扩展 (`hardware/lge`)
- **逻辑相机元数据修补方案支持**：
  - **方案一（HAL Shim 代理方案 - 当前默认实施）**：由 `device/lge/sdm845-common/shims/camera.sdm845.cpp` 代理，拦截 `get_camera_info` 并基于系统属性动态修补，`hardware/lge` 基础库保持干净无侵入。
  - **方案二（AIDL Provider 适配层方案 - 源码备选支持）**：在 `hardware/lge/aidl/camera/device/CameraDevice.cpp` 的 `CameraDevice::getCameraCharacteristics` 中为具备 `LOGICAL_MULTI_CAMERA` 的节点直接注入 `ANDROID_LOGICAL_MULTI_CAMERA_PHYSICAL_IDS`（物理 ID `"0"` 与 `"2"`），同样能够满足 AIDL 框架校验。
- **`sepolicy/vendor/property.te`**：
  - 将 `vendor_lge_misc_prop` 声明为 `vendor_public_prop`，允许平台应用读取 `ro.vendor.lge.build.target_country`、`ro.vendor.lge.build.target_operator` 等必要硬件特征属性。

---

## 三、关键问题与修复详录

### 1. 取景器黑屏与界面交互全无响应 (HAL 流配置失败 -38)

* **现象描述**：
  * 打开 LG Camera 后，取景器完全黑屏，没有预览画面。
  * 点击界面上的任何按钮（包括切换镜头、快门、设置、图库、滤镜栏等）均无任何反应与动画。
  * `logcat` 日志中出现以下核心报错：
    ```text
    CHIUSECASE: [E ] chxusecaseutils.cpp:1065 DefaultMatchingUsecase() Failed to match usecase. pSelectedUsecase is NULL
    CHIUSECASE: [E ] chxextensionmodule.cpp:1898 InitializeOverrideSession() For cameraId = 0 CreateUsecaseObject failed
    CamX      : [ E][HAL    ] camxhaldevice.cpp:745 ConfigureStreams() CHI Module did not override configure streams - this cannot be!
    Camera3-Device: Camera 0: configureStreamsLocked: Unable to configure streams with HAL: Function not implemented (-38)
    CameraCaptureSession: Session 0: Failed to create capture session; configuration failed
    CameraAppBlockingOpener: onConfigureFailed:main session is not created
    CameraApp: [StateDirector.java:191:setDevSt()-[Thread:CAM-CTX] ###[CAMSTATE] : 0x0003
    CameraApp: [StateDirector.java:408:isValid()-[Thread:Other] IDLE invalid - ###[CAMSTATE] : 0x0003
    CameraApp: [ShotModeWrapper.java:1386:checkAvailableSwapCamera()-[Thread:Other] onSwapCameraBtnClicked, not valid, return.
    ```
* **原因分析**：
  * **流配置不匹配**：在普通拍照预览模式下，`LGCameraApp` 的 `OutputManager` 配置了 4 个非重处理输出流（Preview `1440x1080`、Jpeg `4656x3492`、FullFrameReader `4656x3492` YUV、PreviewCallback `1440x1080` YUV）。高通 SDM845 平台的 CHI 覆盖库 `com.qti.chi.override.so` 的拍照用例选择器 `DefaultMatchingUsecase` 仅支持至多 3 个纯输出流；所有支持 4 个流的预设模板中均要求包含 1 个输入流（`streamType = 1`，用于硬件重处理）。面对 4 个纯输出流且存在两个不同分辨率 YUV 流时，CHI 遍历模板全部匹配失败，抛出 `-38 (ENOSYS)`，导致 CaptureSession 建立失败，预览无画面。
  * **Framework 冗余流触发根源**：反编译 `LGCameraApp.apk` 发现，`com.lge.camera.constants.FunctionProperties` 的 `isEnableFrameworkShotSolution()` 被硬编码返回 `true`，导致 `OutputManager` 将 `mOutputType` 强行置为 `293`（二进制 `0x125`），激活了 Framework Shot 机制并挂载额外的 FullFrame YUV 流。而 G7 硬件配置 `camera_config.xml` 中 `shot_solution_supported` 为 `0`，算法完全由底层 HAL 自主处理，无需框架层 YUV 流。
  * **按钮点击无响应机理**：Session 创建失败后，`StateDirector` 相机状态机停留在中间过渡状态 `0x0003`（启动预览中）。App 界面所有点击事件在分发前均需通过 `StateDirector.isValid()` 校验。由于状态从未迁移至就绪态（`IDLE` 或 `PREVIEW`），所有点击事件均被直接过滤并丢弃。
* **修复方案**：
  * 反编译 `LGCameraApp.apk`，在 `com.lge.camera.constants.FunctionProperties` 中修正 `isEnableFrameworkShotSolution()` 实现，使其依 `ConfigurationUtil.sSHOT_SOLUTION_SUPPORTED == 2` 动态判定。在 G7 硬件环境下正确返回 `false`。
  * 停用框架层全尺寸 YUV 流挂载，使普通拍照保持为标准的 3 流配置（Preview Surface + JpegReader Surface + PreviewCallback Surface），与高通底层 CHI 用例精确匹配。

---

### 2. 平台应用读取设备特征属性遭 SELinux 拦截

* **现象描述**：
  * 相机启动时无法正确读取设备销售区域及运营商分支配置，`logcat` 输出大量 SELinux 拒绝日志：
    ```text
    avc: denied { read } for name="u:object_r:vendor_lge_misc_prop:s0" ... scontext=u:r:platform_app:s0:c512,c768 tcontext=u:object_r:vendor_lge_misc_prop:s0 tclass=file
    libc: Access denied finding property "ro.vendor.lge.build.target_country"
    libc: Access denied finding property "ro.vendor.lge.build.target_operator"
    libc: Access denied finding property "ro.vendor.lge.build.target_region"
    ```
* **原因分析**：
  * `hardware/lge/sepolicy/vendor/property.te` 中将 `vendor_lge_misc_prop` 定义为 `vendor_internal_prop`。根据 Android Treble 架构的 SELinux neverallow 规则，运行于 `platform_app` 域的应用无法访问 Vendor 内部私有属性。
* **修复方案**：
  * 在 `hardware/lge/sepolicy/vendor/property.te` 中将 `vendor_lge_misc_prop` 声明为 `vendor_public_prop`，允许向 coredomain 及平台应用开放只读访问。
  * 在 `device/lge/sdm845-common/sepolicy/vendor/platform_app.te` 中显式添加 `get_prop(platform_app, vendor_lge_misc_prop)` 授权。

---

### 3. 胶片滤镜数据文件缺失导致滤镜模块异常

* **现象描述**：
  * 进入滤镜选择或启动胶片模式时，应用抛出文件未找到异常：
    ```text
    java.io.FileNotFoundException: vendor/etc/camera/film/0_film.dat: open failed: ENOENT
    CameraApp: [FilterMgr.java:1344:readLUTFileList()-[Thread:UI] [Film] LUT data read fail...
    ```
* **原因分析**：
  * LG 相机色彩分级包含两套 LUT 资源：电影滤镜（`cinema/`）与胶片滤镜（`film/`）。设备初始专有文件部署清单仅包含了 `vendor/etc/camera/cinema/`，未将原厂 `vendor/etc/camera/film/` 目录下的 11 个 `*_film.dat` 纳入编译打包规则。
* **修复方案**：
  * 从原厂固件提取目录完整补齐 `0_film.dat` 至 `10_film.dat` 全部 11 个二进制色彩查找表，部署于 `vendor/lge/judyln-common/proprietary/vendor/etc/camera/film/`。
  * 在 `device/lge/judyln-common/proprietary-files.txt` 与 `vendor/lge/judyln-common/judyln-common-vendor.mk` 中注册 `vendor/etc/camera/film/` 文件的打包拷贝规则。

---

### 4. 逻辑多摄寻址错误与物理相机元数据缺失

* **现象描述**：
  * 相机服务或应用启动时抛出异常：
    ```text
    java.lang.IllegalArgumentException: Unable to retrieve camera characteristics for unknown device 4
    ```
* **原因分析**：
  * G7 硬件拓扑包含 3 个物理传感器（主摄 0、前摄 1、广角 2）及 1 个逻辑双摄节点（相机 3）。`CameraIdProperties` 缺省回退值使用了 5，导致将相机 3 计为物理相机并把双摄寻址为不存在的相机 4。
  * Android 框架要求声明具备 `LOGICAL_MULTI_CAMERA` 能力的相机节点必须在其静态特性中包含 `ANDROID_LOGICAL_MULTI_CAMERA_PHYSICAL_IDS` 字段，而原生底层库缺少该字段。
* **修复方案**：
  * **元数据补全实现（支持两种架构设计）**：
    * **架构一：HAL Shim 代理拦截（当前默认实施）**：
      在 `device/lge/sdm845-common/shims/camera.sdm845.cpp` 构建 32 位 Shim 库，代理原厂 `camera.sdm845.orig.so`。拦截 `get_camera_info`，解析逻辑多摄节点并通过读取属性 `ro.vendor.camera.logical.physical_ids`（默认 `"0,2"`）动态注入缺失的 `ANDROID_LOGICAL_MULTI_CAMERA_PHYSICAL_IDS` 元数据，彻底隔离不同机型的物理 ID 拓扑差异，保持上层 `hardware/lge` 基础仓干净通用。
    * **架构二：AIDL Provider 适配层拦截（有效备选方案）**：
      在 `hardware/lge/aidl/camera/device/CameraDevice.cpp` 的 `getCameraCharacteristics` 中直接拦截逻辑相机节点并注入物理 ID 列表（`"0"` 与 `"2"`）。此方案直接内建于 `camera.device-impl.lge`，同样可满足框架校验。
  * 调整 `com.lge.camera.device.angle.CameraIdProperties` 的默认物理相机数为 3，并在 `setDualCamera` 中将异常捕获扩展至 `java.lang.Exception`。
  * 声明 `vendor_public_prop(vendor_lge_camera_prop)` 并配置 `ro.vendor.lge.physical.camera=3`，保证属性可被系统应用正常读取。

---

### 5. 编译依赖与系统属性字符超限

* **现象描述**：
  * 编译构建阶段报 `libSNPE_G depends on undefined module "libc++_shared"` 与 `check_elf_files: DT_NEEDED "libstdc++.so" is not specified`。
  * 运行时报错 `vendor.camera.aux.packagelist cannot exceed 91 bytes`。
* **原因分析**：
  * `system_ext` 分区预编译模块名被追加后缀后，依赖项未同步匹配；部分旧版闭源预编译库使用了已被新版 NDK 移除的 `libstdc++`。
  * Android 系统属性单项长度上限为 91 字节，辅摄白名单包名拼接后达到 106 字节。
* **修复方案**：
  * `Android.bp` 中将依赖引用对齐为 `libc++_shared_system_ext`，并在预编译库中配置 `check_elf_files: false`。
  * 精简 `vendor.camera.aux.packagelist` 中的冗余包名，将总长度控制在 88 字节以内。

---

### 6. 相机启动提示轻触唤醒且点击后闪退 (底层 HAL 缺失 `libswregistrationalgo.so` 触发 SIGSEGV)

* **现象描述**：
  * 打开相机后界面显示 "Tap anywhere to use the camera." 引导遮罩。
  * 点击屏幕任意区域后，应用立即闪退退出。
  * `logcat` 日志中，底层相机服务 `android.hardware.camera.provider-service_32.lge` 发生段错误崩溃（SIGSEGV），随后上层报 Broken pipe 并退出：
    ```text
    CHISWREG: Error Loading Library: /vendor/lib/libswregistrationalgo.so
    CHISWREG: FATAL: Cannot open swreg module library
    CHISWREG: Unable to get swreg Entry point!
    CamX    : [ I][CORE   ] camxpipeline.cpp:120 Destroy() Destroy pipeline LGE_MfnrBlend
    CamX    : [ E][CHI    ] camxchicontext.cpp:2645 CreatePipelineDescriptor() Pipeline descriptor creation failed
    libc    : Fatal signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x14 in tid 8239 (android.hardwar), pid 8239 (android.hardwar)
    CameraCaptureSession: Camera 0: The camera device has encountered a serious error
    Camera3-Device: Camera 0: flush: Transaction failed with code 4 (-32)
    ```
* **原因分析**：
  * **"Tap anywhere" 提示成因**：该提示来自 `LGCameraApp` 资源中的 Multi-Resume 待机引导层 `multi_resume_dummy_activity_guide.xml`。由于高版本 Android 的窗口生命周期在冷启动初期尚未激活相机视图，应用挂载引导层等待用户轻触激活会话。
  * **点击后闪退成因**：用户点击后唤醒相机会话并启动预览流与多帧降噪管线（`LGE_InternalZSLYuv2JpegMFNR_0` 与 `LGE_MfnrBlend`）。在构建 `LGE_MfnrBlend` 过程中，CHI 节点 `com.qti.node.swregistration.so` 尝试加载算法库 `/vendor/lib/libswregistrationalgo.so`。
  * 系统 vendor 分区缺失 `libswregistrationalgo.so`，导致 CHI 无法获取软件对齐注册入口点，管线描述符创建失败，后续空指针解引用触发 `SIGSEGV`（段错误地址 `0x14`）。底层 HAL 进程挂掉后，CameraService 管道断开（Broken pipe -32），上层应用捕捉到硬件致命错误后闪退。
* **修复方案**：
  * 从原生提取镜像中补齐 32 位与 64 位 `libswregistrationalgo.so`，部署至 `vendor/lge/judyln-common/proprietary/vendor/lib/` 与 `vendor/lge/judyln-common/proprietary/vendor/lib64/`。
  * 在 `device/lge/judyln-common/proprietary-files.txt` 中注册 `vendor/lib/libswregistrationalgo.so` 与 `vendor/lib64/libswregistrationalgo.so`。
  * 在 `vendor/lge/judyln-common/judyln-common-vendor.mk` 的 `PRODUCT_PACKAGES` 中加入 `libswregistrationalgo`。
  * 在 `vendor/lge/judyln-common/Android.bp` 中定义 `libswregistrationalgo` 预编译共享库模块，配置 `compile_multilib: "both"`、`check_elf_files: false` 与 `soc_specific: true`。

---

### 7. Make 构建阶段报 non-existent modules in PRODUCT_PACKAGES

* **现象描述**：
  * 执行构建时，Kati 在模块依赖解析阶段中断退出：
    ```text
    build/make/core/main.mk:1074: warning: device/lge/judyln/lineage_judyln.mk includes non-existent modules in PRODUCT_PACKAGES
    Offending entries:
    Cineshot
    LGCameraApp
    LGCameraSolution
    LgeResourcesPort
    com.lge.camerasolution
    libAutoContrast_system_ext
    libLGCameraSolution-jni
    ...
    build/make/core/main.mk:1074: error: Build failed.
    14:03:47 kati failed with: exit status 1
    ```
* **原因分析**：
  * `judyln-common-vendor.mk` 的 `PRODUCT_PACKAGES` 中声明了 35 个相机应用、框架与算法模块，但 `vendor/lge/judyln-common/Android.bp` 中未同步生成这些模块的 Soong 规则（缺少 `android_app_import`、`dex_import` 和 `cc_prebuilt_library_shared`）。
  * Kati 校验发现 `PRODUCT_PACKAGES` 中包含了构建图谱中不存在的模块，按 Android 编译规范报错终止。
* **修复方案**：
  * 在 `device/lge/judyln-common/extract-files.py` 的 `lib_fixup_system_ext_suffix` 规则中加入 `'libc++_shared'`，确保 Soong 依赖分析时将 `libc++_shared` 准确重映射为 `libc++_shared_system_ext`。
  * 重新执行 `device/lge/judyln-common/setup-makefiles.py`，依据 `proprietary-files.txt` 完整生成 `vendor/lge/judyln-common/Android.bp` 中的全部 35 个预编译模块定义。
  * 确认各模块名称与 `judyln-common-vendor.mk` 的 `PRODUCT_PACKAGES` 保持 100% 一致。

---

### 8. 闭源 JNI 与算法动态库触发 check_elf_file 未解析符号报错

* **现象描述**：
  * Ninja 构建在执行共享库 ELF 校验阶段中断：
    ```text
    FAILED: out/soong/.intermediates/vendor/lge/judyln-common/liblgcamera_jni/android_arm64_armv8-2a_shared/liblgcamera_jni.so.check_elf_file
    vendor/lge/judyln-common/proprietary/system_ext/lib64/liblgcamera_jni.so: error: Unresolved symbol: jniRegisterNativeMethods@LIBNATIVEHELPER_1
    vendor/lge/judyln-common/proprietary/system_ext/lib64/liblgcamera_jni.so: error: Unresolved symbol: jniThrowException@LIBNATIVEHELPER_1
    vendor/lge/judyln-common/proprietary/system_ext/lib64/liblgcamera_jni.so: error: Unresolved symbol: jniThrowRuntimeException@LIBNATIVEHELPER_1
    14:19:50 ninja failed with: exit status 1
    ```
* **原因分析**：
  * 预编译 JNI 及算法库包含旧版 Android 环境的历史版本符号（如 `LIBNATIVEHELPER_1`），现代 Android 16 Soong 构建系统开启的 `check_elf_file` 严格静态检查因符号版本不匹配而报错。
* **修复方案**：
  * 在 `device/lge/judyln-common/proprietary-files.txt` 中，为全部 28 个 `system_ext` 相机 JNI/算法动态库及 `libswregistrationalgo.so` 声明 `;DISABLE_CHECKELF` 属性。
  * 重新生成 `vendor/lge/judyln-common/Android.bp`，使生成的预编译模块自动配置 `check_elf_files: false`，避免编译期静态符号版本校验失败。

---

### 9. 切换至 4K 60fps 录像提示轻触唤醒且点击后闪退 (4K60 流拓扑错配与底层 CamX PDAF 驱动越界 SIGSEGV)

* **现象描述**：
  * 在相机中切换至录像模式并选择 4K 60fps（3840x2160@60）规格后，界面弹出 "Tap anywhere to use the camera." 待机引导层。
  * 点击屏幕任意位置唤醒相机会话时，应用闪退退出。
  * `logcat` 日志中，底层相机服务 `android.hardware.camera.provider-service_32.lge` 发生致命段错误（SIGSEGV），调用栈显示崩溃于高通 CamX 传感器节点初始化阶段的 NEON 向量循环拷贝：
    ```text
    CHIUSECASE: [F ] chxsensorselectmode.cpp:636 FindBestSensorMode() SelectedMode W=3840, H=2160, FPS:60, NumBatchedFrames:0, modeIndex:13
    CamX    : [ I][CORE   ] camxpipeline.cpp:855 CreateNodes() Topology: PreviewVideoUHD60_0
    libc    : Fatal signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x43dc8000 in tid 9039 (CamX:ChiPipeline)
    DEBUG   : #00 pc 002c1864  /vendor/lib/hw/camera.sdm845.so (CamX::SensorNode::ProcessingNodeFinalizeInitialization(CamX::FinalizeInitializationData*)+12784)
    DEBUG   : #01 pc 0033de8c  /vendor/lib/hw/camera.sdm845.so (CamX::Pipeline::FinalizePipeline(CamX::FinalizeInitializationData*)+2532)
    DEBUG   : #02 pc 003602ac  /vendor/lib/hw/camera.sdm845.so (CamX::ChiCreateSession(void*, unsigned int, ChiPipelineInfo*, ChiCallBacks*, void*, ChiSessionFlags)+8792)
    DEBUG   : #03 pc 0007895c  /vendor/lib/hw/com.qti.chi.override.so (Session::Create(Pipeline**, unsigned int, ChiCallBacks*, void*)+276)
    DEBUG   : #04 pc 0003a0c4  /vendor/lib/hw/com.qti.chi.override.so (CameraUsecaseBase::Initialize(ChiCallBacks*, int)+3588)
    init    : Service 'vendor.camera.provider' (pid 9015) received SIGSEGV
    Camera3-Device: Camera 0: flush: Transaction failed with code 4 (-32)
    ```
* **原因分析**：
  * **应用层流拓扑差异**：LG G7 搭载的骁龙 845（Spectra 280 ISP）在 4K 60fps 规格下硬件吞吐受限，原生设计全面停用边录边拍（LiveSnapshot）功能。若应用层挂载 3 个输出流（Preview + Video + Snapshot JPEG），高通 CHI 无法匹配专用的 `UsecaseVideoUHD60Id` 硬件录像拓扑，导致管线匹配失败。
  * **底层驱动 PDAF 模式数据越界（根本原因）**：
    * 索尼 IMX351 传感器驱动配置 `com.qti.sensormodule.imx351.bin` 包含 14 组物理模式（0 ~ 13），其中模式 13 为 3840x2160@60fps 规格。
    * 硬件上 IMX351 在 4K 60fps 模式下不输出相位对焦数据，驱动中的 `PDSensorNativePatternInfo` 结构体数组仅定义了 11 个元素（索引 0 ~ 10）。
    * 高通 SDM845 CamX 闭源驱动 `camera.sdm845.so` 在 `SensorNode::ProcessingNodeFinalizeInitialization`（偏移 `0x2c177c`）按每个元素 72 字节寻址：
      `r0 = pNativePatternInfo + modeIndex * 72`
      代码缺乏对 `modeIndex < 11` 的有效上限校验，寻址至模式 13 时越界偏移 144 字节，读取到了后续结构体 `PDBufferBlockPatternInfo` 中的浮点数据 `0x43c10000`（386.0），并将该值误作为 PDAF 拷贝计数 `count`。
    * 后续在偏移 `0x2c1864` 执行 NEON 向量循环展开（`vld3.32 {d16, d18, d20}, [r0]!`）时，循环计数上限被扩大至约 11.3 亿次，内存连续递增读取 1.8MB 触碰未映射虚存页面（`0x43dc8000`），触发致命 `SIGSEGV`。
* **修复方案**：
  * **应用层流配置收敛**：
    * 在 `com.lge.camera.app.shotMode.RearVideoMode.smali` 中重载 `isLiveSnapShotAvailable()`，在检测到 UHD 或 60fps 规格时返回 `false`，禁用边录边拍并隐藏快门按钮。
    * 在 `com.lge.camera.device.api2.OutputManager.smali` 中增强 `isSupportLiveSnapShot()`，校验分辨率宽度若达到 3840 则拦截 Snapshot 辅流。4K 60fps 输出流收敛为标准的 2 流配置（Preview 1920x1080 + Video 3840x2160），精确激活 CHI `PreviewVideoUHD60_0` 拓扑。
  * **底层 CamX 驱动二进制热补丁**：
    * 对 `vendor/lge/judyln-common/proprietary/vendor/lib/hw/camera.sdm845.so` 执行精准机器码修补，在 `ProcessingNodeFinalizeInitialization` 偏移 `0x2c177c` 插入边界守卫指令：
      ```asm
      2c177c: ldr     r2, [r11]          ; r2 = modeIndex
      2c1780: cmp     r2, #11            ; 检查 modeIndex 是否 >= 11
      2c1784: bhs     0x2c16e0           ; 越界模式直接跳转至原生无 PDAF 处理分支
      2c1788: ldr     r3, [r0, #0x50]    ; 合法模式加载 pNativePatternInfo 首地址
      2c178c: mov     r12, #0
      2c1790: mov     r6, #0
      2c1794: mov     r4, #1
      2c1798: add     r0, r2, r2, lsl #3 ; r0 = modeIndex * 9
      2c179c: add     r0, r3, r0, lsl #3 ; r0 = pNativePatternInfo + modeIndex * 72
      2c17a0: ldr     r1, [r0, #0x10]    ; 加载 count
      2c17a4: cmp     r1, #0
      2c17a8: ldrne   r12, [r0, #0x1c]   ; 加载 patternData
      2c17ac: add     r0, r0, #32
      2c17b0: vld1.32 {d16, d17}, [r0]   ; 加载 nativePattern
      2c17b4: cmp     r1, #4
      2c17b8: bge     0x2c1818           ; count >= 4 进入向量拷贝
      2c17bc: b       0x2c190c           ; count < 4 进入标量拷贝
      2c17c0~2c17f0:  mov r0, r0         ; 填充 nop 保持文件节区大小与符号偏移完全对齐
      ```
    * 当 `modeIndex >= 11` 时，代码直接跳转至原生分支 `0x2c16e0`：将 `m_isPDAFSupported` 置 0 并跳转至 `0x2c1a9c` 正常完成节点初始化，彻底杜绝越界读取与段错误崩溃。

---

### 10. 从后摄切换至前摄时抛出 IllegalArgumentException 闪退

* **现象描述**：
  * 在相机预览界面点击切换摄像头按钮切至前置自拍时，应用闪退退出。
  * `logcat` 日志中，`ShotCtx` 工作线程抛出未捕获的 `java.lang.IllegalArgumentException`：
    ```text
    11-05 15:49:14.721  8411  9337 I CameraApp: [ShotCtxImpl.java:334:run()-[Thread:Other] ###ShotCtx changeShotMode selectShotMode : mode_front, prev shotmode : mode_normal
    11-05 15:49:14.721  8411  9337 W CameraApp: [ListPreference.java:352:setValue()-[Thread:Other] setValue failed, mKey : key_mode, value : mode_front
    11-05 15:49:14.721  8411  9337 W CameraApp: [ListPreference.java:354:setValue()-[Thread:Other] mEntryValues[0] [mode_panorama_lg_raw]
    ...
    11-05 15:49:14.722  8411  9337 W CameraApp: [ListPreference.java:354:setValue()-[Thread:Other] mEntryValues[15] [mode_manual_camera]
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: FATAL EXCEPTION: ShotCtx
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: Process: com.lge.camera, PID: 8411
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: java.lang.IllegalArgumentException
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: 	at com.lge.camera.settings.ListPreference.setValue(ListPreference.java:356)
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: 	at com.lge.camera.settings.Setting.setSetting(Setting.java:188)
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: 	at com.lge.camera.settings.Setting.setSetting(Setting.java:244)
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: 	at com.lge.camera.settings.SettingCtx.setSettingAllPreferences(SettingCtx.java:262)
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: 	at com.lge.camera.settings.SettingCtx.setSetting(SettingCtx.java:255)
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: 	at com.lge.camera.app.ShotCtxImpl.setSetting(ShotCtxImpl.java:920)
    11-05 15:49:14.722  8411  9337 E AndroidRuntime: 	at com.lge.camera.app.ShotCtxImpl$1.run(ShotCtxImpl.java:338)
    ```
* **原因分析**：
  * **模式语义混淆**：`mode_front` 属于前摄自拍内部运行管线（`FrontMode`）的唯一标识，而非用户模式菜单项。切换至前摄完成后，`ShotCtxImpl` 执行 `setSetting("key_mode", mCurShotMode.getShotModeName(), false)` 触发模式同步。
  * **配置广播冲突**：`SettingCtx.setSetting()` 将 `key_mode` 列在 `setSettingAllPreferences()` 白名单中，导致其被强制同时广播写入后摄配置 `mRearSetting` 与前摄配置 `mFrontSetting`。
  * **可选值越界抛错**：后摄 `key_mode`（`ListPreference`）仅收录后摄具备的 16 种拍摄模式（`mode_normal`、`mode_manual_camera`、`mode_panorama_lg_raw` 等），不存在 `mode_front`。`ListPreference.setValue()` 在找不到对应 entry 且列表非空时，打印 warning 日志后直接执行 `throw new IllegalArgumentException()`，引发线程崩溃。
* **修复方案**：
  * **增强 `ListPreference` 防御性**：
    在 `com.lge.camera.settings.ListPreference.smali` 中修改 `setValue(Ljava/lang/String;)V` 方法，当 `findIndexOfValue(value) < 0` 且 `mEntryValues.length > 0` 时，遍历记录 warning 日志后直接 `return-void`，移除 `throw new IllegalArgumentException()`。
  * **解除 `key_mode` 全量广播**：
    在 `com.lge.camera.settings.SettingCtx.smali` 的 `setSetting(Ljava/lang/String;Ljava/lang/String;Z)Z` 方法中，移除 `key_mode` 跳转至 `setSettingAllPreferences` 的逻辑，使其直接进入 `mCurSetting.setSetting()`，仅向当前激活摄像头的 Preference 同步模式设置，避免前摄模式污染后摄配置。
  * **重新打包预编译应用**：
    使用 `smali.jar` 重新汇编 `classes2.dex` 并更新写入 `vendor/lge/judyln-common/proprietary/product/priv-app/LGCameraApp/LGCameraApp.apk`。


