# judyln (LG G7) FM 收音机问题 —— 分析与修复记录

- 修复日期：2026-09-24（初版修复）/ 2026-09-29（实机验证与内核完备修复）
- 状态：
  - 症状一（打开无声）、症状二（白噪音）、症状三（耳机↔扬声器切换）：**全部修复并实机验证通过！**
    - 症状一/二：通过应用侧 `handle_fm` 与配置侧 `FM_LNA_ENABLE` 自动使能修复（打开 FM 立刻有声，弱信号明显改善）；
    - 症状三：通过内核侧**路线 B2 + DAPM 路由补齐**彻底解决（`tfa98xx` 驱动新增 `SPK Hostless Enable` mixer 控件；内核 DAPM 补齐 `QUAT_MI2S_RX_DL_HL` ← `SLIM0_DL_HL` 路由，激活扬声器硬件后端）；应用侧完全撤除方案 A 的静音 AudioTrack 保持流，回到“纯发参数”（`handle_fm` 停/起与音量重发）规范。
- 相关配置与内核改动：
  - `kernel/lge/sdm845/techpack/audio/asoc/codecs/tfa9872/tfa98xx.c` & `inc/config.h`（路线 B2：`SPK Hostless Enable` 控制功放 hostless 启停）
  - `kernel/lge/sdm845/techpack/audio/asoc/msm-pcm-routing-v2.c`（补齐 `{"QUAT_MI2S_RX_DL_HL", "Switch", "SLIM0_DL_HL"}` DAPM 路径，使 PCM 5 hostless 前端驱动 QUAT_MI2S_RX 后端激活）
  - `device/lge/judyln-common/audio/mixer_paths_tavil.xml`（`play-fm speaker` 加入 `SPK Hostless Enable = 1`；恢复 `3rdP-speaker-protected`；`play-fm` 加入 `FM_LNA_ENABLE = On`）
  - `vendor/qcom/opensource/commonsys/fm/fmapp2/src/com/caf/fmradio/FMRadioService.java`（`handle_fm` 路由重起与 400ms 音量延时恢复）
- 相关文档：`AUDIO_EARPIECE_FIX.md`（同一轮 639ad89 引入的听筒无声问题）

---

## 0. 结论摘要

FM 的三个长期症状（**打开无声需两次静音切换 / 白噪音必须挑耳机线角度 / 耳机↔扬声器切换无效**）根源都在
**软件栈协议不匹配**：ROM 用的是 **LG 预编译音频 HAL**（LG 自家 FM 应用/框架的配套二进制），而 FM 应用是
**AOSP/CAF 的 `fmapp2`**，两者使用的 Audio HAL 参数键不同：

| 症状 | 根因 |
|---|---|
| 打开无声 | LG HAL 在 FM 启动序列末尾用 `-1.0` 哨兵调用音量函数，被钳位成 **0**，应用侧没有重发音量 |
| 白噪音 | 天线 LNA 只能由 `FM_LNA_ENABLE` 打开，而 HAL 仅在收到 **`FmRadioStart`** 参数时才写它；CAF 应用从不发这个键 |
| 切换无效 | 应用发 `fm_routing`，**HAL 里根本没有这个键**；HAL 的 `routing` 键又被 AudioFlinger 过滤（应用发不出去），实际可用的是 `handle_fm` 停 + 起 |

修复做法：在 `fmapp2` 侧改用 LG HAL 真正认识的参数键（`FmRadioStart`、`fm_speakerphone`、`handle_fm`），并补一次音量重发。

---

## 1. 背景

### 1.1 硬件通路

| 环节 | 说明 |
|---|---|
| FM 芯片 | WCN3990（dts 中 `qcom,wcn-btfm`），天线即耳机线 |
| 天线 LNA | `tlmm GPIO128` 使能 + `PM8998 L16` 供电（`sdm845-judy_common-sound.dtsi:120-121`） |
| FM 音频回环 | FM 音频经 **SLIMBUS_8** 回环进编解码器：`SLIMBUS_6_RX Port Mixer SLIM_8_TX`（耳机）/ `QUAT_MI2S_RX Port Mixer SLIM_8_TX`（扬声器，走 TFA9872 功放） |
| FM 音量控制 | `SLIMBUS_8 LOOPBACK Volume`（HAL 侧 `FM_RX_VOLUME`） |

内核侧的 LNA 控制只有一条路径：混音控件 **`FM_LNA_ENABLE`**（枚举文本 `Off` / `On`），由 `fmradio_lna_state_put()`
（`kernel/lge/sdm845/techpack/audio/asoc/sdm845.c`）驱动 GPIO/稳压器。**驱动 probe 时默认把 GPIO 置低、稳压器关闭**，
所以没有谁去写这个控件时，LNA 一直是不工作的状态。

另一个控件 `FM_RF_ENABLE`（射频开关，`tlmm 92`）只在部分机型/版本的 dts 里提供 —— 例如 KR/LAO 的
`*-sound_kr_rev-a.dtsi` 有 `lge,fmradio-rf-ctrl-gpio`，而公共的 `sdm845-judy_common-sound.dtsi` 没有。
dts 未提供该属性时，写 `FM_RF_ENABLE` 会返回 `-EINVAL`（内核 `fmradio_rf_ctrl_*` 直接 return -EINVAL，无害）。
LG HAL 的 `FmRadioStart` 会把同一个值同时写进这两个控件，因此有 RF 开关的机型会一并被正确设置。

### 1.2 软件栈

- `639ad89 judyln-common: switch back to prebuilt audio HAL` 之后，音频 HAL 改为 **LG 预编译** `vendor/lib64/hw/audio.primary.judyln.so`
  （`proprietary-files.txt` 里由 `audio.primary.sdm845.so` 重命名而来）。它是 LG 自家 FM 应用/框架的配套二进制。
- FM 应用是 **`fmapp2`**（包名 `com.caf.fmradio`），源码就在本仓库：`vendor/qcom/opensource/commonsys/fm/fmapp2`，
  由 `device/lge/sdm845-common/sdm845.mk` 的 `PRODUCT_PACKAGES += FM2` 编入。
- 因此：**应用说的是 AOSP/CAF 的方言，HAL 只认 LG 的方言。**

### 1.3 双方参数键对照

