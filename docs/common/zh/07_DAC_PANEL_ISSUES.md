# LG SDM845 系列 Hi-Fi Quad DAC (ES9218P) 控制面板问题分析与改进方案

- **涉及机型**：LG G7 ThinQ (judyln), LG V35 ThinQ (judyp), LG V40 ThinQ (judypn) 等搭载 ESS Sabre ES9218P Quad DAC 的 SDM845 平台机型
- **涉及模块**：
  - 应用层：[`hardware/lge/dac_panel/`](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/dac_panel) (Quad DAC 面板应用，Jetpack Compose + ViewModel)
  - HIDL HAL 层：[`hardware/lge/interfaces/hardware/audio/dac/control/2.0/default/`](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/interfaces/hardware/audio/dac/control/2.0/default) (`DacControl.cpp` / `IDacControl.hal`)
  - 内核驱动层：[`kernel/lge/sdm845/techpack/audio/asoc/codecs/`](https://github.com/mirukurusan/android_kernel_lge_sdm845/tree/lineage-23.2/techpack/audio/asoc/codecs) (`es9218p.c` / `es9218p.h`)
- **状态**：方案一已实施（HAL 与面板应用已平铺暴露全部 8 种内置 ROM 预设，且选项名称已全面还原为 ESS 官方硬件 DSP 规范命名，自定义滤波器后移至选项 8）。

---

## 1. 现象与问题概述

在基于 AOSP / LineageOS 的第三方开源系统上，LG 机型的 Hi-Fi Quad DAC 控制面板（`QuadDACPanel`）提供了一组丰富的数字滤波器设置选项：

```text
[Digital filter 下拉框]
  ├── Short
  ├── Sharp
  ├── Slow
  └── Customizable Filter (自定义滤波器)
        ├── Custom Filter Shape (8 种波形)
        ├── Custom Filter Symmetry (Sine / Cosine)
        └── Customizable Filter Coefficients (14 个滑动条/输入框，索引 0 ~ 13)
```

然而在实际使用中存在以下严重问题与体验陷阱：

1. **静音死区（Mute by Default）**：
   用户一旦选中 `Customizable Filter`，不论随后在子菜单选择哪一种 Filter Shape（如 Fast roll-off、Brick wall 等），**系统均会立刻完全静音**。必须手动为 14 个系数填入特定的非零数值才能出声。
2. **“8 种内置预设”无法免配置调用**：
   ES9218P 芯片内部原本固化了 8 种无需填写系数的硬件 ROM 滤波器，但面板的二级菜单将“自定义模式下的 Shape 参数”误呈现为预设选择，导致用户无法正常享用官方固化的 8 种预设。
3. **“重置系数（Reset）”依然保持静音**：
   面板底部的“重置系数”按钮直接将 14 个系数归零，重置操作后音频仍然处于静音状态。
4. **DSP 参数对普通用户极不友好**：
   将 14 个 24-bit 定点 FIR 抽头参数直接暴露给终端用户输入，没有任何默认模板回填，也没有针对平坦度、增益溢出的合法性检查。

---

## 2. 软硬件分层机制与根本原因深度剖析

通过贯穿分析 **Panel UI $\to$ HIDL HAL $\to$ Linux Sysfs $\to$ ES9218P I2C 寄存器** 的完整调用链，问题的根源可以归结为**芯片硬件工作机制与上层控制软件抽象之间的严重脱节**。

```mermaid
flowchart TD
    subgraph UI["hardware/lge/dac_panel (App)"]
        A["Digital filter: 0=Short, 1=Sharp, 2=Slow, 3=Custom"]
        B["Custom Filter Shape: 0~7 (8 种)"]
        C["14 个系数: 默认全部初始化为 0"]
    end

    subgraph HAL["hardware/lge/interfaces/.../DacControl.cpp (HAL)"]
        D["setDigitalFilterState(): 0->9, 1->4, 2->5, 3->3"]
        E["sysfs: ess_filter & ess_custom_filter"]
    end

    subgraph Kernel["kernel/.../es9218p.c (Kernel Driver)"]
        F{"g_sabre_cf_num > 3 ?"}
        G["Filter 4~11: REG_44=0 (ROM 模式)\n直接调用内部固化预设发声\n无需任何系数"]
        H["Filter 3: REG_44=1 (RAM 模式)\n从 es9218_sabre_custom_ft[3] 写入 RAM\n驱动内 stage2_coeff 初始全为 0 !"]
    end

    subgraph Hardware["ES9218P DAC Hardware"]
        I["硬件直接解码 ROM 预设"]
        J["硬件根据 RAM 进行 FIR 卷积\n因全部为 0，乘加卷积输出恒为 0 -> 静音"]
    end

    A --> D
    D --> E
    E --> F
    F -- "Filter 4, 5, 9" --> G --> I
    F -- "Filter 3 (Custom)" --> H
    B & C -.写入参数.-> H
    H --> J
```

---

### 2.1 芯片硬件机制：ROM 固化模式 vs RAM 编程模式

在 ES9218P 芯片设计中，滤波器工作模式通过寄存器严格划分：

1. **内置 ROM 预设模式**：
   * 寄存器 `ES9218P_REG_44` 的 `PROG_COEFF_EN`（bit 0）为 `0`。
   * 寄存器 `ES9218P_REG_07` 的 bits [7:5]（`FILTER_SHAPE`）负责指定使用芯片 ROM 里的哪一种预设。
   * **硬件行为**：芯片完全依靠内部 ROM 中固化的系数运算，**完全不需要外部 I2C 写入任何系数即可正常发声**。
   * **硬件限制**：ESS Sabre 芯片没有开放“回读内部 ROM 滤波系数”的寄存器指令，外界软件**无法通过 I2C 逆向读出官方的固化系数**。
2. **自定义 RAM 编程模式**：
   * 寄存器 `ES9218P_REG_44` 的 `PROG_COEFF_EN`（bit 0）为 `1`。
   * 芯片会**完全忽略内部 ROM 预设**，强制使用通过寄存器 `REG_39` / `REG_40` 写入 RAM 的两级插值 FIR 抽头系数。
   * 若 RAM 中的系数全部为 0，卷积运算结果恒为 0，导致**硬件静音**。

---

### 2.2 驱动层实现现状：驱动已支持 8 种预设，但被 Custom 模式拦截

在内核驱动 [`es9218p.c`](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/techpack/audio/asoc/codecs/es9218p.c#L1744-L1798) 中，实际上已经完整编写了 8 种内置预设的切换逻辑：

```c
// kernel/lge/sdm845/techpack/audio/asoc/codecs/es9218p.c
if (g_sabre_cf_num > 3) {
    // 写入 REG_44 = 0x00，关闭自定义模式，启用硬件内置 ROM 预设！
    rc = es9218_write_reg(g_es9218_priv->i2c_client, ES9218P_REG_44, 0x00);

    switch (g_sabre_cf_num) {
        case 4:  // Linear phase fast roll-off
        case 5:  // Linear phase slow roll-off
        case 6:  // Minimum phase fast roll-off
        case 7:  // Minimum phase slow roll-off
        case 8:  // Apodizing fast roll-off 1
        case 9:  // Apodizing fast roll-off 2
        case 10: // Hybrid fast roll-off
        case 11: // Brick wall
            ...
            rc = es9218_write_reg(g_es9218_priv->i2c_client, ES9218P_REG_07, rv);
            break;
    }
    return rc;
}
```

**关键矛盾点**：
* 只要往 `/sys/devices/platform/soc/.../ess_filter` 写入数字 **4 到 11**，芯片就会自动切换到这 8 种官方内置预设，并以 ROM 模式正常播放音频，**无需输入任何系数**！
* 但内核中索引为 **3** 的结构体 `es9218_sabre_custom_ft[3]` 被分配给了自定义滤波器插槽。而在 [`es9218p.h`](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/techpack/audio/asoc/codecs/es9218p.h#L399-L402) 中，该插槽的 Stage 2 系数被硬编码为**全 0**：
  ```c
  { // custom filter 4 (customizable by the panel)
      stage2_coeff: {
          0, 0, 0, 0, 0, 0, 0, 0,
          0, 0, 0, 0, 0, 0, 0, 0
      }
  }
  ```

---

### 2.3 HAL 层封装缺陷：阉割官方预设，过度简化映射

在 HIDL HAL 实现 [`DacControl.cpp`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/interfaces/hardware/audio/dac/control/2.0/default/DacControl.cpp#L330-L345) 中：

```cpp
bool DacControl::setDigitalFilterState(int32_t value) {
    int filter;
    switch (value) {
        case 0: filter = 9; break; // Short (Apodizing 2)
        case 1: filter = 4; break; // Sharp (Linear phase fast)
        case 2: filter = 5; break; // Slow  (Linear phase slow)
        case 3: filter = 3; break; // Custom -> 触发 Filter 3
        default: return false;
    }
    bool ok = set(essFilterPath, filter);
    ...
}
```

1. **官方预设被裁剪**：内核支持的 8 种 ROM 预设（4~11）中，HAL 仅挑出了 9, 4, 5 三个映射到面板的 Short、Sharp、Slow；剩余 5 种预设（Minimum phase slow、Brick wall、Hybrid 等）完全没有在主菜单暴露。
2. **Custom 模式未做系数回落**：当用户选择 value 3 时，HAL 向底层写入 `filter = 3`，强行开启了 `PROG_COEFF_EN = 1`。

---

### 2.4 面板层抽象错位：把“自定义 Shape”当成“预设选择”

在面板应用 [`hardware/lge/dac_panel`](https://github.com/mirukurusan/android_hardware_lge/tree/lineage-23.2-mod/dac_panel) 中：

1. **概念错位**：
   在 `Customizable Filter` 下暴露了 `cf_shape`（共 8 个选项：Fast roll-off、Slow roll-off、Brick wall...）。用户会直觉性地认为“我选了 Brick wall 预设，应该直接有 Brick wall 声音”。然而此时硬件已经处于 **自定义 RAM 模式**，这个 Shape 仅仅是自定义模式下 Stage 1 的 roll-off 形状参数，并不代表使用 ROM 预设。
2. **全流程默认填 0**：
   * [`QuadDACUiState.kt`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/dac_panel/src/org/lineageos/settings/device/dac/QuadDACUiState.kt#L52)：`val coefficients: List<Int> = List(14) { 0 }`
   * [`QuadDACViewModel.kt`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/dac_panel/src/org/lineageos/settings/device/dac/QuadDACViewModel.kt#L219)：重置按钮同样也是赋值 `List(14) { 0 }`
   * 芯片内部 ROM 系数无法读出，App 也没有硬编码任何一组参考系数，导致进入该菜单后系数永远为 0，静音无法避免。

---

## 3. DSP 理论：为什么全为 0 会静音？为什么不能全部设为同一数值？

为帮助理解 14 个系数的本质，从数字信号处理角度解析：

### 3.1 为什么全为 0 会静音
ES9218P 内部插值滤波器为时域离散卷积：
$$y[n] = \sum_{k=0}^{N-1} h[k] \cdot x[n-k]$$
其中 $h[k]$ 为输入的 14 个 Stage 2 系数。当 $h[k] = 0 \ (\forall k)$ 时，输出 $y[n] \equiv 0$，所有音频样点被归零抹除。

### 3.2 为什么不能全部设为同一数值（如全部设为 1 或 0.1）
若所有抽头系数均相等（$h[k] = C$），该滤波器在 DSP 理论中等价于**矩形窗滑动平均滤波器（Moving Average Filter）**：
1. **幅频响应严重衰减**：其频域响应为 $\text{Sinc}$ 函数形态，在音频高频段（10kHz ~ 20kHz）衰减极大，声音听感极度发闷、浑浊、毫无细节。
2. **阻带衰减不足导致镜像混叠**：矩形窗的第一旁瓣衰减仅约为 $-13.3\text{ dB}$，远无法达到音频 DAC 所需的带外抑制（通常需 $>-100\text{ dB}$）。数模转换过程中产生的超采样镜像高频噪点无法滤除，直接混叠进入可听频段，引发严重的互调失真（IMD）与相位失真。

### 3.3 Custom Filter Symmetry（正弦/余弦对称性）机制解析

在 `Customizable filter` 子面板中，除了 14 个系数外，还提供了一个核心选项：`Custom Filter Symmetry`（可选择 **Sine Symmetry** 或 **Cosine Symmetry**）。这是直接控制芯片内部 DSP 硬件抽头折叠行为的底层开关：

#### 1. 硬件折叠机制（为什么只填 14 个系数却能构成 28-tap 滤波器？）
* **硬件背景**：ES9218P 的 Stage 2 是一个 2 倍超采样插值 FIR 滤波器，完整工作时实际需要 **27 ~ 28 个时域抽头（Taps）**。
* **节省 RAM 的硬件折叠**：为了减少高速 RAM 面积与 I2C 传输开销，ESS 芯片利用了数字滤波器的数学对称性，**硬件中仅存储前 14 个独立系数**。
* **寄存器映射**：在驱动 [`es9218p.c`](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/techpack/audio/asoc/codecs/es9218p.c#L1803) 中，该选项写入芯片寄存器 `ES9218P_REG_44`（`ES9218P_FIR_CONFIG`）的 Bit 2：
  $$\text{REG\_44} = (\text{symmetry} \ll 2) \mid 0x01$$
* **工作行为**：当音频数据经过 Stage 2 时，芯片内部的乘加运算单元（MAC）会根据 `symmetry` 标志位，**自动将这 14 个系数向后镜像折叠/延拓出后半段**，动态组合成一个完整的全长低通滤波器。

#### 2. Cosine 对称与 Sine 对称的本质区别
* **Cosine Symmetry（余弦对称 / 偶对称，对应值 1，常用推荐）**：
  * **数学模型**：对应信号处理中的**偶对称（Even Symmetry）**：
    $$h[n] = h[N - 1 - n]$$
    其离散傅里叶展开中仅保留余弦（$\cos$）分量，中心点两侧呈严格的完全镜像。
  * **听感与声学特性**：这是最标准的**线性相位（Linear Phase）FIR 滤波器**结构。**群延迟严格恒定**，所有频率通过 DAC 时延一致，无相位畸变，声场定位精准，音色自然保真。
  * **适用场景**：绝大多数标准音乐重放滤波（如官方驱动的 Filter 1 快速滚降、Filter 2 慢滚降）。
* **Sine Symmetry（正弦对称 / 奇对称，对应值 0）**：
  * **数学模型**：对应信号处理中的**奇对称（Odd Symmetry / Anti-symmetry）**：
    $$h[n] = -h[N - 1 - n]$$
    其傅里叶展开以正弦（$\sin$）为基底，硬件在镜像补全时会引入符号反转或正弦相位网格拓展。
  * **听感与声学特性**：用于需要引入 90 度相移、希尔伯特变换（Hilbert Transform）或构造极陡峭阻带边界的特殊滤波拓扑。
  * **适用场景**：专门配合正弦奇对称基底计算生成的特定滤波曲线（如官方驱动的 Filter 3）。

#### 3. 核心注意事项：系数与 Symmetry 必须成套绑定
**绝对不能在填写了一套系数后随意更改 Symmetry 开关！**
* 若输入一套按照 **Cosine（偶对称）** 平滑单峰规律设计的系数（如方案 A），却在面板上误选为 **Sine Symmetry**，芯片会对后半段系数进行奇对称取反，导致原本设计的低通滤波器通带中心剧烈抵消崩塌，输出变成极度尖锐、干瘪的梳状滤波失真与杂音。
* 反之，为 Sine 对称计算的系数在 Cosine 模式下也同样会严重畸变。必须严格遵循“系数形态与对称性成套匹配”的原则。

---

## 4. 可用官方基准参考系数（Stage 2）

如果需要在当前的 `Customizable Filter` 模式下使系统正常发声，必须使用符合低通插值 FIR 冲激响应（单峰平滑过渡）的系数组。

以下提取自官方底层驱动头文件 [`es9218p.h`](https://github.com/mirukurusan/android_kernel_lge_sdm845/blob/lineage-23.2/techpack/audio/asoc/codecs/es9218p.h#L325-L375) 的 Stage 2 真实参考系数（芯片定点数范围 $\pm 8388607$）：

| 系数索引 | Cosine 对称基准值 (Filter 1) | Sine 对称基准值 (Filter 3) | 说明 |
| :--- | :--- | :--- | :--- |
| **Coeff 0** | `0` | `0` | 前段平滑零点 |
| **Coeff 1** | `0` | `0` | 前段平滑零点 |
| **Coeff 2** | `0` | `0` | 前段平滑零点 |
| **Coeff 3** | `0` | `8997` | 过渡带起点 |
| **Coeff 4** | `6917` | `47076` | 逐渐上升 |
| **Coeff 5** | `36010` | `154163` | 逐渐上升 |
| **Coeff 6** | `117457` | `392557` | 逐渐上升 |
| **Coeff 7** | `294022` | `819728` | 逐渐上升 |
| **Coeff 8** | `601886` | `1472724` | 快速爬升 |
| **Coeff 9** | `1056422` | `2329930` | 快速爬升 |
| **Coeff 10** | `1624172` | `3284770` | 接近主峰 |
| **Coeff 11** | `2218368` | `4177061` | 接近主峰 |
| **Coeff 12** | `2720371` | `4814439` | 接近主峰 |
| **Coeff 13** | `3007535` | `5043562` | **主峰值 (Peak)** |

---

## 5. 建议修复与重构方案

针对上述缺陷，建议按以下两步进行系统级修复：

### 方案一：在主菜单平铺暴露全部 8 种内置 ROM 预设（推荐，彻底解决）

直接释放硬件原厂 8 种固化预设，让用户无需配置任何系数即可使用。

1. **扩展 HAL [`DacControl.cpp`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/interfaces/hardware/audio/dac/control/2.0/default/DacControl.cpp)**：
   将 `Feature::DigitalFilter` 映射扩充并采用 ESS 官方规范命名与严谨逻辑排序（0..7 对应内核 Filter 4..11）：
   * 0: Linear phase fast roll-off (原 Sharp, 内核 Filter 4)
   * 1: Linear phase slow roll-off (原 Slow, 内核 Filter 5)
   * 2: Minimum phase fast roll-off (内核 Filter 6)
   * 3: Minimum phase slow roll-off (内核 Filter 7)
   * 4: Apodizing fast roll-off 1 (内核 Filter 8)
   * 5: Apodizing fast roll-off 2 (原 Short, 内核 Filter 9)
   * 6: Hybrid fast roll-off (内核 Filter 10)
   * 7: Brick wall (内核 Filter 11)
   * 8: Customizable Filter (内核 Filter 3)
2. **更新 UI [`res/values/arrays.xml`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/dac_panel/res/values/arrays.xml)**：
   在 `digital_filter_entry_values` 中完整列出这 8 个预设，消除了原 Short/Sharp/Slow 通俗词与专业术语混杂的割裂感。用户选择任一预设时直接往内核写对应编号，完全走芯片 ROM 路径，杜绝静音问题。
3. **顶置专业 DSP 警示卡片并强化文案**：
   将原位于抽头系数上方单一的“全 0 静音”提示移至整个自定义配置卡片的最顶端（置于波形与对称性设置之前）。同时升级警示文案，明确指出对称性与 14 个抽头系数属于底层硬件 FIR 参数，不可随意调整，必须通过专业 DSP 工具（如 MATLAB / SciPy）联合计算生成，防止频响严重失真、音量剧变或静音。

### 方案二：为 Customizable Filter 提供模板与默认系数回填

针对高级发烧友的自定义模式进行 UX 兜底：

1. **ViewModel 自动联动填充**：
   在 [`QuadDACViewModel.kt`](https://github.com/mirukurusan/android_hardware_lge/blob/lineage-23.2-mod/dac_panel/src/org/lineageos/settings/device/dac/QuadDACViewModel.kt) 中建立预置系数映射表。当用户选择不同的 Shape 或对称模式（Sine / Cosine）时，自动将上面第 4 节的官方基准系数填入 14 个输入框，而非填入 0。
2. **重置功能修复**：
   将 `onResetCoefficients()` 改造为“重置为当前 Shape 的基准推荐值”，禁止将系数重置为全 0。
3. **安全校验与约束**：
   在输入时校验系数和（防止直流增益过大产生爆音），并在系数全为 0 时给出阻断性保存提示。

---

## 6. 验证方式与测试指南

### 6.1 测试前提条件
1. 必须**插入 3.5mm 有线耳机**，并在面板中开启 **Hi-Fi Quad DAC** 开关。
2. 后台必须**正在播放音频**（如播放无损音乐），确保 ES9218P 芯片处于供电工作状态（`es9218_power_state >= ESS_PS_HIFI`）。若音频暂停，芯片进入省电睡眠模式，驱动仅在内存中暂存参数，待下次唤醒上电时才下发硬件。

---

### 6.2 分层验证方式

#### 1. 查看 Sysfs 节点（最直接）
在终端或 `adb shell`（需 root 权限）执行：
```bash
su
cat /sys/kernel/es9218_dac/ess_filter
```
在控制面板下拉框切换不同预设时，该节点输出应立即更新为对应的底层内核 Filter 编号：

| 面板选项名称 | UI 索引 | 内核期望值 (`ess_filter`) | 原 LG 别名 / 说明 |
| :--- | :---: | :---: | :--- |
| **Linear phase fast roll-off** | 0 | `4` | 原 Sharp (Linear Phase Fast) |
| **Linear phase slow roll-off** | 1 | `5` | 原 Slow (Linear Phase Slow) |
| **Minimum phase fast roll-off** | 2 | `6` | 最小相位快速滚降 |
| **Minimum phase slow roll-off** | 3 | `7` | 最小相位慢速滚降 |
| **Apodizing fast roll-off 1** | 4 | `8` | 变迹快速滚降 1 |
| **Apodizing fast roll-off 2** | 5 | `9` | 原 Short (Apodizing 2) |
| **Hybrid fast roll-off** | 6 | `10` | 混合快速滚降 |
| **Brick wall** | 7 | `11` | 砖墙滤波器 |
| **Customizable Filter** | 8 | `3` | 进入 RAM 编程模式 |

#### 2. 观察内核实时日志（dmesg）
在播放音频的同时切换面板选项：
```bash
su
dmesg -w | grep -E "es9218|sabre"
```
预期输出：驱动会打印进入 `es9218_sabre_cfg_custom_filter()` 并配置 I2C 寄存器的日志：
```text
es9218_sabre_cfg_custom_filter(): g_sabre_cf_num = 6, ES9218P_REG_07:44
```

#### 3. 回读芯片硬件寄存器
回读芯片当前寄存器配置，验证 ROM/RAM 模式及滤波波形位：
```bash
su
cat /sys/kernel/es9218_dac/registers | grep -E "(07|44)_REGISTER"
```
- **ROM 模式检查 (`REG_44`)**：
  - 选项 0 ~ 7：`REG_44` bit 0 为 `0`（`PROG_COEFF_EN = 0`，ROM 固化模式）。
  - 选项 8（Custom）：`REG_44` bit 0 为 `1`（`PROG_COEFF_EN = 1`，RAM 编程模式）。
- **滤波器波形位检查 (`REG_07` bits [7:5])**：
  - 随不同预设写入对应的波形编码：
    - 0 (`filter = 4`): Linear Phase Fast -> `0x00` (`3'b000`)
    - 1 (`filter = 5`): Linear Phase Slow -> `0x20` (`3'b001`)
    - 2 (`filter = 6`): Minimum Phase Fast -> `0x40` (`3'b010`)
    - 3 (`filter = 7`): Minimum Phase Slow -> `0x60` (`3'b011`)
    - 4 (`filter = 8`): Apodizing Fast 1 -> `0x80` (`3'b100`)（已修复 LG 原厂劫持篡改为 0x40 的缺陷）
    - 5 (`filter = 9`): Apodizing Fast 2 -> `0xA0` (`3'b101`)（已修复 LG 原厂劫持篡改为 0x40 的缺陷）
    - 6 (`filter = 10`): Hybrid Fast -> `0xC0` (`3'b110`)
    - 7 (`filter = 11`): Brick Wall -> `0xE0` (`3'b111`)

#### 4. 系统属性检查
免 root 快速检查 UI 与 HAL 通信状态：
```bash
getprop persist.vendor.audio.ess.digitalFilter
```
返回值在 `0` ~ `8` 之间，且与面板当前选中的索引项严格一致。

---

### 6.3 听感差异与声学特性说明

#### 为什么 8 种原厂预设切换时“几乎听不出差别”？
这是**数字重构滤波器（Reconstruction FIR Filter）正常且正确的物理表现**：
1. **幅频响应极度平坦**：ESS 固化的 8 种滤波器并非调音 EQ，它们在人耳可闻的主力频段（$20\text{Hz} \sim 18\text{kHz}$）内幅频响应严格平坦（波动 $< \pm 0.001\text{ dB}$），不改变三频能量分布。
2. **差异集中在超高频边缘与时域振铃**：各预设的区别仅在于奈奎斯特截止频率（如 44.1kHz 下的 22.05kHz）附近的滚降斜率与时域冲激响应（Pre-ringing / Post-ringing 振铃时间）。
3. **此前在 Customizable Filter 听出巨大差异的原因**：此前自定义模式由于填入的 FIR 抽头系数未针对通带做严谨平坦度约束，系数累加和变动导致**通带总增益出现数 dB 的明显响度跳变**，并在可听频段产生剧烈波纹失真甚至梳状滤波，人耳感受到的是“响度差与频响畸变”，而非标准数字滤波效果。

#### 如何正确捕捉原厂预设的微弱差异？
- **音源格式**：必须使用 **44.1 kHz** 无损 PCM 音频（CD 规格）。若使用 96kHz / 192kHz 等高解析音频，截止频率推高至 48kHz 以上，人耳生理极限内各滤波器响应完全一致，物理上无法分辨。
- **曲目类型**：选择高频泛音与瞬态打击丰富的录音（如爵士乐中的镲片、三角铁、钢弦吉他扫弦、大动态定音鼓）。
  - 对比 **Sharp (Linear Fast)** 与 **Slow (Linear Slow)**：感受高频延伸与泛音是干脆锐利还是温润退晕。
  - 对比 **Sharp (Linear Phase)** 与 **Minimum Phase**：感受敲击瞬态的爆发力（最小相位无前振铃，冲击力更自然）。
- **器材要求**：搭配高解析度、瞬态响应优异的有线动铁/动圈耳机。

---

### 6.4 修复 LG 驱动中人为造成的 Master Trim 响度跳变

在排查中发现，LG 原厂内核驱动曾存在一处“利用硬件增益伪造听感差异”的人为作弊逻辑：
* **原厂代码逻辑**：
  在 `set_forced_ess_filter()` 与 `mute_work_function()` 中：
  - 选 `Short`（`filter = 9`）：`g_volume = 0`（Master Trim 为 **0 dB**，全幅满音量）；
  - 选 `Sharp`（`filter = 4`）：`g_volume = 4`（Master Trim 衰减 **-2 dB**）；
  - 选 `Slow`（`filter = 5`）及其他预设：`g_volume = 2`（Master Trim 衰减 **-1 dB**）。
* **产生的负面体验**：
  普通用户切换不同滤波器时，人耳最先感知到的并非滤波曲线特性的微弱差异，而是高达 **1 ~ 2 dB 的硬件响度跳变**。这不仅严重误导听感，还导致选择 Linear Fast 显得单薄发虚、选择 Apodizing 2 显得大声饱满。
* **修复措施**：
  在内核驱动中彻底移除依据 `g_sabre_cf_num` 切换 `g_volume` 的逻辑，统一固定为 `g_volume = 0`（0 dB 硬件满幅输出，`MasterTrim = 0x7FFFFFFF`）。彻底消除切换滤波器时的音量落差，使所有滤波器处于同等音量下进行纯粹的声学对比。

---

### 6.5 修复预设滤波配置中的数组越界传参（Undefined Behavior）

* **缺陷背景**：
  头文件 `es9218p.h` 中定义的自定义滤波器数组 `es9218_sabre_custom_ft` 仅有 4 个元素（索引 0 ~ 3）。
  而在各处调用滤波配置函数时，原厂驱动均直接编写了：
  ```c
  es9218_sabre_cfg_custom_filter(&es9218_sabre_custom_ft[g_sabre_cf_num]);
  ```
  当选择 ROM 固化预设（`g_sabre_cf_num = 4 ~ 11`）时，取地址操作直接跨越了数组边界，属于 C 语言标准的**未定义行为（Undefined Behavior）**。虽然此前因函数内部第一行 `if (g_sabre_cf_num > 3) return rc;` 未立即解引用指针而侥幸未崩，但潜藏着被现代编译器激进优化判定为无效路径甚至崩溃的风险。
* **重构修复**：
  1. 重构函数签名，改为接收整型编号：`static int es9218_sabre_cfg_custom_filter(int filter_num);`。
  2. 调用处直接传入 `g_sabre_cf_num`，不再在外部做数组越界取地址。
  3. 函数内部增加输入值边界校验（`0 <= filter_num <= 11`），且**当且仅当 `filter_num <= 3` 时**才在受保护范围内安全索引 `es9218_sabre_custom_ft[filter_num]`，彻底消除数组越界指针隐患。