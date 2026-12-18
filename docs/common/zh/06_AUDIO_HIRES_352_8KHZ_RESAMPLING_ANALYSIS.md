# LG G7 (judyln) Quad DAC 352.8kHz 重采样与硬件时钟极限全景深度剖析

## 0. 概述与核心结论

* **方案基准**：本文档实施细节**严格以未修改的官方原厂闭源音频 HAL 二进制库及原生 Linux 内核源码为初始基准**进行描述，直接呈现从原版到最终最优方案（方案 A）的一步到位实施细节，不包含中途试错过程。
* **最终全频段状态一览**：
  * **44.1kHz、48kHz、88.2kHz、96kHz、176.4kHz、192kHz、384kHz @ 32-bit**：全部实现真正的 **Bit-Perfect 硬件直通**（经 `/sys/kernel/es9218_dac/` 节点实机检验）。
  * **352.8kHz**：受限于 Qualcomm Snapdragon 845 (SDM845) aDSP LPASS 物理硬件时钟发生器的硬性限制（无法为 MI2S 接口输出 22.5792 MHz 位时钟），**硬件物理上无法走 MI2S 总线原生输出**。
  * **最终解决方案（方案 A）**：由 Audio HAL 在检测到 352.8kHz 音轨时，将其后端输出动态配置为 **176.4kHz**（即 $352.8\text{ kHz} \div 2$）。利用高通 aDSP 硬件音频矩阵进行**精确 2:1 整数倍抽取降采样（Decimation by 2）**，彻底避免非整数倍 SRC 产生的谐波失真与频偏，同时终结硬件死锁循环。

---

## 1. 硬件时钟树机理与 352.8kHz 无法直通的深层根因

### 1.1 SDM845 LPASS MI2S 时钟生成原理
在 SDM845 架构中，SoC 作为 MI2S 主机（Master）负责生成 BCLK（位时钟）驱动 ES9218P DAC：
$$\text{BCLK} = \text{采样率} \times \text{通道数}(2) \times \text{位深}(32)$$

* **48kHz 系列（以 384kHz 为例）**：
  $$\text{BCLK}_{384\text{k}} = 384000 \times 2 \times 32 = 24,576,000 \text{ Hz } (24.576\text{ MHz})$$
  SDM845 LPASS 的主音频 PLL 为 122.88 MHz。通过硬件整数分频器：
  $$122.88\text{ MHz} \div 5 = 24.576\text{ MHz}$$
  硬件分频器能够精准输出 24.576 MHz，因此 **384kHz @ 32-bit 能够原生完美工作**。

* **44.1kHz 系列（以 176.4k 与 352.8k 为例）**：
  * **176.4kHz**：
    $$\text{BCLK}_{176.4\text{k}} = 176400 \times 2 \times 32 = 11,289,600 \text{ Hz } (11.2896\text{ MHz})$$
    高通 aDSP LPASS 时钟树完整支持该频点（头文件预设 `Q6AFE_LPASS_IBIT_CLK_11_P2896_MHZ`），因此 **176.4kHz @ 32-bit 能够原生完美工作**。
  * **352.8kHz**：
    $$\text{BCLK}_{352.8\text{k}} = 352800 \times 2 \times 32 = 22,579,200 \text{ Hz } (22.5792\text{ MHz})$$
    高通 aDSP 固件内部的时钟合法性查找表中**根本没有 22.5792 MHz 频点**。
    一旦底层请求为 MI2S 配置 22.5792 MHz 时钟，aDSP 固件会在 APR 校验阶段直接拒绝并报错返回 `0x2`（`APR_EBADPARAM`，不支持的参数）：
    ```text
    afe_callback: cmd = 0x100f3 returned error = 0x2
    afe_set_lpass_clk_cfg: config cmd failed
    sdm845-asoc-snd: afe lpass clock failed to enable MI2S clock, err:-22
    ASoC: TERT_MI2S_RX startup failed: -22
    ```
    进而引发 AudioFlinger 每 140ms 循环重试，使声卡陷入高频掉电复位的震荡死循环，最终将 ES9218P 芯片锁死。