| 用途 | AOSP/CAF 应用发出的键 | LG 预编译 HAL 实际支持的键 |
|---|---|---|
| 启动/停止 FM 音频 | `handle_fm=<device\|DEVICE_OUT_FM>` | `handle_fm`（同左）、`fm_audio=activate/deactivate` |
| 切换输出设备 | `fm_routing=<device\|DEVICE_OUT_FM>` ❌ **HAL 无此键** | `handle_fm` 停+起（可用）、`fm_speakerphone=on\|off`（可用）、`routing=<device>`（HAL 有，但被 AudioFlinger 过滤，应用发不出去） |
| 设置音量 | `fm_volume=<0..1>` | `fm_volume`（同左） |
| 静音 | `fm_mute=0/1` | `fm_mute`（同左） |
| 天线 LNA / RF | ❌ 应用从不发 | `FmRadioStart=On\|Off` ← **值会被原样当作枚举名写入 `FM_LNA_ENABLE` / `FM_RF_ENABLE`** |

> `fm_routing` 这个字符串在预编译 HAL 二进制里**不存在**（`strings` 可验证），因此应用发的切换请求被静默丢弃。
> `FmRadioStart` 的值必须是 `On` / `Off`（内核枚举文本），不能是 `1`/`0`；`fm_speakerphone` 的值是小写 `on`/`off`。
> 应用能发出的键只有：`handle_fm`、`fm_volume`、`fm_mute`、`fm_speakerphone`、`FmRadioStart`（`routing` 会被 AudioFlinger 拦掉）。

---

## 2. 症状与根因

### 2.1 症状一：打开 FM 无声，必须点两次静音/取消静音

**根因：FM 启动序列末尾把 FM 音量写成了 0。**

`adb logcat | grep audio` 中的时间线（`audio_hw_fm` 标签）：

| 时刻 | 事件 |
|---|---|
| 36.080 | 应用发 `fm_volume=0.2511894` → HAL 写 `SLIMBUS_8 LOOPBACK Volume = 1091` |
| 36.082 | 应用发 `handle_fm=1048580` → `fm_start` 开始，应用 `play-fm headphones` 路径 |
| 36.096 | 又一次 `fm_set_volume` → 1091 |
| 36.098 | `select_devices: done` |
| **36.172** | `fm_set_volume: (-1.000000)` → `lge_fm_calc_volume: (-1.000000) Under 0.0, assuming 0.0` → **`Setting FM volume to 0`** |
| 36.173 | `fm_start: exit` |
| 41.234 | 点“取消静音” → `fm_set_volume(0.2511894)` → 1091 → 出声 |

反汇编 `lge_set_fm_volume`（HAL 0xa1dfc）：

```asm
fmov s2, #-1.0
fcmp s0, s2
fcsel s0, s1, s0, eq     ; 入参 == -1.0 时改用后备值 s1
```

即 `-1.0` 本是 LG 约定的“使用后备值”哨兵，但 FM 启动路径这次把 `-1.0` 直接交给钳位函数 `lge_fm_calc_volume`，
被钳成 0 → 启动即静音；直到下一次 `fm_set_volume(fmmod.fm_volume)`（静音切换或 `routing=` 参数）才恢复。
**这是 LG 预编译 HAL 的缺陷，配置层无法修正，只能在应用侧重发音量。**

旁证：`lge_fm_calc_volume` 里乘了一个增益因子（取自属性 `vendor.lge.fm_gain_control_speaker` /
`vendor.lge.fm_gain_control_headset`，默认 `0.53`，详见 §3.9）：
`0.2511894 × 0.53 × 8192 ≈ 1091`，与日志数值完全一致。该属性也可用来调整 FM 整体音量。

### 2.2 症状二：白噪音严重、必须把耳机线摆到极苛刻的角度

**根因：天线 LNA 从未被打开。**

- 内核 probe 时 `gpio_direction_output(fmradio_lna_en_gpio, 0)`、`lna_regulator_enabled = false`（`sdm845.c`）；
  全内核只有 `FM_LNA_ENABLE` 枚举能打开它。
- LG 预编译 HAL 只在收到 **`FmRadioStart`** 参数时才写这两个控件 —— 反汇编 `lge_audio_extn_fm_set_parameters`（0x865b8 起）：

```asm
865b8: "FmRadioStart"            ; 取参数值
86604: "FM_RF_ENABLE"  → mixer_ctl_set_enum_by_string(ctl, value)
86674: "FM_LNA_ENABLE" → mixer_ctl_set_enum_by_string(ctl, value)
```

- 而 `fmapp2` 里完全没有 `FmRadioStart` 这个键（它是 LG 私有协议），于是 LNA 永远是 Off → 灵敏度骤降 →
  只有极强信号（线材正好充当良好天线）时才能听清，其余全是白噪音。

### 2.3 症状三：FM 的“耳机/扬声器”切换按钮无效

**根因：应用发 `fm_routing=<device|DEVICE_OUT_FM>`，而 LG 预编译 HAL 没有实现这个键。**

- 日志证据：`fm_routing=1048578`（`FM|SPEAKER`）到达 `adev_set_parameters` → `audio_extn_fm_set_parameters: Enter`
  后**再无任何动作**（没有 `select_devices`、没有路径应用），与现象一致。
- 二进制证据：HAL 里没有 `fm_routing` 字符串，却有 `handle_fm` / `fm_volume` / `fm_mute` / `fm_restore_volume` /
  `routing` / `fm_speakerphone` / `FmRadioStart` / `fm_audio`。
- LG HAL 的实际机制（反汇编 `fm_set_parameters` 0x857f0 起）：键 **`routing=<val>`** →

```c
fm_set_volume(adev, 当前音量, persist=0);      // 顺带重发当前音量
if (val > 0) {
    select_devices(adev, 18);                 // 18 = USECASE_AUDIO_PLAYBACK_FM
    if (val == 2) fm_speaker_start(adev);     // 扬声器：再打开 PCM 102 硬件回环
}
```

  `fm_speaker_start()` 里是 `pcm_open(card, 102)` + `pcm_start`（LG 备选的独立回环），
  另有 `fm_speakerphone=on|off` 用来改 FM usecase 的输出设备列表。

- **但 `routing` 这个键对应用不可达**：用 `AudioManager.setParameters("routing=2")` 实测被 AudioFlinger 拦下：

```
AudioFlinger: logFilteredParameters: UID 10460, 1 KVP rejected: routing=2
AudioSystem-JNI: Command failed for android_media_AudioSystem_setParameters: -22
```
  参数根本没有到达 HAL（HAL 侧完全没有 `adev_set_parameters: enter: routing=` 的日志）。原因：`routing` 在 AOSP 里是
  **stream 级**参数，AudioFlinger 的全局 `setParameters` 白名单会丢弃它（app 调用者只允许少数字符串参数）。

