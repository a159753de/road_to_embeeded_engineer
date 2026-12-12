# 嵌入式工程師 26 週學習 Roadmap

> 從 ESP32-S3 暫存器到 RISC-V Linux kernel driver：26 週、每週 15–20 小時，從 MCU 一路做到「感測器 → kernel driver → 使用者空間程式 → MQTT 上雲」的完整產品原型。

**期間**：2026-12-14（週一）～ 2027-06-13
**背景**：資工碩二，目標職缺為韌體、BSP、嵌入式 Linux／IoT 工程師
**完整週計畫**：[26 週學習計畫文件](https://claude.ai/artifact/Fnjjd66aC3AVmXcp3sWSPa)（本 README 是它的精簡版，細節以文件為準）

---

## 最終目標

26 週後能獨立完成下面這條資料路徑，並且在面試中講清楚每一層：

```
BME280 ──I2C──▶ 自寫 IIO kernel driver ──▶ C daemon ──MQTT──▶ Mosquitto broker（RV2 上）
                     (Orange Pi RV2, Buildroot)                        ▲
                                                                       │ MQTT
                                              ESP32-S3 節點（FreeRTOS + OTA）
```

三個作品集專案：

| 專案                        | 週次       | 內容                                                     | 板子                     |
| --------------------------- | ---------- | -------------------------------------------------------- | ------------------------ |
| **A 微型終端顯示器**        | 第 5 週    | UART ISR → Ring Buffer → 8×8 字型 → 手刻 I2C 寫 OLED     | ESP32-S3                 |
| **B 安全 OTA + 指令解析器** | 第 9–10 週 | 雙分區 OTA、SHA-256 驗證、防變磚回滾、MQTT/UART 指令解析 | ESP32-S3                 |
| **C IoT 閘道器**            | 第 21 週   | RV2 跑自寫 BME280 driver + Mosquitto，ESP32 節點也接進來 | Orange Pi RV2 + ESP32-S3 |

---

## 四個階段

| 階段             | 週次  | 日期                     | 板子          | 階段產出                                                      |
| ---------------- | ----- | ------------------------ | ------------- | ------------------------------------------------------------- |
| 一、MCU 基本功   | 1–6   | 2026-12-14 ～ 2027-01-24 | ESP32-S3      | 暫存器級 GPIO/UART/I2C/SPI 驅動、專案 A                       |
| 二、RTOS 與 IoT  | 7–10  | 2027-01-25 ～ 2027-02-21 | ESP32-S3      | FreeRTOS 多任務、MQTT 上雲、專案 B                            |
| 三、嵌入式 Linux | 11–22 | 2027-02-22 ～ 2027-05-16 | Orange Pi RV2 | Buildroot 映像、Device Tree、I2C 感測器 kernel driver、專案 C |
| 四、作品集與面試 | 23–26 | 2027-05-17 ～ 2027-06-13 | —             | 作品集、技術文章、面試準備                                    |

---

## 週次總表與進度

每週日寫完週記後勾選。連續兩週沒勾到就重排後面時程，優先保住第 11–21 週的 Linux 任務。

### 階段一：MCU 基本功（ESP32-S3）

- [V] [第 1 週](week01/)（12/14–12/20）環境、USB-JTAG + GDB、邏輯分析儀、基礎電子
- [ ] [第 2 週](week02/)（12/21–12/27）純暫存器 GPIO（不呼叫 `gpio_*` API，自寫 `reg_gpio.h`）
- [ ] 第 3 週（12/28–01/03）UART 暫存器驅動 + RX 中斷 + Ring Buffer
- [ ] 第 4 週（01/04–01/10）GPIO 手刻 I2C（bit-banging），讀 BME280 chip ID、驅動 SSD1306
- [ ] 第 5 週（01/11–01/17）**專案 A** 微型終端顯示器
- [ ] 第 6 週（01/18–01/24）SPI + DMA、Timer、PWM、ADC、低功耗

### 階段二：RTOS 與 IoT（ESP32-S3）

- [ ] 第 7 週（01/25–01/31）FreeRTOS 多任務與同步（Queue、Mutex、Event Group）
- [ ] 第 8 週（02/01–02/07）Wi-Fi + MQTT 上雲、斷線重連
- [ ] 第 9 週（02/08–02/14）**專案 B（上）** 雙分區 OTA；RV2 燒官方映像確認可開機
- [ ] 第 10 週（02/15–02/21）**專案 B（下）** 回滾 + 指令解析器

### 階段三：嵌入式 Linux（Orange Pi RV2，SpacemiT K1 RISC-V）

- [ ] 第 11 週（02/22–02/28）RISC-V 開機流程（OpenSBI → U-Boot → kernel）＋ OSC 2026 Lab 0–1
- [ ] 第 12 週（03/01–03/07）Buildroot BSP（SpacemiT Bianbu Linux SDK）
- [ ] 第 13 週（03/08–03/14）Kernel module 入門
- [ ] 第 14 週（03/15–03/21）字元設備驅動
- [ ] 第 15 週（03/22–03/28）Kernel 並行與阻塞（mutex、spinlock、wait queue、poll、ftrace）
- [ ] 第 16 週（03/29–04/04）Device Tree 與 platform driver
- [ ] 第 17 週（04/05–04/11）BME280 I2C driver（上）：probe、regmap
- [ ] 第 18 週（04/12–04/18）BME280 IIO driver（下）：補償公式、sysfs 輸出
- [ ] 第 19 週（04/19–04/25）Kernel 除錯與主線 kernel 對照
- [ ] 第 20 週（04/26–05/02）使用者空間 MQTT daemon
- [ ] 第 21 週（05/03–05/09）**專案 C** IoT 閘道器
- [ ] 第 22 週（05/10–05/16）緩衝與收尾

### 階段四：作品集與面試

- [ ] 第 23 週（05/17–05/23）作品集與 2 篇技術文章
- [ ] 第 24 週（05/24–05/30）C 與硬體基礎複習（50 題題庫）
- [ ] 第 25 週（05/31–06/06）作業系統與 Linux 複習、模擬面試
- [ ] 第 26 週（06/07–06/13）履歷定稿與投遞

---

## 硬體

| 品項            | 規格                                              | 何時需要   | 狀態    |
| --------------- | ------------------------------------------------- | ---------- | ------- |
| ESP32-S3 開發板 | DevKitC-1 N8R8 / N16R8，兩個 USB 孔               | 第 1 週    | ✅ 已有 |
| Orange Pi RV2   | Ky X1（SpacemiT K1，8 核 RISC-V），32 GB+ microSD | 第 9 週    | ✅ 已有 |
| 邏輯分析儀      | 24 MHz 8 通道（fx2lafw 相容）                     | 第 1 週    | ⬜      |
| SSD1306 OLED    | 0.96 吋 128×64，I2C                               | 第 1 週    | ⬜      |
| BME280 模組     | 注意不要買到 BMP280                               | 第 1 週    | ⬜      |
| 麵包板與杜邦線  | 830 孔，公公/公母/母母                            | 第 1 週    | ✅      |
| 電子零件包      | 電阻（含 4.7 kΩ）、LED、按鈕、10 kΩ 可變電阻      | 第 1 週    | ✅      |
| 三用電錶        | 一般數位電錶                                      | 第 1 週    | ⬜      |
| ST7789 SPI 螢幕 | 1.3 或 1.54 吋 240×240                            | 第 5 週    | ⬜      |
| USB 轉 TTL      | 3.3 V，CP2102 或 FT232                            | 第 10 週前 | ✅      |
| microSD 讀卡機  | —                                                 | 第 10 週前 | ⬜      |

> 之前的練習用 [Wokwi](https://wokwi.com/) 模擬。從本 repo 開始，所有任務以**實體板子 + 邏輯分析儀量測**為準；零件未到貨時可先用 Wokwi 寫邏輯，但完成標準裡的波形與量測必須補實機版本。
>
> ⚠️ ESP32-S3 與 RV2 都是 **3.3 V 邏輯**，絕不接 5 V 訊號到 GPIO。

---

## Repo 結構

```
.
├── README.md                 ← 本檔：整體 roadmap 與進度
├── week01/                   ← 每週一個資料夾
│   ├── README.md             ← 當週目標、步驟、完成標準、截圖、心得
│   ├── images/               ← 波形截圖、GDB 截圖、接線照片
│   └── ...                   ← 當週程式碼（ESP-IDF 專案或 kernel module）
├── week02/
├── ...
├── week26/
├── journal/                  ← 週記：2026-W51.md、2026-W52.md ...（第 23 週改寫成文章）
└── docs/
    ├── hardware.md           ← 接線、腳位對照、量測紀錄
    └── references.md         ← 讀過的手冊章節與筆記
```

**規則**

1. 一個任務一個資料夾，每個資料夾都有 README、接線圖、波形截圖。
2. 每個協定都要用邏輯分析儀看過波形，不是「能動就好」。
3. 落後超過一週時，砍掉當週的「延伸」項目，不要砍除錯與驗證。
4. 專案 A、B、C 在第 23 週會拆成獨立 repo 置頂到 GitHub 個人首頁。

**每週 README 統一格式**：目標 → 硬體與接線 → 步驟 → 完成標準（可驗證）→ 截圖與量測 → 遇到的 bug 與除錯過程 → 學到什麼。

---

## 每週固定節奏（約 18 小時）

- **平日每天 2 小時**：讀手冊與文件 40 分鐘，寫程式 80 分鐘
- **週末一天 6–8 小時**：完成當週任務、用邏輯分析儀或 GDB 驗證、寫 README
- **週日 30 分鐘**：寫週記（遇到的 bug、怎麼除錯、學到什麼），勾選上方進度

---

## 主要參考資源

**ESP32-S3 與 MCU**

- [ESP32-S3 技術參考手冊 TRM](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)（[簡中版](https://documentation.espressif.com/esp32-s3_technical_reference_manual_cn.pdf)）
- [ESP-IDF 入門（ESP32-S3）](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/index.html)、[JTAG Debugging](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/jtag-debugging/index.html)
- [Mastering the FreeRTOS Real Time Kernel](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book)
- [NXP UM10204 I2C 規格](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)、[SSD1306 datasheet](https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf)、[BME280](https://www.bosch-sensortec.com/products/environmental-sensors/humidity-sensors-bme280/)
- [PulseView](https://sigrok.org/wiki/PulseView)、[SparkFun 邏輯分析儀教學](https://learn.sparkfun.com/tutorials/using-the-usb-logic-analyzer-with-sigrok-pulseview/all)

**嵌入式 Linux**

- [Orange Pi RV2 官方 wiki](http://www.orangepi.org/orangepiwiki/index.php/Orange_Pi_RV2)、[K1 使用手冊 V6.1](<https://github.com/nycu-caslab/OSC2026/raw/main/references/K1_User_Manual_(V6.1_2025.08.06).pdf>)、[交大 OSC 2026](https://nycu-caslab.github.io/OSC2026/index.html)
- [Milk-V Jupiter Buildroot SDK 指南（SpacemiT K1）](https://milkv.io/docs/jupiter/build-os/buildroot)、[Buildroot 使用手冊](https://buildroot.org/downloads/manual/manual.html)
- [Bootlin Embedded Linux 訓練](https://bootlin.com/training/embedded-linux/)、[Bootlin Kernel 驅動訓練](https://bootlin.com/training/kernel/)
- [Linux kernel 文件](https://docs.kernel.org/)、[LDD3（免費）](https://lwn.net/Kernel/LDD3/)
- [Linux 核心設計（jserv）](https://hackmd.io/@sysprog/linux-kernel-internal)、[你所不知道的 C 語言：指標篇](https://hackmd.io/@sysprog/c-pointer)
- [Interrupt 部落格（Memfault）](https://interrupt.memfault.com/)
