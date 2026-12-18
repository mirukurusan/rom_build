# LG G7 (judyln) 第三方 ROM 高解析度音频激活 DIRECT 直通模式排查与修复记录

- 状态：已修复，实机验证 24-bit/32-bit 以及 >48kHz 音频成功开辟 `type 1 (DIRECT)` 线程，直通 ESS Sabre Quad DAC
- 核心修改：
  - 新增 `hardware/lge/audiopolicy/` 自定义 AudioPolicy 库（`libaudiopolicymanagercustom`），保持 `frameworks/av` 核心纯净。
  - 在 `hardware/lge/dac_panel/Android.bp` 的 `QuadDACPanel` 中配置 `required: ["libaudiopolicymanagercustom"]`，实现只要集成 Quad DAC 面板即自动级联打包底层策略库，无需在各机型 Makefile 中手动维护。

---

## 0. 现象与对比

在 LG 原厂官方 ROM 上使用播放器（如 Poweramp 开启 Hi-Res 输出）播放高解析度音频（例如 32-bit 96kHz / 192kHz FLAC）时，执行 `dumpsys media.audio_flinger` 可以观察到系统创建了 DIRECT 直通线程：
```text
Output thread 0x73ca545800, name AudioOut_55, tid 7647, type 1 (DIRECT):
  Sample rate: 192000 Hz
  HAL format: 0x6 (AUDIO_FORMAT_PCM_24_BIT_PACKED)
  AudioStreamOut: 0x7461024b80 flags 0x1 (AUDIO_OUTPUT_FLAG_DIRECT)
  1 Tracks of which 1 are active
  0 Effect Chains
```
但在 crDroid 等基于 AOSP 的第三方开源 ROM 上，相同的曲目和配置却始终被分配给普通混音线程，被系统的 AudioMixer 强行重采样压缩为 48kHz 16-bit 输出：
```text
Output thread 0x72ab18c600, name AudioOut_15, tid 12831, type 0 (MIXER):
  Sample rate: 48000 Hz
  HAL format: 0x1 (AUDIO_FORMAT_PCM_16_BIT)
  AudioStreamOut: 0x72bb4af580 flags 0x8 (AUDIO_OUTPUT_FLAG_DEEP_BUFFER)
  1 Tracks of which 1 are active (SRate: 192000, Format: 24-bit packed)
```

---

## 1. 根本原因深度分析

经实机抓取 `[DIRECT_DEBUG]` 日志定位，无法走 DIRECT 的根本原因完全在于 **AOSP 原生音频策略引擎（AudioPolicyManager）的路由逻辑缺陷与 Flags 标志位冲突**：

### 1.1 AOSP 原生逻辑对高解析度 PCM 的保守回退
在原生 AOSP 的 `AudioPolicyManager::openDirectOutput()` 中：
```cpp
if (((flags & AUDIO_OUTPUT_FLAG_DIRECT) == 0) &&
        audio_is_linear_pcm(config->format) && config->sample_rate <= SAMPLE_RATE_HZ_MAX &&
        audio_channel_count_from_out_mask(config->channel_mask) <= 2) {
    return NAME_NOT_FOUND;
}
```
* 系统定义 `SAMPLE_RATE_HZ_MAX = 192000`。
* 只要客户端 App 未在 Track 创建时显式带上 `AUDIO_OUTPUT_FLAG_DIRECT`，即便曲目采样率高达 192kHz、位深达到 24/32bit，原生 AOSP 依然默认其可以被混音器处理，从而拒绝走 Direct。
* **官方 ROM 的区别**：LG 官方在 AudioPolicyManager 中做了定制，一旦检测到采样率高于 48kHz 或位深大于 16bit，会自动判定为直通流并赋予 Direct 标志。

### 1.2 `DEEP_BUFFER` 与 `DIRECT` 标志位冲突（核心卡点）
在高通平台开启 `audio.deep_buffer.media=true` 的情况下，普通音乐流在进入 `getOutputForAttr()` / `getOutputForDevices()` 时往往已经被打上了 `AUDIO_OUTPUT_FLAG_DEEP_BUFFER` (0x8)。

如果我们在策略中单纯判断 Hi-Res 并追加 `AUDIO_OUTPUT_FLAG_DIRECT` (0x1)，此时 flags 会变成：
$$0x9 = 0x8 \ (\text{DEEP\_BUFFER}) \ | \ 0x1 \ (\text{DIRECT})$$

再看 `openDirectOutput()` 开头的互斥校验：
```cpp
// Reject flag combinations that do not make sense.
if ((flags & AUDIO_OUTPUT_FLAG_DEEP_BUFFER) != 0) {
    return NAME_NOT_FOUND;
}
```
**因为携带有 `DEEP_BUFFER` 标志，`openDirectOutput` 直接一票否决返回 `-2 (NAME_NOT_FOUND)`**，导致系统重新回退到 48kHz 的普通混音线程。