- 因此真正可用的切换方式是 **重启 FM 音频路径**：LG HAL 的 `handle_fm` 分支语义（反汇编 0x858e0 起）为

```c
if (val & AUDIO_DEVICE_OUT_FM) {          // 带 FM 位（0x100000）
    if (已在运行) 什么都不做;              // ← 必须先停
    reassign_device_list(adev, val & ~AUDIO_DEVICE_OUT_FM, "");  // 设备来自参数
    fm_start(adev);                       // 在新设备上重新起 FM 路径
} else {                                  // 不带 FM 位
    if (在运行) { fm_set_volume(0); usleep(2000); fm_stop(adev); }
}
```

  即：`handle_fm=<设备>`（停）→ `handle_fm=<设备|DEVICE_OUT_FM>`（在新设备上起）。这与应用启动 FM 时用的是同一套
  参数（启动时发的就是 `handle_fm=1048580` = `FM|WIRED_HEADSET`，日志证明它把 FM 正确路由到耳机），因此可靠。

---

## 3. 修复内容

### 3.1 应用侧（本次修改）

文件：`vendor/qcom/opensource/commonsys/fm/fmapp2/src/com/caf/fmradio/FMRadioService.java`

| # | 位置 | 改动 | 对应症状 |
|---|---|---|---|
| 1 | 常量区（`DEFAULT_VOLUME_INDEX` 之后） | 新增 `FM_PARAM_SPEAKERPHONE` / `FM_PARAM_HANDLE_FM` / `FM_VOLUME_RESTORE_DELAY_MS`、参数键与含义注释 | — |
| 2 | `startFM()` 的 `configureFMDeviceLoopback(true)` 之后 | 提交 `mFmVolumeRestoreHandler` | 2.1 |
| 3 | 新增 `mFmVolumeRestoreHandler`（紧随 `mFmVolumeHandler`） | 延时 400 ms 后调用 `setCurrentFMVolume()`，覆盖 HAL 启动末尾写入的 0 音量 | 2.1 |
| 4 | `configureFMDeviceLoopback()` 中“残留硬件回环”分支 | `fm_routing=` → `fm_speakerphone=off` + `handle_fm=<耳机>`（停掉残留路径） | 2.3 |
| 5 | `enableSpeaker(boolean)` | `fm_routing=` → `fm_speakerphone=on\|off` + **`handle_fm=<设备>`（停）→ `handle_fm=<设备\|DEVICE_OUT_FM>`（在新设备上重起）** + 延时重发音量；同时删掉不再使用的局部变量 `mAudioDeviceType` | 2.3 |
| 6 | 其余 `handle_fm=` 字面量 | 统一改用 `FM_PARAM_HANDLE_FM` 常量 | — |
| 7 | 音频保持流（§3.6 方案 A） | 新增工作线程 `mFmSpkKeepAliveThread` 与静音 AudioTrack 保持流，用于点亮 TFA9872 扬声器功放 | 2.3 |

编号 2/4/5 的改动位于 `mUseAudioSession == false` 的分支（本机默认，`ro.vendor.fm.use_audio_session`
未设置，即日志中实际使用的路径）。

> **注（症状二迁移）**：早期曾尝试在应用层通过 `FmRadioStart=On|Off` 控制 LNA。现已完全移至配置层 `mixer_paths_tavil.xml` 实施（见 §3.2），`fmapp2` 源码已清理掉相关的私有参数调用，实现应用解耦。

### 3.1.1 迭代记录

| 症状 | 历史做法 | 当前做法 | 理由 |
|---|---|---|---|
| 症状二（白噪音 / LNA） | `fmapp2` 发送 `FmRadioStart=On\|Off` | 在 `mixer_paths_tavil.xml` 的 `play-fm*` 路径中直接配置 `<ctl name="FM_LNA_ENABLE" value="On" />` | 解耦应用层，标准 AOSP/第三方 FM 应用皆可生效；HAL 启/停音频路径时通过 `audio_route` 自动开关 LNA |
| 症状三（耳机↔扬声器） | 第一版：改用 `routing=<设备>` ❌ | 第二版：`fm_speakerphone` + `handle_fm` 停/起 + 方案 A（静音 keep-alive 播放流） | `routing` 键被 AudioFlinger 拦截过滤；功放依赖播放流点亮 |

### 3.2 配置侧修改（`audio/mixer_paths_tavil.xml`）

- **症状二（天线 LNA 使能）**：
  - 全局默认保持 `<ctl name="FM_LNA_ENABLE" value="Off" />`。
  - 在 `<path name="play-fm">`、`<path name="play-fm headphones">`、`<path name="play-fm speaker">` 路径中均加入：
    ```xml
    <ctl name="FM_LNA_ENABLE" value="On" />
    ```
  - **原理**：HAL 在启动 FM 路由（`fm_start`）时调用 `select_devices`，`audio_route` 自动将 `FM_LNA_ENABLE` 置为 `On`（打开天线 LNA）；当 FM 停止注销路径（`fm_stop`）时，`audio_route` 自动恢复为全局初始值 `Off`。
- **扬声器保护路径**：
  - 恢复 `3rdP-speaker-protected` 路径（预编译 LG HAL 在切换扬声器时按名引用，内容映射到 `PRI_MI2S_RX_VI_FB_MUX = QUAT_MI2S_TX`）。

### 3.3 验证要点

```bash
# 启动 FM：LNA 必须先开（HAL 侧应打印 FM LNA Enable : On）
adb logcat -s audio_hw_fm | grep -E 'FM (LNA|RF) Enable'
# 音量要被重设，而不是停在 0（386 = 音量×0.53×8192 附近）
adb logcat -s audio_hw_fm | grep 'Setting FM volume'
# 切换扬声器：期望先 fm_speakerphone=on，再 handle_fm 停/起
adb logcat -s FMService   | grep -E 'keyValPairs|speakerOn'
adb logcat -s audio_hw_fm | grep -E 'fm_stop|fm_start|select_devices|Apply path'
# 期望能看到：out_snd_device(...: speaker) 与 Apply path: play-fm speaker
# 内核里直接确认 LNA 状态（需 root）
tinymix 'FM_LNA_ENABLE'                             # 期望 On
```

### 3.5 症状三：二次实测（2026-09-24 19:04）与当前状态

**已确认走通的部分**（`handle_fm` 停/起方案生效）：

