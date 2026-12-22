<p align="left">
  <a href="README.zh.md"><img src="docs/badge-lang-zh.svg" alt="中文"></a>
</p>

<p align="center">
  <img src="docs/logo-aipi-dark.png" alt="Ai-Thinker AiPi" width="420">
</p>

<h1 align="center">AiPi-PalChatV3</h1>

<p align="center"><em>Smart AI offline/online voice-control development board</em></p>

<p align="center">
  <a href="https://oshwhub.com/ai-thiner_openteam/project_nqxfprht"><img src="docs/badge-source-en.svg" alt="Open Source"></a>
  <a href="https://docs.ai-thinker.com/en/aipi-palchatv3/"><img src="docs/badge-docs-en.svg" alt="Official Docs"></a>
</p>

---

**One board, three paths: offline wake-up, Baidu RTC cloud conversation and device control.** AiPi-PalChatV3 integrates the main controller, voice chip, audio, cloud platform and power supply on a single board.

## 1. Overview

AiPi-PalChatV3 is a smart AI voice-control development board for offline and online use.

- **Offline ready**: 41 local voice phrases; a matching phrase triggers control immediately, without network access.
- **Cloud conversation**: whole sentences are sent to the cloud for understanding, with parameter adjustment and state queries.
- **Development**: the main controller is an `Ai-M64P-32S`; commonly used IOs are exposed for direct development.

![Offline vocabulary composition](docs/offline-vocabulary.webp)

The 41 recognition phrases consist of a wake word, a network-provisioning phrase and 39 control commands. The control commands cover 12 device types.

## 2. Hardware overview

![AiPi-PalChatV3 dimensions](docs/board-dimensions.webp)

| Item | Details |
|---|---|
| Core | `Ai-M64P-32S`, Wi-Fi 6 / BLE 5.3 |
| Voice | `VB7014` voice chip |
| Audio | `NS4150C` power amplifier, 3.5mm audio jack, speaker/microphone connectors |
| Power | Type-C and lithium-battery power, `TP5400` charge management, `TPS2116` power-source selection |
| Interfaces and expansion | BOOT/RST buttons, power switch, power and charging indicator LEDs, 2×4 debug header, 40P expansion header, function-expansion Type-C port, IPEX antenna connector |

**Main controller: Ai-M64P-32S.** This is a module from Ai-Thinker's latest Ai-M64 series, built around the `BL616CL` chip; offline phrase responses, cloud conversation and peripheral control all run on this main controller.

| Item | Specification |
|---|---|
| Chip | `BL616CL` |
| Wireless | Wi-Fi 802.11 b/g/n/ax (Wi-Fi 6) + BLE 5.3 |
| CPU | 32-bit RISC-V at 320MHz, with FPU / DSP |
| Flash | 4 MB |
| PSRAM | 4 MB |
| SRAM | 388KB |
| Package | SMD-40, 25.5 × 18 × 3.1 mm |
| Interfaces | GPIO / UART / I2C / SPI / PWM / ADC / I2S / USB2.0 |
| Low power | 90μA standby at DTIM10 |

