# 第 2 週：純暫存器 GPIO（2026-12-21 ～ 2026-12-27）

> 階段一：MCU 基本功 · 板子：ESP32-S3-DevKitC-1（N8R8）· 預計投入約 18 小時

## 本週目標

**不呼叫任何 `gpio_*` API**，只靠 TRM 查到的暫存器位址，用 `volatile uint32_t *` 加位元遮罩控制 GPIO：

1. 從 TRM 的 **IO MUX and GPIO Matrix** 章節找出需要的暫存器、位址與欄位
2. 寫出自己的 `reg_gpio.h`：設定輸出、寫高低電位、設定輸入與內部上拉、讀輸入
3. LED 閃爍 → 按鈕切換 LED（含去彈跳）
4. 用 GDB 的 `x` 指令直接看暫存器內容，證明寫進去的值正確

> 為什麼要繞過 API：第 3 週 UART、第 4 週手刻 I2C、第 14 週後的 kernel driver，本質都是「查手冊 → 找位址 → 讀寫位元」。這週把這個流程在最簡單的週邊上練熟。

---

## 時間分配（建議）

| 日  | 內容                                                       | 時數 |
| --- | ---------------------------------------------------------- | ---- |
| 一  | 讀 TRM：記憶體映射、IO MUX、GPIO Matrix 章節概觀           | 2    |
| 二  | 查出所有暫存器位址與欄位，填完下方暫存器表                 | 2    |
| 三  | 建專案、寫 `reg_gpio.h` 的輸出部分，LED 閃爍               | 2    |
| 四  | 輸入與內部上拉，讀按鈕；GDB 用 `x` 驗證暫存器              | 2    |
| 五  | 按鈕切換 LED、去彈跳                                       | 2    |
| 六  | 整理程式、補 README 暫存器表與截圖、（延伸）邏輯分析儀量測 | 6–8  |
| 日  | 週記 `journal/2026-W52.md`、勾選進度                       | 0.5  |

---

## 硬體與接線

| 需要                         | 狀態 |
| ---------------------------- | ---- |
| ESP32-S3-DevKitC-1           | ✅   |
| LED（一般單色，非 WS2812）   | ⬜   |
| 330 Ω 電阻（220～1 kΩ 皆可） | ✅   |
| 按鈕（tact switch）          | ⬜   |
| 麵包板、杜邦線               | ✅   |

> 板上的 RGB LED（v1.1 版在 GPIO38，絲印 `RGB@IO38`）是 WS2812 類可定址 LED，要用特定時序協定驅動，不能拿來練 GPIO 高低電位，所以要外接一般 LED。

| 元件 | 接法                                      | 說明                                                 |
| ---- | ----------------------------------------- | ---------------------------------------------------- |
| LED  | GPIO4 → 330 Ω → LED 長腳（+），短腳 → GND | 輸出 High 時亮                                       |
| 按鈕 | GPIO5 ↔ 按鈕 ↔ GND                        | 用**內部上拉**：沒按 = 1、按下 = 0（第 1 週第 1 題） |

**避開的腳位**：GPIO33–37（Octal PSRAM）、GPIO19/20（USB-JTAG）、GPIO43/44（UART0）、GPIO38（板上 RGB LED）、GPIO0/3/45/46（strapping pins）。完整清單見 [docs/hardware.md](../docs/hardware.md)。

LED 電阻估算：(3.3 V − LED 順向電壓約 2 V) / 330 Ω ≈ 4 mA，在 GPIO 驅動能力內。

---

## 步驟

### 1. 建立專案

```powershell
. C:\Espressif\tools\Microsoft.v6.1.PowerShell_profile.ps1
idf.py create-project --path week02\reg_gpio reg_gpio
Copy-Item sdkconfig.defaults week02\reg_gpio\   # 帶入 N8R8 設定
cd week02\reg_gpio
idf.py set-target esp32s3
```

用 VS Code 開 `week02\reg_gpio` 資料夾（不是 repo 根目錄，見第 1 週週記）。

### 2. 讀 TRM，填暫存器表

讀 [ESP32-S3 TRM](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)：

- **System and Memory** 章節的週邊位址表 → 找 GPIO 與 IO MUX 的**基底位址**
- **IO MUX and GPIO Matrix** 章節 → 找下表每個暫存器的**偏移量**與**欄位**

要搞懂的觀念：

- **IO MUX** 決定一支腳接到哪個功能（`MCU_SEL` 選 Function 1 = GPIO），也管輸入致能、上下拉、驅動強度
- **GPIO Matrix** 決定訊號怎麼繞到腳位；當一般 GPIO 輸出時，`GPIO_FUNCn_OUT_SEL_CFG_REG` 要設成「由 `GPIO_OUT_REG` 控制」
- **W1TS / W1TC**（Write 1 To Set / Clear）：寫 1 的位元才會變，寫 0 的位元不動。為什麼比「讀 → 改 → 寫」安全？（寫進「學到什麼」）