```
19:04:23.740 handle_fm=2        → fm_set_volume(0) → fm_stop → disable play-fm headphones / snd_device 9
19:04:23.816 handle_fm=1048578  → fm_start → select_devices: out_snd_device(2: speaker)
                                → changing use case play-fm output device from(9: headphones) to (2: speaker)
19:04:23.821 enable_snd_device: snd_device(2: speaker) → Apply path: speaker
19:04:23.822 enable_audio_route: apply mixer and update path: play-fm speaker ✓
19:04:24.265 fm_volume=0.06576619 → Setting FM volume to 286   （扬声器 dB 曲线下的音量，由延时重发补上）
```
即：设备选择、混音路径、音量三件事都做对了（`play-fm speaker` 路径与 judyp/V35 完全相同）。

**扬声器仍无声，日志暴露出两个「缺失资源」**（LG HAL 在**每次**使能扬声器设备时都会跑
`audio_hw_3rdP_spkr_prot` 扬声器保护流程）：

```
E audio_route: unable to find path '3rdP-speaker-protected'
V lge_audio_3rdP_spk_prot_enable: cannot open device 81 for card 0: No such file or directory
E send_app_type_cfg_for_device: Could not get ctl for mixer cmd - Audio Stream Capture 81 App Type Cfg
```

1. **mixer 路径 `3rdP-speaker-protected` 缺失** —— 该路径由 639ad89 引入，在"还原 V40 差异"那一步被我删除；
   实测证明**预编译 LG HAL 需要按这个名字应用它** → 已恢复（`audio/mixer_paths_tavil.xml:2035`，
   内容 `PRI_MI2S_RX_VI_FB_MUX = QUAT_MI2S_TX`，与 `spkr-vi-record` 同一控件）。
2. **捕获设备 81 不存在** —— HAL 的 `USECASE_AUDIO_3RDP_SPKR_PROT_TX` 要开一个 capture FE（81），
   内核里没有该设备；V40 配置里这个 usecase 映射到 capture id **91**（639ad89 的 `pcm_ids` 有这条，已被删除）。
   要恢复哪条 id 需先确认内核实际有哪些 capture FE。

**该路径是否有效：已确认有效**（2026-09-29 设备实测）—— 预编译 LG HAL 确实按名应用它，且取值合法：

```
tinymix -a PRI_MI2S_RX_VI_FB_MUX
    → >ZERO SENARY_TX QUAT_MI2S_TX   （可选值含 QUAT_MI2S_TX）
tinymix PRI_MI2S_RX_VI_FB_MUX QUAT_MI2S_TX
    → rc=0                           （写入成功）
logcat: enable_audio_route: apply mixer and update path: 3rdP-speaker-protected
        audio_route: Apply path: 3rdP-speaker-protected                  （无报错）
```

判定该取值是否合法**只看 techpack 的 `CONFIG_SND_SOC_TFA9872`**（`techpack/audio/config/sdm845auto.conf`
第 60/88 行，经 `techpack/audio/Makefile` 的 `-include sdm845autoconf.h` 注入），它是**按 sdm845 平台**
生效的，judyp/judypn 构建同理；主线 `.config` 与设备 `/proc/config.gz` 里的
`# CONFIG_SND_SOC_TFA9872 is not set` 只反映主线内核配置，**与 techpack 音频驱动无关**，
不要据此判定此路径无效。

**相关属性**（`device/lge/sdm845-common/vendor.prop`）：
`vendor.audio.feature.spkr_prot.enable=true`（保护流程开启）、
`vendor.audio.feature.external_speaker_tfa.enable=false`（HAL 不通过 `libextspkr_tfa.so` 驱动 TFA 功放 ——
该库也不在本 ROM 里；功放由**内核 tfa98xx 驱动** + mixer 里的 `SPK Profile` 等控件驱动）。

**下一步需要的三份数据**（据此决定最终改法）：

| # | 命令 / 操作 | 用途 |
|---|---|---|
| 1 | `adb shell tinymix \| grep 'Audio Stream Capture'` | 枚举内核真实存在的 capture FE id，决定 `USECASE_AUDIO_3RDP_SPKR_PROT_TX` 该指到哪个 |
| 2 | 播放音乐到扬声器 + FM 切到扬声器，各抓一次同样的日志（见 §3.3 的标签） | 对比"能出声的扬声器场景"多做了哪些步骤（功放使能 / `SPK Profile` / `lge_nxp_stereo` / 3rdP 流程是否成功） |
| 3 | 两种场景下 `adb shell tinymix \| grep -iE 'SPK\|Profile'` 与 `adb shell dmesg \| grep -i tfa` | 判断功放（TFA9872）在 FM 场景下是否根本没被打开 / profile 是否不同 |

若对比显示功放在能出声的场景里被显式打开（例如某个 `SPK Profile` 写入），则把它补进 `play-fm speaker` 路径即可；
若两种场景日志完全一致却只有 FM 无声，则问题在 FM 数据源到 QUAT_MI2S 的回环本身（LG 备选的 PCM 102 机制正是为此存在，
但应用侧不可达），需要另寻方案。

### 3.6 症状三：根因确认（2026-09-24 19:30/19:31 对照日志）

把「音乐播放到扬声器」（有声音）与「FM 切到扬声器」（无声）两份日志并排对比，差别只有一处、且是决定性的：

**能出声（deep-buffer-playback → speaker）**：

```
start_output_stream: enter ... usecase(0: deep-buffer-playback) devices(0x2)
select_devices: out_snd_device(2: speaker)
Apply path: deep-buffer-playback speaker
select_devices: done
I/tfa98xx_hw_params(): tfa98xx_profile 0            ← 内核 TFA 驱动被 hw_params 唤醒
I/_tfa98xx_mute(): _tfa98xx_mute: start tfa amp     ← 功放被启动
I/tfa_start(): [cold] device:TFA profile:mboom      ← 以 mboom profile 起振
```

**无声（play-fm → speaker）**：

```
fm_start: enter → select_devices: out_snd_device(2: speaker)
Apply path: speaker → Apply path: play-fm speaker → select_devices: done → fm_start: exit
（此后没有任何 tfa98xx / tfa_start 内核日志）
```

**根因**：TFA9872 功放由内核 `tfa98xx` 驱动在「**扬声器后端上有一条真实的播放流**（`tfa98xx_hw_params`）」
时才启动。FM 播放是 **hostless 用例**（没有输出流、没有 PCM 打开），所以功放始终不被启动 → 扬声器无声；
而耳机（SLIMBUS_6 → 编解码器）不需要功放，所以耳机一直正常。

