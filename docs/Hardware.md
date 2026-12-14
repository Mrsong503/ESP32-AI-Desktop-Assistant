# 🔌 硬件文档

> 本页按主项目当前硬件配置更新；本仓库 `firmware/`、`reference/` 为 v0.3.0 阶段快照。

## 开发板

**ESP32-S3-DevKitC-1**（16MB Flash / 8MB PSRAM）

## 外设接线表

| 外设 | 接口 | 引脚 | 说明 |
|------|------|------|------|
| **AHT20** 温湿度 | I2C | SDA→GPIO8, SCL→GPIO9 | VIN, GND；软件模拟 I²C |
| **INMP441** 麦克风 | I2S | SCK→GPIO4, WS→GPIO5, SD→GPIO6, L/R→GND | VDD 3.3V, GND |
| **MAX98357A** 功放 | I2S | BCLK→GPIO15, LRC→GPIO16, DIN→GPIO17, SD→3.3V | VIN 3.3V, GND, GAIN 悬空 |
| **喇叭** 4Ω 3W | - | 接 MAX98357A 输出 | 型号 3525 |
| **ST7789 TFT LCD**（2.4"，320×240 横屏） | SPI | SCLK→GPIO12, MOSI→GPIO11, CS→GPIO10, DC→GPIO13, RST→GPIO14 | 背光 BLK 接 3.3V，不占 GPIO |
| **继电器模块**（毕业设计扩展） | GPIO | IN→GPIO18 | 含回读校验；外接演示 LED 负载 |
| **RGB LED** | 板载 | GPIO48 | NeoPixel 1 颗 |
| **BOOT 按钮** | 板载 | GPIO0 | 会话 / 按键通话 |

## 后续计划

- 触摸交互与多页显示（当前为单页 Desk Weather 仪表盘）
- 日历 / 提醒展示（当前已完成时钟、日期、天气与室内温湿度）

## GPIO 总览

| GPIO | 功能 |
|------|------|
| 0 | BOOT 按钮 |
| 4 | I2S 麦克风 SCK |
| 5 | I2S 麦克风 WS |
| 6 | I2S 麦克风 SD |
| 8 | I2C SDA（AHT20） |
| 9 | I2C SCL（AHT20） |
| 10 | LCD CS |
| 11 | LCD MOSI（SDA） |
| 12 | LCD SCLK（SCL） |
| 13 | LCD DC |
| 14 | LCD RES（复位） |
| 15 | I2S 功放 BCLK |
| 16 | I2S 功放 LRC |
| 17 | I2S 功放 DIN |
| 18 | 继电器 IN（毕业设计扩展） |
| 48 | RGB LED |

## 注意事项

- MAX98357A 的 `SD`（关断）引脚接 3.3V 使能输出
- INMP441 的 `L/R` 接 GND 表示左声道
- 所有传感器电源统一 3.3V，注意总电流不要超过 LDO 能力
