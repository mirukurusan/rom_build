# LG G7 (judyln) Hi-Fi Quad DAC Sound Preset (声音预设) 机制解析与失效排查修复记录

- **涉及机型**：LG G7 ThinQ (`judyln` / `judyln-common`) 及其他搭载 SDM845 + ESS Sabre ES9218P 的机型（如 V35 `judyp`、V40 `judypn`）
- **涉及组件**：
  - 应用层：[`hardware/lge/dac_panel/`](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/dac_panel) (`QuadDACPanelScreen.kt`, `QuadDACViewModel.kt`)
  - HIDL 控制层：[`hardware/lge/interfaces/hardware/audio/dac/control/2.0/default/`](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/interfaces/hardware/audio/dac/control/2.0/default) (`DacControl.cpp`, `Constants.h`)
  - 核心音频 HAL：LG 官方预编译 Primary Audio HAL (`vendor/lib64/hw/audio.primary.judyln.so`)
  - DSP 校准数据库：高通 Hexagon ADSP ACDB (`vendor/etc/acdbdata/Headset_cal.acdb`)
  - 内核驱动层：[`kernel/lge/sdm845/techpack/audio/asoc/codecs/es9218p.c`](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/techpack/audio/asoc/codecs/es9218p.c)
- **状态**：已解决并实机验证通过。在 `device/lge/judyln-common/vendor.prop` 中开启属性门禁即可激活 ADSP 侧的 ACDB 声音预设切换。

---

## 1. 现象与认知误区

### 1.1 异常现象
在基于 AOSP / LineageOS 的第三方开源 ROM 中，进入 LG Quad DAC 控制面板（Quad DAC Panel）切换 **声音预设（Sound Preset）**（包含：普通 Normal、增强 Enhanced、清晰 Detailed、现场 Live、低音 Bass）时：
- 界面选项可以正常勾选或切换；
- 但耳机内听感没有任何 EQ 频响变化，声音预设功能完全不生效。

### 1.2 常见认知误区
在排查该问题时，开发者或高级用户往往容易产生一个直觉性假设：
> “Quad DAC 的声音预设既然写在 DAC 控制面板里，那肯定是在 ESS ES9218P 的内核驱动（`es9218p.c`）中配置芯片寄存器实现的。”

然而查阅内核源码后发现，`es9218p.c` 完全找不到任何 EQ 或声音预设的逻辑。

---

## 2. 软硬件分层定位：ES9218P 与 Sound Preset 的真实关系

### 2.1 内核驱动 `es9218p.c` 实际负责的范围
ESS SABRE ES9218P 是一颗集成了高保真耳放的独立立体声 DAC 芯片。它通过 I2C 总线受控于内核驱动 [`es9218p.c`](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/techpack/audio/asoc/codecs/es9218p.c)，硬件上仅支持以下特性：
1. **数码滤波器（Digital Filter）**：控制芯片内部的硬件 FIR 滚降滤波器（`ess_filter` / `ess_custom_filter`），对应 Short Delay Sharp、Sharp、Slow 及 14 阶自定义抽头。
2. **左右声道平衡（Balance）**：控制 DAC 内部左右声道的模拟音量衰减器（`left_volume`、`right_volume`）。
3. **模拟音量步进控制（AVC Volume）**：模拟音量细分调节（`avc_volume`）。
4. **阻抗与增益模式（Hi-Fi Mode / Impedance）**：普通耳机（Normal，<50Ω）、高阻抗耳机（High Impedance，50Ω~600Ω）以及外接 AUX 模式（`headset_type`）。

**ES9218P 芯片本身完全不具备多段 EQ 音效处理能力，内核驱动中也没有任何 Sound Preset 代码。**

### 2.2 Sound Preset 的真实载体：高通 ADSP + ACDB
LG 原厂 ROM 中的“声音预设”本质上是**软件 DSP 频响曲线（EQ）**，它是跑在高通骁龙 845 平台的 **Hexagon ADSP（音频数字信号处理器）** 上的，依赖高通专属的 **ACDB（Audio Calibration Database）** 音频校准数据库实现。

---

## 3. 全链路调用机制深度剖析

完整的数据与控制链路如下图所示：