---

## 2. 修复实施（硬件厂商库解耦方案）

Android `AudioPolicyService` 原生设计了策略插件机制：启动时会优先使用 `dlopen("libaudiopolicymanagercustom.so")` 加载厂商专属策略。因此，我们无需修改 `frameworks/av` 通用框架，而是直接在 `hardware/lge` 建立自定义策略库。

### 2.1 目录结构
```text
hardware/lge/audiopolicy/
├── Android.bp
├── AudioPolicyManagerCustom.h
└── AudioPolicyManagerCustom.cpp
```

### 2.2 核心逻辑实现
在 `AudioPolicyManagerCustom::getOutputForAttr()` 中拦截音频流：
当检测到属于 `AUDIO_STREAM_MUSIC` 且满足：
1. **Quad DAC 处于活跃状态**：
   - 插入了有线耳机（路由至 `AUDIO_DEVICE_OUT_WIRED_HEADPHONE` / `HEADSET` / `LINE`）；
   - 开启了 Quad DAC 开关。代码同时兼容原厂专有 HAL 属性（`persist.vendor.lge.audio.hifi_dac=ON`）与开源 HAL 属性（`persist.vendor.audio.hifi.enabled=true`）；
2. **音频数据为 PCM 格式，且非 48kHz 16-bit**。48kHz 16-bit 为 Android 系统默认混音与大多数应用的标准媒体规格，保持走普通混音通道以保证平滑混音与稳定性；其余 PCM 格式（如 44.1kHz CD 规格、24-bit/32-bit、>48kHz 等）一律走 DIRECT 直通硬件 DAC 输出。

处理动作：
1. **强制清除 `AUDIO_OUTPUT_FLAG_DEEP_BUFFER` 标志**（防止被 `openDirectOutput` 拒收）；
2. **打上 `AUDIO_OUTPUT_FLAG_DIRECT` 标志**，使直通音频在开启 Quad DAC 并插耳机时直通 DAC；底层策略引擎会自动依据 `audio_policy_configuration.xml` 匹配最优 Profile 并完成采样率/位深校验与回退。

```cpp
status_t AudioPolicyManagerCustom::getOutputForAttr(
        const audio_attributes_t *attr,
        audio_io_handle_t *output,
        audio_session_t session,
        audio_stream_type_t *stream,
        const AttributionSourceState& attributionSource,
        audio_config_t *config,
        audio_output_flags_t *flags,
        DeviceIdVector *selectedDeviceIds,
        audio_port_handle_t *portId,
        std::vector<audio_io_handle_t> *secondaryOutputs,
        output_type_t *outputType,
        bool *isSpatialized,
        bool *isBitPerfect) {

    audio_stream_type_t streamType = mEngine->getStreamTypeForAttributes(*attr);

    DeviceVector devices = mEngine->getOutputDevicesForAttributes(*attr);
    bool isWiredHeadphone = false;
    for (const auto& dev : devices) {
        audio_devices_t type = dev->type();
        if (type == AUDIO_DEVICE_OUT_WIRED_HEADPHONE ||
            type == AUDIO_DEVICE_OUT_WIRED_HEADSET ||
            type == AUDIO_DEVICE_OUT_LINE) {
            isWiredHeadphone = true;
            break;
        }
    }

    char dacState[PROPERTY_VALUE_MAX] = {0};
    bool isQuadDacEnabled = false;
    if (property_get("persist.vendor.lge.audio.hifi_dac", dacState, NULL) > 0) {
        isQuadDacEnabled = (strcasecmp(dacState, "ON") == 0 || strcmp(dacState, "1") == 0);
    } else {
        isQuadDacEnabled = property_get_bool("persist.vendor.audio.hifi.enabled", false);
    }

    bool is48k16b = (config->sample_rate == 48000) &&
                    (config->format == AUDIO_FORMAT_PCM_16_BIT || audio_bytes_per_sample(config->format) == 2);
    bool shouldDirect = audio_is_linear_pcm(config->format) && !is48k16b;

    if (isWiredHeadphone && isQuadDacEnabled && streamType == AUDIO_STREAM_MUSIC && shouldDirect) {
        *flags = (audio_output_flags_t)((*flags & ~AUDIO_OUTPUT_FLAG_DEEP_BUFFER) | AUDIO_OUTPUT_FLAG_DIRECT);
        ALOGI("%s: Quad DAC Active! Force routing stream to DIRECT (rate=%u, format=0x%x, flags=0x%x)",
              __func__, config->sample_rate, config->format, *flags);
    }

    return AudioPolicyManager::getOutputForAttr(
            attr, output, session, stream, attributionSource, config,
            flags, selectedDeviceIds, portId, secondaryOutputs,
            outputType, isSpatialized, isBitPerfect);
}
```