### 1.2 原厂 HAL 历史设计的真相
LG 工程师在开发原厂闭源库（`audio.primary.judyln.so`）时早已获悉此硬件限制，因此在代码中留下了明确记录：
```text
%s:becf: afe: LGE do not support 352.8 native play backset 192K
```
原厂的做法是将 352.8kHz 强制降采样为 192kHz。但由于 $352.8 \div 192 = 1.8375$ 为非整数倍 SRC，会带来明显的重采样谐波失真。

### 1.3 方案 A 的最优性
将 352.8kHz 的后端配置重定向为 **176.4kHz**：
$$352.8\text{ kHz} \div 2 = 176.4\text{ kHz}$$
这是**纯数学意义上的 2:1 整数倍降采样（Decimation by 2）**，没有任何非整数倍插值产生的失真与相位畸变，音质远优于原厂 192kHz 回退，且 176.4kHz 32-bit 在 SDM845 上完全处于硬件时钟树的合法区间。

---

## 2. 完整实施细节（以纯净原厂文件为基准）

### 2.1 用户空间：Audio HAL 二进制机器码精准 Patch

目标库文件：
* `vendor/lge/judyln-common/proprietary/vendor/lib64/hw/audio.primary.judyln.so` (64-bit)
* `vendor/lge/judyln-common/proprietary/vendor/lib/hw/audio.primary.judyln.so` (32-bit)

#### 1) 64 位库 (`lib64/hw/audio.primary.judyln.so`)
原厂库在 `platform_check_and_set_codec_backend_cfg` 存在三处限制，实施以下精准修改：

1. **跳过 na_mode 分数采样率限制表**
   * **文件偏移**：`0x73ad0`
   * **原厂指令**：`529621e8` (`mov w8, #0xb10f`)
   * **修改指令**：`14000023` (`b 0x73b5c`)

2. **跳过非白名单后端降频至 48kHz**
   * **文件偏移**：`0x73bc0`
   * **原厂指令**：`34000148` (`cbz w8, 0x73be8`)
   * **修改指令**：`1400000a` (`b 0x73be8`)

3. **仅拦截 352.8kHz 并放行其余全部采样率直通**
   * **文件偏移**：`0x73efc`
   * **原厂指令**：`528b1108` (`mov w8, #0x5888`，原厂在比较完 352.8k 后继续检查 88.2k)
   * **修改指令**：`14000020` (`b 0x73f7c`)
   * **原理解析**：原厂在 `0x73eec` 至 `0x73ef8` 已经完成了 `cmp w21, #352800` 并 `b.eq 0x73f4c`。将 `0x73efc` 改为 `b 0x73f7c` 后，凡是**非 352.8kHz** 的采样率（44.1k/88.2k/176.4k/384k）均直接放行原生直通！

4. **将 352.8kHz 回退目标由 192kHz 改为 176.4kHz（方案 A）**
   * **文件偏移**：`0x73f4c` 与 `0x73f54`
   * **原厂指令**：
     * `0x73f4c`: `529dc008` (`mov w8, #0xee00` -> 配合后文构建 192000)
     * `0x73f54`: `529dc015` (`mov w21, #0xee00` -> 配合后文构建 192000)
   * **修改指令**：
     * `0x73f4c`: `52962208` (`mov w8, #0xb110` -> 配合后文构建 176400)
     * `0x73f54`: `52962215` (`mov w21, #0xb110` -> 配合后文构建 176400)

* **64 位完整字节 Diff（对比原版）**：
  ```text
  Offset 0x73ad0: e8 21 96 52 -> 23 00 00 14
  Offset 0x73bc0: 48 01 00 34 -> 0a 00 00 14
  Offset 0x73efc: 08 11 8b 52 -> 20 00 00 14
  Offset 0x73f4d: c0 9d       -> 22 96
  Offset 0x73f55: c0 9d       -> 22 96
  ```

---

#### 2) 32 位库 (`lib/hw/audio.primary.judyln.so`)
对 32 位库执行相同逻辑的 ARMv7 A32 机器码补丁：

1. **跳过 na_mode 限制**：
   * **文件偏移**：`0x6ba28`（虚拟地址 `0x6ca28`）
   * **原厂指令**：`e30a0c44` $\to$ **修改指令**：`ea000018` (`b 0x6ca90`)
2. **跳过非白名单后端降频**：
   * **文件偏移**：`0x6bb00`（虚拟地址 `0x6cb00`）
   * **原厂指令**：`0a00000a` $\to$ **修改指令**：`ea00000a` (`b 0x6cb2c`)
