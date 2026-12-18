# judyln (LG G7) 通话听筒无声 —— 分析与修复记录

- 修复日期：2026-09-23
- 状态：已修复，实机验证听筒恢复正常
- 涉及文件：`audio/audio_platform_info.xml`、`audio/mixer_paths_tavil.xml`
- 问题来源提交：`639ad89 judyln-common: switch back to prebuilt audio HAL`（2025-04-13）

---

## 0. 结论摘要

`639ad89` 在"切回预编译 audio HAL"时，把 **V40 (judypn) 的音频 XML 当作 stock 整体带进了 judyln (G7)**。其中两处叠加，导致"选听筒 → 声音仍从扬声器出来"：

1. `audio_platform_info.xml` 给所有听筒设备加了 `backend="receiver" interface="QUAT_MI2S_RX"`，HAL 因此组合出 `voice-call receiver` —— 而该路径在 mixer_paths 里走的是 **QUAT_MI2S（扬声器功放）**，与 `voice-call speaker` 是同一个后端；
2. `mixer_paths_tavil.xml` 的 `<path name="handset">` 里，**编解码器 EAR 使能链被替换成一句 `SPK Profile=rcvcall`** —— 该 profile 名只存在于 V40 的功放容器中，G7 容器里没有，内核按枚举名精确匹配失败后静默丢弃（无日志、无报错）。

即：音频被送到扬声器功放，而听筒通路从未被打开，所以无论系统里怎么切换都只有扬声器出声。

---

## 1. 现象

- 拨打电话时，无论切换听筒 / 扬声器 / 免提，声音一律从扬声器出来，听筒从不工作。
- 无任何报错：HAL 不会因为路径名写错而报错，内核 mixer 控件写入失败返回 `-EINVAL` 也被上层忽略。

---

## 2. 相关机制（理解本问题的前提）

### 2.1 HAL 如何拼出一条 mixer 路径

对每一个输出流，HAL 会：

- 用 **用例路径** = `use_case_table[usecase]` + `" "` + `backend_tag_table[snd_device]`
- 再用 **设备路径** = `device_table[snd_device]`（例如 `voice-handset`、`handset`）

关键点：

- `hardware/qcom/audio/hal/msm8974/platform.c:683`
  ```c
  static char * backend_tag_table[SND_DEVICE_MAX] = {0};
  ```
  **默认全是 NULL**，只有 BT SCO / HDMI / USB / afe-proxy 等少数几项在同文件 1350 行之后有编译进 HAL 的默认值；LG 自己的设备（`SND_DEVICE_OUT_HANDSET`、`SND_DEVICE_LGE_OUT_*`）默认没有后端。
- `platform_add_backend_name()`（同文件 2115-2131）：仅当后缀非 NULL 时才追加 `" <backend>"`。**后缀为 NULL 时路径就是纯用例名**，例如 `voice-call`。
- 后缀由 `audio_platform_info.xml` 的 `<backend_names>` 填充；**缺少 `backend` 属性的条目会被 `process_backend_name()` 直接丢弃**（`hardware/qcom/audio/hal/platform_info.c:363`）。

因此：XML 里写 `backend="receiver"` → 路径变成 `voice-call receiver`；不写 → 路径就是 `voice-call`。

### 2.2 TFA9872 的 `SPK Profile` 枚举

- 内核按功放容器（`.cnt`）里的 **application 名**注册枚举控件 `"<app> Profile"`。judyln 的容器为
  `vendor/lge/judyln-common/proprietary/vendor/firmware/Tfa9872.cnt`，application = `SPK`；驱动见
  `kernel/lge/sdm845/techpack/audio/asoc/codecs/tfa9872/tfa98xx.c`。
- 写入通过 `mixer_ctl_set_enum_by_string()`，**逐项精确字符串比较**，不匹配直接返回 `-EINVAL`
  （`external/tinyalsa/mixer.c:783` 起）。
