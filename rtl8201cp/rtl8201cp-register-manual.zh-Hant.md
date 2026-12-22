> [English](rtl8201cp-register-manual.en.md) · [简体中文](rtl8201cp-register-manual.md) · [**繁體中文**](rtl8201cp-register-manual.zh-Hant.md)

## 目錄

1. [概述與韌體](#1-概述與韌體)
2. [管理介面與設定方式](#2-管理介面與設定方式)
3. [標準 Clause 22 暫存器（0–6）](#3-標準-clause-22-暫存器06)
4. [私有 / 擴充暫存器（16–19、25）](#4-私有--擴充暫存器161925)
5. [測試模式與診斷](#5-測試模式與診斷)
6. [上電時序與復位](#6-上電時序與復位)
7. [暫存器位址速查表](#7-暫存器位址速查表)
8. [設定示例（命令可直接貼上）](#8-設定示例命令可直接貼上)

---

## 1. 概述與韌體

### 1.1 晶片定位

— RTL8201CP 是 Realtek 經典百兆 PHY，單晶片整合 10Base-T 與 100Base-TX/100Base-FX，48-pin，用於 10/100M 快速乙太網路。
— 物理層功能：4B/5B 編解碼、加擾/解擾（Scrambling/De-scrambling）、NRZ→NRZI→MLT-3 轉換、時脈與資料恢復、自適應均衡（Adaptive Equalization）、自動極性校正。
— MAC 介面：**MII（18 訊號，25MHz/2.5MHz）**，並支援 **7 線 SNI（Serial Network Interface，僅 10Mbps）**。
— 支援 IEEE 802.3u clause 28 自動協商（NWay）、流控（PAUSE）、auto crossover、硬體/MDIO 可設定速率/雙工/協商能力。
— 光纖模式下支援遠端故障指示 FEFI（Far End Fault Indication）。

### 1.2 韌體情況

— **不需要任何外部韌體/ramcode**。RTL8201CP 是純硬體 PHY，上電後內部狀態機自行工作，無 MCU、無 SPI Flash、無需要下載的微碼。
— 所有設定透過硬體 strap（上電時鎖存）或 MDIO 讀寫暫存器完成，斷電丟失，需重新設定（或由 strap 提供預設值）。

| 專案 | 結論 |
|------|------|
| 主機載入韌體 | 不需要 |
| request_firmware | 無 |
| 內部 MCU / DSP 程式碼 | 無 MCU，純狀態機硬體實現 |
| 外部 SPI Flash | 無 |

### 1.3 PHY ID

| 暫存器 | 欄位 | 值 |
|--------|------|----|
| 2（PHYID1） | 高 16 位 | `0x0000` |
| 3（PHYID2） | 低 16 位 | `0x8201` |
| 拼接 32 位 | 完整 PHY ID | **`0x00008201`** |

— 主線驅動：`PHY_ID_MATCH_EXACT(0x00008201)`，名稱 "RTL8201CP Ethernet"。
— 本晶片 OUI 編碼與新款 Realtek（0x001ccxxxx）不同，看到 `0x00008201` 即可判定為老款 8201CP。

---

## 2. 管理介面與設定方式

### 2.1 C22 管理幀結構

MDIO 一幀 64 個 MDC 週期，欄位順序：

| 欄位 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 長度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 讀 | 01 | 10 | 位址 | 位址 | Z0 | 資料 |
| 寫 | 01 | 01 | 位址 | 位址 | 10 | 資料 |

— ST=01 表示 Clause 22；OP=10 讀、OP=01 寫。
— PHYAD 由 strap 決定（PHYAD[4:0]，與 LED 腳位複用），REGAD 為暫存器位址（0–31）。
— 資料寬度固定 16 bit。

### 2.2 訪問型別

| 縮寫 | 含義 |
|------|------|
| RO | Read Only 只讀 |
| RW | Read/Write 讀寫 |
| RC | Read-Cleared 讀後清零 |
| LH | Latch High 鎖存高（故障狀態保持，讀後更新） |
| SC | Self-Clearing 自清除（寫 1 觸發後自動回 0） |

### 2.3 無分頁機制

— RTL8201CP **沒有頁選擇暫存器**（沒有 0x1F PAGE_SEL），所有暫存器直接透過 5 bit REGAD 定址，位址 0–31。
— 其中 16/17/18/19/25 是 Realtek 私有/擴充暫存器，仍在同一位址空間，無需切頁。

### 2.4 裝置上的訪問命令

前提：核心啟用 `CONFIG_MDIO_BUS` / mdio-netlink，使用者態有 `mdio` 工具。以下 `eth1` 為 MAC 對應的 netdev，PHY 位址以 `0` 為例，實際按匯流排與 PHYAD 替換。

```bash
# 讀暫存器（C22）
mdio eth1 read 0x00          # 讀 PHY 0 的 BMCR
mdio eth1 read 0x01          # BMSR
mdio eth1 read 0x10          # 私有暫存器 16（NSR）

# 寫暫存器
mdio eth1 write 0x00 0x1000  # 寫 BMCR，bit12=1 使能自動協商
mdio eth1 write 0x00 0x8000  # 軟復位（bit15）
```

ethtool 通用檢視：

```bash
ethtool eth1                 # 速率/雙工/協商
ethtool -i eth1              # 驅動與 PHY 資訊
ethtool --phy-statistics eth1
```

### 2.5 標準設定流程

1. 讀暫存器 2/3 確認 PHY ID = 0x00008201。
2. 設定暫存器 4（ANAR）：通告能力（速率/雙工/PAUSE）。
3. 寫暫存器 0 bit12=1 使能自動協商，再寫 bit9=1 重啟協商（或軟復位）。
4. 輪詢暫存器 1 bit5（Auto-Negotiation Complete）直到為 1。
5. 讀暫存器 0 bit13（速率）、bit8（雙工）獲取協商結果，或讀 BMSR。

---

## 3. 標準 Clause 22 暫存器（0–6）

### 3.1 Register 0 — BMCR（Basic Mode Control Register）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW, SC | 0 | 1=軟復位，把所有暫存器恢復預設；自清除。0=正常 |
| 14 | Loopback | RW | 0 | 1=使能回路，傳送 nibble TXD[3:0] 路由到接收資料通路；0=正常 |
| 13 | Spd_Set | RW | 0 | 速率選擇：1=100Mbps，0=10Mbps。協商完成後反映速率狀態；100Base-FX 模式下只讀 |
| 12 | Auto Negotiation Enable | RW | 1 | 1=使能 NWay；0=關閉，由 bit13、bit8 決定速率/雙工。100Base-FX 下只讀 |
| 11 | Power Down | RW | 0 | 1=斷電（含內部晶振），MDC/MDIO 仍可訪問；0=正常 |
| 10 | Reserved | — | — | 保留 |
| 9 | Restart Auto Negotiation | RW, SC | 0 | 1=重啟 NWay 自動協商；0=正常 |
| 8 | Duplex Mode | RW | 0 | 協商關閉時設雙工：1=全雙工，0=半雙工；協商完成後反映雙工狀態 |
| 7:0 | Reserved | — | — | 保留 |

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000   # 軟復位
mdio eth1 write 0x00 0x1200   # 使能 AN 並重啟協商
```

### 3.2 Register 1 — BMSR（Basic Mode Status Register）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | 1=支援 T4（本晶片不支援，恆 0） |
| 14 | 100Base-TX_FD | RO | 1 | 1=支援 100Base-TX 全雙工 |
| 13 | 100Base-TX_HD | RO | 1 | 1=支援 100Base-TX 半雙工 |
| 12 | 10Base-T_FD | RO | 1 | 1=支援 10Base-T 全雙工 |
| 11 | 10Base-T_HD | RO | 1 | 1=支援 10Base-T 半雙工 |
| 10:7 | Reserved | RO | — | 保留 |
| 6 | MF Preamble Suppression | RO | 1 | 1=接受前導抑制幀；復位後首個事務至少需 32 個前導位，之後一個 idle bit 即可 |
| 5 | Auto Negotiation Complete | RO | 0 | 1=協商完成，0=未完成 |
| 4 | Remote Fault | RO, LH | 0 | 1=檢測到遠端故障（鎖存高，讀後更新）；100Base-FX 下見 §5.4 FEFI |
| 3 | Auto Negotiation Ability | RO | 1 | 1=支援自動協商，0=不支援 |
| 2 | Link Status | RO, LL | 0 | 1=鏈路建立，0=鏈路失敗（鏈路從有變無時刻鎖存，讀後更新） |
| 1 | Jabber Detect | RO, LH | 0 | 1=檢測到 Jabber，0=未檢測 |
| 0 | Extended Capability | RO | 1 | 1=有擴充暫存器能力 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（PHY Identifier Register 1）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | PHYID1 | RO | 0x0000 | PHY 標識高 16 位 |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2（PHY Identifier Register 2）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | PHYID2 | RO | 0x8201 | PHY 標識低 16 位 |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR（Auto-Negotiation Advertising Register）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NP | RO | 0 | Next Page 位：0=傳送主頁能力資料，1=傳送下一頁 |
| 14 | ACK | RO | 0 | 1=確認收到鏈路夥伴能力資料字（本端不主動置位） |
| 13 | RF | RW | 0 | 1=通告遠端故障檢測能力，0=不通告 |
| 12 | Reserved | — | — | 保留 |
| 11 | TXFC | RW | 0 | 1=本端支援 TX 流控（PAUSE） |
| 10 | RXFC | RW | 0 | 1=本端支援 RX 流控 |
| 9 | T4 | RO | 0 | 100Base-T4 支援（本晶片恆 0） |
| 8 | TXFD | RW | 1 | 1=支援 100Base-TX 全雙工 |
| 7 | TX | RW | 1 | 1=支援 100Base-TX 半雙工 |
| 6 | 10FD | RW | 1 | 1=支援 10Base-T 全雙工 |
| 5 | 10 | RW | 1 | 1=支援 10Base-T 半雙工 |
| 4:0 | Selector | RW | 00001 | 選擇子欄位，僅 00001=CSMA/CD（IEEE 802.3），無其他協議 |

```bash
mdio eth1 read 0x04
mdio eth1 write 0x04 0x01E1   # 通告 10/100 全/半雙工
```

### 3.6 Register 5 — ANLPAR（Auto-Negotiation Link Partner Ability Register）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NP | RO | 0 | 鏈路夥伴 Next Page 位 |
| 14 | ACK | RO | 0 | 鏈路夥伴確認位 |
| 13 | RF | RO | 0 | 鏈路夥伴遠端故障 |
| 12 | Reserved | RO | — | 保留 |
| 11 | TXFC | RO | 0 | 鏈路夥伴 TX 流控 |
| 10 | RXFC | RO | 0 | 鏈路夥伴 RX 流控 |
| 9 | T4 | RO | 0 | 鏈路夥伴 T4 |
| 8 | TXFD | RO | 0 | 鏈路夥伴 100TX 全雙工 |
| 7 | 100BASE-TX | RO | 0 | 鏈路夥伴 100TX 半雙工；並行檢測建立鏈路時也置 1 |
| 6 | 10FD | RO | 0 | 鏈路夥伴 10 全雙工 |
| 5 | 10Base-T | RO | 0 | 鏈路夥伴 10 半雙工；10Base-T 並行檢測建立鏈路時置 1 |
| 4:0 | Selector | RO | 00000 | 鏈路夥伴選擇子 |

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER（Auto-Negotiation Expansion Register）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:5 | Reserved | — | — | 保留 |
| 4 | MLF | RO | 0 | 1=發生多鏈路故障（Multiple Link Fault），0=無故障 |
| 3 | LP_NP_ABLE | RO | 0 | 1=鏈路夥伴支援 Next Page，0=不支援 |
| 2 | NP_ABLE | RO | 0 | 本端能否傳送額外 Next Page（內部使用） |
| 1 | PAGE_RX | RO, LH | 0 | 收到新 LCW 程式碼字頁時置 1，讀暫存器 5 時自動清零 |
| 0 | LP_NW_ABLE | RO | 0 | 1=鏈路夥伴支援 NWay 自動協商，0=不支援 |

```bash
mdio eth1 read 0x06
```

---

## 4. 私有 / 擴充暫存器（16–19、25）

### 4.1 Register 16 — NSR（NWay Setup Register）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | Reserved | — | — | 保留 |
| 11 | ENNWLE | RW | 0 | 1=LED4 腳位指示鏈路脈衝（link pulse） |
| 10 | Testfun | RW | 0 | 1=自動協商使用內部定時器（測試用途） |
| 9 | NWLPBK | RW | 0 | 1=NWay 進入回路模式 |
| 8:3 | Reserved | — | — | 保留 |
| 2 | FLAGABD | RO | 0 | 1=自動協商經歷能力檢測（Ability Detect）狀態 |
| 1 | FLAGPDF | RO | 0 | 1=自動協商經歷並行檢測故障（Parallel Detect Fault）狀態 |
| 0 | FLAGLSC | RO | 0 | 1=自動協商經歷鏈路狀態檢查（Link Status Check）狀態 |

```bash
mdio eth1 read 0x10
```

### 4.2 Register 17 — LBREMR（Loopback, Bypass, Receiver Error Mask Register）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | RPTR | RW | 0 | 1=進入中繼器（repeater）模式 |
| 14 | BP_4B5B | RW | 0 | 1=旁路 4B/5B 與 5B/4B 編碼器 |
| 13 | BP_SCR | RW | 0 | 1=旁路加擾/解擾器（scrambler/descrambler） |
| 12 | LDPS | RW | 0 | 1=進入 Link Down Power Saving 模式 |
| 11 | AnalogOFF | RW | 0 | 1=關斷發射機和接收機的模擬功能 |
| 10 | Reserved | — | 0 | 保留 |
| 9 | LB | RW | 0 | 1=使能 DSP Loopback |
| 8 | F_Link_10 | RW | 1 | 診斷時強制 10Mbps 良好鏈路 |
| 7 | F_Link_100 | RW | 1 | 診斷時強制 100Mbps 良好鏈路 |
| 6 | JBNK | RW | 1 | 1=10Base-T 下使能 Jabber 功能 |
| 5 | CODE_err | RW | 0 | 1=使能 code 錯誤檢測被報告 |
| 4 | PME_err | RW | 0 | 1=使能 pre-mature 結束錯誤被報告 |
| 3 | LINK_err | RW | 0 | 1=使能 link 錯誤檢測被報告 |
| 2 | PKT_err | RW | 0 | 1=使能因 722ms 超時導致的分組錯誤被報告 |
| 1 | FXMODE | RO | 0 | 1=當前為 Fiber Mode，0=非光纖模式 |
| 0 | RMIIMODE | RO | 0 | 1=當前為 RMII 模式（本晶片實際為 MII/SNI，正常讀 0） |

```bash
mdio eth1 read 0x11
```

### 4.3 Register 18 — REC（RX_ER Counter）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | RXERCNT | RO | 0x0000 | 16 bit 計數器，每收到一個無效分組加 1；鏈路建立期間有效 |

```bash
mdio eth1 read 0x12
```

### 4.4 Register 19 — SNR Display Register

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:4 | Reserved | — | — | Realtek 測試模式內部使用，未經 Realtek 許可不得更改 |
| 3:0 | SNR | RW | 0000 | 4 bit 訊雜比（Signal-to-Noise Ratio）顯示值 |

```bash
mdio eth1 read 0x13
```

### 4.5 Register 25 — Test Register

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | Test | — | — | 內部測試保留 |
| 11:7 | PHYAD[4:0] | RO | 00001 | 回讀外部 PHY 位址設定腳位（strap）鎖存的 PHY 位址 |
| 6:2 | Test | — | — | 內部測試保留 |
| 1 | LINK10 | RO | 0 | 1=10Base-T 鏈路建立，0=未建立 |
| 0 | LINK100 | RO | 0 | 1=100Base-FX 或 100Base-TX 鏈路建立，0=未建立 |

```bash
mdio eth1 read 0x19
```

---

## 5. 測試模式與診斷

### 5.1 回路（Loopback）

本晶片提供多級回路，透過不同暫存器位組合，回路點從 MAC 側到模擬前端依次深入：

— **BMCR Loopback（reg0 bit14）**：標準 MII 側回路，TXD[3:0] 直接路由到 RXD，不經過物理鏈路。
— **NWay Loopback（reg16 bit9 NWLPBK）**：協商狀態機回路。
— **DSP Loopback（reg17 bit9 LB）**：DSP 側回路，更靠近模擬前端。
— 旁路控制（reg17）：BP_4B5B（旁路編解碼）、BP_SCR（旁路加擾）、AnalogOFF（關模擬），用於把回路點定位在不同層級。

### 5.2 強制鏈路診斷

— reg17 bit8 F_Link_10、bit7 F_Link_100：預設均為 1，強制對應速率良好鏈路，用於在不接對端時驗證內部資料通路。
— reg19 SNR：讀取 4 bit 訊雜比，評估鏈路質量。
— reg18 REC：統計無效分組數，配合回路做誤碼/丟包測試。

### 5.3 完整測試操作流程

以驗證內部傳送→接收資料通路為例：

1. 讀 reg2/3 確認身份。
2. 寫 reg17 設定旁路與回路點（如 `BP_SCR=1` 旁路加擾）。
3. 寫 reg17 bit9 `LB=1` 使能 DSP 回路，或寫 reg0 bit14 使能 MII 回路。
4. 從 MAC 側傳送已知測試幀。
5. 讀 reg18（REC）確認無 RX_ER 累加；讀 reg19（SNR）確認訊雜比。
6. 測試結束寫 reg17 恢復 0，再寫 reg0 bit15 軟復位恢復預設。

### 5.4 中繼器模式

— reg17 bit15 RPTR=1 進入 repeater 模式，用於中繼器/集線器應用。

### 5.5 遠端故障（FEFI）

— 光纖模式下，BMSR bit4 Remote Fault 反映 FEFI；ANAR bit13 可設定是否通告遠端故障能力。
— 100Base-FX 模式檢測到 in-band 訊號 Far-End-Fault 時，BMSR bit4 鎖存為 1。

---

## 6. 上電時序與復位

### 6.1 電源軌

| 電源 | 腳位 | 電壓 | 用途 |
|------|------|------|------|
| AVDD33 | 36 | 3.3V | 模擬電源 |
| DVDD33 | 14, 48 | 3.3V | 數字電源 |
| AGND | 29, 35 | 0V | 模擬地 |
| DGND | 11, 17, 45 | 0V | 數字地 |

— 模擬/數字電源均為 3.3V，AGND/DGND 應在低阻大面積地平面匯接，各電源腳位就近放 0.1µF 去耦電容。

### 6.2 硬體復位（RESETB，pin 42）

— RESETB 低電平有效。完整復位需拉低至少 **10ms**。
— 復位釋放後所有暫存器恢復預設值，strap 重新鎖存。

### 6.3 軟體復位

— 寫 BMCR bit15=1 觸發軟復位，該位自清除，復位期間所有暫存器恢復預設。

### 6.4 上電 strap 鎖存

— 上電/復位時，PHYAD[4:0]（與 LED 腳位複用）等設定被鎖存，決定預設 PHY 位址與工作模式。
— reg25 bit11:7 可回讀 strap 鎖存的 PHY 位址。

### 6.5 電源反饋腳位

— PWFBIN（pin 8）/PWFB OUT（pin 32）為電源反饋腳位。PWFB OUT 接 22µF 鉭電容（頻率補償）+ 0.1µF 去耦電容，經磁珠接到 3.3V；PWFBIN 為電源轉換反饋輸入。

---

## 7. 暫存器位址速查表

| 位址 | 縮寫 | 名稱 | 型別 |
|------|------|------|------|
| 0x00 | BMCR | Basic Mode Control | RW |
| 0x01 | BMSR | Basic Mode Status | RO |
| 0x02 | PHYID1 | PHY Identifier 1 | RO |
| 0x03 | PHYID2 | PHY Identifier 2 | RO |
| 0x04 | ANAR | Auto-Negotiation Advertising | RW |
| 0x05 | ANLPAR | Link Partner Ability | RO |
| 0x06 | ANER | Auto-Negotiation Expansion | RO |
| 0x10 | NSR | NWay Setup（私有） | RW/RO |
| 0x11 | LBREMR | Loopback/Bypass/Error Mask（私有） | RW/RO |
| 0x12 | REC | RX_ER Counter（私有） | RO |
| 0x13 | SNR | SNR Display（私有） | RW/RO |
| 0x19 | TEST | Test Register（私有） | RO |

---

## 8. 設定示例（命令可直接貼上）

### 8.1 確認晶片身份

```bash
mdio eth1 read 0x02    # 期望 0x0000
mdio eth1 read 0x03    # 期望 0x8201 → 0x00008201 = RTL8201CP
```

### 8.2 使能自動協商並通告全部能力

```bash
mdio eth1 write 0x04 0x01E1   # 通告 10/100 全/半雙工
mdio eth1 write 0x00 0x1200   # bit12=1 使能 AN，bit9=1 重啟協商
mdio eth1 read 0x01           # bit5=1 表示完成
```

### 8.3 強制 100M 全雙工（關閉協商）

```bash
mdio eth1 write 0x00 0x2000   # bit13=1（100M），bit12=0（關協商），bit8=1（全雙工）
```

### 8.4 進入 MII 回路

```bash
mdio eth1 write 0x00 0x4000   # bit14=1 loopback
```

### 8.5 斷電與恢復

```bash
mdio eth1 write 0x00 0x0800   # bit11=1 power down
mdio eth1 write 0x00 0x0000   # 恢復正常
```

### 8.6 讀診斷資訊

```bash
mdio eth1 read 0x13    # SNR 訊雜比（低 4 bit）
mdio eth1 read 0x12    # RX_ER 無效分組計數
mdio eth1 read 0x19    # Test：bit0=100M link，bit1=10M link
```

### 8.7 軟復位

```bash
mdio eth1 write 0x00 0x8000   # bit15=1，自清除
```