3. **放行其余全频段直通**：
   * **文件偏移**：`0x6bec0`（虚拟地址 `0x6cec0`）
   * **原厂指令**：`e3050888` $\to$ **修改指令**：`ea00001b` (`b 0x6cf34`)
4. **将 352.8kHz 回退为 176.4kHz**：
   * **文件偏移**：`0x6bef0`（虚拟地址 `0x6cef0`）
   * **原厂指令**：`e30ebe00` (`movw r11, #0xee00`) $\to$ **修改指令**：`e30bb110` (`movw r11, #0xb110`)

* **32 位完整字节 Diff（对比原版）**：
  ```text
  Offset 0x6ba28: 44 0c 0a e3 -> 18 00 00 ea
  Offset 0x6bb03: 0a          -> ea
  Offset 0x6bec0: 88 08 05 e3 -> 1b 00 00 ea
  Offset 0x6bef0: 00 be 0e    -> 10 b1 0b
  ```

---

### 2.2 内核空间：解禁 CPU DAI 上限与修复 DAC 驱动

基于原厂内核代码，仅需修改两个关键驱动文件：

#### 1) `kernel/lge/sdm845/techpack/audio/asoc/msm-dai-q6-v2.c`
放开 `msm_dai_q6_mi2s_dai[MSM_TERT_MI2S]`（`TERT_MI2S_RX` CPU DAI）的能力上限：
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
* **必要性**：原厂缺少 88.2k/176.4k/384k 及 32-bit 声明，且限制 `rate_max = 192000`。此修改是实现 384kHz 及 32-bit 原生发声的绝对基石。

#### 2) `kernel/lge/sdm845/techpack/audio/asoc/codecs/es9218p.c`
补齐 DAC 自身的采样率支持与超采样寄存器逻辑：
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
* **必要性**：原厂 `ES9218_RATES` 遗漏了最常用的 `44100` 与 `88200`；同时修复了数字滤波器开启时对 8x 超采样寄存器 `REG_44` 的误写。

#### 3) `kernel/lge/sdm845/techpack/audio/asoc/sdm845.c`
* **完全保持官方原厂原生状态，严禁修改**：
  原厂的 `mi2s_rate_text` 已经包含 `KHZ_176P4`, `KHZ_192`, `KHZ_384`。由于 22.5792 MHz 物理时钟无法生成，**严禁向内核添加 `KHZ_352P8`**，避免因悬空配置引发 aDSP 报错。

---

## 3. 全频段音频工作状态全景对照表

完成上述纯净修复后，各采样率音轨的最终输出状态如下：

| 音轨原始规格 | AudioFlinger 处理 | HAL 后端配置 | aDSP 硬件处理 | ES9218P 物理工作状态 | 输出保真度 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **44.1 kHz / 16-32b** | 44.1k DIRECT | 44.1 kHz | 透传直通 | **44100 Hz @ 32-bit** | **Bit-Perfect 硬件直通** |
| **48.0 kHz / 16-32b** | 48.0k DIRECT | 48.0 kHz | 透传直通 | **48000 Hz @ 32-bit** | **Bit-Perfect 硬件直通** |
| **88.2 kHz / 16-32b** | 88.2k DIRECT | 88.2 kHz | 透传直通 | **88200 Hz @ 32-bit** | **Bit-Perfect 硬件直通** |
| **96.0 kHz / 16-32b** | 96.0k DIRECT | 96.0 kHz | 透传直通 | **96000 Hz @ 32-bit** | **Bit-Perfect 硬件直通** |
| **176.4 kHz / 16-32b**| 176.4k DIRECT| 176.4 kHz| 透传直通 | **176400 Hz @ 32-bit**| **Bit-Perfect 硬件直通** |
| **192.0 kHz / 16-32b**| 192.0k DIRECT| 192.0 kHz| 透传直通 | **192000 Hz @ 32-bit**| **Bit-Perfect 硬件直通** |
| **352.8 kHz / 16-32b**| 352.8k DIRECT| **176.4 kHz**| **硬件 2:1 抽取** | **176400 Hz @ 32-bit**| **无损整数倍降采样（无 SRC 谐波）** |
| **384.0 kHz / 16-32b**| 384.0k DIRECT| 384.0 kHz| 透传直通 | **384000 Hz @ 32-bit**| **Bit-Perfect 硬件直通** |