LG 的 HAL 对此本来有对策：`fm_speaker_start()` 会打开一路**专用 PCM（device 102）**来点亮功放 —— 日志里能看到它
被调用了两次（一次在媒体播放时、一次在 FM 切扬声器时），两次都因为**内核没有 device 102** 而失败：

```
fm_route: routing device(2)
fm_speaker_start: cannot open device 102 for card 0: No such file or directory
fm_speaker_start: Problem in FM Speaker start: status(-5)
```

（媒体场景那次失败无妨 —— 媒体自己的播放流已经把功放启动了；FM 场景没有任何流，于是静音。）

因此这一步**不是 mixer 配置能解决的**：`play-fm speaker` 的路径/音量/设备选择都已经正确，缺的是"让内核把功放启动起来"
这一动作。

**可立即验证该结论的实验**（无需重新构建）：FM 切到扬声器（无声）时，播放任意音乐 → 若 FM 声音随即出现
（与音乐混在一起），则功放启动依赖得到确认。

**两条修法**：

| 方案 | 内容 | 代价 |
|---|---|---|
| **A. 应用侧 keep-alive 播放流**（推荐先做） | 在 `fmapp2` 中：FM 输出为扬声器期间，后台保持一路**静音 AudioTrack**（`setPreferredDevice(扬声器)`）持续播放，用它代替缺失的 PCM 102 点亮功放；切回耳机时释放 | 仅改应用（~20 行），可立即验证；副作用是这段时间扬声器设备被占用 |
| B. 内核侧（原厂等价） | 让内核在 hostless 的 FM 播放场景自己启动功放：**B1** 补齐原厂 PCM device 102 的链接布局；**B2** 给 `tfa98xx` 驱动加一条显式启动路径并由 mixer 路径驱动 —— 详见 **§3.7** | 内核改动；B1 牵动全局 PCM 编号、风险高，B2 自包含、较推荐 |

补充观察（支持 A）：媒体日志里 HAL 在扬声器设备被选中的瞬间就会尝试 `fm_speaker_start`（`fm_route: routing device(2)`），
说明 LG 的设计就是「只要扬声器被激活且 FM 在跑，就要有一路播放流把功放带起来」。

**实测确认**（用户操作）：FM 切到扬声器后播放音乐 → 扬声器同时出现 FM 声音；音乐暂停几秒 → FM 声音随之消失。
即功放的启动/停止确实由「扬声器后端上是否存在播放流」驱动 ✓。

**方案 A 已实施**（`FMRadioService.java`）：一路 **MODE_STATIC 的静音 AudioTrack**（48 kHz / 立体声 / 16 bit，
写满静音后 `setLoopPoints` 无限循环，`setPreferredDevice(TYPE_BUILTIN_SPEAKER)`），用它代替缺失的 PCM 102 点亮功放。

首版直接在按键路径上创建并播放该流，实测**每次冷启动 FM 应用后首次切换会卡约 10 秒**（日志显示 10 s 间隔正好落在
`getOrCreate…()`/`play()` 内），而同一台机器「开机后第一次用媒体播放器放扬声器」是**秒出声**的 —— 说明这 10 秒不是
平台通用开销，而是 **FM 应用进程内第一次往扬声器建立播放流的代价**（AudioFlinger 客户端/输出流/功放 bring-up 的组合，
进程内只付一次；第二次切换就快了）。因此修法是**把这笔一次性开销从按键路径挪走**：

| 组成 | 作用 |
|---|---|
| 专用 `HandlerThread`（`mFmSpkKeepAliveThread`） | 建流/播放/暂停全部在**工作线程**上做，绝不阻塞处理切换的 binder/UI 线程 |
| `getOrCreateFmSpkKeepAliveTrack()` | 只创建一次（静音 + 循环 + 定向扬声器），后续复用 |
| `mFmSpkKeepAliveStart` / `Pause` / `Release` | 播放 / 暂停（保留对象）/ 释放，post 到上述线程 |
| `mFmSpkKeepAliveWarmUpPause` | 预热结束用的延时任务（若已切到扬声器则不暂停） |

调用点：

| 位置 | 动作 |
|---|---|
| `startFM()`（FM 输出为扬声器） | `startFmSpkKeepAlive()` 常驻播放 |
| `startFM()`（FM 输出为耳机） | `warmUpFmSpkKeepAlive()` —— 播放 1.5 s 后暂停，把「进程内第一次建流」的代价在 FM 启动时就付掉 |
| `enableSpeaker(true)` / `(false)` | 播放 / 暂停（保留对象，下次切换免建流；因进程已预热，首次切换也应即时） |
| `stopFM()` / `resetFM()` / `onDestroy()` | `releaseFmSpkKeepAlive()` 彻底释放（`onDestroy` 再退出工作线程） |

注意点：keep-alive 期间扬声器设备被这路静音流占用（通知等也会从扬声器出声，与 LG 原厂在 FM 扬声器模式下的行为一致）；
通话中或 `mUseAudioSession` 模式下不启用（内部有 guard）。

### 3.7 方案 B（内核侧）思路 —— "让功放在 FM 播放时被启动"

**定位**：方案 A（应用侧静音 keep-alive 流）已经能让 FM 从扬声器出声，但它是"用应用的行为去模拟一条播放流"。
方案 B 的目标是从根上补上原厂机制 —— 让内核在 FM（hostless 用例）播放到扬声器时自己把功放拉起来，
从而去掉静音流的副作用（扬声器设备被占用、功放多耗电、与其它媒体的耦合）。

**B 可以直接利用的事实**（均已在本文档核实）：

| 事实 | 出处 |
|---|---|
| 功放只在「扬声器后端上存在播放流」时启动：`tfa98xx_hw_params()` → `_tfa98xx_mute()` → `tfa98xx_set_stream_state()` → `tfa_start()` | §3.6 对照日志 + `techpack/audio/asoc/codecs/tfa9872/tfa98xx.c`（`hw_params` @3773、`_tfa98xx_mute` @3836、`set_stream_state` @1965） |
| FM 是 hostless 用例，没有任何播放流 → 功放不启动 | §3.6 |
| 原厂 HAL 的对策是打开一路专用 PCM：`fm_speaker_start()` → `pcm_open(card, 102, PCM_OUT, pcm_config_fm)`，本内核无 device 102 | §3.6 日志 |
| 驱动里已有「额外 pstream 位」的先例：`tfa98xx->ignored_pstream` | `tfa98xx.c` @3865 / @3907 |

#### 路线 B1：补齐 PCM device 102（复刻原厂布局）