```mermaid
flowchart TD
    subgraph UI["1. 应用层 (QuadDACPanel)"]
        A["QuadDACPanelScreen.kt\n选择 Sound Preset (0~4)"] --> B["QuadDAC.setSoundPreset(preset)"]
    end

    subgraph HIDL["2. HIDL 控制层 (DacControl.cpp)"]
        B --> C["vendor.lge.hardware.audio.dac.control@2.0-service.proprietary"]
        C --> D["setAudioHALParameters('SOUND_PRESET', '0~4')\n通过 HIDL 调用 Primary Audio HAL"]
    end

    subgraph HAL["3. 厂商预编译 HAL (audio.primary.judyln.so)"]
        D --> E["lge_set_sound_preset(preset)"]
        E --> F{"检查门禁条件:\nlge_check_adv_hifi_condition()"}
        F -- "support_sound_preset == false\n(拦截报错)" --> G["返回 -1，设置失败\n打印: return false. support_sound_preset false"]
        F -- "support_sound_preset == true\n(放行)" --> H["lge_apply_sound_preset()"]
        H --> I["静音 ES9018 防爆音"]
        I --> J["disable_audio_route -> disable_snd_device"]
        J --> K["重新映射 ACDB 设备 ID:\nlge_get_sound_preset_acdb()"]
    end

    subgraph ADSP["4. 高通 Hexagon ADSP (DSP 固件与调音)"]
        K --> L["ACDB Device ID = 1500 + Preset\n(1500: Normal, 1501: Enhanced,\n1502: Detailed, 1503: Live, 1504: Bass)"]
        L --> M["从 Headset_cal.acdb 读取对应 EQ 拓扑"]
        M --> N["enable_snd_device -> enable_audio_route"]
        N --> O["恢复 ES9018 音量，完成无缝调音切换"]
    end
```

### 3.1 ACDB ID 映射逻辑
逆向分析 `vendor/lib64/hw/audio.primary.judyln.so` 中的 `lge_get_sound_preset_acdb` 函数，其反汇编逻辑如下：

```arm
00000000000a7424: mov  w0, #0x9              // 9 = SND_DEVICE_OUT_HEADPHONES
00000000000a7428: bl   platform_get_snd_device_acdb_id
00000000000a742c: cmp  w0, w19               // 检查当前设备是否为耳机
00000000000a7430: b.ne 0xa746c
00000000000a7434: ldr  w8, [x20, #0x500]     // 读取 sound_preset 编号 (0 ~ 4)
00000000000a7444: add  w20, w8, #0x5dc       // 0x5dc = 1500 (十进制) !
```

音频 HAL 将基础耳机 ACDB ID 直接换算为：
$$\text{ACDB ID} = 1500 + \text{Preset Index}$$

| 预设索引 | 预设名称 (UI) | 目标 ACDB Device ID | 校准文件位置 |
| :---: | :---: | :---: | :--- |
| `0` | Normal (普通) | **1500** (`0x05DC`) | `vendor/etc/acdbdata/Headset_cal.acdb` |
| `1` | Enhanced (增强) | **1501** (`0x05DD`) | `vendor/etc/acdbdata/Headset_cal.acdb` |
| `2` | Detailed (清晰) | **1502** (`0x05DE`) | `vendor/etc/acdbdata/Headset_cal.acdb` |
| `3` | Live (现场) | **1503** (`0x05DF`) | `vendor/etc/acdbdata/Headset_cal.acdb` |
| `4` | Bass (低音) | **1504** (`0x05E0`) | `vendor/etc/acdbdata/Headset_cal.acdb` |

经二进制检索确认，`Headset_cal.acdb` 中完整预置了 1500 到 1504 的全部 DSP 调音参数块。

---

## 4. 故障根本原因定位

反汇编预编译 HAL 的初始化函数 `lge_init_hifi_sound_preset_func`（位于 `0xa78d4`）：

```arm
lge_init_hifi_sound_preset_func:
   a78f8: adrp x0, #0x2d000
   a7904: add  x0, x0, #0xe48       // "persist.vendor.lge.audio.hifi_adv_support"
   a78fc: adrp x2, #0x24000
   a7908: add  x2, x2, #0x810       // 默认值 "0"
   a790c: mov  x1, sp
   a7924: bl   property_get
   a7954: mov  x0, sp
   a7958: bl   atoi
   a7964: cmp  w0, #0x1             // 比较属性值是否为 1
   a7980: cset w23, eq
   a7988: strb w23, [x19, #0x4fc]   // 存储至 adev->support_sound_preset
```

再看 `lge_check_adv_hifi_condition`（位于 `0xa22d8`）：
- 检查 `hifi_dac_enable == true`（Hi-Fi DAC 已开启）
- 检查 `mqa_enable == false`（未处于 MQA 硬件解码流）
- 检查 `dop_status == 0`（未处于 DSD over PCM 播放）
- **检查 `adev->support_sound_preset == true`**（要求偏移 `0x4fc` 为 1）

