# 未知运营商 VoLTE 注册失败与 2G CSFB 回落深度技术分析

本文档详细记录基于高通骁龙 845（SDM845）平台的 LG 设备（如 LG G7 ThinQ `LM-G710ULM` / `LM-G710EMW`）在运行 Android 16（API 36）自定义 ROM 时，针对海外未知运营商（以巴基斯坦 Telenor `MCC 410, MNC 06` 为典型场景）出现的 VoLTE 注册异常、状态栏图标差异以及呼叫回落到 2G（CSFB）的根本原因分析与技术规范。

---

## 1. 现象描述

在刷入包含通用运营商识别补丁的 ROM 后，巴基斯坦用户（使用设备 `LM-G710ULM`，SIM 卡运营商为 Telenor Pakistan，MCC `410`，MNC `06`）反馈以下现象：

1. **系统设置中的开关状态**：
   - 移动网络设置中正常出现了“VoLTE 高清通话”开关，且开关处于开启状态。
2. **状态栏图标表现**：
   - 信号格左上角出现了 crDroid / AOSP 自带的 HD 标识（可在系统状态栏图标设置中手动关闭）。
   - 状态栏**未出现** LG 原生 IMS 服务（[`Ims6.apk`](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk)）独立的常驻 HD 图标（该图标在正常注册时常驻且系统设置中无法关闭）。
3. **系统工程模式状态**：
   - 拨打 `*#*#4636#*#*` 进入“手机信息”菜单，IMS 状态显示：“IMS 已注册”、“VoLTE 可用”。
4. **呼叫行为与回退**：
   - 当有来电接入或接听电话时，网络连接立即从 LTE 回落至 2G GSM（CSFB 过程）。
   - 通话过程中，由于脱离了 LTE 网络，信号格旁的 HD 图标立即消失。
5. **官方固件对比**：
   - 该 SIM 卡在官方原厂固件（LG Stock ROM）中能够稳定进行 VoLTE 通话，证明运营商核心网侧已正常激活该用户的 VoLTE 签约权限，基站亦正常下发相关业务配置。

---

## 2. 状态显示与双 HD 图标技术机理

针对用户观察到的“双 HD 图标”差异以及工程模式显示“已注册”却依然回落 2G 的矛盾现象，底层 Telephony 与 IMS 协议栈的架构机制如下：

```mermaid
flowchart TD
    subgraph AOSP_Framework ["AOSP Telephony 框架层"]
        A1["基站下发 VoPS 支持 (mVopsSupport = 2)"] --> A3["crDroid SystemUI HD 图标 (可开关)"]
        A2["CarrierConfig: carrier_volte_available_bool = true"] --> A3
        A2 --> A4["*#*#4636#*#* 上报 MMTel Capability 就绪"]
    end

    subgraph LG_IMS_Native ["LG 原生 IMS 协议栈 (Ims6.apk / libims.lge.so)"]
        B1["SIM 运营商策略匹配 (SIMOperatorDetector)"] --> B2["AoS 申请建立 IMS PDN 承载"]
        B2 --> B3["获取本地 IP 与 P-CSCF 地址"]
        B3 --> B4["SIPTransport 建立 Socket 通道"]
        B4 --> B5["发送 SIP REGISTER 并接收 200 OK"]
        B5 --> B6["点亮 LG IMS 原生常驻 HD 图标 (不可开关)"]
    end
```

