# 第 1 週：環境與工具（2026-12-14 ～ 2026-12-20）

> 階段一：MCU 基本功 · 板子：ESP32-S3-DevKitC-1 · 預計投入約 18 小時

## 本週目標

這週不寫功能，只把之後 25 週天天會用的工具練熟：

1. 裝好 ESP-IDF，在實體 ESP32-S3 跑起 `hello_world`
2. 用晶片內建的 **USB-JTAG + OpenOCD + GDB** 下斷點、單步、看變數
3. 用 **邏輯分析儀 + PulseView** 抓下 `hello_world` 的 UART 波形並解碼
4. 補齊基礎電子：上拉電阻、3.3 V 邏輯電位、開汲極（第 4 週手刻 I2C 會用到）
5. 建好這個 repo 與 README 格式

> 之前用 Wokwi 模擬過。這週開始以實體板子為準：Wokwi 模擬不出 JTAG 連線、USB 權限、接地不良、取樣率不足這些真實問題，而它們正是這週要踩過一次的坑。

---

## 時間分配（建議）

| 日  | 內容                                                | 時數 |
| --- | --------------------------------------------------- | ---- |
| 一  | 安裝 ESP-IDF、跑 hello_world                        | 2    |
| 二  | 讀 JTAG Debugging 文件，接通 OpenOCD                | 2    |
| 三  | GDB 斷點、單步、看變數、看暫存器                    | 2    |
| 四  | 讀 SparkFun：Pull-up Resistors、I2C、邏輯分析儀教學 | 2    |
| 五  | 裝 PulseView、確認邏輯分析儀能被辨識                | 2    |
| 六  | 抓 UART 波形、量 bit 寬度、寫 README 與截圖         | 6–8  |
| 日  | 週記 30 分鐘、勾選進度                              | 0.5  |

---

## 硬體與接線

| 需要                                        | 狀態 |
| ------------------------------------------- | ---- |
| ESP32-S3-DevKitC-1                          | ✅   |
| 邏輯分析儀（24 MHz 8ch，fx2lafw 相容）      | ⬜   |
| 杜邦線（公母）                              | ✅   |
| 兩條 USB 傳輸線（要能傳資料，不是只能充電） | ✅   |
| 三用電錶（選用）                            | ⬜   |

DevKitC-1 有兩個 USB 孔：

| 板上標示 | 接到                                                 | 本週用途                      |
| -------- | ---------------------------------------------------- | ----------------------------- |
| **UART** | USB-UART 橋接晶片 → UART0（GPIO43 TX / GPIO44 RX）   | 燒錄、`idf.py monitor` 看 log |
| **USB**  | ESP32-S3 原生 USB（GPIO19/20），內含 USB-Serial-JTAG | OpenOCD + GDB                 |

邏輯分析儀接線（抓 UART0 TX）：

| 邏輯分析儀             | ESP32-S3                            |
| ---------------------- | ----------------------------------- |
| CH1（PulseView 的 D0） | GPIO43（U0TXD）                     |
| GND                    | GND（**一定要共地**，否則波形會亂） |

> 實際腳位以 [DevKitC-1 使用者指南](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/index.html) 的 pin layout 為準，接之前自己對一次。

---

## 步驟

### 1. 安裝 ESP-IDF 並跑 hello_world

照 [ESP-IDF 入門（ESP32-S3，stable）](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/index.html) 安裝（Linux 建議手動安裝或 EIM 安裝器，版本用 stable）。

```bash
. $IDF_PATH/export.sh            # 或依安裝方式啟用環境
cp -r $IDF_PATH/examples/get-started/hello_world ./week01/hello_world
cd week01/hello_world
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor   # 埠名依實際裝置，可能是 /dev/ttyACM0
```

Linux 權限：把自己加進 `dialout`（或 `uucp`）群組，並依文件裝 OpenOCD 的 udev rules，否則下一步會出現 `LIBUSB_ERROR_ACCESS`。

- [V] `idf.py --version` 版本：`___ESP-IDF v6.1____`
- [V] monitor 看到 `Hello world!` 與晶片資訊

