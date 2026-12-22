<p align="left">
  <a href="README.md"><img src="docs/badge-lang-en.svg" alt="English"></a>
</p>

<p align="center">
  <img src="docs/logo-aipi-dark.png" alt="Ai-Thinker AiPi" width="420">
</p>

<h1 align="center">AiPi-PalChatV3</h1>

<p align="center"><em>智能 AI 离在线语音控制开发板</em></p>

<p align="center">
  <a href="https://oshwhub.com/ai-thiner_openteam/project_nqxfprht"><img src="docs/badge-source-zh.svg" alt="开源工程"></a>
  <a href="https://docs.ai-thinker.com/aipi-palchatv3/"><img src="docs/badge-docs-zh.svg" alt="官方文档"></a>
</p>

---

**一块板打通离线唤醒、百度 RTC 云端对话与设备控制。** AiPi-PalChatV3 将主控、语音芯片、音频、云平台与电源集成在同一块板卡上。

## 一、概述

AiPi-PalChatV3 是一块智能 AI 离在线语音控制开发板。

- **离线可用**：41 条本地词条，命中即进入控制，不依赖网络。
- **联网对话**：整句交给云端理解，可带参数调节、可查询状态。
- **二次开发**：主控为 `Ai-M64P-32S`，常用 IO 已引出，可直接开发。

![离线词表构成](docs/offline-vocabulary.zh.webp)

41 条识别词分为唤醒词、配网词与 39 条控制词，控制词覆盖 12 类设备。

## 二、硬件概览

![AiPi-PalChatV3 尺寸标注图](docs/board-dimensions.zh.webp)

| 项目 | 内容 |
|---|---|
| 核心 | `Ai-M64P-32S`，Wi-Fi 6 / BLE 5.3 |
| 语音 | `VB7014` 语音芯片 |
| 音频 | `NS4150C` 功放、3.5mm 音频座、扬声器/麦克风接线座 |
| 电源 | Type-C 供电、锂电池供电、`TP5400` 充电管理、`TPS2116` 电源切换 |
| 交互与扩展 | BOOT/RST 按键、电源开关、电源与充电指示灯、2×4 调试座、40P 扩展排针、功能拓展 Type-C、IPEX 天线座 |

**主控模组：Ai-M64P-32S。** 这是安信可最新推出的 Ai-M64 系列模组，搭载 `BL616CL` 芯片；离线词条动作响应、联网对话与外设控制都跑在这颗主控上。

| 项目 | 参数 |
|---|---|
| 芯片 | `BL616CL` |
| 无线 | Wi-Fi 802.11 b/g/n/ax（Wi-Fi 6）+ BLE 5.3 |
| CPU | 32 位 RISC-V，320MHz，带 FPU / DSP |
| Flash | 4 MB |
| PSRAM | 4 MB |
| SRAM | 388KB |
| 封装 | SMD-40，25.5 × 18 × 3.1 mm |
| 接口 | GPIO / UART / I2C / SPI / PWM / ADC / I2S / USB2.0 |
| 低功耗 | DTIM10 待机 90μA |

