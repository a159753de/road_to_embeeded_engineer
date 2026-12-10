# 硬體紀錄：接線、腳位、量測

## 板子清單

| 板子 | 規格 | 備註 |
| --- | --- | --- |
| ESP32-S3-DevKitC-1 | N8R8：8MB flash + 8MB Octal PSRAM，silicon v0.2 | ESP-IDF v6.1 |
| Orange Pi RV2 | SpacemiT K1（RISC-V） | 第 11 週起使用 |

## ESP32-S3-DevKitC-1

### USB 孔

| 板上標示 | 接到 | 用途 | Windows 埠號 |
| --- | --- | --- | --- |
| **UART** | USB-UART 橋接晶片 → UART0（GPIO43 TX / GPIO44 RX） | 燒錄、`idf.py monitor` | COM4 |
| **USB** | 原生 USB（GPIO19/20），USB-Serial-JTAG | OpenOCD + GDB | — |

### 已使用的腳位

| GPIO | 用途 | 週次 | 備註 |
| --- | --- | --- | --- |
| 43 | UART0 TX → 邏輯分析儀 CH0 | W01 | |
| 44 | UART0 RX | W01 | |

> Octal PSRAM 會占用 GPIO33–37，不能當一般 GPIO 用。

## 量測紀錄

| 日期 | 項目 | 儀器 | 讀值 | 備註 |
| --- | --- | --- | --- | --- |
| | 3V3 腳 對 GND | 三用電錶 | `____ V` | W01 第 6 題 |
| | UART 115200 bit 寬度 | 邏輯分析儀 | `____ µs`（理論 8.68 µs） | W01 |
