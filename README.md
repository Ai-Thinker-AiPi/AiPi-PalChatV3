# AiPi-PalChatV3

**Smart AI offline/online voice-control development board**

**English** | [简体中文](README.zh.md)

## Project overview

AiPi-PalChatV3 is a smart AI voice-control development board that works both offline and online. Its main controller, voice chip, audio, cloud platform and power supply are integrated on a single board, bringing together offline wake-up, cloud conversation via Baidu RTC, and device control.

- **Offline ready**: 41 local voice phrases, with a match triggering control immediately without a network connection.
- **Cloud conversation**: Full sentences are understood in the cloud, with support for parameter adjustment and state queries.
- **Developer friendly**: The main controller is an `Ai-M64P-32S`, with commonly used IOs broken out for direct development.

![Figure 1 Vocabulary composition](https://image.lceda.cn/oshwhub/pullImage/1c741f90aed64647b9b5f5eaec014709.png)

*Figure 1　Offline vocabulary composition: the 41 recognition phrases consist of a wake word, a network-provisioning phrase and 39 control commands; the control commands cover 12 device types*

## Hardware overview

![Figure 2 Dimensions](https://image.lceda.cn/oshwhub/pullImage/30cee0c22a5a4725b7b111845e0fb061.png)

*Figure 2　AiPi-PalChatV3 dimensions*

| Item | Details |
| --- | --- |
| Core | `Ai-M64P-32S`, Wi-Fi 6 / BLE 5.3 |
| Voice | `VB7014` voice chip |
| Audio | `NS4150C` power amplifier, 3.5mm audio jack, speaker/microphone connectors |
| Power | Type-C and lithium-battery power, `TP5400` charge management, `TPS2116` power-source selection |
| Interfaces and expansion | BOOT/RST buttons, power switch, power and charging indicator LEDs, 2×4 debug header, 40P expansion header, function-expansion Type-C port, IPEX antenna connector |

### Main controller module: Ai-M64P-32S

The board's main controller is the `Ai-M64P-32S`, a module from Ai-Thinker's latest Ai-M64 series. It is built around the `BL616CL` chip, which handles offline phrase responses, cloud conversation and peripheral control.

| Item | Specification |
| --- | --- |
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

![Figure 3 Resource diagram](https://image.lceda.cn/oshwhub/pullImage/850125f8b4c84f8f88b96cb0eecb9fbe.png)

*Figure 3　AiPi-PalChatV3 resource diagram*

## Hardware resources

| Resource / Interface | What it connects | Typical use |
| --- | --- | --- |
| 40P expansion header | Common IO (GPIO / I2C / SPI / UART / PWM / ADC) | Relays, sensors, displays, motors |
| Type-C power port | Power input | Flashing and debugging |
| Function-expansion Type-C port | USB host | External USB devices |
| 3.5mm audio jack | Headphones or an external speaker | Audio monitoring and debugging |
| Speaker/microphone connector | Speaker and microphone | Conversation and voice playback |
| Lithium-battery power | External lithium battery | Portable applications |
| 2×4 debug header | UART / flashing / debugging | Development and logs |

![Figure 4 40P pinout](https://image.lceda.cn/oshwhub/pullImage/ef5152a25f9c47d5b495baf42d40396d.png)

*Figure 4　40P expansion header pinout*

## Example use cases

| Device | Offline · local phrases | Online · cloud understanding |
| --- | --- | --- |
| Light | `打开灯光` (turn on the light) / `关闭灯光` (turn off the light) | Turn the light on / Switch off the light |
| Air conditioner | `打开空调` (turn on the AC) / `关闭空调` (turn off the AC) / `制冷模式` (cooling mode) / `制热模式` (heating mode) | Turn on the air conditioner for me / Turn it off |
| Curtains | `打开窗帘` (open the curtains) / `关闭窗帘` (close the curtains) | Open the curtains / Close the curtains |
| Socket | `打开插座` (turn on the socket) | Switch off the socket |

### Additional cloud capabilities

| Capability | What you can say | Range |
| --- | --- | --- |
| Parameter adjustment | Set the air conditioner to 26 °C | AC: 16–30 °C; volume: 0–100; fan: levels 1–5 |
| State queries | Is the light on? What temperature is the air conditioner set to? | Current device state |
| Natural conversation | Placed on a desk, it supports follow-up questions and casual chat | Weather, stories, music |

![Figure 5 System diagram](https://image.lceda.cn/oshwhub/pullImage/d2648108f83b4afd9c37c768d9e847fc.png)

*Figure 5　Offline/online voice-control flow*

## Development and peripheral integration

The board's `Ai-M64P-32S` main controller has exposed its commonly used IOs on the 40P expansion header. Relays, sensors, motors and displays can connect directly to the controller pins; the board handles both understanding and driving, and the control logic runs in the main controller firmware.

> **Driven directly by the main controller**: saves the cost and resources of an extra MCU. The signal path is short — once a phrase or intent is recognized, control is executed immediately, and the control logic shares the same main controller as voice processing.

If your project already has a mature MCU control solution, you can keep the existing control logic unchanged. The board converts recognized intents into control commands and sends them over UART; your MCU drives the peripherals and returns their status, with no need to re-debug the voice side.

> **Bring your own MCU**: existing control logic does not need to be rewritten and the voice side does not need to be debugged again — existing solutions upgrade smoothly.

### Connecting your MCU: emMCP

![Figure 6 emMCP principle diagram](https://image.lceda.cn/oshwhub/pullImage/2c00e479275746ef9fec7deb541e7828.png)

*Figure 6　emMCP principle diagram*

**AiPi-PalChatV3 → your MCU**: after intent recognition, control commands are sent over UART.

```json
{
  "role": "AI board",
  "msgType": "mcp_set",
  "tools": "air_conditioner",
  "data": { "cmd": "temp_up", "cmd_id": 6 }
}
```

Here `tools` is the device name, `data.cmd` is the action, and `data.cmd_id` is the command ID, for easier logging and validation.

**Your MCU → AiPi-PalChatV3**: return the execution result.

```text
mcp-responsive {"role":"MCU","msgType":"status","data":"true"}
```

| Response | Board action |
| --- | --- |
| `data` is `true` | Plays a confirmation prompt |
| `data` is `false` | Plays a failure prompt |
| No response within 5 seconds | Treated as a timeout; plays a failure prompt |

## Software and provisioning

![Figure 7 Provisioning process](https://image.lceda.cn/oshwhub/pullImage/766eed445eff4854b4479fa949d43b1a.png)

*Figure 7　Network provisioning flow*

## Open source

| Resource | Location |
| --- | --- |
| Firmware source (submodule `Ai-Thinker-WiFi-BaiduRTC/`) | [Ai-Thinker-AIoT / Ai-Thinker-WiFi-BaiduRTC](https://github.com/Ai-Thinker-AIoT/Ai-Thinker-WiFi-BaiduRTC) |
| Extension board source (submodule `Ai-Thinker-PalChatV3-AIoT-Board/`) | [Ai-Thinker-AIoT / Ai-Thinker-PalChatV3-AIoT-Board](https://github.com/Ai-Thinker-AIoT/Ai-Thinker-PalChatV3-AIoT-Board) |
| emMCP library | [Ai-Thinker-AIoT / emMCP](https://docs.ai-thinker.com/uart_mcp/emMCP.html) |

Clone the repository together with its submodules:

```sh
git clone --recursive https://github.com/Ai-Thinker-AiPi/AiPi-PalChatV3.git
```

If you have already cloned the repository, run the following from its root:

```sh
git submodule update --init --recursive
```

> [!NOTE]
> The firmware submodule contains long paths. On Windows, if `git clone` fails with `Filename too long`, run `git config --global core.longpaths true` first.

## License

Released under the [MIT License](LICENSE).
