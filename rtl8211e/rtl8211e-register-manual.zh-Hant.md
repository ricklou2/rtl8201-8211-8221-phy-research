> [English](rtl8211e-register-manual.en.md) · [简体中文](rtl8211e-register-manual.md) · [**繁體中文**](rtl8211e-register-manual.zh-Hant.md)

## 目錄

1. [概述與韌體](#1-概述與韌體)
2. [管理介面與設定方式](#2-管理介面與設定方式)
3. [Page 0 標準暫存器（0–15）](#3-page-0-標準暫存器015)
4. [Page 0 私有暫存器（16–31）](#4-page-0-私有暫存器1631)
5. [擴充頁暫存器（ExtPage 44/45）](#5-擴充頁暫存器extpage-4445)
6. [MMD EEE 暫存器（Device 3/7）](#6-mmd-eee-暫存器device-37)
7. [測試模式與診斷](#7-測試模式與診斷)
8. [上電時序與復位](#8-上電時序與復位)
9. [暫存器位址速查表](#9-暫存器位址速查表)
10. [設定示例（命令可直接貼上）](#10-設定示例命令可直接貼上)

---

## 1. 概述與韌體

### 1.1 晶片定位與三封裝差異

RTL8211E 是 Realtek 千兆 PHY，整合 10Base-T/100Base-TX/1000Base-T，支援 RGMII/GMII，自動協商、auto-MDIX、EEE、WOL、中斷。

| 料號 | 封裝 | IO 電壓 | 備註 |
|------|------|---------|------|
| RTL8211E-VB-CG | 48-pin QFN | 3.3/2.5V | 最常用 |
| RTL8211E-VL-CG | 48-pin QFN | 1.5/1.8V | 低電壓 IO 版 |
| RTL8211EG-VB-CG | 64-pin QFN | 3.3/2.5V | 大封裝、腳位更多 |

— 同 PHY ID 0x001cc915，同一份 datasheet。

### 1.2 韌體情況

— **不需要任何外部韌體/ramcode**。純硬體 PHY，無 MCU、無 SPI Flash、無需要下載的微碼。
— 設定透過硬體 strap 或 MDIO 暫存器完成，斷電丟失。

| 專案 | 結論 |
|------|------|
| 主機載入韌體 | 不需要 |
| request_firmware | 無 |
| 內部 MCU / DSP | 無 MCU，純狀態機 |
| 外部 SPI Flash | 無 |

### 1.3 PHY ID

| 暫存器 | 欄位 | 值 |
|--------|------|----|
| 2（PHYID1） | OUI_MSB | `0x001c` |
| 3（PHYID2） | OUI_LSB + Model + Revision | `0xc915` |
| 拼接 32 位 | 完整 PHY ID | **`0x001cc915`** |

reg3 內部編碼：bit15:10 OUI_LSB=`110010`，bit9:4 Model=`010001`，bit3:0 Revision=`0101`，拼得 0xC915。

— 主線驅動：`PHY_ID_MATCH_EXACT(0x001cc915)`，名稱 "RTL8211E Gigabit Ethernet"。

---

## 2. 管理介面與設定方式

### 2.1 C22 管理幀

| 欄位 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 長度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 讀 | 01 | 10 | 位址 | 位址 | Z0 | 資料 |
| 寫 | 01 | 01 | 位址 | 位址 | 10 | 資料 |

— ST=01 為 C22；OP=10 讀、01 寫；資料 16 bit。

### 2.2 雙級分頁機制（關鍵）

**第一級：PAGSEL（reg31，bit2:0，3 bit）**

| bit2:0 | 選中頁 |
|:---:|--------|
| 000 | Page 0（預設，標準暫存器） |
| 001 | Page 1 |
| 010 | Page 2 |
| 011 | Page 3 |
| 100 | Page 4 |
| 101 | Page 5 |
| 110 | Page 6 |
| 111 | **Extension page（擴充頁）** |

**第二級：EPAGSR（reg30，bit7:0）**，僅當 PAGSEL=111 時有效，給出 8 bit 擴充頁號。

datasheet Table 22 公開的擴充頁：

| ExtPage | Offset | 名稱 | 用途 |
|:---:|:---:|------|------|
| 44（0x2c） | 26（0x1a） | LACR | LED 動作控制 |
| 44（0x2c） | 28（0x1c） | LCR | LED 控制 |
| 45（0x2d） | 24（0x18） | ACCR | 自動交叉控制 |

**關於 ExtPage 0xa4（RGMII 延遲）：** 主線驅動 `realtek_main.c` 透過擴充頁 0xa4、reg28（0x1c）設定 RGMII TX/RX 延遲（bit13 總控、bit12 TX、bit11 RX），但公開 Rev1.6 datasheet 的 ExtPage mapping 未列出該頁，故此處不展開其逐 bit 表，只記錄驅動實際用法。

驅動訪問擴充頁的標準流程：

```c
oldpage = phy_select_page(phydev, 0x07);          // 1. PAGSEL=111 進擴充頁
__phy_write(phydev, 0x1e, ext_page);              // 2. EPAGSR=目標擴充頁
__phy_modify(phydev, regnum, mask, set);          // 3. 改該頁暫存器
phy_restore_page(phydev, oldpage, ret);           // 4. 恢復原頁
```

### 2.3 MMD 間接訪問（C45 over C22）

— reg13 MACR（Function bit15:14 + DEVAD bit4:0）+ reg14 MAADR（16 bit 位址/資料），訪問 MMD Device 3/7 的 EEE 暫存器。
— Function：00=位址，01=資料無自增，10=資料讀寫自增，11=資料僅寫自增。

### 2.4 訪問型別

| 縮寫 | 含義 |
|------|------|
| RO | 只讀 |
| RW | 讀寫 |
| RC | 讀後清零 |
| LH | 鎖存高 |
| SC | 自清除 |
| WO | 只寫 |

---

## 3. Page 0 標準暫存器（0–15）

### 3.1 Register 0 — BMCR（Basic Mode Control，Table 23）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1=PHY 軟復位，reg0/1 恢復預設；自清除 |
| 14 | Loopback | RW | 0 | 1=使能 PCS 回路，0=關閉 |
| 13 | Speed[0] | RW | 0 | 速率選擇低位，見下表 |
| 12 | ANE | RW | 1 | 1=使能自動協商，0=關閉 |
| 11 | PWD | RW | 0 | 1=斷電（僅管理介面與邏輯工作），0=正常 |
| 10 | Isolate | RW | 0 | 1=RGMII/GMII 隔離（MDC/MDIO 仍活），0=正常 |
| 9 | Restart_AN | RW/SC | 0 | 1=重啟自動協商，0=正常 |
| 8 | Duplex | RW | 1 | 1=全雙工，0=半雙工；僅強制模式有效 |
| 7 | Collision Test | RW | 0 | 1=碰撞測試使能，0=正常 |
| 6 | Speed[1] | RW | 1 | 速率選擇高位 |
| 5:0 | RSVD | RO | 000000 | 保留 |

強制模式速率選擇（bit6/13）：

| Speed[1] | Speed[0] | 速率 |
|:---:|:---:|------|
| 1 | 1 | 保留 |
| 1 | 0 | 保留 |
| 0 | 1 | 100Mbps |
| 0 | 0 | 10Mbps |

預設：bit12/8/6=1 → `0x1140`。

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000
```

### 3.2 Register 1 — BMSR（Basic Mode Status，Table 24）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | T4 不支援，恆 0 |
| 14 | 100Base-TX(full) | RO | 1 | 1=能做 100Base-TX 全雙工 |
| 13 | 100Base-TX(half) | RO | 1 | 1=能做 100Base-TX 半雙工 |
| 12 | 10Base-T(full) | RO | 1 | 1=能做 10Base-T 全雙工 |
| 11 | 10Base-T(half) | RO | 1 | 1=能做 10Base-T 半雙工 |
| 10 | 10Base-T2(full) | RO | 0 | T2 全雙工不支援，恆 0 |
| 9 | 10Base-T2(half) | RO | 0 | T2 半雙工不支援，恆 0 |
| 8 | 1000Base-T Ext Status | RO | 1 | 1=支援擴充狀態暫存器 reg15，恆 1 |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | Preamble Suppression | RO | 1 | 1=永久接受前導抑制幀 |
| 5 | Auto-Negotiation Complete | RO | 0 | 1=協商完成（reg5/6/8 有效），0=未完成 |
| 4 | Remote Fault | RC | 0 | 1=遠端故障（讀或復位清零），0=無故障 |
| 3 | Auto-Negotiation Ability | RO | 1 | 1=能做自動協商，0=不能 |
| 2 | Link Status | RO | 0 | 1=鏈路建立，0=未建立；指示自上次讀以來是否掉線，需讀兩次 |
| 1 | Jabber Detect | RC | 0 | 1=檢測到 Jabber，0=未檢測 |
| 0 | Extended Capability | RO | 1 | 1=有擴充暫存器能力，恆 1 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（Table 25）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI_MSB | RO | 0x001c | OUI bit3:18，Realtek OUI=0x001cc732 |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2（Table 26）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI bit19:24 |
| 9:4 | Model Number | RO | 010001 | 廠商型號編號 |
| 3:0 | Revision Number | RO | 0101 | 版本號 |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR（AN Advertisement，Table 27）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NextPage | RW | 0 | 1=需要額外下一頁，0=不需要 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Remote Fault | RW | 0 | 1=置 Remote Fault 位，0=無 |
| 12 | RSVD | RO | 0 | 保留 |
| 11 | Asymmetric PAUSE | RW | 0 | 1=支援非對稱 PAUSE，0=不支援 |
| 10 | PAUSE | RW | 1 | 1=支援 PAUSE 幀，0=不支援 |
| 9 | 100Base-T4 | RO | 0 | 恆 0 |
| 8 | 100Base-TX(Full) | RW | 1 | 1=通告 100TX 全雙工，0=不通告 |
| 7 | 100Base-TX(Half) | RW | 1 | 1=通告 100TX 半雙工，0=不通告 |
| 6 | 10Base-T(Full) | RW | 1 | 1=通告 10 全雙工，0=不通告 |
| 5 | 10Base-T(Half) | RW | 1 | 1=通告 10 半雙工，0=不通告 |
| 4:0 | Selector Field | RO | 00001 | 00001=IEEE 802.3 |

注：若通告 1000Base-T，所需下一頁自動傳送，reg4 bit15 應保持 0。

```bash
mdio eth1 read 0x04
mdio eth1 write 0x04 0x0DE1
```

### 3.6 Register 5 — ANLPAR（Link Partner Ability，Table 28）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 對端 Next Page 指示 |
| 14 | ACK | RO | 0 | 對端確認 |
| 13 | Remote Fault | RO | 0 | 對端遠端故障 |
| 12 | RSVD | RO | 0 | 保留 |
| 11:5 | Technology Ability Field | RO | 0000000 | 對端能力 bit12:5 |
| 4:0 | Selector Field | RO | 00000 | 對端選擇子 bit4:0 |

注：reg5 僅在 reg1 bit5 協商完成後有效。

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER（AN Expansion，Table 29）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:5 | RSVD | RO | 0x0000 | 保留 |
| 4 | Parallel Detection Fault | RC | 0 | 1=並行檢測故障，0=無故障 |
| 3 | Link Partner Next Pageable | RO | 0 | 1=對端支援 Next Page，0=不支援 |
| 2 | Local Next Pageable | RO | 1 | 本端支援 Next Page（恆 1） |
| 1 | Page Received | RC | 0 | 1=收到新 LCW，0=未收到 |
| 0 | Link Partner AN capable | RO | 0 | 1=對端支援自動協商，0=不支援 |

```bash
mdio eth1 read 0x06
```

### 3.8 Register 7 — ANNPTR（Next Page TX，Table 30）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 1=還有更多頁要發，0=無 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Message Page | RW | 1 | 1=訊息頁，0=非格式頁 |
| 12 | Acknowledge 2 | RW | 0 | 1=本端能遵守訊息，0=不能 |
| 11 | Toggle | RO | 0 | Toggle 位 |
| 10:0 | Message/Unformatted Field | RW | 0x001 | 訊息/非格式頁內容 |

```bash
mdio eth1 read 0x07
```

### 3.9 Register 8 — ANNPRR（Next Page RX，Table 31）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 對端 LCW bit15 |
| 14 | Acknowledge | RO | 0 | 對端 LCW bit14 |
| 13 | Message Page | RO | 0 | 對端 LCW bit13 |
| 12 | Acknowledge 2 | RO | 0 | 對端 LCW bit12 |
| 11 | Toggle | RO | 0 | 對端 LCW bit11 |
| 10:0 | Message/Unformatted Field | RO | 0x00 | 對端 LCW bit10:0 |

```bash
mdio eth1 read 0x08
```

### 3.10 Register 9 — GBCR（1000Base-T Control，Table 32）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Test Mode | RW | 000 | 測試模式選擇，見下表 |
| 12 | MASTER/SLAVE Manual Enable | RW | 0 | 1=手動主從設定，0=自動 |
| 11 | MASTER/SLAVE Config Value | RW | 0 | 1=手動配 MASTER，0=手動配 SLAVE |
| 10 | Port Type | RW | 0 | 1=優選多埠(MASTER)，0=優選單埠(SLAVE) |
| 9 | 1000Base-T Full Duplex | RW | 1 | 1=通告 1000T 全雙工，0=不通告 |
| 8 | RSVD | RW | 0 | 保留 |
| 7:0 | RSVD | RO | 0 | 保留 |

Test Mode 編碼：000 正常；001 測試1 TX Jitter；010 測試2 TX Jitter（MASTER）；011 測試3 TX Jitter（SLAVE）；100 測試4 TX Distortion；101/110/111 保留。

注：bit11/10 在 bit12=0 時被忽略。

```bash
mdio eth1 read 0x09
```

### 3.11 Register 10 — GBSR（1000Base-T Status，Table 33）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | MASTER/SLAVE Config Fault | RO/RC | 0 | 1=主從設定故障，0=無故障 |
| 14 | MASTER/SLAVE Config Resolution | RO | 0 | 1=本端 resolve 為 MASTER，0=SLAVE |
| 13 | Local Receiver Status | RO | 0 | 1=本地接收器 OK，0=不 OK |
| 12 | Remote Receiver Status | RO | 0 | 1=對端接收器 OK，0=不 OK |
| 11 | LP 1000Base-T FD Capability | RO | 0 | 1=對端能做 1000T 全雙工，0=不能 |
| 10 | LP 1000Base-T HD Capability | RO | 0 | 1=對端能做 1000T 半雙工，0=不能 |
| 9:8 | RSVD | RO | 00 | 保留 |
| 7:0 | Idle Error Count | RO/RC | 0x00 | Idle 錯誤計數（MSB），到 0xff 停止 |

注：reg10 僅在 reg6 bit1=1 後有效。

```bash
mdio eth1 read 0x0a
```

### 3.12 Register 13 — MACR（MMD Access Control，Table 34）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00 位址，01 資料無自增，10 資料讀寫自增，11 資料僅寫自增 |
| 13:5 | RSVD | RO | 000000000 | 保留 |
| 4:0 | DEVAD | WO | 00000 | MMD 裝置位址 |

```bash
mdio eth1 read 0x0d
```

### 3.13 Register 14 — MAADR（MMD Access Data，Table 35）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | 位址模式=MMD 暫存器位址，資料模式=讀寫資料 |

```bash
mdio eth1 read 0x0e
```

### 3.14 Register 15 — GBESR（1000Base-T Ext Status，Table 36）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 1000Base-X FD | RO | 0 | 1=能做 1000X 全雙工，0=不能 |
| 14 | 1000Base-X HD | RO | 0 | 1=能做 1000X 半雙工，0=不能 |
| 13 | 1000Base-T FD | RO | 1 | 1=能做 1000T 全雙工，0=不能 |
| 12 | 1000Base-T HD | RO | 1 | 1=能做 1000T 半雙工，0=不能 |
| 11:0 | RSVD | RO | 0x000 | 保留 |

```bash
mdio eth1 read 0x0f
```

---

## 4. Page 0 私有暫存器（16–31）

### 4.1 Register 16 — PHYCR（PHY Specific Control，Table 37）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Disable RXC | RW | 0 | 1=關閉 RXC 時脈輸出，0=使能 |
| 14:12 | Select FPR Fail | RW | 000 | 'LPRFAIL'（10M Link Pulse Receive Status）選擇訊號 |
| 11 | Assert CRS on Transmit | RW | 1 | 1=傳送時斷言 CRS（GMII），0=從不斷言 |
| 10 | Force Link Good | RW | 0 | 1=強制鏈路良好，0=正常 |
| 9:8 | RSVD | RW | 01 | 保留 |
| 7 | RSVD | RW | 0 | 保留 |
| 6 | Enable Crossover | RW | 1 | 1=使能自動交叉，0=關閉（PHY 復位 bit15=1 後） |
| 5 | MDI Mode | RW | 1 | 自動交叉關閉時：0=MDI，1=MDIX |
| 4 | Disable CLK125 | RW | 0 | 1=CLK125 保持低，0=CLK125 翻轉使能 |
| 3:1 | RSVD | RW | 111 | 保留 |
| 0 | Disable Jabber | RW | 0 | 1=關閉 Jabber，0=使能 |

關閉自動交叉的兩種方法：① reg16 bit6=0 + 設 bit5；② ExtPage45 reg24 bit5=1 + 設 reg16 bit5。

```bash
mdio eth1 read 0x10
mdio eth1 write 0x10 0x0040
```

### 4.2 Register 17 — PHYSR（PHY Specific Status，Table 38）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Speed | RO | 01 | 10=1000M，01=100M，00=10M |
| 13 | Duplex | RO | 0 | 1=全雙工，0=半雙工 |
| 12 | Page Received | RC | 0 | 1=收到新頁，0=未收到 |
| 11 | Speed and Duplex Resolved | RO | 0 | 1=速率雙工已 resolve，0=未 resolve |
| 10 | Link (Real Time) | RO | 0 | 1=實時鏈路 OK，0=不 OK |
| 9:7 | RSVD | RO | 000 | 保留 |
| 6 | MDI Crossover Status | RO | 0 | 1=MDI 交叉，0=MDI |
| 5:2 | RSVD | RW | 0000 | 保留 |
| 1 | pre_linkok | RO | 0 | 1=本地接收器 OK，0=不 OK |
| 0 | Jabber (Real Time) | RO | 0 | 1=實時 Jabber，0=無 Jabber |

```bash
mdio eth1 read 0x11
```

### 4.3 Register 18 — INER（Interrupt Enable，Table 39）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Auto-Negotiation Error Interrupt | RW | 1 | 1=使能，0=遮蔽 |
| 14:13 | RSVD | RW | 00 | 保留 |
| 12 | Page Received Interrupt | RW | 1 | 1=使能，0=遮蔽 |
| 11 | Auto-Negotiation Completed Interrupt | RW | 1 | 1=使能，0=遮蔽 |
| 10 | Link Status Change Interrupt | RW | 1 | 1=使能，0=遮蔽 |
| 9 | Symbol Error Interrupt | RW | 1 | 1=使能，0=遮蔽 |
| 8 | False Carrier Interrupt | RW | 1 | 1=使能，0=遮蔽 |
| 7:1 | RSVD | RW | 0000000 | 保留 |
| 0 | Jabber Interrupt | RW | 1 | 1=使能，0=遮蔽 |

注：reg19 對應位始終反映中斷行為，reg18 只遮蔽 INTB 腳位事件。

```bash
mdio eth1 read 0x12
```

### 4.4 Register 19 — INSR（Interrupt Status，Table 40）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Auto-Negotiation Error | RC | 0 | 1=自動協商錯誤，0=無 |
| 14:13 | RSVD | RO | 00 | 保留 |
| 12 | Page Received | RC | 0 | 1=收到新 LCW，0=未收到 |
| 11 | Auto-Negotiation Completed | RC | 0 | 1=協商完成，0=未完成 |
| 10 | Link Status Change | RC | 0 | 1=鏈路變化，0=未變化 |
| 9 | Symbol Error | RC | 0 | 1=符號錯誤，0=無 |
| 8 | False Carrier | RC | 0 | 1=假載波，0=無 |
| 7:1 | RSVD | RO | 0000000 | 保留 |
| 0 | Jabber | RC | 0 | 1=檢測到 Jabber，0=無 |

```bash
mdio eth1 read 0x13
```

### 4.5 Register 24 — RXERC（Receive Error Counter，Table 41）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Receive Error Count | RC | 0x0000 | 接收錯誤計數，讀後清零 |

```bash
mdio eth1 read 0x18
```

### 4.6 Register 27 — LDPSR（Link Down Power Saving，Table 42）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:1 | RSVD | RO | 0 | 保留 |
| 0 | Power Save Mode | RO | 0 | 1=進入 Link Down 省電（插網線後 21ms 反映），0=未進入 |

```bash
mdio eth1 read 0x1b
```

### 4.7 Register 30 — EPAGSR（Extension Page Select，Table 43）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:8 | RSVD | RO | 0 | 保留 |
| 7:0 | ExtPageSel | RW | 0x00 | 擴充頁選擇（HEX），僅 reg31 bit2:0=111 時有效 |

```bash
mdio eth1 read 0x1e
```

### 4.8 Register 31 — PAGSEL（Page Select，Table 44）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RO | 0 | 保留 |
| 2:0 | PageSel | RW | 000 | 000 Page0 … 110 Page6，111 Extension page |

```bash
mdio eth1 read 0x1f
```

---

## 5. 擴充頁暫存器（ExtPage 44/45）

訪問前置：寫 reg31=0x0007 進擴充頁，寫 reg30=目標 ExtPage，再讀寫；結束寫 reg31=0。

### 5.1 ExtPage 44（0x2c）reg26（0x1a）— LACR（LED Action Control，Table 51）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:7 | RSVD | RO | 0 | 保留 |
| 6:4 | LEDActCtrl | RW | 101 | LED 閃爍模式設定，1=閃爍，0=穩定 |
| 3:0 | RSVD | RO | 0 | 保留 |

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002c
mdio eth1 read 0x1a
mdio eth1 write 0x1f 0x0000
```

### 5.2 ExtPage 44（0x2c）reg28（0x1c）— LCR（LED Control，Table 52）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | 0 | 保留 |
| 10:8 | LED2 Control | RO | 111 | LED2 控制位 |
| 7 | RSVD | RO | 0 | 保留 |
| 6:4 | LED1 Control | RO | 111 | LED1 控制位 |
| 3 | RSVD | RO | 0 | 保留 |
| 2:0 | LED0 Control | RO | 000 | LED0 控制位 |

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002c
mdio eth1 read 0x1c
mdio eth1 write 0x1f 0x0000
```

### 5.3 ExtPage 45（0x2d）reg24（0x18）— ACCR（Auto-Crossover Control，Table 53）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:6 | RSVD | RO | 0 | 保留 |
| 5 | Disable Crossover | RW | 0 | 1=關閉自動交叉，由 reg16 bit5 決定 MDI/MDIX，0=使能 |
| 4:0 | RSVD | RO | 0 | 保留 |

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002d
mdio eth1 read 0x18
mdio eth1 write 0x1f 0x0000
```

---

## 6. MMD EEE 暫存器（Device 3/7）

### 6.1 MMD 對映（Table 21）

| Device | Offset | 訪問 | 名稱 |
|:---:|:---:|:---:|------|
| 3 | 0x00 | RW | PC1R（PCS Control 1） |
| 3 | 0x01 | RO/LH | PS1R（PCS Status 1） |
| 3 | 0x14 | RO | EEECR（EEE Capability） |
| 3 | 0x16 | RC | EEEWER（EEE Wake Error） |
| 7 | 0x3c | RW | EEEAR（EEE Advertisement） |
| 7 | 0x3d | RO | EEELPAR（EEE Link Partner Ability） |

### 6.2 MMD3 0x00 — PC1R（Table 45）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RW | 0 | 保留 |
| 10 | Clock Stop Enable | RW | 0 | 1=PHY 在 LPI 停 RXC，0=RXC 不可停 |
| 9:0 | RSVD | RW | 0 | 保留 |

### 6.3 MMD3 0x01 — PS1R（Table 46）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0 | 保留 |
| 11 | TX LPI Received | RO/LH | 0 | 1=TX PCS 已收到 LPI，0=未收到 |
| 10 | RX LPI Received | RO/LH | 0 | 1=RX PCS 已收到 LPI，0=未收到 |
| 9 | TX LPI Indication | RO | 0 | 1=TX PCS 正在接收 LPI，0=否 |
| 8 | RX LPI Indication | RO | 0 | 1=RX PCS 正在接收 LPI，0=否 |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | Clock Stop Capable | RO | 1 | 1=MAC 可停 TXC 進 LPI，0=TXC 不可停 |
| 5:0 | RSVD | RO | 0 | 保留 |

### 6.4 MMD3 0x14 — EEECR（Table 47）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RO | 0 | 保留 |
| 2 | 1000BASE-T EEE | RO | 1 | 1=支援 1000T EEE，0=不支援 |
| 1 | 100BASE-TX EEE | RO | 1 | 1=支援 100TX EEE，0=不支援 |
| 0 | RSVD | RO | 0 | 保留 |

### 6.5 MMD3 0x16 — EEEWER（Table 48）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | EEE Wake Error Counter | RC | 0 | 喚醒失敗計數，PHY 未能在規定時間完成正常喚醒序列時累加 |

### 6.6 MMD7 0x3c — EEEAR（Table 49）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RW | 0 | 保留 |
| 2 | 1000BASE-T EEE | RW | 1 | 1=通告 1000T EEE，0=不通告 |
| 1 | 100BASE-TX EEE | RW | 1 | 1=通告 100TX EEE，0=不通告 |
| 0 | RSVD | RW | 0 | 保留 |

### 6.7 MMD7 0x3d — EEELPAR（Table 50）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | 保留 |
| 1 | LP 1000BASE-T EEE | RO | 0 | 1=對端支援 1000T EEE，0=不支援 |
| 0 | LP 100BASE-TX EEE | RO | 0 | 1=對端支援 100TX EEE，0=不支援 |

---

## 7. 測試模式與診斷

### 7.1 回路（Loopback）

— **BMCR Loopback（reg0 bit14）**：PCS 側回路。
— **PHYCR Force Link Good（reg16 bit10）**：強制鏈路良好，配合回路驗證內部通路。
— 關閉自動交叉（reg16 bit6 或 ExtPage45 ACCR bit5）可固定 MDI/MDIX。

### 7.2 診斷計數

— reg24 RXERC：接收錯誤計數（讀後清零）。
— reg10 Idle Error Count：Idle 錯誤計數。
— reg17 PHYSR：實時鏈路/速率/雙工/接收器狀態。

### 7.3 完整測試操作流程

1. 讀 reg2/3 確認身份 0x001cc915。
2. 寫 reg9 bit15:13 選測試模式（如 100=TX Distortion）。
3. 按需寫 reg16 bit10=1 強制鏈路良好。
4. 用示波器在 MDI 側量測，或發測試幀後讀 reg24/reg10 計數。
5. 測試結束寫 reg0 bit15=1 軟復位恢復預設。

### 7.4 遠端故障

— reg1 bit4 Remote Fault 反映對端故障；reg4 bit13 可通告本端遠端故障。

---

## 8. 上電時序與復位

### 8.1 電源軌

| 電源 | 用途 |
|------|------|
| AVDD33 | 模擬 3.3V |
| DVDD33 | 數字 3.3V |
| 2.5V/1.8V/1.5V | IO 供電（按料號） |

### 8.2 硬體復位

— RESETB 低電平有效，完整復位需拉低足夠時間，復位後 strap 鎖存、暫存器恢復預設。

### 8.3 軟體復位

— 寫 reg0 bit15=1，自清除，reg0/1 恢復預設；復位後從斷電恢復時會自動重啟協商。

### 8.4 strap 鎖存

— 上電時外部 AN[1:0]、CONFIG 腳位決定速率/雙工/AN 預設；reg31/reg30 配合可進入擴充頁。

---

## 9. 暫存器位址速查表

### 9.1 Page 0

| 位址 | 縮寫 | 名稱 | 型別 |
|------|------|------|------|
| 0x00 | BMCR | Basic Mode Control | RW |
| 0x01 | BMSR | Basic Mode Status | RO |
| 0x02 | PHYID1 | PHY Identifier 1 | RO |
| 0x03 | PHYID2 | PHY Identifier 2 | RO |
| 0x04 | ANAR | AN Advertisement | RW |
| 0x05 | ANLPAR | Link Partner Ability | RO |
| 0x06 | ANER | AN Expansion | RO |
| 0x07 | ANNPTR | Next Page TX | RW |
| 0x08 | ANNPRR | Next Page RX | RO |
| 0x09 | GBCR | 1000Base-T Control | RW |
| 0x0A | GBSR | 1000Base-T Status | RO |
| 0x0D | MACR | MMD Access Control | WO |
| 0x0E | MAADR | MMD Access Data | RW |
| 0x0F | GBESR | 1000Base-T Ext Status | RO |
| 0x10 | PHYCR | PHY Specific Control | RW |
| 0x11 | PHYSR | PHY Specific Status | RO |
| 0x12 | INER | Interrupt Enable | RW |
| 0x13 | INSR | Interrupt Status | RO |
| 0x18 | RXERC | Receive Error Counter | RC |
| 0x1B | LDPSR | Link Down Power Saving | RO |
| 0x1E | EPAGSR | Extension Page Select | RW |
| 0x1F | PAGSEL | Page Select | RW |

### 9.2 擴充頁 / MMD

| 空間 | 位址 | 名稱 |
|------|------|------|
| ExtPage 0x2c | 0x1a | LACR |
| ExtPage 0x2c | 0x1c | LCR |
| ExtPage 0x2d | 0x18 | ACCR |
| MMD3 | 0x00/0x01/0x14/0x16 | PC1R/PS1R/EEECR/EEEWER |
| MMD7 | 0x3c/0x3d | EEEAR/EEELPAR |

---

## 10. 設定示例（命令可直接貼上）

### 10.1 確認身份

```bash
mdio eth1 read 0x02     # 0x001c
mdio eth1 read 0x03     # 0xc915 → 0x001cc915
```

### 10.2 自動協商（通告全部）

```bash
mdio eth1 write 0x04 0x0de1
mdio eth1 write 0x09 0x0200    # 通告 1000T 全雙工
mdio eth1 write 0x00 0x1300    # AN 使能 + 重啟
mdio eth1 read 0x01            # bit5=1 完成
```

### 10.3 強制 100M 全雙工

```bash
mdio eth1 write 0x00 0x0100    # bit8=1，bit12=0，bit6=0/bit13=0 → 100M
```

### 10.4 設定 RGMII 延遲（驅動擴充頁 0xa4，datasheet 未公開 bit 表）

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x00a4
mdio eth1 write 0x1c 0x3000    # 驅動：bit13 總控 + bit12 TX + bit11 RX
mdio eth1 write 0x1f 0x0000
```

### 10.5 關閉自動交叉並固定 MDI

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002d
mdio eth1 write 0x18 0x0020    # ACCR bit5=1
mdio eth1 write 0x1f 0x0000
mdio eth1 write 0x10 0x0000    # PHYCR bit6=0，bit5=0 → MDI
```

### 10.6 讀錯誤計數

```bash
mdio eth1 read 0x18     # RXERC，讀後清零
mdio eth1 read 0x1b     # LDPSR 省電狀態
```

### 10.7 軟復位

```bash
mdio eth1 write 0x00 0x8000
```