For full specifications, see [Ai-Thinker Documentation · Ai-M64 series modules](https://docs.ai-thinker.com/ai_m64/). Package dimensions are subject to the datasheet.

![AiPi-PalChatV3 resource map](docs/resource-map.webp)

## 3. Hardware resources

| Resource / Interface | Connects to | Typical use |
|---|---|---|
| 40P expansion header | Common IO (GPIO / I2C / SPI / UART / PWM / ADC) | Relays, sensors, displays, motors |
| Type-C power port | Power input | Flashing and debugging |
| Function-expansion Type-C port | USB host | External USB devices |
| 3.5mm audio jack | Headphones or an external speaker | Audio monitoring and debugging |
| Speaker/microphone connector | Speaker and microphone | Conversation and voice playback |
| Lithium-battery power | External lithium battery | Portable applications |
| 2×4 debug header | UART / flashing / debugging | Development and logs |

![40P expansion header pinout](docs/pinout-40p.webp)

## 4. Example use cases

| Device | Offline · local phrases | Online · cloud understanding |
|---|---|---|
| Light | `打开灯光` (turn on the light) / `关闭灯光` (turn off the light) | Turn the light on / Switch off the light |
| Air conditioner | `打开空调` (turn on the AC) / `关闭空调` (turn off the AC) / `制冷模式` (cooling mode) / `制热模式` (heating mode) | Turn on the air conditioner for me / Turn it off |
| Curtains | `打开窗帘` (open the curtains) / `关闭窗帘` (close the curtains) | Open the curtains / Close the curtains |
| Socket | `打开插座` (turn on the socket) | Switch off the socket |

**Additional cloud capabilities.**

| Capability | What you can say | Range |
|---|---|---|
| Parameter adjustment | Set the air conditioner to 26 °C | AC: 16–30 °C; volume: 0–100; fan: levels 1–5 |
| State queries | Is the light on? What temperature is the air conditioner set to? | Current device state |
| Natural conversation | Placed on a desk, it supports follow-up questions and casual chat | Weather, stories, music |

![Offline/online voice-control flow](docs/voice-control-flow.webp)

## 5. Development and peripheral integration

The board's `Ai-M64P-32S` main controller exposes commonly used IOs on the 40P expansion header. Relays, sensors, motors and displays can connect directly to the controller pins; the board handles both understanding and driving, with the control logic running in the main controller firmware.

**Direct drive from the main controller.** Saves the cost and resources of an extra MCU. The signal path is short: once a phrase or intent is recognized, control is executed immediately, and the control logic shares the same main controller as voice processing.

If your project already has a mature MCU control solution, you can keep the existing control logic unchanged. The board converts recognized intents into control commands and sends them over UART; your MCU drives the peripherals and returns their status, with no need to re-debug the voice side.

**Bring your own MCU.** Existing control logic does not need to be rewritten and the voice side does not need to be debugged again — existing solutions upgrade smoothly.

**Connecting your MCU: emMCP.**

![emMCP principle diagram](docs/emmcp-overview.webp)

**AiPi-PalChatV3 → your MCU.** After intent recognition, control commands are sent over UART.

```json
{
  "role": "AI board",
  "msgType": "mcp_set",
  "tools": "air_conditioner",
  "data": { "cmd": "temp_up", "cmd_id": 6 }
}
```

Here `tools` is the device name, `data.cmd` is the action, and `data.cmd_id` is the command ID, for easier logging and validation.

**Your MCU → AiPi-PalChatV3.** The MCU returns the execution result.

```text
mcp-responsive {"role":"MCU","msgType":"status","data":"true"}
```

| Response | Board action |
|---|---|
| `data` is `true` | Plays a confirmation prompt |
| `data` is `false` | Plays a failure prompt |
| No response within 5 seconds | Treated as a timeout; plays a failure prompt |

## 6. Software and provisioning

![Network provisioning flow](docs/provisioning-flow.webp)

## 7. Repository layout

```text
AiPi-PalChatV3/
├─ Ai-Thinker-WiFi-BaiduRTC/          firmware submodule
├─ Ai-Thinker-PalChatV3-AIoT-Board/   extension board submodule
├─ docs/                              images used by the READMEs
├─ ProPrj_AiPi-PalChatV3 — 离在线语音控制开发板_2026-12-22.epro2
│                                     EasyEDA Pro project file
├─ .gitmodules
├─ LICENSE
├─ README.md                          English
└─ README.zh.md                       Chinese
```

The firmware and extension-board directories are git submodules pinned to commits in their upstream repositories.

## 8. Open source

| Resource | Location |
|---|---|
| Firmware source (submodule `Ai-Thinker-WiFi-BaiduRTC/`) | [Ai-Thinker-AIoT / Ai-Thinker-WiFi-BaiduRTC](https://github.com/Ai-Thinker-AIoT/Ai-Thinker-WiFi-BaiduRTC) |
| Extension board source (submodule `Ai-Thinker-PalChatV3-AIoT-Board/`) | [Ai-Thinker-AIoT / Ai-Thinker-PalChatV3-AIoT-Board](https://github.com/Ai-Thinker-AIoT/Ai-Thinker-PalChatV3-AIoT-Board) |
| emMCP library | [Ai-Thinker-AIoT / emMCP](https://docs.ai-thinker.com/uart_mcp/emMCP.html) |
| EasyEDA Pro project | [ProPrj_AiPi-PalChatV3 — 离在线语音控制开发板_2026-12-22.epro2](<./ProPrj_AiPi-PalChatV3 — 离在线语音控制开发板_2026-12-22.epro2>) |

**Submodule usage.** Clone the repository together with its submodules:

```bash
git clone --recursive https://github.com/Ai-Thinker-AiPi/AiPi-PalChatV3.git
```

For an existing clone, run the following from the repository root:

```bash
git submodule update --init --recursive
```

**Windows long paths.** The firmware submodule contains long paths. If `git clone` fails with `Filename too long`, run `git config --global core.longpaths true` first.

## 9. License

Released under the [MIT License](LICENSE).