- 该容器中实际存在的 profile 名只有：**`mboom` / `music` / `voicecall` / `RaM`**（另有 vstep 项 Cboom / Combo / Bypass / Cal）。
  **没有** V40 容器里的 `ras` / `rcvcall` / `spkcall` / `rcvbypass` / `spkbypass` / `ram`。

> 结论：在 G7 上写这些 V40 名字，等于什么都没做，而且不会有任何日志。

### 2.3 judyln 与 judypn 的听筒硬件不同

- `kernel/lge/sdm845/arch/arm64/boot/dts/lge/sdm845-judy/sdm845-judy_common/sdm845-judy_common-sound.dtsi:118-119`
  ```dts
  lge,3rd-spk-amp = <1>;
  lge,ras-spk-amp = <0>;
  ```
  同一文件 209 行起只有单个 `tfa98xx@34` 节点 → **G7 的听筒（receiver）由 WCD9341 编解码器的 EAR 通路驱动**，TFA9872 功放只负责扬声器。
- V40 (judypn) 使用 RaS 智能功放驱动 receiver，因此 V40 的配置用 `SPK Profile` 来切听筒 —— 这正是 V40 版 XML 中出现 `SPK Profile=rcvcall`、`receiver` 后端等内容的由来。

---

## 3. 根因

### 3.1 主因：听筒设备被指向扬声器功放通路

`639ad89` 为听筒类设备写入了 `backend="receiver" interface="QUAT_MI2S_RX"`：

- HAL 组合出的用例路径为 `voice-call receiver`；
- 而 `voice-call receiver`（`audio/mixer_paths_tavil.xml` 的 QUAT MI2S RECEIVER 段）当时使用的控件是
  `QUAT_MI2S_RX_Voice Mixer CSVoice` —— **与 `voice-call speaker` 完全相同的后端**，即扬声器功放；
- 于是"切到听筒"的实际效果是把通话音频送进了扬声器功放。

G7 原本（`639ad89^`）中**没有任何 `receiver` 后端**，听筒设备只有设备路径 `voice-handset` → `handset`，用例路径就是纯粹的 `voice-call`。

### 3.2 次因：编解码器 EAR 使能链被删除

| `audio/mixer_paths_tavil.xml` 的 `<path name="handset">` | 内容 |
| --- | --- |
| `639ad89` 之前（G7 stock / 与 V35 一致） | `SLIM RX0 MUX=AIF1_PB`、`CDC_IF RX0 MUX=SLIM RX0`、`SLIM_0_RX Channels=One`、`RX INT0_1 MIX1 INP0=RX0`、`RX INT0 DEM MUX=CLSH_DSM_OUT`、`EAR PA Gain=G_6_DB` |
| `639ad89` 之后（V40） | `SPK Profile = rcvcall` |

即使音频被正确送到编解码器，听筒也不会出声，因为使能链被删了；而替换进去的那句 profile 写在 G7 上还是无效值（见 2.2）。

同一提交引入的无效 `SPK Profile` 值共 **11 处**：`ras`(×1)、`rcvcall`(×1)、`spkcall`(×3)、`rcvbypass`(×1)、`spkbypass`(×1)、`ram`(×4)。

---

## 4. 本次修复

### 4.1 `audio/audio_platform_info.xml`（-14 / +11 行）

- 删除 V40 专有的两行（G7/V35 都没有）：
  `SND_DEVICE_OUT_HANDSET`、`SND_DEVICE_OUT_VOICE_HANDSET`
- 删除与 173 行重复的 `SND_DEVICE_OUT_VOICE_TTY_HCO_HANDSET`（保留 `backend="handset"` 的原版）
- 其余 **11 个听筒类设备**去掉 `backend="receiver"`，`interface` 改回 `SLIMBUS_0_RX`（即 G7 stock / V35 的写法）：
  `SND_DEVICE_LGE_OUT_HAC_EARPIECE`、`..._VOICE_HANDSET_VC_CLEAN/VC_SOFT/VC_SMOOTH/VC/CLEAN/SOFT/SMOOTH`、
  `..._LOOPBACK_HANDSET`、`..._MT_LOOPBACK_HANDSET`、`..._VOIP_HANDSET`