### 2. USB-JTAG + OpenOCD + GDB

參考 [ESP-IDF JTAG Debugging](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/jtag-debugging/index.html)。兩條 USB 都接上。

```bash
# 終端機 1：啟動 OpenOCD（ESP32-S3 內建 USB-JTAG）
idf.py openocd
# 或手動：openocd -f board/esp32s3-builtin.cfg

# 終端機 2：啟動 GDB 並連上
idf.py gdb
```

在 GDB 裡練習這些指令：

```gdb
mon reset halt          # 重置並停住
break app_main          # 在 app_main 下斷點
continue
next / step             # 單步（next 不進函式、step 會進）
info locals             # 看區域變數
print chip_info         # 看結構內容
x/8xw 0x60000000        # 直接看記憶體（之後看周邊暫存器會常用）
info registers          # 看 CPU 暫存器
bt                      # backtrace
```

小實驗：在 `hello_world_main.c` 的倒數迴圈裡下斷點，用 `set var i = 1` 改掉倒數變數，看重開機是否提前發生。

> 注意：ESP32-S3 硬體斷點數量有限（每核 2 個），下太多會失敗；預設最佳化是 `-Og`，若變數顯示 `<optimized out>`，到 `idf.py menuconfig` → Compiler options 檢查最佳化等級。

- [V] 成功在 `app_main` 停下並單步
- [V] 用 GDB 改變數，行為跟著改變

### 3. PulseView 抓 UART 波形

> 邏輯分析儀於 2026-12-12 到貨補做（24 MHz 8ch，Saleae Logic 相容，USB ID 0925:3881，Zadig 裝 WinUSB）。設定：8 MHz、20 M samples。

