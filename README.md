<div style="margin:0 0 40px 0">
<div style="display:flex;align-items:center;gap:12px;margin:0 0 18px 0"><span style="display:inline-block;padding:4px 10px;border-radius:5px;background:#14181F;color:#E3C27A;font-size:12px;font-weight:700;letter-spacing:1.5px;font-family:ui-monospace,monospace">CH.01</span><h2 id="1-项目简介" style="margin:0;padding:0;border:none;color:#14181F;font-size:26px;line-height:1.3;font-weight:800">项目简介</h2></div>
<p style="margin:0 0 24px 0;color:#485160;font-size:15px;line-height:1.8">AiPi-PalChatV3 是一块智能 AI 离在线语音控制开发板，主控、语音芯片、音频、云平台与电源集成在同一块板卡上，打通离线唤醒、百度RTC云平台云端对话与设备控制三条链路。</p>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:20px;margin:0 0 26px 0">
<div style="border-top:3px solid #8A5608;padding-top:12px"><div style="color:#14181F;font-size:16px;font-weight:700;margin:0 0 6px 0">离线可用</div><div style="color:#485160;font-size:14px;line-height:1.75">41 条本地词条，命中即进入控制，不依赖网络。</div></div>
<div style="border-top:3px solid #1748A6;padding-top:12px"><div style="color:#14181F;font-size:16px;font-weight:700;margin:0 0 6px 0">联网对话</div><div style="color:#485160;font-size:14px;line-height:1.75">整句交给云端理解，可带参数调节、可查询状态。</div></div>
<div style="border-top:3px solid #14181F;padding-top:12px"><div style="color:#14181F;font-size:16px;font-weight:700;margin:0 0 6px 0">二次开发</div><div style="color:#485160;font-size:14px;line-height:1.75">主控为 <code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">Ai-M64P-32S</code>，常用 IO 已引出，可直接开发。</div></div>
</div>
<img src="https://image.lceda.cn/oshwhub/pullImage/1c741f90aed64647b9b5f5eaec014709.png" alt="图 1 词表构成" style="width:100%;display:block;box-sizing:border-box;border:1px solid #E3E6EB;border-radius:8px;margin:0 0 10px 0" />
<p style="margin:0 0 26px 0;text-align:center;color:#485160;font-size:13px;line-height:1.7">图 1　离线词表构成：41 条识别词拆为唤醒词、配网词与 39 条控制词，控制词覆盖 12 类设备</p>
</div>
<div style="margin:0 0 40px 0">
<div style="display:flex;align-items:center;gap:12px;margin:0 0 18px 0"><span style="display:inline-block;padding:4px 10px;border-radius:5px;background:#14181F;color:#E3C27A;font-size:12px;font-weight:700;letter-spacing:1.5px;font-family:ui-monospace,monospace">CH.02</span><h2 id="2-硬件概览" style="margin:0;padding:0;border:none;color:#14181F;font-size:26px;line-height:1.3;font-weight:800">硬件概览</h2></div>
<img src="https://image.lceda.cn/oshwhub/pullImage/30cee0c22a5a4725b7b111845e0fb061.png" alt="图 2 尺寸标注图" style="width:100%;display:block;box-sizing:border-box;border:1px solid #E3E6EB;border-radius:8px;margin:0 0 10px 0" />
<p style="margin:0 0 26px 0;text-align:center;color:#485160;font-size:13px;line-height:1.7">图 2　AiPi-PalChatV3 尺寸标注图</p>
<div style="overflow-x:auto;margin:0 0 10px 0">
<div style="display:grid;grid-template-columns:150px 1fr;gap:0;background:#FFFFFF;border:1px solid #E3E6EB;border-radius:8px;overflow:hidden;min-width:520px">
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">项目</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;box-sizing:border-box">内容</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">核心</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box"><code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">Ai-M64P-32S</code>，Wi-Fi 6 / BLE 5.3</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">语音</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box"><code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">VB7014</code> 语音芯片</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">音频</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box"><code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">NS4150C</code> 功放、3.5mm 音频座、扬声器/麦克风接线座</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">电源</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">Type-C 供电、锂电池供电、<code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">TP5400</code> 充电管理、<code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">TPS2116</code> 电源切换</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-right:1px solid #E3E6EB;box-sizing:border-box">交互与扩展</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;box-sizing:border-box">BOOT/RST 按键、电源开关、电源与充电指示灯、2×4 调试座、40P 扩展排针、功能拓展 Type-C、IPEX 天线座</div>
</div></div>
<h3 style="margin:26px 0 12px 0;padding:0;color:#14181F;font-size:18px;line-height:1.4;font-weight:700">主控模组：Ai-M64P-32S</h3>
<p style="margin:0 0 18px 0;color:#485160;font-size:15px;line-height:1.8">板上的主控是安信可最新推出的 Ai-M64 系列模组 Ai-M64P-32S，搭载 <code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">BL616CL</code> 芯片，离线词条动作响应、联网对话与外设控制都跑在这颗主控上。</p>
<div style="overflow-x:auto;margin:0 0 10px 0">
<div style="display:grid;grid-template-columns:130px 1fr;gap:0;background:#FFFFFF;border:1px solid #E3E6EB;border-radius:8px;overflow:hidden;min-width:460px">
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">项目</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;box-sizing:border-box">参数</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">芯片</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box"><code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">BL616CL</code></div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">无线</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">Wi-Fi 802.11 b/g/n/ax（Wi-Fi 6）+ BLE 5.3</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">CPU</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">32 位 RISC-V，320MHz，带 FPU / DSP</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">Flash</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">4 MB</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">PSRAM</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">4 MB</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">SRAM</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">388KB</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">封装</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">SMD-40，25.5 × 18 × 3.1 mm</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">接口</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">GPIO / UART / I2C / SPI / PWM / ADC / I2S / USB2.0</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-right:1px solid #E3E6EB;box-sizing:border-box">低功耗</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;box-sizing:border-box">DTIM10 待机 90μA</div>
</div></div>
<p style="margin:8px 0 24px 0;color:#485160;font-size:13px;line-height:1.7;font-family:ui-monospace,monospace">完整参数见 <a href="https://docs.ai-thinker.com/ai_m64/" target="_blank" rel="noopener" style="color:#1748A6;font-weight:700">安信可文档中心 · Ai-M64 系列模组专题</a>；封装尺寸以规格书为准。</p>
<img src="https://image.lceda.cn/oshwhub/pullImage/850125f8b4c84f8f88b96cb0eecb9fbe.png" alt="图 3 资源标注图" style="width:100%;display:block;box-sizing:border-box;border:1px solid #E3E6EB;border-radius:8px;margin:0 0 10px 0" />
<p style="margin:0 0 26px 0;text-align:center;color:#485160;font-size:13px;line-height:1.7">图 3　AiPi-PalChatV3-资源标注图</p>
</div>
<div style="margin:0 0 40px 0">
<div style="display:flex;align-items:center;gap:12px;margin:0 0 18px 0"><span style="display:inline-block;padding:4px 10px;border-radius:5px;background:#14181F;color:#E3C27A;font-size:12px;font-weight:700;letter-spacing:1.5px;font-family:ui-monospace,monospace">CH.03</span><h2 id="3-硬件资源" style="margin:0;padding:0;border:none;color:#14181F;font-size:26px;line-height:1.3;font-weight:800">硬件资源</h2></div>
<div style="overflow-x:auto;margin:0 0 10px 0">
<div style="display:grid;grid-template-columns:170px 1fr 1fr;gap:0;background:#FFFFFF;border:1px solid #E3E6EB;border-radius:8px;overflow:hidden;min-width:640px">
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">资源 / 接口</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">能接什么</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;box-sizing:border-box">对应场景</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">40P 扩展排针</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">常用 IO（GPIO / I2C / SPI / UART / PWM / ADC）</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">继电器、传感器、屏幕、电机</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">Type-C 供电口</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">供电</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">烧录、调试</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">功能拓展 Type-C</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">USB 主机</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">外接 USB 设备</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">3.5mm 音频座</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">耳机或外接音箱</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">听音、音频调试</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">扬声器/麦克风接线座</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">扬声器、麦克风</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">对话、播报</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">锂电池供电</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">外接锂电池</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">移动便携场景</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-right:1px solid #E3E6EB;box-sizing:border-box">2×4 调试座</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-right:1px solid #E3E6EB;box-sizing:border-box">串口 / 烧录 / 调试</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;box-sizing:border-box">二次开发、日志</div>
</div></div>
<img src="https://image.lceda.cn/oshwhub/pullImage/ef5152a25f9c47d5b495baf42d40396d.png" alt="图 4 40P 引脚图" style="width:100%;display:block;box-sizing:border-box;border:1px solid #E3E6EB;border-radius:8px;margin:0 0 10px 0" />
<p style="margin:0 0 26px 0;text-align:center;color:#485160;font-size:13px;line-height:1.7">图 4　40P 扩展排针引脚图</p>
</div>
<div style="margin:0 0 40px 0">
<div style="display:flex;align-items:center;gap:12px;margin:0 0 18px 0"><span style="display:inline-block;padding:4px 10px;border-radius:5px;background:#14181F;color:#E3C27A;font-size:12px;font-weight:700;letter-spacing:1.5px;font-family:ui-monospace,monospace">CH.04</span><h2 id="4-应用场景示例" style="margin:0;padding:0;border:none;color:#14181F;font-size:26px;line-height:1.3;font-weight:800">应用场景示例</h2></div>
<div style="overflow-x:auto;margin:0 0 10px 0">
<div style="display:grid;grid-template-columns:110px 1fr 1fr;gap:0;background:#FFFFFF;border:1px solid #E3E6EB;border-radius:8px;overflow:hidden;min-width:620px">
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">设备</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">离线 · 本地词条</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;box-sizing:border-box">联网 · 云端理解</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">灯</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box"><code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">打开灯光</code> / <code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">关闭灯光</code></div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">把灯打开 / 关掉灯光</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">空调</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box"><code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">打开空调</code> / <code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">关闭空调</code> / <code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">制冷模式</code> / <code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">制热模式</code></div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">帮我把空调打开/空调关闭</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">窗帘</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box"><code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">打开窗帘</code> / <code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">关闭窗帘</code></div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">把窗帘打开 / 窗帘关闭</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-right:1px solid #E3E6EB;box-sizing:border-box">插座</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-right:1px solid #E3E6EB;box-sizing:border-box"><code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">打开插座</code></div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;box-sizing:border-box">把插座关掉</div>
</div></div>
<h3 style="margin:26px 0 12px 0;padding:0;color:#14181F;font-size:18px;line-height:1.4;font-weight:700">联网多出来可控项</h3>
<div style="overflow-x:auto;margin:0 0 10px 0">
<div style="display:grid;grid-template-columns:130px 1fr 1fr;gap:0;background:#FFFFFF;border:1px solid #E3E6EB;border-radius:8px;overflow:hidden;min-width:620px">
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">能力</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">怎么说</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;box-sizing:border-box">范围</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">带参数调节</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">把空调调到 26 度</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">空调 16–30 度、音量 0–100、风扇 1–5 档</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">查询状态</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">灯是不是开着、空调现在多少度</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">设备当前状态</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-right:1px solid #E3E6EB;box-sizing:border-box">自然表述</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-right:1px solid #E3E6EB;box-sizing:border-box">置于桌面，可连续追问、闲聊</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;box-sizing:border-box">天气、故事、音乐</div>
</div></div>
<img src="https://image.lceda.cn/oshwhub/pullImage/d2648108f83b4afd9c37c768d9e847fc.png" alt="图 5 系统框图" style="width:100%;display:block;box-sizing:border-box;border:1px solid #E3E6EB;border-radius:8px;margin:0 0 10px 0" />
<p style="margin:0 0 26px 0;text-align:center;color:#485160;font-size:13px;line-height:1.7">图 5　离在线语音控制链路示意图</p>
</div>
<div style="margin:0 0 40px 0">
<div style="display:flex;align-items:center;gap:12px;margin:0 0 18px 0"><span style="display:inline-block;padding:4px 10px;border-radius:5px;background:#14181F;color:#E3C27A;font-size:12px;font-weight:700;letter-spacing:1.5px;font-family:ui-monospace,monospace">CH.05</span><h2 id="5-二次开发与外设接入" style="margin:0;padding:0;border:none;color:#14181F;font-size:26px;line-height:1.3;font-weight:800">二次开发与外设接入</h2></div>
<p style="margin:0 0 18px 0;color:#485160;font-size:15px;line-height:1.8">板上的主控 <code style="background:#F6F8FA;color:#14181F;padding:2px 6px;border-radius:4px;font-size:13px;font-family:ui-monospace,monospace">Ai-M64P-32S</code> 已把常用 IO 引出到 40P 扩展排针，继电器、传感器、电机、屏幕可以直接接在主控引脚上，由板子自己完成听懂与驱动，控制逻辑写在主控固件里。</p>
<div style="display:flex;gap:14px;align-items:baseline;padding:12px 16px;border-left:3px solid #1748A6;background:#F6F8FA;margin:0 0 10px 0"><span style="color:#14181F;font-size:14px;font-weight:700;white-space:nowrap">主控直驱</span><span style="color:#485160;font-size:14px;line-height:1.75">省掉一颗 MCU 的成本与资源占用；链路短，命中词条或意图后立即执行，控制逻辑与语音跑在同一颗主控上。</span></div>
<p style="margin:0 0 14px 0;color:#485160;font-size:15px;line-height:1.8">如果你的项目里已经有成熟的 MCU 控制方案时，也可不必改动原有控制逻辑。板子把识别到的意图转化成控制指令经串口下发过去，由你的 MCU 驱动外设并回传状态，语音侧不需要重新调试。</p>
<div style="display:flex;gap:14px;align-items:baseline;padding:12px 16px;border-left:3px solid #E3E6EB;background:#F6F8FA;margin:0 0 24px 0"><span style="color:#14181F;font-size:14px;font-weight:700;white-space:nowrap">接入你的 MCU</span><span style="color:#485160;font-size:14px;line-height:1.75">原有控制逻辑不用重写，语音侧不用重新调试，已有方案平滑升级。</span></div>
<h3 style="margin:26px 0 12px 0;padding:0;color:#14181F;font-size:18px;line-height:1.4;font-weight:700">接入你的 MCU：emMCP</h3>
<img src="https://image.lceda.cn/oshwhub/pullImage/2c00e479275746ef9fec7deb541e7828.png" alt="图 6 emMCP 原理简图" style="width:100%;display:block;box-sizing:border-box;border:1px solid #E3E6EB;border-radius:8px;margin:0 0 10px 0" />
<p style="margin:0 0 26px 0;text-align:center;color:#485160;font-size:13px;line-height:1.7">图 6　emMCP原理简图</p>
<p style="margin:0 0 10px 0;color:#485160;font-size:15px;line-height:1.8">AiPi-PalChatV3→ 你的 MCU，意图识别完成后串口下发控制指令</p>
<div style="background:#F6F8FA;border:1px solid #E3E6EB;border-radius:8px;padding:16px 18px;margin:0 0 18px 0;font-family:ui-monospace,monospace;font-size:13px;line-height:1.9;color:#14181F;overflow-x:auto">
<span style="color:#8A5608">{</span><br />
<span style="color:#14181F">  "role": "AI board",</span><br />
<span style="color:#14181F">  "msgType": "mcp_set",</span><br />
<span style="color:#14181F">  "tools": "air_conditioner",</span><br />
<span style="color:#14181F">  "data": { "cmd": "temp_up", "cmd_id": 6 }</span><br />
<span style="color:#8A5608">}</span><br />
</div>
<p style="margin:8px 0 20px 0;color:#485160;font-size:13px;line-height:1.7;font-family:ui-monospace,monospace">其中tools 为设备名，data.cmd 为动作，data.cmd_id 为命令编号，便于日志与校验。</p>
<p style="margin:0 0 10px 0;color:#485160;font-size:15px;line-height:1.8">你的 MCU →AiPi-PalChatV3，回传执行结果</p>
<div style="background:#F6F8FA;border:1px solid #E3E6EB;border-radius:8px;padding:16px 18px;margin:0 0 18px 0;font-family:ui-monospace,monospace;font-size:13px;line-height:1.9;color:#14181F;overflow-x:auto">
<span>mcp-responsive {"role":"MCU","msgType":"status","data":"true"}</span><br />
</div>
<div style="overflow-x:auto;margin:0 0 10px 0">
<div style="display:grid;grid-template-columns:150px 1fr;gap:0;background:#FFFFFF;border:1px solid #E3E6EB;border-radius:8px;overflow:hidden;min-width:460px">
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">应答情况</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;box-sizing:border-box">板子动作</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">data 为 true</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">播报确认</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">data 为 false</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box">播报失败提示</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-right:1px solid #E3E6EB;box-sizing:border-box">5 秒内无应答</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;box-sizing:border-box">按超时处理，播报失败提示</div>
</div></div>
</div>
<div style="margin:0 0 40px 0">
<div style="display:flex;align-items:center;gap:12px;margin:0 0 18px 0"><span style="display:inline-block;padding:4px 10px;border-radius:5px;background:#14181F;color:#E3C27A;font-size:12px;font-weight:700;letter-spacing:1.5px;font-family:ui-monospace,monospace">CH.06</span><h2 id="6-软件与配网" style="margin:0;padding:0;border:none;color:#14181F;font-size:26px;line-height:1.3;font-weight:800">软件与配网</h2></div>
<img src="https://image.lceda.cn/oshwhub/pullImage/766eed445eff4854b4479fa949d43b1a.png" alt="图 7 配网流程" style="width:100%;display:block;box-sizing:border-box;border:1px solid #E3E6EB;border-radius:8px;margin:0 0 10px 0" />
<p style="margin:0 0 26px 0;text-align:center;color:#485160;font-size:13px;line-height:1.7">图 7　配网过程示意图</p>
</div>
<div style="margin:0 0 40px 0">
<div style="display:flex;align-items:center;gap:12px;margin:0 0 18px 0"><span style="display:inline-block;padding:4px 10px;border-radius:5px;background:#14181F;color:#E3C27A;font-size:12px;font-weight:700;letter-spacing:1.5px;font-family:ui-monospace,monospace">CH.07</span><h2 id="7-开源资料" style="margin:0;padding:0;border:none;color:#14181F;font-size:26px;line-height:1.3;font-weight:800">开源资料</h2></div>
<div style="overflow-x:auto;margin:0 0 10px 0">
<div style="display:grid;grid-template-columns:130px 1fr;gap:0;background:#FFFFFF;border:1px solid #E3E6EB;border-radius:8px;overflow:hidden;min-width:460px">
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">项目</div>
<div style="background:#14181F;color:#FFFFFF;padding:10px 14px;font-size:13px;font-weight:700;letter-spacing:0.5px;border-bottom:1px solid #E3E6EB;box-sizing:border-box">内容</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-bottom:1px solid #E3E6EB;border-right:1px solid #E3E6EB;box-sizing:border-box">固件仓库</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;border-bottom:1px solid #E3E6EB;box-sizing:border-box"><a href="https://github.com/Ai-Thinker-AIoT/Ai-Thinker-WiFi-BaiduRTC" target="_blank" rel="noopener" style="color:#1748A6;font-weight:700">Ai-Thinker-AIoT / Ai-Thinker-WiFi-BaiduRTC ↗</a></div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#14181F;font-weight:700;border-right:1px solid #E3E6EB;box-sizing:border-box">emMCP 库</div>
<div style="background:#FFFFFF;padding:11px 14px;font-size:14px;line-height:1.7;color:#485160;font-weight:400;box-sizing:border-box"><a href="https://docs.ai-thinker.com/uart_mcp/emMCP.html" target="_blank" rel="noopener" style="color:#1748A6;font-weight:700">Ai-Thinker-AIoT / emMCP ↗</a></div>
</div></div>
<div style="background:#F6F8FA;border:1px solid #E3E6EB;border-radius:8px;padding:16px 18px;margin:0 0 18px 0;font-family:ui-monospace,monospace;font-size:13px;line-height:1.9;color:#14181F;overflow-x:auto">
<span style="color:#8A5608">$</span><br />
<span style="color:#14181F">git clone https://github.com/Ai-Thinker-AIoT/Ai-Thinker-WiFi-BaiduRTC.git</span><br />
</div>
</div>

---

## 源码

本仓库以子模块形式收录以下两份源码：

| 子模块目录 | 内容 | 上游仓库 |
| --- | --- | --- |
| `Ai-Thinker-WiFi-BaiduRTC` | 主控固件源码 | [Ai-Thinker-AIoT/Ai-Thinker-WiFi-BaiduRTC](https://github.com/Ai-Thinker-AIoT/Ai-Thinker-WiFi-BaiduRTC) |
| `Ai-Thinker-PalChatV3-AIoT-Board` | 扩展板源码 | [Ai-Thinker-AIoT/Ai-Thinker-PalChatV3-AIoT-Board](https://github.com/Ai-Thinker-AIoT/Ai-Thinker-PalChatV3-AIoT-Board) |

克隆本仓库时一并拉取子模块：

```sh
git clone --recursive https://github.com/Ai-Thinker-AiPi/AiPi-PalChatV3.git
```

已经克隆过本仓库时，在仓库根目录执行：

```sh
git submodule update --init --recursive
```

> **Windows 用户提示**：固件子模块包含较长路径，如果 `git clone` 时遇到 `Filename too long`，请先执行 `git config --global core.longpaths true`。
