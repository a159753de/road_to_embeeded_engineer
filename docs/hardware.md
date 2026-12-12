# 硬體紀錄：接線、腳位、量測

## 板子清單

| 板子 | 規格 | 備註 |
| --- | --- | --- |
| ESP32-S3-DevKitC-1 **v1.1** | N8R8：8MB flash + 8MB Octal PSRAM，silicon v0.2 | ESP-IDF v6.1；絲印 `RGB@IO38` |
| Orange Pi RV2 | SpacemiT K1（RISC-V） | 第 11 週起使用 |
| 邏輯分析儀 | 24 MHz 8ch，fx2lafw（Saleae Logic 相容），USB ID `0925:3881` | Zadig 裝 WinUSB；外殼 CH1–CH8 = PulseView D0–D7，CLK 不用 |

## ESP32-S3-DevKitC-1

### USB 孔

| 板上標示 | 接到 | 用途 | Windows 埠號 |
| --- | --- | --- | --- |
| **UART** | USB-UART 橋接晶片 → UART0（GPIO43 TX / GPIO44 RX） | 燒錄、`idf.py monitor` | 未使用 |
| **USB** | 原生 USB（GPIO19/20），USB-Serial-JTAG | 燒錄、monitor、OpenOCD + GDB（一條線全包） | COM4 |

> 目前只接 **USB** 孔：COM4 是 USB-Serial-JTAG 的序列介面（Interface 0/1），JTAG 是 Interface 2（Zadig 換成 WinUSB）。log 同時從 UART0（GPIO43）和 USB-Serial-JTAG 送出（`CONFIG_ESP_CONSOLE_SECONDARY_USB_SERIAL_JTAG=y`），所以邏輯分析儀夾 GPIO43 也抓得到。

### 板上元件

| 元件 | 接到 | 備註 |
| --- | --- | --- |
| RGB LED（WS2812 類可定址 LED） | **GPIO38** | v1.1 版；v1.0 版是 GPIO48。需特定時序協定驅動，不能當一般 LED |
| BOOT 按鍵 | GPIO0 | 開機時按住進燒錄模式 |
| RESET 按鍵 | EN（晶片重置腳） | 重開機 |

### 接線顏色規則

- **黑線 = GND**，訊號線用其他顏色（目前：白線 = 邏輯分析儀 CH1）
- 邏輯分析儀抓 UART0 TX：接板子 J3 排針尾端相鄰的 **TX** 與 **G** 兩腳，線最短

### 已使用的腳位

| GPIO | 用途 | 週次 | 備註 |
| --- | --- | --- | --- |
| 43 | UART0 TX → 邏輯分析儀 CH1（D0） | W01 | |
| 44 | UART0 RX | W01 | |

### 保留腳位（不要拿來接外部元件）

| GPIO | 原因 |
| --- | --- |
| 33–37 | Octal PSRAM 占用 |
| 19、20 | 原生 USB（USB-Serial-JTAG） |
| 43、44 | UART0（燒錄、console） |
| 38 | 板上 RGB LED（v1.1） |
| 0、3、45、46 | strapping pins，開機時的電位會影響開機模式 |

## 量測紀錄

| 日期 | 項目 | 儀器 | 讀值 | 備註 |
| --- | --- | --- | --- | --- |
| | 3V3 腳 對 GND | 三用電錶 | `____ V` | W01 第 6 題 |
| 2026-12-12 | UART 115200 bit 寬度 | 邏輯分析儀（8 MHz） | 8.68 µs（理論 8.68 µs，< 0.01%） | 78.125 µs ÷ 9 bit = 625 個取樣點；先前讀 79 µs 是游標顯示四捨五入到 1 µs |
