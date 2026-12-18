# LG G7 (judyln) Hi-Fi Quad DAC 左右平衡在音乐暂停/继续播放后失效清零排查与修复记录

- **涉及机型**：LG G7 ThinQ (`judyln` / `judyln-common`) 及其他搭载 SDM845 + ESS Sabre ES9218P 的机型（如 V35 `judyp`、V40 `judypn`）
- **涉及组件**：
  - HIDL 控制服务：[`hardware/lge/interfaces/hardware/audio/dac/control/2.0/default/DacControl.cpp`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/interfaces/hardware/audio/dac/control/2.0/default/DacControl.cpp)、[`Constants.h`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/interfaces/hardware/audio/dac/control/2.0/default/Constants.h)
  - 厂商预编译音频 HAL：`vendor/lib64/hw/audio.primary.judyln.so`
  - 内核驱动层：[`kernel/lge/sdm845/techpack/audio/asoc/codecs/es9218p.c`](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/techpack/audio/asoc/codecs/es9218p.c)
  - 应用层面板：[`hardware/lge/dac_panel/`](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/dac_panel) (`QuadDACPanelScreen.kt`, `QuadDACViewModel.kt`)
- **状态**：已修复并验证。

---

## 1. 现象与问题表现

用户在系统设置中的 Quad DAC 面板调节左右声道平衡（Balance）：
1. **即时调节有效**：拉动滑块（如向右偏，降低左声道 6dB），耳机内能够立刻听到明显的偏音效果。
2. **检查底层寄存器**：通过 sysfs 节点检查 ES9218P 芯片内部寄存器，左声道衰减成功写入：
   ```bash
   judyln:/ # cat /sys/kernel/es9218_dac/registers | grep -E "(15|16)_REGISTER"
   15_REGISTER     <#15>= 0x0C    # 寄存器 15 写入 12 (0x0C，步长 0.5dB，即 -6dB)
   16_REGISTER     <#16>= 0x00    # 寄存器 16 保持 0 (0dB)
   ```
3. **音乐暂停（Pause）**：再次读取寄存器，数值依然正常保持：
   ```bash
   judyln:/ # cat /sys/kernel/es9218_dac/registers | grep -E "(15|16)_REGISTER"
   15_REGISTER     <#15>= 0x0C
   16_REGISTER     <#16>= 0x00
   ```
4. **继续播放（Resume）**：偏音效果瞬间消失，声音恢复居中；重新读取寄存器发现被重置为 0：
   ```bash
   judyln:/ # cat /sys/kernel/es9218_dac/registers | grep -E "(15|16)_REGISTER"
   15_REGISTER     <#15>= 0x00
   16_REGISTER     <#16>= 0x00
   ```
5. **UI 状态脱节**：控制面板界面上依然残留着上次调整的数值（如 `-6.0 dB`），UI 与底层硬件状态彻底脱节。

---

## 2. 根本原因深度分析

这一现象的本质是 **“上层 HAL 与底层驱动控制通道不一致（双轨冲突）”**。

```mermaid
sequenceDiagram
    autonumber
    participant UI as Quad DAC Panel (UI)
    participant DacControl as DacControl (HIDL Service)
    participant HAL as audio.primary.judyln.so (Audio HAL)
    participant Kernel as es9218p.c (Kernel Driver)
    participant ES9218P as ES9218P Chip (Hardware)

    Note over UI,ES9218P: 阶段 1: 用户在面板调节平衡 (-6dB)
    UI->>DacControl: setLeftBalance(12)
    rect rgb(255, 235, 235)
    Note over DacControl,Kernel: 故障点: 仅写 Sysfs，绕过了 Audio HAL!
    DacControl->>Kernel: 写 /sys/kernel/es9218_dac/left_volume = 12
    end
    Kernel->>ES9218P: I2C 写 Reg 15 = 0x0C (即时听到偏音)
    DacControl-->>UI: 保存属性 persist.vendor.audio.ess.left_balance = 12

    Note over UI,ES9218P: 阶段 2: 音乐暂停 (Pause)
    Note over Kernel,ES9218P: 内核保持 Reg 15 = 0x0C，未做修改

    Note over UI,ES9218P: 阶段 3: 音乐继续播放 (Resume)
    HAL->>HAL: start_output_stream() 触发
    rect rgb(255, 220, 220)
    Note over HAL: 执行硬编码恢复逻辑 lge_set_dac_volume(adev, 3)<br/>HAL 内部 adev->hifi_dac_l_volume 从未被通知，默认始终为 0!
    HAL->>Kernel: ALSA Mixer "Es9018 Left Volume" = 0
    end
    Kernel->>Kernel: es9218_left_volume_put() 触发
    Kernel->>ES9218P: I2C 覆写 Reg 15 = 0x00 !
    Note over ES9218P: 硬件平衡丢失!
    Note over UI: UI 读取系统属性依然是 12，形成残留脱节假象!
```

