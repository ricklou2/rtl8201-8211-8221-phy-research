> [English](rtl8211fs-register-manual.en.md) · [简体中文](rtl8211fs-register-manual.md) · [**繁體中文**](rtl8211fs-register-manual.zh-Hant.md)

## 目錄

1. [概述與韌體](#1-概述與韌體)
2. [管理介面與設定方式](#2-管理介面與設定方式)
3. [UTP 標準暫存器（Page 0，0–15）](#3-utp-標準暫存器page-0015)
4. [UTP 分頁私有暫存器（0xa42/0xa43/0xa46/0xd04/0xd08/0xd40）](#4-utp-分頁私有暫存器)
5. [PTP 暫存器組（Page 0xe40–0xe44，VS only）](#5-ptp-暫存器組page-0xe400xe44vs-only)
6. [Fiber 暫存器（獨立空間，0–15）](#6-fiber-暫存器獨立空間015)
7. [SERDES/SGMII 暫存器（0xde1/0xd08/0xdc0）](#7-serdessgmii-暫存器0xde10xd080xdc0)
8. [MMD EEE 暫存器（Device 3/7）](#8-mmd-eee-暫存器device-37)
9. [測試模式與診斷](#9-測試模式與診斷)
10. [上電時序與復位](#10-上電時序與復位)
11. [暫存器位址速查表](#11-暫存器位址速查表)
12. [設定示例（命令可直接貼上）](#12-設定示例命令可直接貼上)

---

## 1. 概述與韌體

### 1.1 晶片定位與四料號

RTL8211FS 是 Realtek "Precision Transceiver"（精密收發器），48-pin QFN，在 8211F 基礎上新增 **SGMII 介面、SerDes、光纖（Fiber）模式**，VS 版新增 **PTP（IEEE 1588 硬體時間戳）與 SyncE**。

| 料號 | 封裝 | 溫度 | PTP/SyncE | 備註 |
|------|------|------|-----------|------|
| RTL8211FS-CG | 48-pin QFN | 商業 | 無 | 標準 |
| RTL8211FSI-CG | 48-pin QFN | 工業級 | 無 | 工業 |
| RTL8211FS-VS-CG | 48-pin QFN | 商業 | **有** | 精密時間 |
| RTL8211FSI-VS-CG | 48-pin QFN | 工業級 | **有** | 工業+精密 |

— 字尾：I=Industrial 工業級，VS=PTP/SyncE 版本，CG=Green 無鉛。
— 工作模式（CFG_MODE[2:0]）：UTP↔RGMII、UTP↔SGMII、SGMII(PHY)↔RGMII(MAC)、SGMII(MAC)↔RGMII(PHY)、Fiber↔RGMII、UTP↔RGMII（媒體自動檢測）、UTP↔Fiber（媒體轉換）。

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

— FS 有獨立 PHY ID（datasheet 內 PHYID 暫存器，model/revision 欄位），具體值以 datasheet Rev 1.3 為準；其編碼沿用 Realtek OUI 0x001c 體系。
— 注意：v6.18 主線驅動未對 FS 做獨立 EXACT 匹配，廠商一般提供專用驅動或在更新核心中支援。

---

## 2. 管理介面與設定方式

### 2.1 C22 管理幀

| 欄位 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 長度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 讀 | 01 | 10 | 位址 | 位址 | Z0 | 資料 |
| 寫 | 01 | 01 | 位址 | 位址 | 10 | 資料 |

### 2.2 單級分頁機制

透過 **reg31（PAGSR）bit11:0** 切換頁（實際 8 bit 頁號），預設頁 `0xa42`。訪問標準暫存器 0–15 時 reg31 寫 0 或 0xa42。

| 頁 | 用途 |
|------|------|
| 0x00 / 0xa42 | 標準暫存器 0–15；0xa42 含 INER(reg18) |
| 0xa43 | PHYCR1/PHYCR2/PHYSR/INSR/PAGSR |
| 0xa46 | PHYSCR |
| 0xd04 | LCR、EEELCR、FLCR（LED） |
| 0xd08 | MIICR + SGMII ANAR/ANARSEL |
| 0xd40 | INTBCR |
| 0xdc0 | SGMII ANLPAR |
| 0xde1 | SERDES INER/INSR |
| 0xe40–0xe44 | PTP（VS only） |

### 2.3 MMD 間接訪問

reg13 MACR（Function bit15:14 + DEVAD bit4:0）+ reg14 MAADR，訪問 MMD Device 3/7。Function：00=位址，01=資料無自增，10=讀寫自增，11=僅寫自增。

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

## 3. UTP 標準暫存器（Page 0，0–15）

### 3.1 Register 0 — BMCR（Table 25）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1=軟復位，自清除 |
| 14 | Loopback | RW | 0 | 1=PCS 回路 |
| 13 | Speed[0] | RW | 0 | 速率低位 |
| 12 | ANE | RW | 1 | 1=自動協商使能 |
| 11 | PWD | RW | 0 | 1=斷電 |
| 10 | Isolate | RW | 0 | 1=隔離 |
| 9 | Restart_AN | RW/SC | 0 | 1=重啟協商 |
| 8 | Duplex | RW | 0 | 1=全雙工 |
| 7 | Collision Test | RW | 0 | 碰撞測試 |
| 6 | Speed[1] | RW | 1 | 速率高位 |
| 5 | Uni-directional enable | RW | 0 | 單向傳送 |
| 4:0 | RSVD | RO | 00000 | 保留 |

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000
```

### 3.2 Register 1 — BMSR（Table 26）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | 恆 0 |
| 14 | 100TX(full) | RO | 1 | 100TX 全雙工能力 |
| 13 | 100TX(half) | RO | 1 | 100TX 半雙工能力 |
| 12 | 10(full) | RO | 1 | 10 全雙工能力 |
| 11 | 10(half) | RO | 1 | 10 半雙工能力 |
| 10 | 10Base-T2(full) | RO | 0 | 恆 0 |
| 9 | 10Base-T2(half) | RO | 0 | 恆 0 |
| 8 | Ext Status | RO | 1 | 支援 reg15 |
| 7 | Uni-directional ability | RO | 0 | 單向能力 |
| 6 | Preamble Suppression | RO | 0 | 前導抑制 |
| 5 | AN Complete | RO | 0 | 協商完成 |
| 4 | Remote Fault | RC/LH | 0 | 遠端故障 |
| 3 | AN Ability | RO | 1 | 協商能力 |
| 2 | Link Status | RO | 0 | 鏈路，讀兩次確認 |
| 1 | Jabber Detect | RC/LH | 0 | Jabber |
| 0 | Extended Capability | RO | 1 | 恆 1 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（Table 27）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI_MSB | RO | 0x001c | OUI bit3:18 |

### 3.4 Register 3 — PHYID2（Table 28）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI bit19:24 |
| 9:4 | Model Number | RO | — | 型號編號 |
| 3:0 | Revision Number | RO | — | 版本號 |

### 3.5 Register 4 — ANAR（Table 29）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NextPage | RW | 0 | 下一頁 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Remote Fault | RW | 0 | 遠端故障 |
| 12 | RSVD | RO | 0 | 保留 |
| 11 | Asymmetric PAUSE | RW | 0 | 非對稱 PAUSE |
| 10 | PAUSE | RW | 0 | PAUSE |
| 9 | T4 | RO | 0 | 恆 0 |
| 8 | 100TX(Full) | RW | 1 | 100TX 全雙工 |
| 7 | 100TX(Half) | RW | 1 | 100TX 半雙工 |
| 6 | 10(Full) | RW | 1 | 10 全雙工 |
| 5 | 10(Half) | RW | 1 | 10 半雙工 |
| 4:0 | Selector Field | RO | 00001 | IEEE 802.3 |

### 3.6 Register 5 — ANLPAR（Table 30）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 對端 Next Page |
| 14 | ACK | RO | 0 | 對端確認 |
| 13 | Remote Fault | RO | 0 | 對端遠端故障 |
| 12 | RSVD | RO | 0 | 保留 |
| 11:5 | Technology Ability | RO | 0000000 | 對端能力 |
| 4:0 | Selector Field | RO | 00000 | 對端選擇子 |

### 3.7 Register 6 — ANER（Table 31）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:7 | RSVD | RO | — | 保留 |
| 6 | RX NP location ability | RO | 1 | 下一頁儲存位置 |
| 5 | RX NP location | RO | 1 | 1=對端下一頁存 reg8 |
| 4 | Parallel Detection Fault | RC/LH | 0 | 並行檢測故障 |
| 3 | LP Next Page Able | RO | 0 | 對端 Next Page |
| 2 | Local Next Page Able | RO | 1 | 本端 Next Page |
| 1 | Page Received | RC/LH | 0 | 收到新 LCW |
| 0 | LP AN capable | RO | 0 | 對端協商能力 |

### 3.8 Register 7 — ANNPTR（Table 32）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 還有更多頁 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Message Page | RW | 1 | 1=訊息頁 |
| 12 | Acknowledge 2 | RW | 0 | 遵守訊息 |
| 11 | Toggle | RO | 0 | Toggle |
| 10:0 | Message Field | RW | 0x001 | 訊息內容 |

### 3.9 Register 8 — ANNPRR（Table 33）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 對端 bit15 |
| 14 | Acknowledge | RO | 0 | 對端 bit14 |
| 13 | Message Page | RO | 0 | 對端 bit13 |
| 12 | Acknowledge 2 | RO | 0 | 對端 bit12 |
| 11 | Toggle | RO | 0 | 對端 bit11 |
| 10:0 | Message Field | RO | 0x00 | 對端 bit10:0 |

### 3.10 Register 9 — GBCR（Table 34）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Test Mode | RW | 000 | 測試模式 |
| 12 | MS Manual Enable | RW | 0 | 手動主從 |
| 11 | MS Config Value | RW | 0 | 1=MASTER |
| 10 | Port Type | RW | 0 | 1=優選 MASTER |
| 9 | 1000T Full Duplex | RW | 1 | 1000T 全雙工 |
| 8 | RSVD | RW | 0 | 保留 |
| 7:0 | RSVD | RO | 0 | 保留 |

### 3.11 Register 10 — GBSR（Table 35）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | MS Config Fault | RO/LH | 0 | 主從故障 |
| 14 | MS Resolution | RO | 0 | 1=MASTER |
| 13 | Local Receiver Status | RO | 0 | 本地接收器 |
| 12 | Remote Receiver Status | RO | 0 | 對端接收器 |
| 11 | LP 1000T FD | RO | 0 | 對端 1000T 全雙工 |
| 10 | LP 1000T HD | RO | 0 | 對端 1000T 半雙工 |
| 9:8 | RSVD | RO | 00 | 保留 |
| 7:0 | Idle Error Count | RO/RC | 0x00 | Idle 錯誤計數 |

### 3.12 Register 13 — MACR（Table 36）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00 位址，01 資料，10 自增，11 僅寫自增 |
| 13:5 | RSVD | RO | 000000000 | 保留 |
| 4:0 | DEVAD | WO | 00000 | MMD 裝置位址 |

### 3.13 Register 14 — MAADR（Table 37）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | 位址/資料 |

### 3.14 Register 15 — GBESR（Table 38）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 1000X FD | RO | 0 | 1000X 全雙工 |
| 14 | 1000X HD | RO | 0 | 1000X 半雙工 |
| 13 | 1000T FD | RO | 1 | 1000T 全雙工 |
| 12 | 1000T HD | RO | 1 | 1000T 半雙工 |
| 11:0 | RSVD | RO | 0x000 | 保留 |

---

## 4. UTP 分頁私有暫存器

### 4.1 Page 0xa42 Register 18 — INER（Table 39）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | — | 保留 |
| 10 | Jabber Interrupt | RW | 0 | Jabber |
| 9 | ALDPS State Change | RW | 0 | ALDPS 狀態 |
| 8 | RSVD | RO | 0 | 保留 |
| 7 | PME (WOL) | RW | 0 | WOL/PME |
| 6 | RSVD | RO | 0 | 保留 |
| 5 | PHY Register Accessible | RW | 1 | 暫存器可訪問 |
| 4 | Link Status Change | RW | 0 | 鏈路變化 |
| 3 | AN Completed | RW | 0 | 協商完成 |
| 2 | Page Received | RW | 0 | 收到頁 |
| 1 | RSVD | RO | 0 | 保留 |
| 0 | AN Error | RW | 0 | 協商錯誤 |

```bash
mdio eth1 write 0x1f 0x0a42
mdio eth1 read 0x12
mdio eth1 write 0x1f 0x0000
```

### 4.2 Page 0xa43 Register 24 — PHYCR1（Table 40）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 13 | PHYAD_0 Enable | RW | 1 | 響應位址 0 |
| 12 | ALDPS XTAL-OFF | RW | 0 | 省電關 XTAL |
| 9 | MDI Manual Enable | RW | 0 | 手動 MDI |
| 8 | MDI Mode | RW | 1 | 1=MDI，0=MDIX |
| 7 | TX CRS Enable | RW | 0 | 傳送斷言 CRS |
| 6 | PHYAD Non-zero Detect | RW | 0 | 鎖存非零位址 |
| 4 | Preamble Check | RW | 1 | 檢查前導 |
| 3 | Jabber Detection | RW | 1 | Jabber 檢測 |
| 2 | ALDPS Enable | RW | 0 | Link Down 省電 |
| 1 | ALDPS PLL-OFF | RW | 0 | 省電關 PLL |

### 4.3 Page 0xa43 Register 25 — PHYCR2（Table 41）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 13:12 | CLKOUT SSC Capability | RW | 00 | 11=CLKOUT 帶 SSC |
| 11 | CLKOUT Frequency | RW | 1 | 1=125MHz，0=25MHz |
| 7 | CLKOUT SSC Enable | RW | 0 | CLKOUT 擴頻 |
| 6 | RSVD | RO | 1 | 保留 |
| 5 | PHY-mode EEE | RW | 1 | PHY 模式 EEE |
| 3 | SYSCLK SSC Enable | RW | 0 | 系統時脈擴頻 |
| 1 | RXC Enable | RW | 1 | RXC 輸出 |
| 0 | CLKOUT Enable | RW | 1 | CLKOUT 輸出 |

### 4.4 Page 0xa43 Register 26 — PHYSR（Table 42）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 14 | ALDPS State | RO | 0 | 省電狀態 |
| 13 | MDI Plug | RO | 0 | 網線插入 |
| 12 | NWay Enable | RO | 1 | 協商使能 |
| 11 | Master Mode | RO | 0 | 1=Master |
| 8 | EEE capability | RO | 0 | 當前速率 EEE |
| 7 | Rxflow | RO | 0 | Rx 流控 |
| 6 | Txflow | RO | 0 | Tx 流控 |
| 5:4 | Speed | RO | 00 | 10=1000，01=100，00=10 |
| 3 | Duplex | RO | 0 | 1=全雙工 |
| 2 | Link (Real Time) | RO | 0 | 實時鏈路 |
| 1 | MDI Crossover | RO | 1 | 1=MDI |
| 0 | Jabber | RO | 0 | 實時 Jabber |

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x1a
mdio eth1 write 0x1f 0x0000
```

### 4.5 Page 0xa43 Register 29 — INSR（Table 43）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 10 | Jabber | RO/RC | 0 | Jabber |
| 9 | ALDPS State Change | RO/RC | 0 | 省電變化 |
| 7 | PME (WOL) | RO/RC | 0 | WOL 事件 |
| 5 | PHY Register Accessible | RO/RC | 0 | 可訪問 |
| 4 | Link Status Change | RO/RC | 0 | 鏈路變化 |
| 3 | AN Completed | RO/RC | 0 | 協商完成 |
| 2 | Page Received | RO/RC | 0 | 收到 LCW |
| 0 | AN Error | RO/RC | 0 | 協商錯誤 |

### 4.6 Page 0xa43 Register 31 — PAGSR（Table 44）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0000 | 保留 |
| 11:0 | PageSel | RW | 0xa42 | 頁選擇 |

### 4.7 Page 0xa46 Register 20 — PHYSCR（Table 45）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 1 | PHY Special Config Done | RW | 0 | 特殊設定完成 |
| 其餘 | RSVD | RO | — | 保留 |

### 4.8 Page 0xd04 — LED 暫存器（LCR/EEELCR/FLCR）

LCR（reg16，Table 46）：bit15 LED_MODE，bit14/13/11/10 LED2 活動/1000/100/10，bit9/8/6/5 LED1，bit4/3/1/0 LED0，每個 LED 有 ACT 與 LINK1000/100/10 位。

EEELCR（reg17，Table 47）：bit3/2/1 分別使能 LED2/1/0 的 EEE 指示，預設全 1。

FLCR（reg18，Table 48，Fiber LED）：bit15/13/12/10 對應 LED2/1/0 的 Common Mode 與 Media Select，bit14/11/8 為 Media Select（0=UTP 狀態，1=SERDES 狀態）。

```bash
mdio eth1 write 0x1f 0x0d04
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x0000
```

### 4.9 Page 0xd08 Register 21 — MIICR（Table 49）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 6 | RGMII In-band CRS | RW | 0 | in-band CRS |
| 其餘 | RSVD | RO | — | 保留 |

### 4.10 Page 0xd40 Register 22 — INTBCR（Table 50）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 5 | INTB/PMEB Selection | RW | 0 | 1=PMEB，0=INTB |
| 其餘 | RSVD | RO | — | 保留 |

---

## 5. PTP 暫存器組（Page 0xe40–0xe44，VS only）

僅 RTL8211FS-VS / FSI-VS 有。所有 PTP 暫存器改完後需寫 reg0 bit15 軟復位才生效。

### 5.1 Page 0xe40 — PTP 總控與中斷

**PTP_CTL（reg0x10，Table 51）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 0 | PTP_Enable | RW | 1 | 1=PTP 使能，改後需軟復位 |

**PTP_INER（reg0x11，Table 52）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 3 | Tx Timestamp Interrupt | RW | 0 | 傳送時間戳就緒 |
| 2 | Rx Timestamp Interrupt | RW | 0 | 接收時間戳就緒 |
| 1 | TrigGen Interrupt | RW | 0 | 觸發產生完成 |
| 0 | EventCap Interrupt | RW | 0 | 事件捕獲就緒 |

**PTP_INSR（reg0x12，Table 53）**：bit3/2/1/0 對應上述中斷狀態，RO/RC，預設 0。

**SYNCE_CTL（reg0x13，Table 54）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 0 | SyncE Enable | RW | 0 | 1=SyncE 使能，改後需軟復位 |

### 5.2 Page 0xe41 — 時脈設定與本地時間

**PTP_CLK_CFG（reg0x10，Table 55）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 16:6:5 | ptp_clkin_freq_sel | RW | 0 | 00=125MHz，01=10MHz，10=25MHz |
| 4 | ptp_clkin_en | RW | 0 | 1=GPIO0 作 PTP CLKIN |
| 3:1 | ptp_clkadj_mod | RW | 0 | 時脈調整模式，見下 |
| 0 | ptp_clkadj_mod_set | RW/SC | 0 | 1=啟用所選調整模式 |

ptp_clkadj_mod：000 無功能，001 Direct Write（直接寫本地時間），010 Direct Read，011 Increment Step，100 Decrement Step，101 Rate Adjustment（速率調整，A2 補碼），110 Rate Read，111 Rate Write。

**時間設定暫存器（寫本地時間/調整量）**

| 暫存器 | 位址 | 欄位 | 描述 |
|------|:---:|------|------|
| PTP_CFG_NS_LO | 0x11 | ns[15:0] | 納秒低 16 位 |
| PTP_CFG_NS_HI | 0x12 | ns[29:16]，bit24 符號 | 納秒高位，bit24=1 高速率 |
| PTP_CFG_S_LO | 0x13 | s[15:0] | 秒低 16 位 |
| PTP_CFG_S_MI | 0x14 | s[31:16] | 秒中 16 位 |
| PTP_CFG_S_HI | 0x15 | s[47:32] | 秒高 16 位 |

### 5.3 Page 0xe42 — TAI 應用介面與觸發

**PTP_TAI_CFG（reg0x10，Table 61）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 9:8 | trig_mod_sel | RW | 00 | 00 單上升沿，01 單下降沿，10 單脈衝，11 週期脈衝 |
| 7 | trig_iflate | RW | 0 | 允許早於當前時間的立即觸發 |
| 6 | evnt_rf_det | RW | 0 | 事件捕獲 0=上升沿，1=下降沿 |
| 5 | evnt_overwr_en | RW | 1 | 事件時間戳覆蓋 |
| 4:3 | tai_gpio_num | RW | 00 | GPIO 編號 |
| 2:1 | tai_func_sel | RW | 00 | 00 禁用，01 觸發，10 事件捕獲，11 時間讀寫 |
| 0 | tai_cfg_set | RW/SC | 0 | 1=啟用 TAI 設定 |

**PTP_TRIG_CFG（reg0x11，Table 62）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 13:12 | pulse_dc | RW | 00 | 佔空比：00 0%，01 25%，10 50%，11 75% |
| 11:10 | pulse_amt_unit | RW | 00 | 00 納秒，01 微秒，10 毫秒，11 秒 |
| 9:0 | pulse_amt | RW | 0 | 週期/脈寬，須 >0 |

**PTP_TAI_STA（reg0x12，Table 63）**：bit15/14/13/12 反映 GPIO0 功能/使能/通知/錯誤，bit11–8 反映 GPIO1。

**TAI 時間戳（reg0x13–0x16）**：TAI_TS_NS_LO/HI、TAI_TS_S_LO/HI，欄位同本地時間。

### 5.4 Page 0xe43 — 收發時間戳狀態

**PTP_TRX_TS_STA（reg0x10，Table 68/69）**

| Bit | 名稱 | 型別 | 描述 |
|:---:|------|:---:|------|
| 15 | txts_sync_rdy | RO | Sync 傳送時間戳就緒 |
| 14 | txts_dlyreq_rdy | RO | Delay_Request 傳送 |
| 13 | txts_pdlyreq_rdy | RO | PDelay_Request 傳送 |
| 12 | txts_pdlyrsp_rdy | RO | PDelay_Response 傳送 |
| 11 | rts_sync_rdy | RO | Sync 接收 |
| 10 | rts_dlyreq_rdy | RO | Delay_Request 接收 |
| 9 | rts_pdlyreq_rdy | RO | PDelay_Request 接收 |
| 8 | rts_pdlyrsp_rdy | RO | PDelay_Response 接收 |
| 4 | trxts_overwr_en | RW | 時間戳覆蓋使能 |
| 3:2 | trxts_msgtype_sel | RW | 00 Sync，01 Delay_Req，10 PDelay_Req，11 PDelay_Rsp |
| 1 | trxts_sel | RW | 0=Tx，1=Rx |
| 0 | trxts_rd | RW/SC | 1=發起時間戳讀 |

### 5.5 Page 0xe44 — 收發時間戳資料

| 暫存器 | 位址 | 欄位 |
|------|:---:|------|
| PTP_TRX_TS_INFO | 0x10 | transspec(bit15:12)、msgtype(11:8)、ptpver(3:0) |
| PTP_TRX_TS_SH | 0x11 | 源埠 Hash（srcash） |
| PTP_TRX_TS_SID | 0x12 | 序列號 seqid |
| PTP_TRX_TS_NS_LO/HI | 0x13/0x14 | 納秒 [15:0]/[29:16] |
| PTP_TRX_TS_S_LO/MI/HI | 0x15/0x16/0x17 | 秒 [15:0]/[31:16]/[47:32] |

讀取流程：先在 0xe43 選 msgtype/Tx-Rx 並寫 trxts_rd=1，再到 0xe44 依次讀 info/seqid/ns/s 拼出完整時間戳。

---

## 6. Fiber 暫存器（獨立空間，0–15）

僅當 MDI 選為 Fiber 模式有效。與 UTP 暫存器獨立編址。

### 6.1 Fiber BMCR（reg0，Table 83）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 軟復位 |
| 14 | Loopback | RW | 0 | 回路 |
| 12 | ANE | RW | 0 | 100Base-FX 無協商，須 0 |
| 11 | PWD | RW | 0 | 斷電 |
| 9 | Restart_AN | RW/SC | 0 | 重啟 |
| 8 | Duplex | RW | 0 | 雙工 |
| 6 | Speed[1] | RW | 1 | 速率位 |
| 5 | Uni-directional | RW | 0 | 單向傳送 |

### 6.2 Fiber BMSR（reg1，Table 84）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 14 | 100Base-FX(Full) | RO | 0 | 100FX 全雙工 |
| 13 | 100Base-FX(Half) | RO | 0 | 100FX 半雙工 |
| 8 | Extended Status | RO | 1 | 恆 1 |
| 5 | AN Complete | RO | 0 | 協商完成 |
| 4 | Remote Fault | RC/LH | 0 | 遠端故障 |
| 3 | AN Ability | RO | 1 | 協商能力 |
| 2 | Link Status | RO | 0 | 鏈路 |
| 1 | Jabber | RC/LH | 0 | Jabber |
| 0 | Extended Capability | RO | 1 | 恆 1 |

### 6.3 1000Base-X 協商暫存器

**1000Base-X ANAR（reg4，Table 85）**：bit15 Next Page，bit13:12 Remote Fault（00 Link OK，01 Link Failure，10 Off Line，11 AN Error），bit8:7 PAUSE（00 無，01 對稱，10 非對稱，11 都支援），bit6 Half Duplex，bit5 Full Duplex（預設 1）。

**1000Base-X ANLPAR（reg5，Table 86）**：bit15 Next Page，bit14 ACK，bit13:12 Remote Fault，bit8:7 PAUSE，bit6 Half，bit5 Full。

**Fiber ESR（reg0x0f，Table 87）**：bit15 1000X FD（預設 1），bit14 1000X HD（預設 0）。

---

## 7. SERDES/SGMII 暫存器（0xde1/0xd08/0xdc0）

### 7.1 Page 0xde1 — SERDES 中斷

**SERDES INER（reg0x11，Table 88）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 7 | Fiber Speed Changed | RW | 0 | 速率變化 |
| 6 | Fiber Duplex Changed | RW | 0 | 雙工變化 |
| 5 | Fiber/SGMII Signal Detection Changed | RW | 0 | 訊號檢測變化 |
| 4 | Fiber/SGMII Link Status Change | RW | 0 | 鏈路狀態變化 |
| 0 | Fiber/SGMII AN Error | RW | 0 | 協商錯誤 |

**SERDES INSR（reg0x12，Table 89）**：bit7/6/5/4/0 對應狀態，RO/RC。

### 7.2 Page 0xd08 — SGMII 自動協商

**SGMII ANARSEL（reg0x14，Table 90）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 11 | En_Select Link Info | RW | 0 | 1=由暫存器選鏈路資訊 |
| 10 | RSVD | RO | 0 | 保留 |
| 9:8 | Select Link Info | RW | 00 | 01=SGMII ANAR |

**SGMII ANAR（reg0x10，Table 91）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 3 | Link Status | RW | 0 | 1=鏈路 |
| 2 | Duplex | RW | 0 | 1=全雙工 |
| 1:0 | Speed | RW | 00 | 00=10M，01=100M，10=1000M |

### 7.3 Page 0xdc0 — SGMII 對端能力

**SGMII ANLPAR（reg0x15，Table 92）**

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Link Status | RO | 0 | 1=鏈路 |
| 12 | Duplex | RO | 0 | 1=全雙工 |
| 11:10 | Speed | RO | 00 | 00=10M，01=100M，10=1000M |

---

## 8. MMD EEE 暫存器（Device 3/7）

### 8.1 MMD 對映（Table 22）

| Device | Offset | 訪問 | 名稱 |
|:---:|:---:|:---:|------|
| 3 | 0x00 | RW | PC1R |
| 3 | 0x01 | RO/LH | PS1R |
| 3 | 0x14 | RO | EEECR |
| 3 | 0x16 | RC | EEEWER |
| 7 | 0x3c | RW | EEEAR |
| 7 | 0x3d | RO | EEELPAR |

### 8.2 MMD3 0x00 — PC1R（Table 77）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 10 | Clock Stop Enable | RW | 0 | 1=收 LPI 停 RXC |

### 8.3 MMD3 0x01 — PS1R（Table 78）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 11 | TX LPI Received | RO/LH | 0 | 傳送 LPI |
| 10 | RX LPI Received | RO/LH | 0 | 接收 LPI |
| 9 | TX LPI Indication | RO | 0 | 正在 TX LPI |
| 8 | RX LPI Indication | RO | 0 | 正在 RX LPI |
| 6 | Clock Stop Capable | RO | 1 | 可停 TXC |

### 8.4 MMD3 0x14 — EEECR（Table 79）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 2 | 1000Base-T EEE | RO | 1 | 1000T EEE |
| 1 | 100Base-TX EEE | RO | 1 | 100TX EEE |

### 8.5 MMD3 0x16 — EEEWER（Table 80）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Wake Error Counter | RC | 0 | 喚醒失敗計數 |

### 8.6 MMD7 0x3c — EEEAR（Table 81）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 2 | 1000Base-T EEE | RW | 1 | 通告 1000T EEE |
| 1 | 100Base-TX EEE | RW | 1 | 通告 100TX EEE |

### 8.7 MMD7 0x3d — EEELPAR（Table 82）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 2 | LP 1000T EEE | RO | 0 | 對端 1000T EEE |
| 1 | LP 100TX EEE | RO | 0 | 對端 100TX EEE |

---

## 9. 測試模式與診斷

### 9.1 回路與隔離

— reg0 bit14 Loopback；bit10 Isolate。
— Fiber 模式有獨立 Fiber BMCR 回路位。

### 9.2 診斷計數與狀態

— reg10 Idle Error Count。
— PHYSR（0xa43）：實時鏈路/速率/雙工/MDI。
— SERDES INSR（0xde1）：光纖側訊號/鏈路/速率變化。
— PTP_TRX_TS_STA（0xe43）：各報文型別時間戳就緒。

### 9.3 完整測試流程

1. 讀 reg2/3 確認身份。
2. 寫 reg9 bit15:13 選測試模式。
3. 示波器量 MDI 或讀 reg10 計數。
4. 寫 reg0 bit15=1 復位恢復。

---

## 10. 上電時序與復位

### 10.1 電源

— 系統供 3.3V/1A，晶片內交換式穩壓器產生 1.0V；RGMII IO 預設 3.3V，支援 2.5/1.8/1.5V。

### 10.2 硬體復位（PHYRSTB）

— 低有效，拉低至少 10ms，再等至少 50ms 內部穩定後才能訪問暫存器。

### 10.3 軟體復位

— reg0 bit15=1 自清除；PTP/SyncE/CLK 設定改動後必須軟復位才生效。

---

## 11. 暫存器位址速查表

### 11.1 UTP 標準（Page 0）

| 位址 | 縮寫 | 名稱 |
|------|------|------|
| 0x00 | BMCR | 基本控制 |
| 0x01 | BMSR | 基本狀態 |
| 0x02/0x03 | PHYID1/2 | ID |
| 0x04 | ANAR | 協商通告 |
| 0x05 | ANLPAR | 對端能力 |
| 0x06 | ANER | 協商擴充 |
| 0x07/0x08 | ANNPTR/ANNPRR | 下一頁 |
| 0x09 | GBCR | 千兆控制 |
| 0x0A | GBSR | 千兆狀態 |
| 0x0D/0x0E | MACR/MAADR | MMD 間接 |
| 0x0F | GBESR | 擴充狀態 |

### 11.2 UTP 分頁

| 頁 | 位址 | 名稱 |
|------|------|------|
| 0xa42 | 0x12 | INER |
| 0xa43 | 0x18/0x19/0x1a/0x1d/0x1f | PHYCR1/2/PHYSR/INSR/PAGSR |
| 0xa46 | 0x14 | PHYSCR |
| 0xd04 | 0x10/0x11/0x12 | LCR/EEELCR/FLCR |
| 0xd08 | 0x15 | MIICR |
| 0xd40 | 0x16 | INTBCR |

### 11.3 PTP（VS）

| 頁 | 內容 |
|------|------|
| 0xe40 | PTP_CTL/INER/INSR/SYNCE_CTL |
| 0xe41 | CLK_CFG + 時間設定 |
| 0xe42 | TAI_CFG/TRIG_CFG/TAI_STA + TAI 時間戳 |
| 0xe43 | TRX_TS_STA |
| 0xe44 | TRX_TS INFO/SH/SID/NS/S |

### 11.4 Fiber / SERDES

| 空間 | 位址 | 名稱 |
|------|------|------|
| Fiber | 0/1/4/5/0x0f | BMCR/BMSR/ANAR/ANLPAR/ESR |
| 0xde1 | 0x11/0x12 | SERDES INER/INSR |
| 0xd08 | 0x10/0x14 | SGMII ANAR/ANARSEL |
| 0xdc0 | 0x15 | SGMII ANLPAR |

---

## 12. 設定示例（命令可直接貼上）

### 12.1 確認身份

```bash
mdio eth1 read 0x02
mdio eth1 read 0x03
```

### 12.2 自動協商（通告全部）

```bash
mdio eth1 write 0x04 0x00e1
mdio eth1 write 0x09 0x0200
mdio eth1 write 0x00 0x1300
mdio eth1 read 0x01
```

### 12.3 強制 100M 全雙工

```bash
mdio eth1 write 0x00 0x2100
```

### 12.4 使能 PTP（VS）

```bash
mdio eth1 write 0x1f 0x0e40
mdio eth1 write 0x10 0x0001    # PTP_Enable
mdio eth1 write 0x1f 0x0000
mdio eth1 write 0x00 0x8000    # 軟復位生效
```

### 12.5 讀接收 Sync 時間戳

```bash
mdio eth1 write 0x1f 0x0e43
mdio eth1 write 0x10 0x0002    # Rx + Sync
mdio eth1 write 0x10 0x0003    # trxts_rd=1
mdio eth1 write 0x1f 0x0e44
mdio eth1 read 0x13            # ns low
mdio eth1 read 0x15            # s low
mdio eth1 write 0x1f 0x0000
```

### 12.6 軟復位

```bash
mdio eth1 write 0x00 0x8000
```