在当前的 `device/lge/judyln-common/vendor.prop` 中：
- **完全没有配置 `persist.vendor.lge.audio.hifi_adv_support` 属性**。
- `property_get` 回退默认值 `"0"`，导致 HAL 初始化时将内部标志位 `support_sound_preset` 永久置为 `false`。
- 上层即便正常下发了 `SOUND_PRESET` 指令，HAL 也会立刻退出并报错：
  ```text
  lge_set_sound_preset: return false. support_sound_preset false
  ```

---

## 5. 修复方案实施

### 5.1 添加配置属性
在 [`device/lge/judyln-common/vendor.prop`](https://github.com/mirukurusan/android_device_lge_judyln-common/blob/lineage-23.2/vendor.prop) 的 `# Audio` 区块中显式增加属性：

```properties
# Audio
ro.hardware.audio.primary=judyln
persist.vendor.lge.audio.hifi_adv_support=1
```

### 5.2 SELinux 上下文完备性分析
增加该属性后，**无需修改或新增任何 SELinux 策略**。系统原有的策略已完全打通该属性的访问通道：

1. **属性标签自动匹配**：
   [`hardware/lge/sepolicy/vendor/property_contexts`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2/sepolicy/vendor/property_contexts#L6) 中已存在前缀通配规则：
   ```text
   # DAC
   persist.vendor.lge.audio.                        u:object_r:vendor_audio_prop:s0
   ```
   因此 `persist.vendor.lge.audio.hifi_adv_support` 在编译期会被自动标记为 `vendor_audio_prop`。

2. **写入权限通畅**：
   [`device/qcom/sepolicy_vndr/legacy-um/legacy/vendor/common/vendor_init.te`](https://github.com/LineageOS/android_device_qcom_sepolicy_vndr/blob/lineage-23.2-legacy-um/legacy/vendor/common/vendor_init.te#L83) 中已有：
   ```te
   set_prop(vendor_init, vendor_audio_prop)
   ```
   开机时 `vendor_init` 读取并加载 `vendor.prop` 不会产生 AVC Denied。

3. **读取权限通畅**：
   [`device/qcom/sepolicy_vndr/legacy-um/legacy/vendor/common/hal_audio.te`](https://github.com/LineageOS/android_device_qcom_sepolicy_vndr/blob/lineage-23.2-legacy-um/legacy/vendor/common/hal_audio.te#L60) 中已有：
   ```te
   get_prop(hal_audio, vendor_audio_prop)
   ```
   加载闭源库 `audio.primary.judyln.so` 的服务 `hal_audio_default` 隶属于 `hal_audio` 域，具备合法的读取权限。

---

## 6. 验证流程与依据

### 6.1 动态热验证（免刷机）
通过 root 权限临时注入属性并重启音频 HAL，即可立即验证听感：

```bash
# 1. 提升为 root
adb root

# 2. 注入开启属性
adb shell setprop persist.vendor.lge.audio.hifi_adv_support 1

# 3. 杀掉旧的 Audio HAL 进程触发重启与重新初始化
adb shell pkill -f "android.hardware.audio"
```

### 6.2 Logcat 判定标准
插上耳机并播放音乐，在 Quad DAC 面板中切换声音预设，执行：
```bash
adb logcat -s lge_audio_adv_hifi
```
当配置生效时，可以看到预编译 HAL 成功完成了 ACDB 重定向，日志输出如下：
```text
lge_audio_adv_hifi: lge_set_sound_preset: sound_preset 1
lge_audio_adv_hifi: lge_get_sound_preset_acdb: original acdb_dev_id 9, new_acdb_dev_id 1501
lge_audio_adv_hifi: lge_apply_sound_preset: SOUND_PRESET acdb change to 1501
```
同时耳机中能明显听到增强模式（Enhanced）、低音模式（Bass）等对应的 DSP EQ 频响切换。

---

## 7. 总结

| 维度 | 结论 / 细节 |
| :--- | :--- |
| **内核驱动角色** | `es9218p.c` 仅控制 ES9218P 的数码滤波（FIR）、左右声道平衡、模拟音量步进及阻抗检测，无任何 EQ 功能。 |
| **功能真实归属** | 属于高通 ADSP 侧的 ACDB 1500~1504 音频校准曲线切换。 |
| **失效根因** | 缺少系统属性门禁 `persist.vendor.lge.audio.hifi_adv_support=1`，导致预编译 HAL 拒绝切换 ACDB。 |
| **解决措施** | 在 `device/lge/judyln-common/vendor.prop` 中添加该属性，SELinux 上下文自动继承无需变更。 |