### 2.1 内核驱动 `es9218p.c` 的行为
在内核驱动 [`es9218p.c`](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/techpack/audio/asoc/codecs/es9218p.c) 中：
- `15_REGISTER`（左声道数字衰减）受控于驱动内部变量 `g_left_volume`；
- `16_REGISTER`（右声道数字衰减）受控于驱动内部变量 `g_right_volume`；
- 提供两种控制途径：
  1. **Sysfs 节点**：`set_forced_left_volume()` 直接解析字符串修改 `g_left_volume` 并写 I2C 寄存器 15；
  2. **ALSA Mixer 控件**：`"Es9018 Left Volume"` 的 `put` 回调 `es9218_left_volume_put()` 解析 ALSA 控件值修改 `g_left_volume` 并写 I2C 寄存器 15。
- 音乐暂停期间，内核既未掉电也未清空 `g_left_volume`，寄存器保持 `0x0C`。

### 2.2 Audio HAL 的自动重置/恢复机制（反汇编分析）
反汇编 LG 官方预编译音频 HAL `vendor/lib64/hw/audio.primary.judyln.so`：

1. **继续播放时触发重置恢复**：
   在 `start_output_stream()`（偏移 `0x4ad80`）中，音频流启动或从暂停唤醒时：
   ```arm
   000000000004ad80: ldr  x8, [x20, #0x6c0]   // 加载 lge_set_dac_volume 函数指针
   000000000004ad84: mov  w1, #0x3            // 模式 3: RESET / RESTORE 恢复模式
   000000000004ad88: mov  x0, x20             // adev
   000000000004ad8c: blr  x8                  // 调用 lge_set_dac_volume(adev, 3)
   ```

2. **恢复逻辑写入 ALSA Mixer**：
   进入 `lge_set_dac_volume`（偏移 `0xa68cc`），当传入模式参数 `3` 时：
   ```arm
   00000000000a6a4c: mov  x0, x23             // ALSA Mixer 控件 "Es9018 Left Volume"
   00000000000a6a54: mov  w2, w21             // 取 adev->hifi_dac_l_volume (HAL 内部全局缓存)
   00000000000a6a58: bl   mixer_ctl_set_value // 写回 ALSA Mixer !
   00000000000a6a5c: mov  x0, x22             // ALSA Mixer 控件 "Es9018 Right Volume"
   00000000000a6a64: mov  w2, w20             // 取 adev->hifi_dac_r_volume (HAL 内部全局缓存)
   00000000000a6a68: bl   mixer_ctl_set_value // 写回 ALSA Mixer !
   ```

3. **原 DacControl 实现漏洞**：
   原版 [`DacControl.cpp`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/interfaces/hardware/audio/dac/control/2.0/default/DacControl.cpp) 的 `setVolumeBalance()` 仅仅向 sysfs 写入了数值，**完全没有通知 Audio HAL**：
   - HAL 内存中的 `adev->hifi_dac_l_volume` 始终是初始默认值 **`0`**；
   - 每次音频流重新启动，HAL 都会忠实地用其内部的 `0` 强行调用 ALSA Mixer 覆写硬件；
   - 内核驱动 `es9218_left_volume_put()` 收到 Mixer 调用后，立即将 `g_left_volume` 与寄存器 15 覆写清零。

### 2.3 Audio HAL 原生支持的参数接口
在反汇编 `audio.primary.judyln.so` 的 `lge_platform_dev_set_parameters()`（偏移 `0x9d590`）时，发现 HAL 实际上早就预留了专用接口：
```arm
000000000009d590: adrp x1, 0x26000
000000000009d594: add  x1, x1, #0x266       // 字符串 "hifi_dac_l_volume"
000000000009d5a0: bl   str_parms_get_int
000000000009d5a8: ldr  w8, [sp, #0xc]       // 解析得到的整数值
000000000009d5b8: str  w8, [x19, #0x4e8]    // 保存至 adev->hifi_dac_l_volume !
000000000009d5bc: blr  x9                   // 调用 lge_set_dac_volume(adev, 1)

000000000009d5c0: adrp x1, 0x30000
000000000009d5c4: add  x1, x1, #0xcae       // 字符串 "hifi_dac_r_volume"
000000000009d5d0: bl   str_parms_get_int
000000000009d5d8: ldr  w8, [sp, #0xc]       // 解析得到的整数值
000000000009d5e8: str  w8, [x19, #0x4ec]    // 保存至 adev->hifi_dac_r_volume !
000000000009d5ec: blr  x9                   // 调用 lge_set_dac_volume(adev, 2)
```