- **PCM 编号规则**（已核实）：ASoC 里 `rtd->num = card->num_rtd`（`sound/soc/soc-core.c:586`），随后
  `soc_new_pcm(rtd, rtd->num)`（`soc-core.c:1679`）→ 也就是说 **PCM device 号 = 该 dai_link 在声卡链接表中的注册序号**，
  与 `MSM_FRONTEND_DAI_*` / `MSM_BACKEND_DAI_*` 的枚举值无关，**位置相关**。
- 因此 "device 102" 是 LG 原厂链接表里第 103 条链接；本内核（DTS 的 `asoc-platform` / `asoc-cpu` 列表 + machine driver
  `sdm845.c` 的链接表）生成的顺序/数量与之不同，102 落在不存在的链接上 → `pcm_open(102)` 得到
  `No such file or directory`。
- **实施思路**：把 LG 原厂链接表补齐，使某条 **playback** 链接正好位于 102：
  1. 枚举现状：`ls /dev/snd/`（`pcmC0DxxP/C` 就是全部 PCM 号），对照 `sdm845.c` 里 `msm_dai_link[]` / `msm_be_dai_link[]`
     的注册顺序，找出与 stock 相比缺失/被禁用的 DAI（DTS 里 `status="disabled"` 或 `asoc-cpu-names` 缺项）。
  2. 在 DTS 中恢复对应 DAI（`msm-dai-q6-dev.*` / `qcom,msm-pcm-*`），必要时在 machine driver 中补链接。
- **验证**：`ls /dev/snd/ | grep 102` 出现 `pcmC0D102P`；FM 切扬声器时 HAL 日志不再出现
  `fm_speaker_start: cannot open device 102`，且 `dmesg` 出现 `tfa98xx_hw_params` / `start tfa amp`。
- **风险**：即便 102 号出现了，该链接还必须真的走 **扬声器后端（QUAT_MI2S RX）**、且能以 FM 的 `pcm_config`
  （48 kHz / 2ch / S16_LE）打开，否则 HAL 依然失败；另外链接顺序是全局的，增删链接会移动其它 PCM 号，
  可能影响其它用例 —— 这是 B1 最大的隐患。

#### 路线 B2：给 tfa98xx 驱动加一条 hostless 启动路径（推荐）

思路是把"功放启动"从一个**隐含副作用**（有播放流才启动）变成一条**显式控制**，由 mixer 路径驱动：

1. **驱动侧**（`techpack/audio/asoc/codecs/tfa9872/tfa98xx.c`）新增一个 mixer 控制，例如
   `SOC_SINGLE_EXT("SPK Hostless Enable", ...)`：
   - 置 1：`tfa98xx->pstream |= BIT_PSTREAM`（复用驱动已有的额外 pstream 位机制，参考 `ignored_pstream`），
     然后调用与开流相同的路径 `tfa98xx_set_stream_state(...)`（即 `_tfa98xx_mute(tfa98xx, 0, SNDRV_PCM_STREAM_PLAYBACK)`）；
   - 置 0：`_tfa98xx_mute(tfa98xx, 1, SNDRV_PCM_STREAM_PLAYBACK)` 并清掉该位。
2. **配置侧**（`device/lge/judyln-common/audio/mixer_paths_tavil.xml`）在 `play-fm speaker` 路径中加入该控制：
   ```xml
   <path name="play-fm speaker">
       <ctl name="SLIMBUS_8 LOOPBACK Volume" value="1" />
       <ctl name="QUAT_MI2S_RX Port Mixer SLIM_8_TX" value="1" />
       <ctl name="QUAT_MI2S_RX_DL_HL Switch" value="1" />
       <ctl name="SPK Hostless Enable" value="1" />   <!-- 新增 -->
   </path>
   ```
   mixer 路径在 apply 时写 1、reset 时写 0，天然对应"FM 到扬声器→开功放 / 离开→关功放"。
3. **验证**：FM 切扬声器时 `dmesg` 出现 `_tfa98xx_mute: start tfa amp` 与 `tfa_start: [cold] ... profile:mboom`；
   切回耳机后功放关闭；此时可以撤掉方案 A 的 keep-alive 流（应用侧回到"只发参数"）。
4. **风险 / 注意**：
   - 功放将在**没有 VI 反馈保护**的情况下运行（扬声器保护的 capture device 81 同样缺失，见 §3.6），
     与现状一致，但长时大音量需谨慎；
   - 需要确认 `pstream` 位不会干扰媒体播放的计数（驱动内 `mute:0 [pstream duplicated]` 分支就是为此设的）；
   - 该改动是**内核改动**，需要同步到 `lineageos_judyln_defconfig` 之外的设备树/驱动维护流程。

#### 3.7.1 路线 B2 实测与后端激活根因修复（2026-09-29）

刷入带 `SPK Hostless Enable` 的内核后，实测功放成功被唤醒进入 `mboom` profile，但扬声器仍无声音。
通过日志分析出关键根因：

1. **日志现象**：
   ```
   [  263.188312] tfa98xx_set_hostless_ctl: hostless_stream = 1
   [  263.188327] tfa98xx_set_hostless_ctl: start tfa amp (hostless)
   [  263.193678] SLIMBUS_0 Hostless: ASoC: no backend DAIs enabled for SLIMBUS_0 Hostless
   [  263.226592] afe_tfadsp_write: adsp_afe_tfadsp_status = 0, Do not send a message to aDSP!!!
   [  263.226746] tfa_run_speaker_boost: set calibration values error = 78
   [  263.234835] tfa_start:[warm] device:TFA profile:mboom
   ```
2. **根因定位**：
   - HAL 启动 FM 播放时打开的是 PCM 5 前端（`SLIMBUS_0 Hostless`，生成 DAPM 节点 `SLIM0_DL_HL`）。
   - 耳机模式下：`mixer_paths_tavil.xml` 置 `SLIMBUS6_DL_HL Switch = 1`，DAPM 路径 `SLIM0_DL_HL -> SLIMBUS6_DL_HL -> SLIMBUS_6_RX` 连通，ALSA DPCM 正确激活耳机后端。
   - 扬声器模式下：`play-fm speaker` 置 `QUAT_MI2S_RX_DL_HL Switch = 1`。但内核原厂 DAPM 路由表（`msm-pcm-routing-v2.c`）中，该 Switch **仅连接了 `QUAT_MI2S_DL_HL`**，**未连接 `SLIM0_DL_HL`**！
   - 导致 DPCM 找不到任何后端连接到 `SLIMBUS_0 Hostless`，后端 `QUAT_MI2S_RX` 根本没有被激活：
     - MI2S 引脚与 LPAIF 时钟未启动；
     - aDSP 未打开 QUAT_MI2S_RX AFE 端口，`adsp_afe_tfadsp_status` 保持为 0，校准失败（error 78）；
     - 即使 TFA 功放被 hostless 控件强行点亮，也因没有 I2S 时钟和 DSP 数据流而完全无声。