### 3. 寫 `reg_gpio.h`

建議介面（實作自己寫）：

```c
#define REG32(addr)  (*(volatile uint32_t *)(addr))

void reg_gpio_set_output(uint32_t pin);              // IO MUX 選 GPIO 功能 + 輸出致能
void reg_gpio_set_input_pullup(uint32_t pin);        // 輸入致能 + 內部上拉
void reg_gpio_write(uint32_t pin, uint32_t level);   // 用 W1TS / W1TC
uint32_t reg_gpio_read(uint32_t pin);                // 讀 GPIO_IN_REG
```

先只做 GPIO0–31（GPIO32 以上要用另一組 `*1_REG` 暫存器，選做）。

### 4. LED 閃爍 → 按鈕切換

1. `app_main` 裡 LED 每 500 ms 閃一次（可以用 `vTaskDelay`，它不是 GPIO API）
2. 讀按鈕，按下時 LED 亮、放開時暗
3. 改成「**按一下切換一次**」：要偵測**下降緣**（上次 1、這次 0），並處理**按鈕彈跳**（機械接點在 1–10 ms 內會抖動好幾次）

### 5. 用 GDB 驗證暫存器

延續第 1 週的 OpenOCD + GDB，在 LED 亮的地方下斷點，直接讀記憶體：

```
x/wx 0x________        # GPIO_OUT_REG：對應 bit 應為 1
x/wx 0x________        # GPIO_ENABLE_REG
x/wx 0x________        # GPIO_IN_REG：按住按鈕時 bit5 應為 0
```

也可以在 GDB 用 `set *(uint32_t *)0x________ = ...` 直接寫暫存器讓 LED 亮，不經過程式。

### 6.（延伸）邏輯分析儀量測

邏輯分析儀到貨才做，時間不夠可砍：

- 迴圈裡連續 W1TS / W1TC 翻轉 GPIO4，量最高翻轉頻率；再換成 `gpio_set_level()` 比較差多少
- 抓按鈕按下瞬間的波形，看到實際的彈跳，決定去彈跳時間

---

## 暫存器表（本週主要產出）

| 暫存器                       | 位址         | 用到的欄位 / 位元 | 用途 |
| ---------------------------- | ------------ | ----------------- | ---- |
| `IO_MUX_GPIOn_REG`           | `0x________` |                   |      |
| `GPIO_FUNCn_OUT_SEL_CFG_REG` | `0x________` |                   |      |
| `GPIO_ENABLE_W1TS_REG`       | `0x________` |                   |      |
| `GPIO_ENABLE_W1TC_REG`       | `0x________` |                   |      |
| `GPIO_OUT_W1TS_REG`          | `0x________` |                   |      |
| `GPIO_OUT_W1TC_REG`          | `0x________` |                   |      |
| `GPIO_IN_REG`                | `0x________` |                   |      |

GPIO 基底位址：`0x________`　IO MUX 基底位址：`0x________`（TRM 頁碼：`___`）

---

## 完成標準（全部打勾才算過）

- [ ] 程式裡**沒有任何** `gpio_*` 呼叫，也沒有 include `driver/gpio.h`
- [ ] 按一下按鈕 LED 切換一次，連按 20 次不會誤觸發
- [ ] 上方暫存器表全部填完，每個位址都能在 TRM 找到出處
- [ ] GDB `x` 指令讀到的暫存器值與預期一致（截圖）
- [ ] 週記 `journal/2026-W52.md`

---

## 截圖與量測

| 說明                           | 截圖                                |
| ------------------------------ | ----------------------------------- |
| 接線照片                       | ![wiring](images/wiring.jpg)        |
| GDB `x/wx` 讀暫存器            | ![gdb](images/gdb-register.png)     |
| （延伸）W1TS/W1TC 翻轉頻率波形 | ![toggle](images/toggle-speed.png)  |
| （延伸）按鈕彈跳波形           | ![bounce](images/button-bounce.png) |

---

## 遇到的 bug 與除錯過程

<!-- 現象 → 猜測 → 驗證 → 原因 → 解法 -->

---

## 學到什麼

<!-- 例如：volatile 拿掉會怎樣？W1TS/W1TC 為什麼比讀改寫安全？IO MUX 與 GPIO Matrix 差在哪？ -->

---

## 參考資源

- [ESP32-S3 TRM](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)：IO MUX and GPIO Matrix 章節（[簡中版](https://documentation.espressif.com/esp32-s3_technical_reference_manual_cn.pdf)）
- [ESP-IDF GPIO API](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/gpio.html)（只拿來對照，不呼叫）
- [你所不知道的 C 語言：指標篇（jserv）](https://hackmd.io/@sysprog/c-pointer)
- [ESP32-S3-DevKitC-1 使用者指南](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/index.html)：pin layout