- 结果：文件内已无任何 `backend="receiver"`，听筒不再被指向 QUAT_MI2S 功放通路。

### 4.2 `audio/mixer_paths_tavil.xml`

| # | 位置 | 修改 | 理由 |
| --- | --- | --- | --- |
| 1 | `<path name="handset">`（约 2256 行） | 恢复 6 条编解码器 EAR 控件（`SLIM RX0 MUX` / `CDC_IF RX0 MUX` / `SLIM_0_RX Channels` / `RX INT0_1 MIX1 INP0` / `RX INT0 DEM MUX` / `EAR PA Gain`） | G7 听筒由编解码器驱动，必须使能 EAR 通路 |
| 2 | QUAT MI2S RECEIVER 段（约 4018-4101 行） | 13 条 `* receiver` 路径的 RX 控件由 `QUAT_MI2S_RX*` 改为 `SLIMBUS_0_RX*` / `SLIM_0_RX_Voice*`；`voice-call receiver` 的 TX 由 `Voice_Tx Mixer SLIM_0_TX_MMode1` 改为 `..._Voice` | 让 `receiver` 在 judyln 上**始终**代表编解码器听筒；即使将来再有设备解析成 receiver 后端，也不会落回扬声器功放 |
| 3 | 11 处 `SPK Profile` | `ras`→`mboom`、`spkcall`→`voicecall`(×3)、`ram`→`RaM`(×4)、`rcvbypass`→`RX0 Digital Volume=84`+`EAR PA Gain`（loopback-earpiece）、`spkbypass`→`RX7 Digital Volume=84`+`SPK Profile=music`（loopback-speaker） | 全部改为 G7 容器中真实存在的 profile 名 / G7 原生的 loopback 控件组合 |

### 4.3 验证

- `xmllint --noout` 两个文件均通过（XML 合法）。
- 与 `639ad89^`（G7 原始 stock）逐字节比对，以下路径**完全一致**：
  `handset`、`loopback-earpiece`、`loopback-speaker`、`voice-speaker`、`speaker-vc`、`voip-speaker`。
- 与同代机 `judyp` (V35) 比对：
  - `handset` 路径内容一致；
  - `SPK Profile` 用法一一对应（`voice-speaker`/`speaker-vc`/`voip-speaker` = `voicecall`，`loopback-speaker` = `music`，四个 `camcorder-*` = `RaM`）；仅开机默认值不同：V35 用 `music`，judyln 沿用 G7 stock 的 `mboom`（两者都在容器中）；
  - 听筒类设备写法一致（无 backend + `SLIMBUS_0_RX`）。
- 实机验证：通话听筒恢复正常。

---

## 5. `639ad89` / `3ebbffd` 带入的其它 V40 配置（本次**未**改动）

以下差异与听筒无关，但同属"V40 配置跑在 G7 上"，出现音量 / 录音 / 回声类问题时应优先排查。

### 5.1 `audio/audio_platform_info.xml`（相对 G7 stock，+5 / -6 行）

| 项目 | G7 stock（`639ad89^`） | 当前（V40 版） |
| --- | --- | --- |
| `SND_DEVICE_OUT_SPEAKER` acdb_id | `14` | `15` |
| `SND_DEVICE_OUT_AFE_PROXY` acdb_id | 无 | `18` |
| `USECASE_AUDIO_SPKR_CALIB_TX` (in) id | `91` | `35` |
| `USECASE_AUDIO_3RDP_SPKR_PROT_TX` (in) id | 无 | `91` |
| `perf_lock_opts` | `4, 0x101, 0x704, 0x20F, 0x1E01` | `4, 0x40400000, 0x1, 0x40C00000, 0x1` |
| `native_audio_mode` | 被注释（注释写着 "LGE not use"） | `src` |
| `SND_DEVICE_OUT_VOICE_SPEAKER_2`（`backend="speaker"`） | 有 | 被移除 |

### 5.2 `audio/mixer_paths_tavil.xml`（相对 G7 stock，26 处 hunk，+136 / -64 行）

按主题归类：