3. **内核修复**：
   在 `kernel/lge/sdm845/techpack/audio/asoc/msm-pcm-routing-v2.c` 的 DAPM 路由表追加：
   ```c
   {"QUAT_MI2S_RX_DL_HL", "Switch", "SLIM0_DL_HL"},
   ```
   使 PCM 5 前端（`SLIM0_DL_HL`）通过已有的 `QUAT_MI2S_RX_DL_HL Switch` 完整驱动 `QUAT_MI2S_RX` 硬件后端，I2S 时钟、DSP 端口与功放校准流程全部走通。
4. **实机验证结果（2026-09-29 13:10）**：
   刷入包含上述修改的新内核后，FM 切换到扬声器：
   - `dmesg` 中 `SLIMBUS_0 Hostless: ASoC: no backend DAIs enabled` 告警彻底消失；
   - 扬声器正常出声，音量调节响应正常；
   - 在耳机与扬声器之间反复切换双向均正常，无破音、杂音或死锁。
   至此，FM 收音机的 3 个历史症状全部得到彻底解决。

### 3.8 遗留问题与后续可选项

- **FM → 扬声器通路状态**：已于 2026-09-29 实机验证通过。`handle_fm` 重起配合 `play-fm speaker` 路径（包含 `SPK Hostless Enable` 及内核补齐的 DAPM 路由）已完美工作。
- LG 备选的 PCM 102 硬件回环（`fm_speaker_start`，由 `routing=2` 触发）在应用侧不可达，已不再使用。
- 若 FM 应用被强杀或异常退出，`FmRadioStart=Off` 不会发出，LNA 会保持开启直到下次 FM 启停或重启（与 LG 原厂行为相同）。
- 音量偏小/偏大可调属性：**`vendor.lge.fm_gain_control_speaker` / `vendor.lge.fm_gain_control_headset`**（默认 `0.53`，见 §3.9）。

---

### 3.9 FM 音量调节：属性名是 `vendor.lge.fm_gain_control_speaker` / `_headset`

#### 3.9.1 反汇编确认的计算式

预编译 HAL 的音量换算在 `lge_fm_calc_volume(usecase, float vol)`（`audio.primary.judyln.so` 偏移
`0x860a8`，196 字节）里，逐条指令可以完整还原：

```
if (vol < 0.0f) { ALOGW("%s: (%f) Under 0.0, assuming 0.0", "lge_fm_calc_volume", vol); vol = 0.0f; }
else if (vol > 1.0f) { ... "Over 1.0, assuming 1.0"; vol = 1.0f; }

k = (compare_device_type(dev, DEVICE_OUT_SPEAKER) != 0) ? 全局B : 全局A;   /* .data 0xc60b8 / 0xc60b0 */
return (int)rintf(vol * 8192.0f * k + 0.5);        /* 即 round(vol × 8192 × k) */
```

- 乘数是硬编码的 `8192.0f`（`0x46000000`），正是控件上限 `INT_RX_VOL_GAIN = 0x2000 = 8192`
  （`kernel/lge/sdm845/techpack/audio/asoc/msm-pcm-routing-v2.h:429-430`）。
- 两个全局变量的 **`.data` 初值是 `1.0`**（即"未读到属性时应当是 1.0"）。

#### 3.9.2 属性名（这是本次的关键发现）

写这两个全局的唯一函数是 `lge_fm_set_gain_factor_from_property()`（偏移 `0x8616c`），它读**两个**属性，
`property_get()` 的默认值参数都是字符串 **`"0.53"`**：

| 属性名 | 读取点 | property_get 默认值 | 落到 |
|---|---|---|---|
| `vendor.lge.fm_gain_control_headset` | `0x86184` | `"0.53"` | 全局 A（`.data 0xc60b0`） |
| `vendor.lge.fm_gain_control_speaker` | `0x862c8` | `"0.53"` | 全局 B（`.data 0xc60b8`） |

（值里若含 `DB`（不区分大小写）则按 dB 换算 `10^(x/20) − 0.5`，该分支只打印日志、不落全局；
本机用纯数字，不走这条路。）

另外还有一个 **同名易混**的属性：

| 属性名 | 读取点 | 说明 |
|---|---|---|
| `vendor.lge.fm_gain_control_factor` | `0xa1e20` | 由导出函数 `lge_set_fm_gain_factor_from_property(float 默认值, char *buf)` 读取后**返回**，**不写**上面两个全局 —— 不在本 HAL 的音量算术路径上（默认值同样是 `"0.53"`） |

**结论：全局初值 1.0 + 实测有效因子 0.53 ⇒ 属性缺席，代码走了 `property_get` 的默认串 `"0.53"`。**
之前一直去改 `vendor.lge.fm_gain_control_factor` → 代码根本不读它，所以"怎么改都没反应"。

#### 3.9.3 日志算术证明（2026-09-28 14:01 实测）

| 日志里的音量 | `vol × 8192 × 0.53` | `+0.5` 取整 | 日志打印值 |
|---|---|---|---|
| `0.017959` | 77.97 | **78** | `Setting FM volume to 78` ✓ |
| `0.010607898` | 46.06 | 46.56 → **47** | `Setting FM volume to 47` ✓ |

反推有效因子：`78 / (0.017959 × 8192) = 0.530`，`47 / (0.010607898 × 8192) = 0.541`（均含取整误差）——两者都指向
默认值 **0.53**。

> ⚠️ 每次切换都会出现的 `lge_fm_calc_volume: (-1.000000) Under 0.0, assuming 0.0` **不是增益**，
> 是 HAL 在 `fm_start` 结尾用 `-1.0` 哨兵调用音量函数的已知行为（§2.1）；
> 真正要看的行是紧随其后的 `Setting FM volume to <数字>`。

#### 3.9.4 修复

1. **属性名要用对** —— `device/lge/judyln-common/vendor.prop`：
   ```
   vendor.lge.fm_gain_control_speaker=1.0
   vendor.lge.fm_gain_control_headset=1.0
   vendor.lge.fm_gain_control_factor=1.0      # 同上，供另一条导出接口读取
   ```
   两个 `_speaker` / `_headset` 都设成 1.0 是刻意的：全局 A/B 的选取依赖 `compare_device_type()` 的返回值，
   两个都设就不必先确认极性；对耳机与扬声器两条路都是"单位增益"，语义也正确。