### 2.1 crDroid 原生 HD 标识
- **驱动来源**：AOSP / crDroid 的 `SystemUI`。
- **判断依据**：系统 Telephony 框架读取基站广播的 `LteVopsSupportInfo`（日志中显示 `mVopsSupport = 2`，表示网络侧支持 PS 域语音）以及 [`vendor.xml`](https://github.com/mirukurusan/android_device_lge_sdm845-common/blob/lineage-23.2/overlay/packages/apps/CarrierConfig/res/xml/vendor.xml) 中的 `carrier_volte_available_bool`。
- **本质属性**：仅代表**当前所处基站与系统配置具备启用 VoLTE 的静态条件**，并不代表协议栈已与运营商核心网建立通信通道。

### 2.2 Ims6 原生常驻 HD 标识
- **驱动来源**：LG IMS 系统应用 [`Ims6.apk`](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk)。
- **判断依据**：底层 C++ 协议栈（`libims.lge.so`）与运营商 P-CSCF/S-CSCF 建立网络套接字，通过 SIP 握手完成完整 `SIP REGISTER` 并收到网络侧回复的 `SIP 200 OK`，内部状态机迁移至 `REGISTERED` 后触发通知。
- **本质属性**：代表**设备已成功接入运营商 IMS 核心网络**。该图标未出现，说明底层协议栈并未完成真正的网络级注册。

### 2.3 工程模式显示“IMS 已注册”的根因
Android 框架层的 `ImsResolver` 在绑定 [`LGImsService`](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/priv-app/Ims6/Ims6.apk) 后，若本地策略满足 VoLTE 打开状态且基站支持 VoPS，框架层即标记 MMTel Feature 就绪。此状态仅反映 Android AIDL 接口层的服务就绪状态，不反映底层 SIP 会话的物理连通性。

---

## 3. APN 子系统设计规范与说明

在 Android 系统的接入点管理机制中，区分了“界面交互层”与“底层数据承载层”：

1. **APN 列表过滤规则**：
   - 系统设置应用（`Settings` / `TelephonyProvider`）内置安全过滤机制。所有 `type` 属性包含 `ims`、`ia`、`emergency` 的 APN 属于系统级核心网承载，在 UI 界面中默认会被强制隐藏，普通用户无法在列表内查看或编辑。
   - 开发者插入中国联通（`46001`）或其他支持 VoLTE 的 SIM 卡时，系统设置 APN 列表中同样不显示 `ims` 项，但 VoLTE 均能正常通信。
2. **底层数据库配置**：
   - 编译系统将 [`vendor/apn/upstream/apns-conf.xml`](https://github.com/LineageOS/android_vendor_apn/blob/main/upstream/apns-conf.xml) 导入内部数据库 `telephony.db`。在该配置文件中，已预置针对巴基斯坦 Telenor（MCC `410`，MNC `06`）的专属 IMS APN：
     ```xml
     <apn
         mcc="410"
         mnc="06"
         carrier="IMS"
         apn="ims"
         bearer_bitmask="14|20"
         carrier_id="1975"
         protocol="IPV4V6"
         roaming_protocol="IPV4V6"
         type="ims"
     />
     ```
   - 系统后台的 `DataNetworkController` 会通过 `NET_CAPABILITY_IMS` 自动匹配该承载，无需亦不应由用户在设置中手动添加。

---

## 4. 日志分析与 CSFB 2G 回落链路

在巴基斯坦用户的日志文件 `logcat-261103122303.txt` 中，LG IMS 底层协议栈持续输出关键错误：

```text
11-03 12:22:36.497 E/LGIMS   (3021): 12:22:36 IMS.SIP.E>> [SIPTransport.cpp:479] Can't find a proper SIP socket information from the transport layer. 
11-03 12:22:36.498 E/LGIMS   (3021): 12:22:36 IMS.SIP.E>> [SIPStack_LSIP.cpp:84] SendToNetwork failed 
...
11-03 12:22:52.511 E/LGIMS   (3021): 12:22:52 IMS.SIP.E>> [SIPTransport.cpp:479] Can't find a proper SIP socket information from the transport layer. 
11-03 12:22:52.511 E/LGIMS   (3021): 12:22:52 IMS.SIP.E>> [SIPStack_LSIP.cpp:84] SendToNetwork failed 
...
11-03 12:23:00.775 I/LGIMS   (3021): 12:23:00 IMS.SIP.I>> [SIPStack_LSIP.cpp:119] TxnTimeout 
```

### 4.1 传输层套接字缺失分析
- **反编译定位**：
  在 `libims.lge.so` 的 `SIPTransport::SendToNetwork`（偏移 `0x857780`）中，协议栈通过 `LookupSocket()` 查询传输套接字：
  ```cpp
  SIPSocket* pSocket = LookupSocket();
  if (!pSocket) {
      Log("Can't find a proper SIP socket information from the transport layer.");
      return 0; // 发送失败
  }
  ```
- **故障链路**：由于传输层尚未建立有效的网络承载套接字，SIP 报文无法经由物理网络接口发出，导致定时器超时（`TxnTimeout`），设备与核心网的通信在传输层彻底中断。

### 4.2 核心网 2G 回落（CSFB）逻辑
1. 由于设备在底层从未完成有效的 SIP 注册，Telenor 核心网（HSS / S-CSCF）中无该用户的有效绑定路由信息。
2. 当有外界呼叫接入该号码时，核心网检测到该用户终端未在 IMS 网络处于注册态，无法通过 SIP 协议下发 `INVITE` 请求。
3. 移动管理实体（MME）依据 3GPP 规范执行标准 **CSFB（Circuit-Switched Fallback，电路域回落）** 机制，通过 SGs 接口向终端下发寻呼（Paging）。
4. 终端基带接收到寻呼后，触发 LTE 网络释放并重定向（Release with Redirection）到 2G GSM 频段接听电话。
5. 设备脱离 LTE 网络进入 2G 模式后，不再满足 LTE VoPS 条件，crDroid 的状态栏 HD 图标相应熄灭。

---

## 5. 运营商策略失配深层原因（OPEN.NA 缺陷）

在处理未知运营商策略时，若简单将所有未匹配运营商回退至 `OPEN.NA`，会引发严重的参数冲突。`NA` 代表 **North America（北美）**，其配置文件 `configuration.OPEN.NA.xml` 中包含了大量专为北美网络定制的参数，与国际通用网络存在本质差异：

### 5.1 域名硬编码约束
- **`OPEN.NA` 配置**：
  ```xml
  <param name="subscriber_0_home_domain_name" type="TEXT" value="ims.mnc001.mcc001.3gppnetwork.org"/>
  ```
  该域名被强行写死为测试网络 `mcc001.mnc001`。
- **标准国际网络配置（如联通 `CU.CN`、Telenor `TELE.BG`）**：
  ```xml
  <param name="subscriber_0_home_domain_name" type="TEXT" value=""/>
  <!-- 或者指定为 anonymous.invalid，由协议栈动态提取 SIM 卡 MCC/MNC -->
  ```
  在标准网络下，协议栈会根据 SIM 卡实际参数动态拼接 3GPP 官方域名（如 `ims.mnc006.mcc410.3gppnetwork.org`）。`OPEN.NA` 的硬编码域名直接导致协议栈向错误的目标发起 DNS 解析与注册。

### 5.2 SIP 协议栈特性标志差异
| 配置项 | 通用标准（如 `TELE.BG`, `CU.CN`） | `OPEN.NA` (北美版本) | 影响 |
| :--- | :--- | :--- | :--- |
| `common_sip_features` | `0x16000000` / `0x16080000` | `0x56060002` | `OPEN.NA` 启用了北美运营商特有的私有头域与扩展鉴权，海外核心网无法识别该字段 |
| `aos_connection_0_access_policy` | `0x20000004` | `0x21000004` | 改变了数据通道优先级与附着策略 |
| `tcp_criterion_length_ipv4/6` | `0` (不限制) | `1230` / `1080` | 强制限制套接字分包阈值，引发非预期报文截断 |

---

## 6. 技术解决架构

为实现全网运营商的可靠 VoLTE 注册，系统采用双层技术架构：

```mermaid
flowchart LR
    SIM["SIM 卡接入 (如 MCC 410, MNC 06)"] --> Detect{"是否匹配到明确运营商?"}
    Detect -->|"是 (命中内置映射)"| TeleMap["映射至精准运营商策略 (如 TELE/BG)"]
    Detect -->|"否 (未内置的国际运营商)"| GlobalMap["加载通用 3GPP 开放模板 (OPEN/NA)"]
    TeleMap --> Connect["动态生成 3GPP 域名并建立 Socket"]
    GlobalMap --> Connect
    Connect --> RegSuccess["完成 SIP 注册，点亮原生常驻 HD 图标"]
```

1. **精准运营商映射（`SmartConfiguration.xml`）**：
   对于海外跨国运营商（例如巴基斯坦 Telenor `MCC 410, MNC 06`），在 `SmartConfiguration.xml` 的 `mccmnc_list` 表中关联至对应的成熟策略（如 `TELE/BG`），直接使用标准 Telenor 核心网优化参数。
2. **通用 3GPP 开放兜底模板（`configuration.OPEN.NA.xml`）**：
   通用开放策略采用标准 3GPP GSMA IR.92 规范配置：
   - **动态域名与身份解析**：`subscriber_0_home_domain_name`、`subscriber_0_impi`、`subscriber_0_impu_0` 均置为空字符串（`""`），`aos_condition_0_features` 启用 `0x00000209`。底层 C++ 协议栈（[`libims.lge.so`](https://github.com/mirukurusan/proprietary_vendor_lge_sdm845-common/blob/lineage-23.2/proprietary/system_ext/lib64/libims.lge.so)）自动从 SIM 卡 IMSI 动态提取 MCC 与 MNC 并拼接为标准 3GPP 规范域名（`ims.mnc<MNC>.mcc<MCC>.3gppnetwork.org`）。
   - **网络端 PCO P-CSCF 发现**：`admin_pcscf` 配置为 `PCO`，直接从基站 LTE 附着与 IMS PDN 建立链路中获取核心网分配的 P-CSCF 地址。
   - **标准化 SIP 协议栈特性与媒体配置**：`common_sip_features` 配置为标准 `0x16080000`，`aos_connection_0_access_policy` 设为 `0x20000004`，支持全网标准的 SIP 端口（5060）与 AMR-WB / AMR-NB 语音编码传输。
   - **来电早期会话与前置条件解耦**：配置 `bPR_Answer = 1`、`LGE_FEATURE_SDP_PRECONDITION = 0` 与 `nUETIMER_QOS_FORCE_FAKE = 2`。对不支持 Precondition 的核心网（如中兴核心网），收到 PRACK 确认后立即完成早期会话转换，向网络发送 `180 Ringing` 并向框架上报来电振铃，避免因等待网络 `UPDATE` 超时回退 2G CSFB。

