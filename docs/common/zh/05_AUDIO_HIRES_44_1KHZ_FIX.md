# LG G7 (judyln) Quad DAC 高解析度音频全采样率直通根因定位与修复

- **状态**：已彻底修复。
  - **全频段原生直通**：44.1kHz、48kHz、88.2kHz、96kHz、176.4kHz、192kHz、384kHz 32-bit 直通 ESS Sabre ES9218P Quad DAC 时均完美保持原始采样率与位深（经 `/sys/kernel/es9218_dac/` 实机检测与听感验证）。
  - **352.8kHz 完美处理**：受限于 SDM845 aDSP LPASS 硬件时钟树无 22.5792 MHz 物理发生器，HAL 精准配置为 **176.4kHz**（即 $352.8\text{ kHz} \div 2$ 精确 2:1 整数倍抽取降采样，零非整数倍 SRC 谐波失真）。详见深度专题文档 [06_AUDIO_HIRES_352_8KHZ_RESAMPLING_ANALYSIS.md](06_AUDIO_HIRES_352_8KHZ_RESAMPLING_ANALYSIS.md)。
- **涉及仓库与文件**：
  - `vendor/lge/judyln-common/proprietary/vendor/lib/hw/audio.primary.judyln.so` (32-bit HAL)
  - `vendor/lge/judyln-common/proprietary/vendor/lib64/hw/audio.primary.judyln.so` (64-bit HAL)
  - `kernel/lge/sdm845/techpack/audio/asoc/msm-dai-q6-v2.c` (内核 CPU DAI 驱动)
  - `kernel/lge/sdm845/techpack/audio/asoc/codecs/es9218p.c` (内核 ES9218P DAC 驱动)

---

## 1. 现象与根本原因

### 1.1 问题一（HAL 空间）：闭源 Vendor HAL 内部的强制降频限制
LG G7 依赖于原厂闭源音频 HAL（`audio.primary.judyln.so`）。逆向审计发现该库存在三层限制：
1. **LGE 专属降采样逻辑**：44.1k $\to$ 48k、88.2k $\to$ 96k、352.8k $\to$ 192k。
2. **Native Audio (na_mode) 分数采样率映射表**：44.1k $\to$ 48k、88.2k $\to$ 96k、176.4k/352.8k $\to$ 192k。
3. **后端白名单检查**：非白名单设备强制重置为 48000Hz。

### 1.2 问题二（内核空间）：CPU DAI 与 DAC 驱动的能力声明遗漏
1. **BE CPU DAI 硬编码上限阻断**：
   在 `kernel/lge/sdm845/techpack/audio/asoc/msm-dai-q6-v2.c` 中，原厂为 `msm_dai_q6_mi2s_dai[MSM_TERT_MI2S]`（即 `TERT_MI2S_RX` CPU DAI）硬编码了：
   ```c
   .rates = ... | SNDRV_PCM_RATE_192000,
   .formats = SNDRV_PCM_FMTBIT_S16_LE,
   .rate_max = 192000,
   ```
   * 遗漏了 `88200`、`176400`、`384000` 采样率。
   * 仅声明了 `S16_LE`（导致 32-bit 高解析位深被降级）。
   * 硬编码 `rate_max = 192000`（导致 384kHz 直接被 ALSA 拒绝）。
2. **ES9218P 芯片采样率配置遗漏**：
   在 `kernel/lge/sdm845/techpack/audio/asoc/codecs/es9218p.c` 中，原厂的 `ES9218_RATES` 宏最初遗漏了 `SNDRV_PCM_RATE_44100` 与 `SNDRV_PCM_RATE_88200`，导致 CODEC DAI 在参数协商时拒绝 44.1k 系列。
   同时 `es9218_sabre_cfg_custom_filter` 中误在滤波器开启时写乱了 8x 超采样寄存器 `REG_44`。

---

## 2. 最终实施细节（以纯净原厂基准描述）

### 2.1 用户空间：HAL 二进制机器码精准 Patch

#### 64 位库 (`vendor/lib64/hw/audio.primary.judyln.so`)
1. **跳过 na_mode 分数采样率限制表**：
   * 偏移 `0x73ad0`：`e8 21 96 52` $\to$ `23 00 00 14` (`b 0x73b5c`)
2. **跳过非白名单后端降频**：
   * 偏移 `0x73bc0`：`48 01 00 34` $\to$ `0a 00 00 14` (`b 0x73be8`)
3. **拦截 352.8k 并放行其余全部采样率直通**：
   * 偏移 `0x73efc`：`08 11 8b 52` $\to$ `20 00 00 14` (`b 0x73f7c`)
4. **将 352.8k 回退目标由 192kHz 改为 176.4kHz（方案 A）**：
   * 偏移 `0x73f4d`：`c0 9d` $\to$ `22 96` (`mov w8, #0xb110`)
   * 偏移 `0x73f55`：`c0 9d` $\to$ `22 96` (`mov w21, #0xb110`)

#### 32 位库 (`vendor/lib/hw/audio.primary.judyln.so`)
1. **跳过 na_mode 表**：
   * 偏移 `0x6ba28`：`44 0c 0a e3` $\to$ `18 00 00 ea` (`b 0x6ca90`)
2. **跳过非白名单后端降频**：
   * 偏移 `0x6bb03`：`0a` $\to$ `ea` (`b 0x6cb2c`)
3. **放行全频段直通**：
   * 偏移 `0x6bec0`：`88 08 05 e3` $\to$ `1b 00 00 ea` (`b 0x6cf34`)