2. **属性要有 SELinux 上下文** —— `device/lge/sdm845-common/sepolicy/vendor/property_contexts`：
   ```
   vendor.lge.fm_gain_control_speaker   u:object_r:vendor_lge_misc_prop:s0
   vendor.lge.fm_gain_control_headset   u:object_r:vendor_lge_misc_prop:s0
   vendor.lge.fm_gain_control_factor    u:object_r:vendor_lge_misc_prop:s0
   ```
   类型必须选 **`vendor_lge_misc_prop`**：本机预编译音频 HAL 跑在 **`hal_audio_default`** 域，
   `device/lge/sdm845-common/sepolicy/vendor/hal_audio_default.te` 只给了它
   `get_prop(hal_audio_default, vendor_lge_misc_prop)` 与 `set_prop(hal_audio_default, vendor_audio_prop)`；
   qcom 策略里 `get_prop(..., vendor_audio_prop)` 只授予 `hal_audio`（源码 HAL）/`audioserver`/`mediaserver` 等域，
   **`hal_audio_default` 没有读 `vendor_audio_prop` 的权限**。选错类型的话，即使属性值存在，HAL 也读不到。
3. **为什么不去放开 `hal_audio_default` 对 `vendor_audio_prop` 的读权限**：那会同时让 `vendor.audio.feature.*`
   这一大类特性开关第一次真正生效（此前它们全部读不到、一直用编译默认值），属于影响面很大的行为变化，
   需要单独评估与测试 —— 本条只解决 FM 增益这几个属性。

#### 3.9.5 验证

改属性后**必须让音频 HAL 重新启动**（全局变量在 HAL 内缓存，切换耳机/扬声器不会重读）。
刷入带 `vendor.prop` 的版本后重启即可；想先不刷机验证，用 permissive 模式临时试：

```bash
adb root; adb shell setenforce 0            # 绕开 SELinux，只影响本次开机
adb shell setprop vendor.lge.fm_gain_control_speaker 1.0
adb shell setprop vendor.lge.fm_gain_control_headset 1.0
adb shell setprop vendor.lge.fm_gain_control_factor  1.0
adb shell getprop vendor.lge.fm_gain_control_speaker   # 回显 1.0 才继续
adb shell ps -A | grep -i android.hardware.audio       # 找音频 HAL 进程
adb shell kill <该 PID>                                # 让 init 重新拉起（或 stop/start audioserver）
# 之后打开 FM → 切扬声器 → 看日志
adb logcat -s audio_hw_fm | grep 'Setting FM volume'
```

同一档位下数值应约为原来的 **1.85 ~ 1.9 倍**（78 → 148、47 → 87 量级）：

```bash
# 改前：0.017959 × 8192 × 0.53 = 77.97 → 78
# 改后：0.017959 × 8192 × 1.00 = 147.12 → 148
# 改前：0.010607898 × 8192 × 0.53 = 46.06 → 47
# 改后：0.010607898 × 8192 × 1.00 = 86.90 → 87
```

- **取值范围**：**不要超过 1.0** —— `vol × 8192 × factor > 8192` 时 ALSA 会因超出控件上限拒绝写入，
  表现正是"音量没变化"（这也是此前 `setprop … 2` 毫无反应的原因之一，与属性名错误叠加在一起）。
  `0.53 → 1.0` 是可用上限（约 +5.5 dB）。
- **排查手法**：`adb shell dmesg | grep -i 'avc.*fm_gain'` 有 `avc: denied { read }` 即缺读权限；
  注意 `getprop` 在 adb shell 域里可能读不到这几个类型（shell 没有 `vendor_lge_misc_prop` 的读权限），
  所以**以日志里的 `Setting FM volume to` 数值为准**，不要只凭 `getprop` 空值下结论。
- **同类隐患**：HAL 还会读 `persist.vendor.lge.audio.*` 与 `vendor.lge.audio.hifi_rec.*` 等 LG 属性，
  它们同样未在 `property_contexts` 中声明（qcom 策略只覆盖 `vendor.audio.` / `persist.vendor.audio.` 前缀），
  相关特性会静默回落到默认值。若以后遇到"改了属性没反应"，先确认属性是否有 SELinux 上下文。

---

## 4. 相关文件索引

| 文件 | 说明 |
|---|---|
| `device/lge/judyln-common/audio/mixer_paths_tavil.xml` | `play-fm` 系列路径、`FM_LNA_ENABLE` / `FM_RF_ENABLE` / `SLIMBUS_8 LOOPBACK Volume` 初始值 |
| `kernel/lge/sdm845/arch/arm64/boot/dts/lge/sdm845-judy/sdm845-judy_common/sdm845-judy_common-sound.dtsi` | `lge,fmradio-lna-enable-gpio`、`lna-supply` |
| `kernel/lge/sdm845/techpack/audio/asoc/codecs/tfa9872/tfa98xx.c` & `inc/config.h` | TFA9872 功放驱动（新增 `SPK Hostless Enable` mixer 控件控制功放 hostless 启停） |
| `kernel/lge/sdm845/techpack/audio/asoc/msm-pcm-routing-v2.c` | ASoC PCM 路由表（补全 `QUAT_MI2S_RX_DL_HL` ← `SLIM0_DL_HL` DAPM 路径驱动硬件后端激活） |
| `hardware/qcom-caf/sdm845/audio/hal/audio_extn/fm.c`、`msm8974/platform.h` | CAF 参考实现（`fm_routing`、`FM_RX_VOLUME = "SLIMBUS_8 LOOPBACK Volume"`） |
| `vendor/lge/judyln-common/proprietary/vendor/lib64/hw/audio.primary.judyln.so` | LG 预编译 HAL（参数键、`FmRadioStart`、`fm_speakerphone`、PCM 102 回环） |
| `vendor/qcom/opensource/commonsys/fm/fmapp2/src/com/caf/fmradio/FMRadioService.java` | FM 应用服务（本次修改文件） |
| `device/lge/sdm845-common/sepolicy/vendor/property_contexts` | LG 属性的 SELinux 上下文（本次新增 `vendor.lge.fm_gain_control_{speaker,headset,factor}`，见 §3.9） |
| `device/lge/judyln-common/vendor.prop` | `vendor.lge.fm_gain_control_{speaker,headset,factor}=1.0`（FM 音量增益因子，见 §3.9） |