完整参数见 [安信可文档中心 · Ai-M64 系列模组专题](https://docs.ai-thinker.com/ai_m64/)；封装尺寸以规格书为准。

![AiPi-PalChatV3 资源标注图](docs/resource-map.zh.webp)

## 三、硬件资源

| 资源 / 接口 | 可连接 | 典型场景 |
|---|---|---|
| 40P 扩展排针 | 常用 IO（GPIO / I2C / SPI / UART / PWM / ADC） | 继电器、传感器、屏幕、电机 |
| Type-C 供电口 | 供电 | 烧录、调试 |
| 功能拓展 Type-C | USB 主机 | 外接 USB 设备 |
| 3.5mm 音频座 | 耳机或外接音箱 | 听音、音频调试 |
| 扬声器/麦克风接线座 | 扬声器、麦克风 | 对话、播报 |
| 锂电池供电 | 外接锂电池 | 移动便携场景 |
| 2×4 调试座 | 串口 / 烧录 / 调试 | 二次开发、日志 |

![40P 扩展排针引脚图](docs/pinout-40p.zh.webp)

## 四、应用场景示例

| 设备 | 离线 · 本地词条 | 联网 · 云端理解 |
|---|---|---|
| 灯 | `打开灯光` / `关闭灯光` | 把灯打开 / 关掉灯光 |
| 空调 | `打开空调` / `关闭空调` / `制冷模式` / `制热模式` | 帮我把空调打开 / 空调关闭 |
| 窗帘 | `打开窗帘` / `关闭窗帘` | 把窗帘打开 / 窗帘关闭 |
| 插座 | `打开插座` | 把插座关掉 |

**联网新增的可控项。**

| 能力 | 怎么说 | 范围 |
|---|---|---|
| 带参数调节 | 把空调调到 26 度 | 空调 16–30 度、音量 0–100、风扇 1–5 档 |
| 查询状态 | 灯是不是开着、空调现在多少度 | 设备当前状态 |
| 自然表述 | 置于桌面，可连续追问、闲聊 | 天气、故事、音乐 |

![离在线语音控制链路示意图](docs/voice-control-flow.zh.webp)

## 五、二次开发与外设接入

板上的主控 `Ai-M64P-32S` 已把常用 IO 引出到 40P 扩展排针，继电器、传感器、电机、屏幕可以直接接在主控引脚上，由板子自己完成听懂与驱动，控制逻辑写在主控固件里。

**主控直驱。** 省掉一颗 MCU 的成本与资源占用；链路短，命中词条或意图后立即执行，控制逻辑与语音跑在同一颗主控上。

如果你的项目里已经有成熟的 MCU 控制方案，也可不必改动原有控制逻辑。板子把识别到的意图转化成控制指令经串口下发，由你的 MCU 驱动外设并回传状态，语音侧不需要重新调试。

**接入你的 MCU。** 原有控制逻辑不用重写，语音侧不用重新调试，已有方案平滑升级。

**接入你的 MCU：emMCP。**

![emMCP 原理简图](docs/emmcp-overview.zh.webp)

**AiPi-PalChatV3 → 你的 MCU。** 意图识别完成后串口下发控制指令。

```json
{
  "role": "AI board",
  "msgType": "mcp_set",
  "tools": "air_conditioner",
  "data": { "cmd": "temp_up", "cmd_id": 6 }
}
```

其中 `tools` 为设备名，`data.cmd` 为动作，`data.cmd_id` 为命令编号，便于日志与校验。

**你的 MCU → AiPi-PalChatV3。** 回传执行结果。

```text
mcp-responsive {"role":"MCU","msgType":"status","data":"true"}
```

| 应答情况 | 板子动作 |
|---|---|
| `data` 为 `true` | 播报确认 |
| `data` 为 `false` | 播报失败提示 |
| 5 秒内无应答 | 按超时处理，播报失败提示 |

## 六、软件与配网

![配网过程示意图](docs/provisioning-flow.zh.webp)

## 七、仓库结构

```text
AiPi-PalChatV3/
├─ Ai-Thinker-WiFi-BaiduRTC/          固件子模块
├─ Ai-Thinker-PalChatV3-AIoT-Board/   扩展板子模块
├─ docs/                              README 使用的图片
├─ ProPrj_AiPi-PalChatV3 — 离在线语音控制开发板_2026-12-22.epro2
│                                     EasyEDA Pro 工程文件
├─ .gitmodules
├─ LICENSE
├─ README.md                          英文
└─ README.zh.md                       中文
```

固件与扩展板目录为子模块，分别固定到上游仓库的提交。

## 八、开源资料

| 资源 | 位置 |
|---|---|
| 固件源码（子模块 `Ai-Thinker-WiFi-BaiduRTC/`） | [Ai-Thinker-AIoT / Ai-Thinker-WiFi-BaiduRTC](https://github.com/Ai-Thinker-AIoT/Ai-Thinker-WiFi-BaiduRTC) |
| 扩展板源码（子模块 `Ai-Thinker-PalChatV3-AIoT-Board/`） | [Ai-Thinker-AIoT / Ai-Thinker-PalChatV3-AIoT-Board](https://github.com/Ai-Thinker-AIoT/Ai-Thinker-PalChatV3-AIoT-Board) |
| emMCP 库 | [Ai-Thinker-AIoT / emMCP](https://docs.ai-thinker.com/uart_mcp/emMCP.html) |
| EasyEDA Pro 本地工程 | [ProPrj_AiPi-PalChatV3 — 离在线语音控制开发板_2026-12-22.epro2](<./ProPrj_AiPi-PalChatV3 — 离在线语音控制开发板_2026-12-22.epro2>) |

**子模块使用。** 克隆本仓库时一并拉取子模块：

```bash
git clone --recursive https://github.com/Ai-Thinker-AiPi/AiPi-PalChatV3.git
```

已经克隆过本仓库时，在仓库根目录执行：

```bash
git submodule update --init --recursive
```

**Windows 长路径提示。** 固件子模块包含较长路径。如果 `git clone` 遇到 `Filename too long`，请先执行 `git config --global core.longpaths true`。

## 九、许可证

本项目以 [MIT 许可证](LICENSE) 发布。