4. **将 352.8k 回退目标由 192kHz 改为 176.4kHz**：
   * 偏移 `0x6bef0`：`00 be 0e` $\to$ `10 b1 0b` (`movw r11, #0xb110`)

---

### 2.2 内核空间：完善 CPU DAI 与 DAC 驱动

基于原厂内核代码，仅需修改以下两处：

#### 1) `kernel/lge/sdm845/techpack/audio/asoc/msm-dai-q6-v2.c`
放开 `TERT_MI2S_RX` CPU DAI 的能力上限至 384kHz / 32-bit：
```diff
--- a/techpack/audio/asoc/msm-dai-q6-v2.c
+++ b/techpack/audio/asoc/msm-dai-q6-v2.c
@@ -4512,6 +4512,20 @@ static struct snd_soc_dai_driver msm_dai_q6_mi2s_dai[] = {
 		.playback = {
 			.stream_name = "Tertiary MI2S Playback",
 			.aif_name = "TERT_MI2S_RX",
+#ifdef CONFIG_MACH_LGE
+			.rates = SNDRV_PCM_RATE_8000 | SNDRV_PCM_RATE_11025 |
+				 SNDRV_PCM_RATE_16000 | SNDRV_PCM_RATE_22050 |
+				 SNDRV_PCM_RATE_32000 | SNDRV_PCM_RATE_44100 |
+				 SNDRV_PCM_RATE_48000 | SNDRV_PCM_RATE_88200 |
+				 SNDRV_PCM_RATE_96000 | SNDRV_PCM_RATE_176400 |
+				 SNDRV_PCM_RATE_192000 | SNDRV_PCM_RATE_384000,
+			.formats = SNDRV_PCM_FMTBIT_S16_LE |
+				 SNDRV_PCM_FMTBIT_S24_LE |
+				 SNDRV_PCM_FMTBIT_S24_3LE |
+				 SNDRV_PCM_FMTBIT_S32_LE,
+			.rate_min =     8000,
+			.rate_max =     384000,
+#else
 			.rates = SNDRV_PCM_RATE_8000 | SNDRV_PCM_RATE_11025 |
 				 SNDRV_PCM_RATE_16000 | SNDRV_PCM_RATE_22050 |
 				 SNDRV_PCM_RATE_32000 | SNDRV_PCM_RATE_44100 |
@@ -4520,6 +4534,7 @@ static struct snd_soc_dai_driver msm_dai_q6_mi2s_dai[] = {
 			.formats = SNDRV_PCM_FMTBIT_S16_LE,
 			.rate_min =     8000,
 			.rate_max =     192000,
+#endif
 		},
```

#### 2) `kernel/lge/sdm845/techpack/audio/asoc/codecs/es9218p.c`
补全 `ES9218_RATES` 宏中遗漏的采样率支持，并修复超采样寄存器覆盖：
```diff
--- a/techpack/audio/asoc/codecs/es9218p.c
+++ b/techpack/audio/asoc/codecs/es9218p.c
@@ -537,8 +537,11 @@ int g_ess_rev = ESS_B;
 
 #define ES9218_RATES (SNDRV_PCM_RATE_8000 | SNDRV_PCM_RATE_11025 |  \
         SNDRV_PCM_RATE_16000 | SNDRV_PCM_RATE_22050 |   \
-        SNDRV_PCM_RATE_32000 | SNDRV_PCM_RATE_48000 |   \
-        SNDRV_PCM_RATE_96000 | SNDRV_PCM_RATE_192000 | SNDRV_PCM_RATE_176400 | SNDRV_PCM_RATE_384000 )
+        SNDRV_PCM_RATE_32000 | SNDRV_PCM_RATE_44100 |   \
+        SNDRV_PCM_RATE_48000 | SNDRV_PCM_RATE_88200 |   \
+        SNDRV_PCM_RATE_96000 | SNDRV_PCM_RATE_176400 |  \
+        SNDRV_PCM_RATE_192000 | SNDRV_PCM_RATE_352800 | \
+        SNDRV_PCM_RATE_384000)
@@ -1813,3 +1816,3 @@ static int es9218_sabre_cfg_custom_filter(struct sabre_custom_filter *sabre_filter)
     if (g_sabre_cf_num > 3) {
-        if(es9218_rate == 384000)
+        if (es9218_rate == 384000 || es9218_rate == 352800)
            rc = es9218_write_reg(g_es9218_priv->i2c_client, ES9218P_REG_44, 0x01);
```

*(注：`sdm845.c` 保持官方原版代码原貌，严禁添加不可用的 `KHZ_352P8`)*

---

## 3. 实机验证结果

通过 sysfs 节点 `/sys/kernel/es9218_dac/` 进行实机播放检测：

| 播放音频格式 | sysfs `sample_rate` | sysfs `bit_width` | 物理输出特性 |
| :---: | :---: | :---: | :---: |
| 44.1 kHz / 16-bit FLAC | 44100 | 32 | Bit-Perfect 直通 |
| 48.0 kHz / 24-bit FLAC | 48000 | 32 | Bit-Perfect 直通 |
| 88.2 kHz / 24-bit FLAC | 88200 | 32 | Bit-Perfect 直通 |
| 96.0 kHz / 24-bit FLAC | 96000 | 32 | Bit-Perfect 直通 |
| 176.4 kHz / 24-bit WAV | 176400 | 32 | Bit-Perfect 直通 |
| 192.0 kHz / 24-bit WAV | 192000 | 32 | Bit-Perfect 直通 |
| 352.8 kHz / 24-bit WAV | **176400** | **32** | **硬件 2:1 整数倍无损抽取** |
| 384.0 kHz / 32-bit WAV | 384000 | 32 | Bit-Perfect 直通 |
