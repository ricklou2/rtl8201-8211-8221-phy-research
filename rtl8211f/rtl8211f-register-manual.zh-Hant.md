> [English](rtl8211f-register-manual.en.md) · [简体中文](rtl8211f-register-manual.md) · [**繁體中文**](rtl8211f-register-manual.zh-Hant.md)

## 目錄

1. [概述與韌體](#1-概述與韌體)
2. [管理介面與設定方式](#2-管理介面與設定方式)
3. [Page 0 標準暫存器（0–15）](#3-page-0-標準暫存器015)
4. [Page 0xa42 / 0xa43 核心私有暫存器](#4-page-0xa42--0xa43-核心私有暫存器)
5. [其他分頁暫存器（0xa46 / 0xd04 / 0xd08 / 0xd40）](#5-其他分頁暫存器0xa46--0xd04--0xd08--0xd40)
6. [WOL 暫存器組（驅動 0xd8a / 0xd8c，datasheet 未公開 bit 表）](#6-wol-暫存器組驅動-0xd8a--0xd8cdatasheet-未公開-bit-表)
7. [MMD EEE 暫存器（Device 3/7）](#7-mmd-eee-暫存器device-37)
8. [測試模式與診斷](#8-測試模式與診斷)
9. [上電時序與復位](#9-上電時序與復位)
10. [暫存器位址速查表](#10-暫存器位址速查表)
11. [設定示例（命令可直接貼上）](#11-設定示例命令可直接貼上)

---

## 1. 概述與韌體

### 1.1 晶片定位與變體

RTL8211F 是 Realtek 千兆 PHY，55nm 製程，40-pin QFN，整合 10/100/1000M，支援 RGMII、自動協商、auto-MDIX、EEE、WOL、中斷。

| 料號 | 供電方式 | 溫度 | 備註 |
|------|----------|------|------|
| RTL8211F-CG | 晶片內交換式穩壓器 | 商業 | 標準 |
| RTL8211FD-CG | LDO 線性供電 | 商業 | 低噪聲 |
| RTL8211FI-CG | 交換式穩壓器 | 工業級 | 工業 |
| RTL8211FDI-CG | LDO | 工業級 | 工業低噪聲 |
| RTL8211F-VD | — | 商業 | 獨立 PHY ID，**缺 PHYCR2** |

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

| 料號 | reg2 | reg3 | 拼接 |
|------|------|------|------|
| F/FD/FI/FDI | `0x001c` | `0xc916` | **`0x001cc916`** |
| F-VD | `0x001c` | `0xc878` | **`0x001cc878`** |

reg3（916）內部：bit15:10 OUI_LSB=`110010`，bit9:4 Model=`010001`，bit3:0 Revision=`0110`。

— 主線驅動：`PHY_ID_MATCH_EXACT(0x001cc916)` 與 `PHY_ID_MATCH_EXACT(0x001cc878)`。
— F-VD：`priv->has_phycr2 = !(phy_id == 0x001cc878)`，F-VD 無 PHYCR2，訪問前判斷 `if (!priv->has_phycr2) return;`。

---

## 2. 管理介面與設定方式

### 2.1 C22 管理幀

| 欄位 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 長度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 讀 | 01 | 10 | 位址 | 位址 | Z0 | 資料 |
| 寫 | 01 | 01 | 位址 | 位址 | 10 | 資料 |

### 2.2 單級分頁機制（關鍵）

本晶片透過 **reg31（PAGSR）bit11:0** 切換頁（實際有效位為 8 bit 頁號），預設頁 `0xa42`。訪問 IEEE 標準暫存器 0–15 時，reg31 寫 0 或 0xa42。

datasheet 暫存器對映涉及的主要頁：

| 頁 | 用途 |
|------|------|
| 0x00 / 0xa42 | 標準暫存器 0–15；0xa42 還含 INER(reg18) |
| 0xa43 | PHYCR1/PHYCR2/PHYSR/INSR/PAGSR |
| 0xa46 | PHYSCR |
| 0xd04 | LCR、EEELCR（LED） |
| 0xd08 | MIICR（含驅動 TXCR/RXCR，RGMII 延遲） |
| 0xd40 | INTBCR |
| 0xd8a / 0xd8c | WOL 事件/實體位址（驅動使用，datasheet 未公開 bit 表） |

切頁方法：寫 reg31 = 目標頁，再讀寫該頁暫存器；結束寫回 0xa42 或 0。

### 2.3 MMD 間接訪問

— reg13 MACR（Function bit15:14 + DEVAD bit4:0）+ reg14 MAADR（16 bit），訪問 MMD Device 3/7 的 EEE 暫存器。
— Function：00=位址，01=資料無自增，10=讀寫自增，11=僅寫自增。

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

### 3.1 Register 0 — BMCR（Table 22）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1=PHY 軟復位，reg0/1 恢復預設；自清除 |
| 14 | Loopback | RW | 0 | 1=PCS 回路（RGMII TX 路由到 RX），0=關閉 |
| 13 | Speed[0] | RW | 0 | 速率低位，強制模式配合 bit6 |
| 12 | ANE | RW | 1 | 1=使能自動協商，0=關閉 |
| 11 | PWD | RW | 0 | 1=斷電（僅管理介面與邏輯活），0=正常 |
| 10 | Isolate | RW | 0 | 1=RGMII 隔離（MDC/MDIO 仍活），0=正常 |
| 9 | Restart_AN | RW/SC | 0 | 1=重啟協商，0=正常 |
| 8 | Duplex | RW | 0 | 1=全雙工，0=半雙工；僅強制模式有效 |
| 7 | Collision Test | RW | 0 | 1=碰撞測試，0=正常 |
| 6 | Speed[1] | RW | 1 | 速率高位 |
| 5 | Uni-directional enable | RW | 0 | 1=允許無視鏈路單向傳送，0=僅鏈路建立時傳送 |
| 4:0 | RSVD | RO | 00000 | 保留 |

強制速率（bit6/13）：11/10 保留，01=100M，00=10M。

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000
```

### 3.2 Register 1 — BMSR（Table 23）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | 不支援，恆 0 |
| 14 | 100Base-TX(full) | RO | 1 | 1=能做 100TX 全雙工 |
| 13 | 100Base-TX(half) | RO | 1 | 1=能做 100TX 半雙工 |
| 12 | 10Base-T(full) | RO | 1 | 1=能做 10 全雙工 |
| 11 | 10Base-T(half) | RO | 1 | 1=能做 10 半雙工 |
| 10 | 10Base-T2(full) | RO | 0 | 不支援，恆 0 |
| 9 | 10Base-T2(half) | RO | 0 | 不支援，恆 0 |
| 8 | 1000Base-T Ext Status | RO | 1 | 1=支援 reg15 擴充狀態，恆 1 |
| 7 | Uni-directional ability | RO | 0 | 單向能力 |
| 6 | Preamble Suppression | RO | 0 | 0=預設不接受前導抑制 |
| 5 | Auto-Negotiation Complete | RO | 0 | 1=協商完成（reg5/6/8 有效），0=未完成 |
| 4 | Remote Fault | RC/LH | 0 | 1=遠端故障（讀/復位清零），0=無 |
| 3 | Auto-Negotiation Ability | RO | 1 | 1=能做協商，0=不能 |
| 2 | Link Status | RO | 0 | 1=鏈路建立，0=失敗；需讀兩次確認當前狀態 |
| 1 | Jabber Detect | RC/LH | 0 | 1=檢測到 Jabber，0=未檢測 |
| 0 | Extended Capability | RO | 1 | 1=有擴充能力，恆 1 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（Table 24）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI_MSB | RO | 0x001c | OUI bit3:18，Realtek OUI=0x001cc732 |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2（Table 25）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI bit19:24 |
| 9:4 | Model Number | RO | 010001 | 型號編號 |
| 3:0 | Revision Number | RO | 0110 | 版本號 |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR（Table 26）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NextPage | RW | 0 | 1=需要額外下一頁，0=不需要 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Remote Fault | RW | 0 | 1=置 Remote Fault，0=無 |
| 12 | RSVD | RO | 0 | 保留 |
| 11 | Asymmetric PAUSE | RW | 0 | 1=支援非對稱 PAUSE，0=不支援 |
| 10 | PAUSE | RW | 0 | 1=支援 PAUSE 幀，0=不支援 |
| 9 | 100Base-T4 | RO | 0 | 恆 0 |
| 8 | 100Base-TX(Full) | RW | 1 | 1=通告 100TX 全雙工，0=不通告 |
| 7 | 100Base-TX(Half) | RW | 1 | 1=通告 100TX 半雙工，0=不通告 |
| 6 | 10Base-T(Full) | RW | 1 | 1=通告 10 全雙工，0=不通告 |
| 5 | 10Base-T(Half) | RW | 1 | 1=通告 10 半雙工，0=不通告 |
| 4:0 | Selector Field | RO | 00001 | 00001=IEEE 802.3 |

```bash
mdio eth1 read 0x04
```

### 3.6 Register 5 — ANLPAR（Table 27）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 對端 Next Page |
| 14 | ACK | RO | 0 | 對端確認 |
| 13 | Remote Fault | RO | 0 | 對端遠端故障 |
| 12 | RSVD | RO | 0 | 保留 |
| 11:5 | Technology Ability Field | RO | 0000000 | 對端能力 bit11:5 |
| 4:0 | Selector Field | RO | 00000 | 對端選擇子 |

注：reg5 僅在 reg1 bit5 協商完成後有效。

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER（Table 28）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:7 | RSVD | RO | — | 保留 |
| 6 | RX NP location ability | RO | 1 | 1=接收下一頁儲存位置由 bit6:5 指定 |
| 5 | RX NP location | RO | 1 | 1=對端下一頁存 reg8，0=存 reg5 |
| 4 | Parallel Detection Fault | RC/LH | 0 | 1=並行檢測故障，0=無故障 |
| 3 | Link Partner Next Page Able | RO | 0 | 1=對端支援 Next Page，0=不支援 |
| 2 | Local Next Page Able | RO | 1 | 本端支援 Next Page（恆 1） |
| 1 | Page Received | RC/LH | 0 | 1=收到新 LCW，0=未收到 |
| 0 | Link Partner AN capable | RO | 0 | 1=對端支援協商，0=不支援 |

```bash
mdio eth1 read 0x06
```

### 3.8 Register 7 — ANNPTR（Table 29）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 1=還有更多頁，0=無 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Message Page | RW | 1 | 1=訊息頁，0=非格式頁 |
| 12 | Acknowledge 2 | RW | 0 | 1=本端能遵守訊息，0=不能 |
| 11 | Toggle | RO | 0 | Toggle 位 |
| 10:0 | Message/Unformatted Field | RW | 0x001 | 訊息/非格式內容 |

```bash
mdio eth1 read 0x07
```

### 3.9 Register 8 — ANNPRR（Table 30）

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

### 3.10 Register 9 — GBCR（Table 31）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Test Mode | RW | 000 | 測試模式，見下 |
| 12 | MASTER/SLAVE Manual Enable | RW | 0 | 1=手動主從，0=自動 |
| 11 | MASTER/SLAVE Config Value | RW | 0 | 1=手動 MASTER，0=手動 SLAVE |
| 10 | Port Type | RW | 0 | 1=優選多埠(MASTER)，0=單埠(SLAVE) |
| 9 | 1000Base-T Full Duplex | RW | 1 | 1=通告 1000T 全雙工，0=不通告 |
| 8 | RSVD | RW | 0 | 保留 |
| 7:0 | RSVD | RO | 0 | 保留 |

Test Mode：000 正常；001 測試1 TX Jitter；010 測試2 TX Jitter（MASTER）；011 測試3 TX Jitter（SLAVE）；100 測試4 TX Distortion；101/110/111 保留。

```bash
mdio eth1 read 0x09
```

### 3.11 Register 10 — GBSR（Table 32）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | MASTER/SLAVE Config Fault | RO/LH | 0 | 1=主從設定故障，0=無 |
| 14 | MASTER/SLAVE Config Resolution | RO | 0 | 1=本端 resolve 為 MASTER，0=SLAVE |
| 13 | Local Receiver Status | RO | 0 | 1=本地接收器 OK，0=不 OK |
| 12 | Remote Receiver Status | RO | 0 | 1=對端接收器 OK，0=不 OK |
| 11 | LP 1000Base-T FD Capability | RO | 0 | 1=對端能做 1000T 全雙工，0=不能 |
| 10 | LP 1000Base-T HD Capability | RO | 0 | 1=對端能做 1000T 半雙工，0=不能 |
| 9:8 | RSVD | RO | 00 | 保留 |
| 7:0 | Idle Error Count | RO/RC | 0x00 | Idle 錯誤計數，到 0xff 停止 |

```bash
mdio eth1 read 0x0a
```

### 3.12 Register 13 — MACR（Table 33）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00 位址，01 資料無自增，10 讀寫自增，11 僅寫自增 |
| 13:5 | RSVD | RO | 000000000 | 保留 |
| 4:0 | DEVAD | WO | 00000 | MMD 裝置位址 |

### 3.13 Register 14 — MAADR（Table 34）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | 位址模式=MMD 位址，資料模式=讀寫資料 |

### 3.14 Register 15 — GBESR（Table 35）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 1000Base-X FD | RO | 0 | 1=能做 1000X 全雙工，0=不能 |
| 14 | 1000Base-X HD | RO | 0 | 1=能做 1000X 半雙工，0=不能 |
| 13 | 1000Base-T FD | RO | 1 | 1=能做 1000T 全雙工，0=不能 |
| 12 | 1000Base-T HD | RO | 1 | 1=能做 1000T 半雙工，0=不能 |
| 11:0 | RSVD | RO | 0x000 | 保留 |

---

## 4. Page 0xa42 / 0xa43 核心私有暫存器

### 4.1 Page 0xa42 Register 18 — INER（Interrupt Enable，Table 36）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | — | 保留 |
| 10 | Jabber Interrupt | RW | 0 | 1=使能 Jabber 中斷，0=遮蔽 |
| 9 | ALDPS State Change Interrupt | RW | 0 | 1=使能 ALDPS 狀態變化中斷，0=遮蔽 |
| 8 | RSVD | RO | 0 | 保留 |
| 7 | PME (Power Management Event of WOL) | RW | 0 | 1=使能 WOL/PME 中斷，0=遮蔽 |
| 6 | RSVD | RO | 0 | 保留 |
| 5 | PHY Register Accessible Interrupt | RW | 1 | 1=使能 PHY 暫存器可訪問中斷，0=遮蔽 |
| 4 | Link Status Change Interrupt | RW | 0 | 1=使能鏈路變化中斷，0=遮蔽 |
| 3 | Auto-Negotiation Completed Interrupt | RW | 0 | 1=使能協商完成中斷，0=遮蔽 |
| 2 | Page Received Interrupt | RW | 0 | 1=使能收到頁中斷，0=遮蔽 |
| 1 | RSVD | RO | 0 | 保留 |
| 0 | Auto-Negotiation Error Interrupt | RW | 0 | 1=使能協商錯誤中斷，0=遮蔽 |

注：reg29（INSR）對應位始終反映中斷行為，INER 只遮蔽 INTB 腳位事件。

```bash
mdio eth1 write 0x1f 0x0a42
mdio eth1 read 0x12
mdio eth1 write 0x1f 0x0000
```

### 4.2 Page 0xa43 Register 24 — PHYCR1（PHY Specific Control 1，Table 37）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 24:14 | RSVD | RO | — | 保留 |
| 13 | PHYAD_0 Enable | RW | 1 | 1=響應位址 0（廣播），MDC/MDIO 會響應 |
| 12 | ALDPS XTAL-OFF Enable | RW | 0 | 1=ALDPS 模式關 XTAL（bit2=1 時有效），0=不關 |
| 11:10 | RSVD | RO | 00 | 保留 |
| 9 | MDI Mode Manual Configuration Enable | RW | 0 | 1=手動 MDI 設定，0=自動 |
| 8 | MDI Mode | RW | 1 | 1=MDI，0=MDIX（bit9=1 時有效） |
| 7 | TX CRS Enable | RW | 0 | 1=傳送時斷言 CRS，0=從不斷言 |
| 6 | PHYAD Non-zero Detect | RW | 0 | 1=位址 0 鎖存首個非零 PHYAD，0=不鎖存 |
| 5 | RSVD | RO | 0 | 保留 |
| 4 | Preamble Check Enable | RW | 1 | 1=接收 MDC/MDIO 時檢查前導，0=不檢查 |
| 3 | Jabber Detection Enable | RW | 1 | 1=使能 Jabber 檢測，0=關閉 |
| 2 | ALDPS Enable | RW | 0 | 1=使能 Link Down Power Saving，0=關閉 |
| 1 | ALDPS PLL-OFF Enable | RW | 0 | 1=ALDPS 關 PLL（bit2=1 時），0=不關 |
| 0 | RSVD | RO | 0 | 保留 |

關閉自動交叉並固定 MDI/MDIX：先寫 bit9=1、bit8=1(MDI)/0(MDIX)，再寫 reg0 bit15=1 做 PHY 復位。

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x18
mdio eth1 write 0x1f 0x0000
```

### 4.3 Page 0xa43 Register 25 — PHYCR2（PHY Specific Control 2，Table 38）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 25:14 | RSVD | RO | — | 保留 |
| 13:12 | CLKOUT SSC Capability Select | RW | 00 | 00=普通 CLKOUT，11=CLKOUT 帶 SSC，其他保留 |
| 11 | CLKOUT Frequency Select | RW | 1 | 1=125MHz，0=25MHz |
| 10:8 | RSVD | RO | 000 | 保留 |
| 7 | CLKOUT SSC Enable | RW | 0 | 1=CLKOUT 擴頻時脈使能，0=關閉 |
| 6 | RSVD | RO | 1 | 保留 |
| 5 | PHY-mode EEE Enable | RW | 1 | 1=PHY 模式使能 EEE，0=關閉 |
| 4 | RSVD | RO | 0 | 保留 |
| 3 | SYSCLK SSC Enable | RW | 0 | 1=系統時脈 SSC 使能，0=關閉 |
| 2 | RSVD | RO | 0 | 保留 |
| 1 | RXC Enable | RW | 1 | 1=RXC 時脈輸出使能，0=關閉 |
| 0 | CLKOUT Enable | RW | 1 | 1=CLKOUT 輸出使能，0=關閉 |

注：設定這些位後應發一次 PHY 復位（reg0 bit15=1）。F-VD 無此暫存器。

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x19
mdio eth1 write 0x1f 0x0000
```

### 4.4 Page 0xa43 Register 26 — PHYSR（PHY Specific Status，Table 39）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | RSVD | RO | 0 | 保留 |
| 14 | ALDPS State | RO | 0 | 1=進入 Link Down 省電（3 秒後反映），0=未進入 |
| 13 | MDI Plug | RO | 0 | 1=已插網線，0=未插 |
| 12 | NWay Enable | RO | 1 | 1=自動協商使能，0=關閉 |
| 11 | Master Mode | RO | 0 | 1=主從模式中為 Master，0=Slave |
| 10:9 | RSVD | RO | 00 | 保留 |
| 8 | EEE capability | RO | 0 | 1=本端與對端當前速率都支援 EEE，0=否 |
| 7 | Rxflow Enable | RO | 0 | 1=Rx 流控使能，0=關閉 |
| 6 | Txflow Enable | RO | 0 | 1=Tx 流控使能，0=關閉 |
| 5:4 | Speed | RO | 00 | 11=保留，10=1000M，01=100M，00=10M |
| 3 | Duplex | RO | 0 | 1=全雙工，0=半雙工 |
| 2 | Link (Real Time) | RO | 0 | 1=實時鏈路 OK，0=不 OK |
| 1 | MDI Crossover Status | RO | 1 | 1=MDI，0=MDI 交叉 |
| 0 | Jabber (Real Time) | RO | 0 | 1=實時 Jabber，0=無 |

注：bit11 僅千兆模式有效；bit8 在 10M 時指示裝置 EEE 能力。

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x1a
mdio eth1 write 0x1f 0x0000
```

### 4.5 Page 0xa43 Register 29 — INSR（Interrupt Status，Table 40）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | 00000 | 保留 |
| 10 | Jabber | RO/RC | 0 | 1=檢測到 Jabber，0=未檢測 |
| 9 | ALDPS State Change | RO/RC | 0 | 1=ALDPS 狀態變化，0=未變化 |
| 8 | RSVD | RO | 0 | 保留 |
| 7 | PME (WOL Event) | RO/RC | 0 | 1=WOL 事件發生，0=未發生 |
| 6 | RSVD | RO | 0 | 保留 |
| 5 | PHY Register Accessible | RO/RC | 0 | 1=可透過 MDC/MDIO 訪問，0=不能 |
| 4 | Link Status Change | RO/RC | 0 | 1=鏈路變化，0=未變化 |
| 3 | Auto-Negotiation Completed | RO/RC | 0 | 1=協商完成，0=未完成 |
| 2 | Page Received | RO/RC | 0 | 1=收到新 LCW，0=未收到 |
| 1 | RSVD | RO | 0 | 保留 |
| 0 | Auto-Negotiation Error | RO/RC | 0 | 1=協商錯誤，0=無錯誤 |

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x1d
mdio eth1 write 0x1f 0x0000
```

### 4.6 Page 0xa43 Register 31 — PAGSR（Page Select，Table 41）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0000 | 保留 |
| 11:0 | PageSel | RW | 0xa42 | 頁選擇（HEX） |

---

## 5. 其他分頁暫存器（0xa46 / 0xd04 / 0xd08 / 0xd40）

### 5.1 Page 0xa46 Register 20 — PHYSCR（PHY Special Config，Table 42）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 20:2 | RSVD | RO | — | 保留 |
| 1 | PHY Special Config Done | RW | 0 | 1=指示特殊 PHY 引數設定已完成，0=未完成 |
| 0 | RSVD | RO | 0 | 保留 |

```bash
mdio eth1 write 0x1f 0x0a46
mdio eth1 read 0x14
mdio eth1 write 0x1f 0x0000
```

### 5.2 Page 0xd04 Register 16 — LCR（LED Control，Table 43）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | LED_MODE | RW | 0 | 0=LED 模式 A，1=LED 模式 B |
| 14 | LED2_ACT | RW | 1 | 1=LED2 收發活動指示，0=關閉 |
| 13 | LED2_LINK_1000 | RW | 1 | 1=LED2 指示 1000M，0=關閉 |
| 12 | RSVD | RO | 0 | 保留 |
| 11 | LED2_LINK_100 | RW | 0 | 1=LED2 指示 100M，0=關閉 |
| 10 | LED2_LINK_10 | RW | 0 | 1=LED2 指示 10M，0=關閉 |
| 9 | LED1_ACT | RW | 1 | 1=LED1 收發活動，0=關閉 |
| 8 | LED1_LINK_1000 | RW | 0 | 1=LED1 指示 1000M，0=關閉 |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | LED1_LINK_100 | RW | 1 | 1=LED1 指示 100M，0=關閉 |
| 5 | LED1_LINK_10 | RW | 0 | 1=LED1 指示 10M，0=關閉 |
| 4 | LED0_ACT | RW | 1 | 1=LED0 收發活動，0=關閉 |
| 3 | LED0_LINK_1000 | RW | 0 | 1=LED0 指示 1000M，0=關閉 |
| 2 | RSVD | RO | 0 | 保留 |
| 1 | LED0_LINK_100 | RW | 1 | 1=LED0 指示 100M，0=關閉 |
| 0 | LED0_LINK_10 | RW | 1 | 1=LED0 指示 10M，0=關閉 |

```bash
mdio eth1 write 0x1f 0x0d04
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x0000
```

### 5.3 Page 0xd04 Register 17 — EEELCR（EEE LED Control，Table 44）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 17:4 | RSVD | RO | — | 保留 |
| 3 | LED2 EEE Enable | RW | 1 | 1=LED2 作 EEE 指示，0=關閉 |
| 2 | LED1 EEE Enable | RW | 1 | 1=LED1 作 EEE 指示，0=關閉 |
| 1 | LED0 EEE Enable | RW | 1 | 1=LED0 作 EEE 指示，0=關閉 |
| 0 | RSVD | RO | 0 | 保留 |

### 5.4 Page 0xd08 Register 21 — MIICR（MII Control，Table 45）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 21:7 | RSVD | RO | — | 保留 |
| 6 | RGMII In-band CRS Enable | RW | 0 | 1=在 RGMII RX flow 使能 in-band CRS，0=關閉 |
| 5:0 | RSVD | RO | 000000 | 保留 |

**RGMII 延遲（驅動，同頁 0xd08）：**
— TXCR = reg17（0x11），bit8 `TX_DELAY`：1=TX 內部延遲 2ns，0=不延遲。
— RXCR = reg21（0x15），bit3 `RX_DELAY`：1=RX 內部延遲，0=不延遲。

```bash
mdio eth1 write 0x1f 0x0d08
mdio eth1 read 0x15
mdio eth1 write 0x1f 0x0000
```

### 5.5 Page 0xd40 Register 22 — INTBCR（INTB Pin Control，Table 46）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 22:6 | RSVD | RO | — | 保留 |
| 5 | INTB/PMEB Selection | RW | 0 | 1=腳位 31 作 PMEB，0=作 INTB |
| 4:0 | RSVD | RO | 00000 | 保留 |

```bash
mdio eth1 write 0x1f 0x0d40
mdio eth1 read 0x16
mdio eth1 write 0x1f 0x0000
```

---

## 6. WOL 暫存器組（驅動 0xd8a / 0xd8c，datasheet 未公開 bit 表）

公開 datasheet 暫存器章節未列這兩頁，以下定義全部來自主線驅動 `realtek_main.c` 宏與 `rtl8211f_set_wol()`，不額外推測 bit。

### 6.1 Page 0xd8a — WOL 事件與復位

| 暫存器 | Bit | 名稱 | 描述 |
|:---:|:---:|------|------|
| 16（0x10） | 12 | WOL_EVENT_MAGIC | 1=使能 Magic Packet 匹配，0=關閉 |
| 17（0x11） | 15 | WOL_RG_RSTB | 1=解除 WOL 復位，0=WOL 處於復位 |
| 17（0x11） | 12:0 | WOL_RMSQ | 最大包長設定，驅動寫 `0x1fff` |

### 6.2 Page 0xd8c — 實體位址（Magic Packet 目標 MAC）

| 暫存器 | 名稱 | 內容 |
|:---:|------|------|
| 16（0x10） | PHYSICAL_ADDR_WORD0 | MAC[1]:MAC[0] |
| 17（0x11） | PHYSICAL_ADDR_WORD1 | MAC[3]:MAC[2] |
| 18（0x12） | PHYSICAL_ADDR_WORD2 | MAC[5]:MAC[4] |

### 6.3 驅動設定流程（Magic Packet）

1. 切頁 0xd8c，依次寫 reg16/17/18 = 本機 MAC 三個 WORD。
2. 切頁 0xd8a，寫 reg16 = BIT(12) 使能 Magic 匹配。
3. 寫 reg17 = 0x1fff（最大包長 + bit15 解除 WOL 復位）。
4. 關閉時：reg16 寫 0，並清 reg17 bit15 把 WOL 放回復位。

---

## 7. MMD EEE 暫存器（Device 3/7）

### 7.1 MMD 對映（Table 21）

| Device | Offset | 訪問 | 名稱 |
|:---:|:---:|:---:|------|
| 3 | 0x00 | RW | PC1R（PCS Control 1） |
| 3 | 0x01 | RO/LH | PS1R（PCS Status 1） |
| 3 | 0x14 | RO | EEECR（EEE Capability） |
| 3 | 0x16 | RC | EEEWER（EEE Wake Error） |
| 7 | 0x3c | RW | EEEAR（EEE Advertisement） |
| 7 | 0x3d | RO | EEELPAR（EEE Link Partner Ability） |

### 7.2 MMD3 0x00 — PC1R（Table 47）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RW | 0 | 保留 |
| 10 | Clock Stop Enable | RW | 0 | 1=PHY 收 LPI 時停 RXC，0=RXC 不可停 |
| 9:0 | RSVD | RW | 0 | 保留 |

### 7.3 MMD3 0x01 — PS1R（Table 48）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0 | 保留 |
| 11 | TX LPI Received | RO/LH | 0 | 1=TX PCS 已收 LPI，0=未收 |
| 10 | RX LPI Received | RO/LH | 0 | 1=RX PCS 已收 LPI，0=未收 |
| 9 | TX LPI Indication | RO | 0 | 1=TX PCS 正在收 LPI，0=否 |
| 8 | RX LPI Indication | RO | 0 | 1=RX PCS 正在收 LPI，0=否 |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | Clock Stop Capable | RO | 1 | 1=MAC 可停 TXC 進 LPI，0=不可停 |
| 5:0 | RSVD | RO | 0 | 保留 |

### 7.4 MMD3 0x14 — EEECR（Table 49）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RO | 0 | 保留 |
| 2 | 1000Base-T EEE | RO | 1 | 1=支援 1000T EEE，0=不支援 |
| 1 | 100Base-TX EEE | RO | 1 | 1=支援 100TX EEE，0=不支援 |
| 0 | RSVD | RO | 0 | 保留 |

### 7.5 MMD3 0x16 — EEEWER（Table 50）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | EEE Wake Error Counter | RC | 0 | 喚醒失敗計數，PHY 未在規定時間完成正常喚醒序列時累加 |

### 7.6 MMD7 0x3c — EEEAR（Table 51）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RW | 0 | 保留 |
| 2 | 1000Base-T EEE | RW | 1 | 1=通告 1000T EEE，0=不通告 |
| 1 | 100Base-TX EEE | RW | 1 | 1=通告 100TX EEE，0=不通告 |
| 0 | RSVD | RW | 0 | 保留 |

### 7.7 MMD7 0x3d — EEELPAR（Table 52）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | 保留 |
| 1 | LP 1000Base-T EEE | RO | 0 | 1=對端支援 1000T EEE，0=不支援 |
| 0 | LP 100Base-TX EEE | RO | 0 | 1=對端支援 100TX EEE，0=不支援 |

---

## 8. 測試模式與診斷

### 8.1 回路

— reg0 bit14 Loopback：PCS/RGMII 側回路。
— reg0 bit10 Isolate：隔離 RGMII 但保留 MDC/MDIO。

### 8.2 診斷計數

— reg10 Idle Error Count：千兆 Idle 錯誤。
— reg26 PHYSR：實時鏈路/速率/雙工/MDI 插拔/接收器狀態。
— reg29 INSR：中斷事件鎖存。

### 8.3 完整測試流程

1. 讀 reg2/3 確認身份。
2. 寫 reg9 bit15:13 選測試模式（如 100=TX Distortion）。
3. 用示波器在 MDI 量測波形；或發測試幀後讀 reg10 計數。
4. 結束寫 reg0 bit15=1 軟復位恢復預設。

### 8.4 強制 100M 協商關閉 quirk

驅動 `rtl8211_config_aneg`：100M 且關協商時寫 reg23=0x2138、reg14=0x0260；否則 reg23=0x2108、reg14=0（原廠 quirk，無更多說明）。

---

## 9. 上電時序與復位

### 9.1 電源與穩壓器

— 系統供 3.3V/1A；1.0V 核心由晶片內交換式穩壓器（8211F/I）或 LDO（8211FD/I）產生，REG_OUT/LDO_OUT 只接 DVDD10/AVDD10，不對外供電。
— RGMII IO 標準 3.3V，支援 2.5/1.8/1.5V 降 EMI。

### 9.2 硬體復位（PHYRSTB）

— 低電平有效，完整復位拉低至少 10ms（內部穩壓器 Tgap），再等至少 50ms 內部電路穩定後才能訪問暫存器。
— 復位後所有暫存器恢復預設。

### 9.3 軟體復位

— 寫 reg0 bit15=1，自清除，reg0/1 恢復預設；從斷電恢復時自動重啟協商。

---

## 10. 暫存器位址速查表

### 10.1 Page 0（標準）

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

### 10.2 各分頁

| 頁 | 位址 | 縮寫 | 名稱 |
|------|------|------|------|
| 0xa42 | 0x12 | INER | Interrupt Enable |
| 0xa43 | 0x18 | PHYCR1 | PHY Control 1 |
| 0xa43 | 0x19 | PHYCR2 | PHY Control 2（F-VD 無） |
| 0xa43 | 0x1a | PHYSR | PHY Status |
| 0xa43 | 0x1d | INSR | Interrupt Status |
| 0xa43 | 0x1f | PAGSR | Page Select |
| 0xa46 | 0x14 | PHYSCR | PHY Special Config |
| 0xd04 | 0x10 | LCR | LED Control |
| 0xd04 | 0x11 | EEELCR | EEE LED Control |
| 0xd08 | 0x11 | TXCR | TX Delay（bit8） |
| 0xd08 | 0x15 | RXCR/MIICR | RX Delay（bit3）/ In-band CRS（bit6） |
| 0xd40 | 0x16 | INTBCR | INTB/PMEB Select |
| 0xd8a | 0x10/0x11 | — | WOL Events / RST（驅動） |
| 0xd8c | 0x10–0x12 | — | Physical Address（驅動） |

### 10.3 MMD

| Device | Offset | 名稱 |
|:---:|:---:|------|
| 3 | 0x00/0x01/0x14/0x16 | PC1R/PS1R/EEECR/EEEWER |
| 7 | 0x3c/0x3d | EEEAR/EEELPAR |

---

## 11. 設定示例（命令可直接貼上）

### 11.1 確認身份

```bash
mdio eth1 read 0x02     # 0x001c
mdio eth1 read 0x03     # 0xc916 或 0xc878(F-VD)
```

### 11.2 自動協商（通告全部）

```bash
mdio eth1 write 0x04 0x00e1
mdio eth1 write 0x09 0x0200    # 1000T 全雙工
mdio eth1 write 0x00 0x1300    # AN 使能 + 重啟
mdio eth1 read 0x01            # bit5=1 完成
```

### 11.3 強制 100M 全雙工

```bash
mdio eth1 write 0x00 0x2100    # bit13=1，bit8=1，bit12=0
```

### 11.4 設定 RGMII TX/RX 延遲

```bash
mdio eth1 write 0x1f 0x0d08
mdio eth1 write 0x11 0x0100    # TXCR bit8=1 TX delay
mdio eth1 write 0x15 0x0008    # RXCR bit3=1 RX delay
mdio eth1 write 0x1f 0x0000
```

### 11.5 使能 WOL Magic Packet

```bash
mdio eth1 write 0x1f 0x0d8c
# 以 MAC 00:1c:c9:16:00:01 為例，按 WORD = MAC[2n+1]:MAC[2n] 拼
mdio eth1 write 0x10 0x1c00    # MAC WORD0 = MAC[1]:MAC[0]
mdio eth1 write 0x11 0x16c9    # WORD1 = MAC[3]:MAC[2]
mdio eth1 write 0x12 0x0100    # WORD2 = MAC[5]:MAC[4]
mdio eth1 write 0x1f 0x0d8a
mdio eth1 write 0x10 0x1000    # bit12 MAGIC
mdio eth1 write 0x11 0x9fff    # RMSQ + bit15 解除復位
mdio eth1 write 0x1f 0x0000
```

### 11.6 軟復位

```bash
mdio eth1 write 0x00 0x8000
```