- **FM**：`FM_RF_ENABLE=Off` 被删；`FM_LNA_ENABLE` 由 `Off` 改为 `On`
  —— 后者是 `3ebbffd` 有意为之（"force enable fm amplifier"），**应保留**。
- **回声参考（AEC）**：`<path name="echo-reference-voip handset">`（内容为 `AUDIO_REF_EC_UL10 MUX=SLIM_RX` + `EC Reference Channels=One`）被删；`3ebbffd` 另加了
  `<path name="echo-reference-voip headset">` → 引用 `echo-reference-voip headphones`。
  若免提 VoIP 通话出现回声，可从这一处查起。
- **低延迟播放**：`<path name="low-latency-playback resume">`（`MultiMedia5_RX QOS Vote=Enable`）被删，换成 V40 的
  `<path name="low-latency-playback headset">`。
- **FM 播放**：`<path name="play-fm speaker-and-headphones">` 被删。
- **新增 V40 路径**：`sidetone-handset-hac`、`3rdP-speaker-protected`（含 `PRI_MI2S_RX_VI_FB_MUX=QUAT_MI2S_TX`）。
- **VI Feedback**：`vi-feedback-mono-1/2` 被注释掉（注释写 "LGE don't use"）。
- **被删的 G7 路径**：`handset-wcd`、`voice-hac-handset`、`voice-headset-mic-qrd`（HAC 相关路径改为直接引用 `handset`）。
- **耳机类**：`voice-headphones` 的 `RX HPH Mode` 由 `CLS_H_HIFI` 改为 `CLS_H_LP`。
- **Quad DAC 音量**：多处 `Es9018 AVC Volume` 值被改（15→14、7→6、6→5）。
- **麦克风增益**：`ADC1/ADC3 Volume` 15→18、`ADC2 Volume` 16→12；多处 headset mic 路径由 `DEC1 Volume` 改为 `DEC0 Volume`。
- **录音 / 摄像头路由**：`speaker-mic` → `speaker-dmic-endfire`、`handset-mic` → `dmic-endfire` 等 V40 麦克风组合。
- **其它**：`BT SampleRate=KHZ_48`、`AFE Input Channels=Two` 等 BT / 采样率项目。

### 5.3 如需整体回到 G7 stock

```bash
git checkout 639ad89^ -- audio/audio_platform_info.xml audio/mixer_paths_tavil.xml
# 然后必须把 3ebbffd 的有意修改改回来：
#   <ctl name="FM_LNA_ENABLE" value="On" />
```

注意：`639ad89` 的目的一是切回预编译 HAL，二是让 XML 与该 HAL 匹配；整体回退后需重新确认与新 HAL 的兼容性（尤其 acdb_id / interface 的对应关系）。

---

## 6. 相关提交

| 提交 | 日期 | 说明 |
| --- | --- | --- |
| `639ad89` | 2025-04-13 | `judyln-common: switch back to prebuilt audio HAL` —— 把 V40 音频 XML 引入 judyln，**本次问题的来源** |
| `3ebbffd` | 2025-12-07 | `audio: force enable fm amplifier; fix earpiece output during phone calls` —— 实际只做了 FM 使能与 `echo-reference-voip headset`，标题中的 "fix earpiece" 并未生效 |
| `3f60f8d` | — | `Add LG Camera`，未触碰 `audio/` |
| 本次修复 | 2026-09-23 | 见第 4 节（`audio/audio_platform_info.xml`、`audio/mixer_paths_tavil.xml`） |

---

## 7. 排查时可用的小技巧

- 查看功放 profile 枚举（确认名字是否被内核接受）：

  ```bash
  adb shell tinymix | grep -A3 "SPK Profile"
  ```

  若 XML 里写的名字不在列出的枚举值中，该写入必然被内核丢弃。

- 确认 HAL 实际应用的路径（需打开 HAL 的 verbose 日志）：

  ```bash
  adb logcat -s audio_hw_primary
  ```

- 对照参考：同代机 V35 的配置在同仓库 `device/lge/judyp/audio/`，是判断"G7 上应该长什么样"的最好样本。