參考 [PulseView](https://sigrok.org/wiki/PulseView) 與 [SparkFun 邏輯分析儀教學](https://learn.sparkfun.com/tutorials/using-the-usb-logic-analyzer-with-sigrok-pulseview/all)。

1. 安裝 PulseView，驅動選 **fx2lafw**，確認能抓到裝置（Linux 一樣要 udev rules）
2. 取樣率設 **≥ 1 MHz**（115200 bps 一個 bit 約 8.68 µs，至少要 8 倍以上取樣）；取樣數設足夠涵蓋一整段輸出
3. 觸發設 D0（外殼標示 CH1）下降緣（UART 閒置為高電位，start bit 會拉低），按 Run 後按板子的 RST 鍵
4. 加 **UART decoder**：RX = D0、baud 115200、8 data bits、no parity、1 stop bit
5. 找到 `Hello world!` 的字元，量一個 bit 的寬度

量測紀錄：

| 項目                     | 理論值  | 量測值                                                  | 誤差       |
| ------------------------ | ------- | ------------------------------------------------------- | ---------- |
| 1 bit 寬度               | 8.68 µs | 8.68 µs（游標夾 start + 8 data = 9 bit，78.125 µs ÷ 9） | < 0.01 %   |
| 1 個字元（10 bits，8N1） | 86.8 µs | \_\_\_\_ µs                                             | \_\_\_\_ % |

延伸（有空再做）：把取樣率故意降到 200 kHz，看 decoder 什麼時候開始解錯，寫下原因。

- [V] PulseView 解碼出 `Hello world!`
- [V] bit 寬度誤差 < 2%

### 4. 基礎電子筆記

讀 [SparkFun Pull-up Resistors](https://learn.sparkfun.com/tutorials/pull-up-resistors/all) 與 [SparkFun I2C](https://learn.sparkfun.com/tutorials/i2c/all)，用自己的話回答（直接寫在下面）：

1. 為什麼 GPIO 輸入腳不能浮接？浮接會發生什麼事？
   > 浮接：腳位或訊號沒有接到明確的電位(如VCC、GND)，導致電位不穩定。
   > 浮接會導致 (1)讀到的值是隨機的 (2)耗電增加，因此要用「上拉/下拉電阻」，讓腳位在沒有驅動時有預設電位。
2. 上拉電阻太大、太小各有什麼問題？I2C 常見為什麼是 4.7 kΩ？
   > 太大：會讓拉升過程變慢(電流小)，在還沒拉升到高電位時就讓 bit 先被讀取，產生干擾。
   > 太小：電流大，讓 Low 拉不下去，可能會被誤判成 High。
   > 經驗法則先用 4.7 kΩ，因為介於上拉電阻的合理範圍區間，可以依照實際狀況再進行調整。
3. 推挽（push-pull）與開汲極（open-drain）輸出差在哪？I2C 為什麼一定要用開汲極？
   > push-pull：可以主動輸出高/低電位，不用上拉電阻。
   > open-drain：只能主動拉低電位，需搭配上拉電阻才能得到高電位。
   > 使用 open-drain 才不會讓設備之間爭搶 bus。
4. 3.3 V 邏輯的 High／Low 門檻大約是多少？為什麼不能把 5 V 訊號直接接到 ESP32-S3 或 RV2 的 GPIO？
   > 一般來說，2 V 以上算 High，0.8 V 以下算 Low。
   > ESP32S3能承受的最大電壓為 3.6 V，5 V 會燒壞腳位；RV2 的 GPIO 同樣不耐 5 V。
5. UART 閒置時是高電位還是低電位？start bit 和 stop bit 分別是什麼電位？
   > 閒置時是高電位。
   > Start bit：低電位。
   > Stop bit：高電位。
6. （選做）用三用電錶量 DevKitC-1 的 3V3 腳與 GND，讀值：`____ V`

### 5. 建立 repo

- [V] 建 GitHub repo，放入根目錄 README.md 與本檔
- [V] 建好 `week01/images/`、`journal/`、`docs/`
- [V] `.gitignore` 排除 `build/`、`sdkconfig.old`、`managed_components/`
- [V] 寫第一篇週記 `journal/2026-W51.md`

---

## 完成標準（全部打勾才算過）

- [V] 實體 ESP32-S3 跑出 `hello_world`
- [V] **GDB 單步截圖**：停在斷點、看得到變數值
- [V] **PulseView 解碼出 hello 的 UART 波形截圖**，附 bit 寬度量測
- [V] 基礎電子筆記 5 題都有答案
- [V] repo 建好並有 README

---

## 截圖與量測

| 說明                            | 截圖                                       |
| ------------------------------- | ------------------------------------------ |
| `idf.py monitor` 輸出           | ![monitor](images/monitor.png)             |
| OpenOCD 連線成功                | ![openocd](images/openocd.png)             |
| GDB 停在斷點、`info locals`     | ![gdb](images/gdb-breakpoint.png)          |
| GDB 修改變數 `i`，倒數跳回 9    | ![setvar](images/gdb-set-var.png)          |
| PulseView UART 解碼（整段）     | ![pulseview](images/pulseview-uart.png)    |
| PulseView 量 1 bit 寬度（放大） | ![bitwidth](images/pulseview-bitwidth.png) |
| 接線照片                        | ![wiring](images/wiring.jpg)               |
| 接線特寫（背面絲印：白 = TX、黑 = G） | ![closeup](images/wiring-closeup.jpg) |

---

## 遇到的 bug 與除錯過程

| 問題 | 現象 | 怎麼查 | 解法 |
| ---- | ---- | ------ | ---- |
|      |      |        |      |

## 學到什麼

-

## 參考資源

- [ESP-IDF 入門（ESP32-S3）](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/index.html)
- [ESP-IDF JTAG Debugging](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/jtag-debugging/index.html)
- [ESP32-S3-DevKitC-1 使用者指南](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/index.html)
- [PulseView](https://sigrok.org/wiki/PulseView)、[SparkFun 邏輯分析儀教學](https://learn.sparkfun.com/tutorials/using-the-usb-logic-analyzer-with-sigrok-pulseview/all)
- [SparkFun Pull-up Resistors](https://learn.sparkfun.com/tutorials/pull-up-resistors/all)、[SparkFun I2C](https://learn.sparkfun.com/tutorials/i2c/all)

---

[← 回到 Roadmap](../README.md) · 下一週：第 2 週 純暫存器 GPIO