导出工厂符号 `createAudioPolicyManager` 与 `destroyAudioPolicyManager` 供 `AudioPolicyService` 调用。

### 2.3 平台打包注册（与 QuadDACPanel 联动自动化）
为避免在不同机型或公共 Makefile（如 `sdm845.mk`）中繁琐且易漏地手动维护 `PRODUCT_PACKAGES`，直接在 `QuadDACPanel` 的模块定义（`hardware/lge/dac_panel/Android.bp`）中通过 Soong 的 `required` 依赖机制进行级联关联：

```bp
android_app {
    name: "QuadDACPanel",
    ...
    required: [
        "libaudiopolicymanagercustom",
    ],
    ...
}
```

* **实现效果**：
  * **自动跟随**：任何搭载 Quad DAC 的机型（G7 `judyln`、V40 `judypn`、V35 `judyp` 等），只要在其设备配置中引入了 `QuadDACPanel`，编译系统便会在生成镜像时自动连带编译并安装 `libaudiopolicymanagercustom` 至 `/system/lib64/`。
  * **解耦干净**：设备专属 Makefile（如 `device.mk` / `sdm845.mk`）无需额外增加配置，随 App 即装即用。

---

## 3. 音效与 DIRECT 线程的关系说明

实机测试与验证结论：
* **系统音效（Dolby Atmos / 杜比音效、高通 Volume Listener 等）不会阻止 DIRECT 线程的创建**。
* **音效旁路（Bypass）**：
  * 当音频走 **DIRECT 通道** 时，音频数据为 Bit-Perfect 直通底层 ESS DAC，DIRECT 线程显示 `0 Effect Chains`，杜比等后处理音效被天然旁路（无效果），实现原汁原味高保真输出。
  * 当音频走 **非 DIRECT 通道**（普通 48kHz 混音）时，音频流挂载在 `type 0 (MIXER)` 线程上，杜比等系统音效正常起效。
* 因此无需改动 `audio_effects.xml`，兼顾了高解析音乐的纯净直通与日常普通音频的杜比音效增强。

---

## 4. 编译与验证

1. **编译并部署**：
   ```bash
   m libaudiopolicymanagercustom
   adb root && adb remount
   adb push $OUT/system/lib64/libaudiopolicymanagercustom.so /system/lib64/
   adb shell killall audioserver
   ```

2. **验证 AudioFlinger 状态**：
   使用 Poweramp、海贝等播放 24-bit/32-bit 或 96kHz/192kHz/384kHz 音乐，执行：
   ```bash
   adb shell dumpsys media.audio_flinger
   ```
   **期望结果**：
   * 出现 `type 1 (DIRECT)` 线程，且 `Standby: no`；
   * `HAL format` 对应 24-bit/32-bit，`Sample rate` 对应 96000 Hz / 192000 Hz / 384000 Hz；
   * `AudioStreamOut` 携带 `flags 0x1 (AUDIO_OUTPUT_FLAG_DIRECT)`；
   * 直通线程保持 `0 Effect Chains`。

---

## 5. 关键运行特性与体验说明

### 5.1 Quad DAC 开关切换与应用音轨生命周期
* **判定时机**：`AudioPolicy` 的 DIRECT 路由决策仅在客户端 App **创建新的 `AudioTrack`（开辟输出流）时**进行评估。
* **现象与建议**：若播放器（如 Poweramp 等专业播放器）开启了“无缝切歌（Gapless Playback）”或在暂停时保持了底层输出流保活，在系统下拉面板切换 Quad DAC 开关后，已激活的 DIRECT 输出流不会即时被销毁重建。**需重新开始播放或重启播放器**，以触发 App 重新向系统协商音频路由（DIRECT 与 MIXER 之间的互相转换）。

### 5.2 多媒体并发播放与系统提示音行为
在开启 Quad DAC 并插耳机时，除标准 48kHz 16-bit 走系统混音通道外，其余规格媒体音频（如 44.1kHz、高采样率、高位深）直通硬件 DIRECT 通道：
1. **48k 16b 标准规格音频体验**：
   * 48k 16b 为系统与短视频应用最常用的媒体规格，走支持多路混音的通道，由系统混音器（AudioMixer）统一调度，避免快速切换流或短视频并发播放时发生独占通道争抢。
2. **系统通知/铃声不受影响**：
   * 通知、按键音、闹钟和通话等属于 `AUDIO_STREAM_NOTIFICATION` / `SYSTEM` / `VOICE_CALL`。
   - 它们不命中此策略，依然走标准的 Primary/Mixer 输出通道，因此在音乐播放期间来通知时，**提示音能够正常、清晰发声**。
3. **直通通道特性**：
   - `DIRECT` 线程的设计定位是**独占式硬件直通**（Bit-Perfect）。
   - 在播放 44.1kHz CD 音频或更高规格 Hi-Res 音乐时，底层开辟独占直通通道以保证完全无重采样的原汁原味输出。