只要通过 Audio HAL 的 HIDL 接口下发参数 `hifi_dac_l_volume=<val>` 与 `hifi_dac_r_volume=<val>`，HAL 就会将数值同步缓存在内存中。后续任何音频流重启/恢复（模式 3），都会使用该缓存值还原硬件，不再被冲刷清零。

---

## 3. 修复方案

### 3.1 增加 HAL 命令定义
在 [`hardware/lge/interfaces/hardware/audio/dac/control/2.0/default/Constants.h`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/interfaces/hardware/audio/dac/control/2.0/default/Constants.h) 中增加两个参数宏：

```cpp
#define SET_SOUND_PRESET_COMMAND "SOUND_PRESET"
#define SET_HIFI_DAC_L_VOLUME_COMMAND "hifi_dac_l_volume"
#define SET_HIFI_DAC_R_VOLUME_COMMAND "hifi_dac_r_volume"
```

### 3.2 同步下发至 Audio HAL
在 [`hardware/lge/interfaces/hardware/audio/dac/control/2.0/default/DacControl.cpp`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/interfaces/hardware/audio/dac/control/2.0/default/DacControl.cpp) 中修改 `setVolumeBalance()`：

```cpp
bool DacControl::setVolumeBalance(Feature direction, int32_t value) {
    int32_t val = std::abs(value);
    switch (direction) {
        case Feature::BalanceLeft: {
            bool ok = set(volumeLeftPath, val);
#ifdef PROPRIETARY_AUDIO_MODULE
            KeyValue kv;
            kv.name = SET_HIFI_DAC_L_VOLUME_COMMAND;
            kv.value = std::to_string(val);
            setAudioHALParameters(kv);
#endif
            return property_set(PROPERTY_LEFT_BALANCE, std::to_string(val).c_str()) == 0 && ok;
        }
        case Feature::BalanceRight: {
            bool ok = set(volumeRightPath, val);
#ifdef PROPRIETARY_AUDIO_MODULE
            KeyValue kv;
            kv.name = SET_HIFI_DAC_R_VOLUME_COMMAND;
            kv.value = std::to_string(val);
            setAudioHALParameters(kv);
#endif
            return property_set(PROPERTY_RIGHT_BALANCE, std::to_string(val).c_str()) == 0 && ok;
        }
        default:
            return false;
    }
}
```

- 使用 `std::abs(value)` 规范化数值，确保符合 ALSA Mixer 与寄存器所期望的非负衰减步进（0 ~ 12）；
- 在包含闭源模块（`PROPRIETARY_AUDIO_MODULE`）环境下，通过 `setAudioHALParameters()` 将当前平衡值同步注入至 Primary Audio HAL，使 `adev->hifi_dac_l_volume` / `adev->hifi_dac_r_volume` 与硬件保持一致；
- 保留原有 sysfs 写入逻辑，确保未放音或开源环境下的双向兼容。

---

## 4. 验证效果

1. **即时性**：滑动平衡滑块，左右耳偏音立刻生效；
2. **防重置验证**：
   - 将左声道拉至 `-6.0 dB`（对应寄存器 15 为 `0x0C`）；
   - 暂停音乐播放，等待数秒；
   - 点击继续播放，声音依然保持原有平衡衰减，没有被重置居中；
   - 读取寄存器验证：
     ```bash
     judyln:/ # cat /sys/kernel/es9218_dac/registers | grep -E "(15|16)_REGISTER"
     15_REGISTER     <#15>= 0x0C
     16_REGISTER     <#16>= 0x00
     ```
     `15_REGISTER` 完美维持为 `0x0C`。
3. **开机与 DAC 开关持久化**：
   - 切换 Quad DAC 开关或重启系统后，由于 `DacControl` 在构造时会读取持久化属性重新调用 `setVolumeBalance()`，Audio HAL 始终持有正确的平衡配置。
