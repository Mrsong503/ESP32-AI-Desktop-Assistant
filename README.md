# 🧠 Eliya's Mind

一个独立运行、具有语音交互能力、可以管理生活和智能家居的**桌面 AI Assistant**。

> 不是一个 ESP32 Demo，而是一个长期维护的产品。

![Eliya's Mind 实物照片](docs/assets/eliyas-mind-hardware.jpg)

*实机照片：ST7789 屏幕显示时间、城市天气与 AHT20 室内温湿度；下方是 ESP32-S3 DevKitC-1 与载板，右侧可见外接继电器端子。*

> 📌 **仓库说明**：本仓库保留 v0.3.0 阶段（2026-09）的代码与记录；项目后续开发已迁移到主仓库
> **[Mrsong503/Eliyas-Mind-ESP32-S3](https://github.com/Mrsong503/Eliyas-Mind-ESP32-S3)**。
> 下文中标注「已完成」的功能以主仓库当前实现为准。

## ✨ 特性

- 🎙️ 语音交互（小智 AI）
- 🗣️ 唤醒词（"你好小智"）+ 连续对话
- 🌡️ AHT20 温湿度传感器（语音查询温度/湿度）
- 📶 MQTT / WebSocket 协议、Wi-Fi 配网与联网
- ⛅ 天气查询 —— **已完成**：Open-Meteo 室外天气（城市、图标、温度、更新时间）
- 📺 屏幕 UI —— **已完成**：ST7789 320×240 横屏「Desk Weather」仪表盘（时钟、日期、天气、室内温湿度、灯带）
- 🔌 自制载板 PCB —— **已完成**：嘉立创 EDA 99×99 mm 打样版（早期 KiCad 草稿归档在主仓库 graduation-final）
- 💡 灯光 MCP 扩展（毕业设计扩展：GPIO18 继电器，已实测）
- 🔄 OTA 无线升级
- 🌐 Web 配置页面
- 🏠 Home Assistant 集成（规划中）
- ✅ Todo 待办（规划中）
- 🎵 音乐播放（规划中）
- 🕹️ 红外控制家电（规划中）

## 📁 工程结构

```
Eliya's Mind/
├── firmware/              # v0.3.0 时期 ESP32 固件（PlatformIO/早期工程）
├── reference/             # 小智 xiaozhi-esp32 官方源码（ESP-IDF 工程）
│   └── xiaozhi-esp32/     # 含 bread-compact-wifi 板级定制 + AHT20 驱动
├── docs/                  # 文档
│   ├── Architecture.md
│   ├── Hardware.md
│   └── PROGRESS.md        # 项目进度记录（历史归档）
└── README.md
```

> 主仓库中的新增目录（如 `main/display/` 自研 UI、`hardware/graduation-extension/` 毕业设计资料）不在本早期快照中。

## 🔧 开发环境

- Windows + VSCode
- ESP32-S3-DevKitC-1（当前配置：16MB Flash / 8MB PSRAM）
- ESP-IDF v5.5.5
- LVGL 9.5 + esp_lvgl_port 2.8（主仓库 UI）

## 🚀 快速开始

### 小智固件（ESP-IDF）

```bash
cd reference/xiaozhi-esp32
python scripts/build.py --board bread-compact-wifi
```

### 主项目（当前开发版本）

见 [Eliyas-Mind-ESP32-S3](https://github.com/Mrsong503/Eliyas-Mind-ESP32-S3) 的 README（`idf.py build` / `idf.py flash monitor`）。

## 📍 当前阶段

- [x] AHT20 温湿度读取
- [x] Audio 模块（I2S 麦克风 INMP441 + 功放 MAX98357A）
- [x] 小智 AI 语音接入（ESP-IDF 固件）
- [x] 唤醒词 + 语音对话
- [x] 语音查询温湿度（AHT20 MCP Tool）
- [x] Wi-Fi 配网与联网
- [x] ST7789 320×240 Desk Weather 屏幕 UI
- [x] Open-Meteo 天气查询
- [x] 自制载板 PCB（嘉立创 EDA 99×99 mm 打样版）
- [x] 灯光/继电器 MCP 工具（毕业设计扩展）
- [ ] 日历/提醒、天气本地缓存、更多 MCP 工具、触摸交互（后续）

## 📜 版本

- v0.1.0 初始化工程与 Audio 模块
- v0.2.0 小智 AI 语音接入（ESP-IDF）
- v0.3.0 AHT20 温湿度语音查询（MCP Tool）
- v0.4+（主仓库）：ST7789 桌面仪表盘 UI、Open-Meteo 天气、Wi-Fi 配网、载板 PCB、灯光 MCP

## 🔌 硬件接线

| 外设 | 接口 | 引脚 |
|------|------|------|
| **AHT20** 温湿度 | I2C | SDA→GPIO8, SCL→GPIO9 |
| **INMP441** 麦克风 | I2S | SCK→GPIO4, WS→GPIO5, SD→GPIO6 |
| **MAX98357A** 功放 | I2S | BCLK→GPIO15, LRC→GPIO16, DIN→GPIO17 |
| **ST7789 TFT LCD**（320×240） | SPI | SCLK→GPIO12, MOSI→GPIO11, CS→GPIO10, DC→GPIO13, RST→GPIO14 |
| **继电器模块** | GPIO | IN→GPIO18（毕业设计扩展） |
| **RGB LED** | 板载 | GPIO48 |
| **BOOT 按钮** | 板载 | GPIO0 |

详见 [docs/Hardware.md](docs/Hardware.md)、[docs/Architecture.md](docs/Architecture.md)。
