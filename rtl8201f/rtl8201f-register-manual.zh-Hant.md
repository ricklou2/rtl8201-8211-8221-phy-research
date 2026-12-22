> [English](rtl8201f-register-manual.en.md) · [简体中文](rtl8201f-register-manual.md) · [**繁體中文**](rtl8201f-register-manual.zh-Hant.md)

## 目錄

1. [概述與韌體](#1-概述與韌體)
2. [管理介面與設定方式](#2-管理介面與設定方式)
3. [Page 0 暫存器（標準 + 私有）](#3-page-0-暫存器標準--私有)
4. [Page 4 — EEE 能力暫存器](#4-page-4--eee-能力暫存器)
5. [Page 7 — RMII / 客製 LED / 中斷 / WOL / SSC](#5-page-7--rmii--客製-led--中斷--wol--ssc)
6. [MMD EEE 暫存器（Device 3/7，經 reg13/14 間接）](#6-mmd-eee-暫存器device-37經-reg1314-間接)
7. [測試模式與診斷](#7-測試模式與診斷)
8. [上電時序與復位](#8-上電時序與復位)
9. [暫存器位址速查表](#9-暫存器位址速查表)
10. [設定示例（命令可直接貼上）](#10-設定示例命令可直接貼上)

---

## 1. 概述與韌體

### 1.1 晶片定位與三封裝差異

RTL8201F 系列是 Realtek 百兆 PHY，整合 10Base-T/100Base-TX，支援 auto-MDIX，MII/RMII 雙 MAC 介面。三個料號同 die、同 PHY ID、同一份 datasheet：

| 料號 | 封裝 | LED | co-layout |
|------|------|-----|-----------|
| RTL8201F-VB-CG | 32-pin QFN | 2 | RTL8201E-VC |
| RTL8201FL-VB-CG | 48-pin LQFP | 2 | RTL8201EL |
| RTL8201FN-VB-CG | 48-pin QFN | 3 | RTL8211D-VB / RTL8211E-VB / RTL8201EN |

— 共性：MII/RMII、自動協商、auto-MDIX、自動極性校正、WOL（PMEB）、EEE（802.3az）、中斷、Link Down 省電。
— 時脈：25MHz 外部晶振/OSC，支援 50MHz 外部 OSC 給 MAC；1.1V 核心由晶片內交換式穩壓器產生，外部供 3.3V；0.11µm 製程。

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
| 2（PHYID1） | OUI 第 6–21 bit | `0x001c` |
| 3（PHYID2） | OUI_LSB + Model + Revision | `0xc816` |
| 拼接 32 位 | 完整 PHY ID | **`0x001cc816`** |

reg3 內部編碼：bit15:10 OUI_LSB=`110010`，bit9:4 Model Number=`000001`，bit3:0 Revision=`0110`，拼得 0xC816。

— 主線驅動：`PHY_ID_MATCH_EXACT(0x001cc816)`，名稱 "RTL8201F Fast Ethernet"。

---

## 2. 管理介面與設定方式

### 2.1 C22 管理幀

| 欄位 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 長度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 讀 | 01 | 10 | 位址 | 位址 | Z0 | 資料 |
| 寫 | 01 | 01 | 位址 | 位址 | 10 | 資料 |

— ST=01 為 C22；OP=10 讀、01 寫；資料 16 bit。

### 2.2 分頁機制（關鍵）

本晶片透過 **Register 31（0x1F）PAGE_SEL[7:0]** 切換頁：

| 頁 | 用途 | 關鍵暫存器 |
|----|------|-----------|
| Page 0 | 標準 IEEE + 部分私有 | 0–6 標準、13 MACR、14 MAADR、24 PSMR、28 Fiber/Loopback、30 中斷/SNR、31 PAGE_SEL |
| Page 4 | EEE 能力 | 16 EEE Capability Enable、21 EEE Capability |
| Page 7 | RMII、客製 LED、中斷/WOL、SSC | 16 RMSR、17 客製 LED、18 EEE LED、19 中斷/WOL/LED、20 TX Isolate、24 SSC |

切頁方法：寫 reg31 = 目標頁號，再讀寫該頁內暫存器；訪問完寫回 0。

```bash
mdio eth1 write 0x1f 0x07     # 切到 Page 7
mdio eth1 read  0x10          # 現在讀 Page7 reg16（RMSR）
mdio eth1 write 0x1f 0x00     # 回到 Page 0
```

### 2.3 MMD 間接訪問（C45 over C22）

— Page 0 的 **reg13 MACR（MMD Access Control）** 與 **reg14 MAADR（MMD Access Address Data）** 提供 MMD 訪問，用於 EEE 暫存器（Device 3/7）。
— Function 欄位（reg13 bit15:14）：00=位址模式，01=資料（無自增），10=資料（讀寫均自增），11=資料（僅寫自增）。
— 流程：寫 MACR=00 + DEVAD，寫 MAADR 建立位址；再寫 MACR=01 + DEVAD，透過 MAADR 讀寫資料。

### 2.4 訪問型別

| 縮寫 | 含義 |
|------|------|
| RO | 只讀 |
| RW | 讀寫 |
| RC | 讀後清零 |
| LH | 鎖存高 |
| SC | 自清除 |
| EFUS | 與 EFUSE/strap 相關，寫受限 |
| RW/LI | 帶內部弱上下拉的讀寫位 |

注：RW/EFUS 與 RW/LI 型別在軟復位（reg0 bit15=1）後回到預設值。

---

## 3. Page 0 暫存器（標準 + 私有）

### 3.1 Register 0 — BMCR（Basic Mode Control，Table 11）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1=軟復位，所有暫存器恢復預設；自清除 |
| 14 | Loopback | RW | 0 | 1=使能回路，TXD[3:0] 路由到接收通路 |
| 13 | Speed Selection | RW | 1 | 1=100Mbps，0=10Mbps；協商後反映速率；100Base-FX 下只讀 |
| 12 | Auto Negotiation Enable | RW | 1 | 1=使能 NWay；0=關閉，由 bit13/bit8 決定速率雙工 |
| 11 | Power Down | RW | 0 | 1=斷電（含內部晶振），MDC/MDIO 仍可訪問；0=正常 |
| 10 | Isolate | RW | 0 | 1=電氣隔離 PHY 與 MII/GMII/RGMII/RMII，仍響應 MDC/MDIO |
| 9 | Restart Auto Negotiation | RW/SC | 0 | 1=重啟 NWay；0=正常 |
| 8 | Duplex Mode | RW | 1 | 1=全雙工，0=半雙工；協商後反映雙工 |
| 7 | Collision Test | RW | 0 | 1=碰撞測試，使 COL 在 TXEN 後 512 bit 內斷言 |
| 6 | Speed Selection[1] | RW | 0 | 速率選擇輔助位，配合 bit13 |
| 5:0 | Reserved | — | — | 保留 |

預設值：bit13/12/8=1 → `0x3100`。

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000   # 軟復位
```

### 3.2 Register 1 — BMSR（Basic Mode Status，Table 12）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | T4 支援（本晶片不支援，恆 0） |
| 14 | 100Base_TX_FD | RO | 1 | 1=支援 100Base-TX 全雙工 |
| 13 | 100Base_TX_HD | RO | 1 | 1=支援 100Base-TX 半雙工 |
| 12 | 10Base_T_FD | RO | 1 | 1=支援 10Base-T 全雙工 |
| 11 | 10Base_T_HD | RO | 1 | 1=支援 10Base-T 半雙工 |
| 10:7 | Reserved | RO | — | 保留 |
| 6 | MF Preamble Suppression | RO | 1 | 1=接受前導抑制；復位後首個事務至少 32 個前導位 |
| 5 | Auto Negotiation Complete | RO | 0 | 1=協商完成，0=未完成 |
| 4 | Remote Fault | RC | 0 | 1=檢測到遠端故障（讀後清零）；100Base-FX 下為 in-band FEFI |
| 3 | Auto-Negotiation Ability | RO | 1 | 1=能做自動協商，0=不能 |
| 2 | Link Status | RO | 0 | 1=鏈路建立，0=失敗；指示自上次讀以來是否掉線，需讀兩次確認 |
| 1 | Jabber Detect | RO | 0 | 1=檢測到 Jabber，0=未檢測 |
| 0 | Extended Capability | RO | 1 | 1=有擴充暫存器能力（恆 1） |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（Table 13）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI | RO | 0x001c | OUI 第 6–21 bit |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2（Table 14）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI 第 0–5 bit |
| 9:4 | Model Number | RO | 000001 | 型號編號 |
| 3:0 | Revision Number | RO | 0110 | 版本號 |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR（Auto-Negotiation Advertising，Table 15）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 1=發下一頁，0=主頁能力資料 |
| 14 | Acknowledge | RO | 0 | 1=確認收到對端能力字（本端不主動置位） |
| 13 | Remote Fault | RW | 0 | 1=通告遠端故障能力 |
| 12 | Reserved | — | — | 保留 |
| 11 | Asymmetric PAUSE | RW | 0 | 1=支援非對稱 PAUSE |
| 10 | PAUSE | RW | 0 | 1=支援對稱 PAUSE |
| 9 | 100Base-T4 | RO | 0 | 恆 0 |
| 8 | 100Base-TX-FD | RW | 1 | 1=支援 100Base-TX 全雙工 |
| 7 | 100Base-TX | RW | 1 | 1=支援 100Base-TX 半雙工 |
| 6 | 10Base-T-FD | RW | 1 | 1=支援 10Base-T 全雙工 |
| 5 | 10Base-T | RW | 1 | 1=支援 10Base-T 半雙工 |
| 4:0 | Selector Field | RO | 00001 | 僅 00001=CSMA/CD（802.3） |

```bash
mdio eth1 read 0x04
mdio eth1 write 0x04 0x01E1
```

### 3.6 Register 5 — ANLPAR（Link Partner Ability，Table 16）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 對端 Next Page 位 |
| 14 | Acknowledge | RO | 0 | 對端確認位 |
| 13 | Remote Fault | RO | 0 | 對端遠端故障 |
| 12 | Reserved | RO | — | 保留 |
| 11 | Asymmetric Pause | RO | 0 | 對端非對稱 PAUSE |
| 10 | Pause | RO | 0 | 對端 PAUSE |
| 9 | 100Base-T4 | RO | 0 | 對端 T4 |
| 8 | 100Base-TX-FD | RO | 0 | 對端 100TX 全雙工 |
| 7 | 100Base-TX | RO | 0 | 對端 100TX 半雙工；並行檢測時也置 1 |
| 6 | 10Base-T-FD | RO | 0 | 對端 10 全雙工 |
| 5 | 10Base-T | RO | 0 | 對端 10 半雙工；10M 並行檢測時置 1 |
| 4:0 | Selector Field | RO | 00001 | 對端選擇子 |

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER（Auto-Negotiation Expansion，Table 17）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:5 | Reserved | — | — | 保留 |
| 4 | Parallel Detection Fault | RC | 0 | 1=並行檢測檢測到故障，0=無故障 |
| 3 | Link Partner Next Page Ability | RO | 0 | 1=對端支援 Next Page |
| 2 | Local Next Page Ability | RO | 0 | 本端 Next Page 能力 |
| 1 | Page Received | RC | 0 | 1=收到新頁，0=未收到 |
| 0 | Link Partner AN Ability | RO | 0 | 1=對端支援自動協商，0=不支援 |

```bash
mdio eth1 read 0x06
```

### 3.8 Register 13 — MACR（MMD Access Control，Table 18）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00=位址，01=資料無自增，10=資料讀寫自增，11=資料僅寫自增 |
| 13:5 | RSVD | RO | 000000000 | 保留 |
| 4:0 | DEVAD | WO | 00000 | MMD 裝置位址（3、7） |

```bash
mdio eth1 read 0x0d
mdio eth1 write 0x0d 0x0003   # 位址模式，DEVAD=3
```

### 3.9 Register 14 — MAADR（MMD Access Address Data，Table 19）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | 位址模式=MMD 暫存器位址；資料模式=讀寫資料 |

```bash
mdio eth1 read 0x0e
mdio eth1 write 0x0e 0x0014
```

### 3.10 Register 24 — PSMR（Power Saving Mode，Table 20）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Enpwrsave | RW | 1 | 1=使能省電模式；軟復位後回預設 |
| 14:0 | Reserved | — | — | 保留 |

注：RMII 輸出模式需要 CLK 時，必須禁用 LDPS。

```bash
mdio eth1 read 0x18
mdio eth1 write 0x18 0x8000
```

### 3.11 Register 28 — Fiber Mode and Loopback（Table 21）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:6 | Reserved | — | — | 保留 |
| 5 | Fxmode | RW | 0 | 1=使能 Fiber Mode，0=UTP |
| 4:3 | Reserved | — | — | 保留 |
| 2 | En_autoMDIX | RW | 1 | 1=使能 auto-MDIX，0=關閉 |
| 1 | Force_MDI | RW | 1 | auto-MDIX 關閉時：1=強制 MDI，0=強制 MDIX |
| 0 | Reserved | — | — | 保留 |

```bash
mdio eth1 read 0x1c
mdio eth1 write 0x1c 0x0004
```

### 3.12 Register 30 — Interrupt Indicators and SNR Display（Table 22）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Anerr | RC | 0 | 1=自動協商錯誤中斷 |
| 14 | Spdchg | RC | 0 | 1=速率模式變化中斷 |
| 13 | Duplexchg | RC | 0 | 1=雙工模式變化中斷 |
| 12 | Reserved | — | — | 保留 |
| 11 | Linkstatuschg | RC | 0 | 1=鏈路狀態變化中斷 |
| 10:4 | Reserved | — | — | 保留 |
| 3:0 | SNR_O | RO | 0000 | 4 bit 訊雜比顯示值 |

```bash
mdio eth1 read 0x1e
```

### 3.13 Register 31 — Page Select（Table 23）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:8 | Reserved | — | — | 內部測試保留 |
| 7:0 | PAGE_SEL | RW | 00000000 | 頁位址 0x00–0xFF |

```bash
mdio eth1 read 0x1f
mdio eth1 write 0x1f 0x0004
```

---

## 4. Page 4 — EEE 能力暫存器

### 4.1 Page4 Register 16 — EEE Capability Enable（Table 24）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Reserved | — | — | 保留 |
| 13 | EEE_10_cap | RW | 1 | 1=使能 EEE 10M 能力 |
| 12 | EEE_nway_en | RW/EFUS | 1 | 1=NWay 中使能 EEE 能力交換 |
| 11:10 | Reserved | — | — | 保留 |
| 9 | Tx_quiet_en | RW/EFUS | 1 | 1=TX 靜態時關斷 100TX 電源（EEE 推薦） |
| 8 | Rx_quiet_en | RW/EFUS | 1 | 1=RX 靜態時關斷 100RX 電源（EEE 推薦） |
| 7:0 | Reserved | — | — | 保留 |

```bash
mdio eth1 write 0x1f 0x04
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x00
```

### 4.2 Page4 Register 21 — EEE Capability（Table 25）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Reserved | — | — | 保留 |
| 12 | Rg_dis_ldvt | RW | 0 | 1=關斷模擬線路驅動器 |
| 11:1 | Reserved | — | — | 保留 |
| 0 | EEE_100_cap | RO | 0 | NWay 結果，1=對端支援 EEE 100M |

```bash
mdio eth1 write 0x1f 0x04
mdio eth1 read 0x15
mdio eth1 write 0x1f 0x00
```

---

## 5. Page 7 — RMII / 客製 LED / 中斷 / WOL / SSC

### 5.1 Page7 Register 16 — RMSR（RMII Mode Setting，Table 26）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Reserved | — | — | 保留 |
| 12 | Rg_rmiiclkdir | RW/LI | 0 | RMII 模式 TXC 型別：0=Output，1=Input |
| 11:8 | Rg_rmit_tx_offset | RW/EFUS | 1111 | 調整 RMII TX 介面時序 |
| 7:4 | Rg_rmiirx_offset | RW/EFUS | 1111 | 調整 RMII RX 介面時序 |
| 3 | RMII Mode | RW/LI | 0 | 0=MII，1=RMII |
| 2 | Rg_rmiirxdi_sel | RW/EFUS | 0 | 0=CRS/CRS_DV 作 RXDV，1=CRS_DV 作 RXDV |
| 1 | Rg_rmiirxdsel | RW/EFUS | 1 | 0=僅 RMII data，1=帶 SSD Error 的 RX data |
| 0 | Reserved | — | — | 保留 |

注：外部 25/50MHz 時脈接入 CKXTAL2 時，本暫存器寫 0x7FB。

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x00
```

### 5.2 Page7 Register 17 — Customized LEDs Setting（Table 27/28）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | Reserved | — | — | 保留 |
| 11:8 | LED_sel2 | RW/EFUS | 0000 | LED2 客製（需 reg19 bit3 使能） |
| 7:4 | LED_sel1 | RW/EFUS | 0000 | LED1 客製 |
| 3:0 | LED_sel0 | RW/EFUS | 0000 | LED0 客製 |

客製 LED 矩陣（Table 27）：每個 LED 由 LINK（10M=Bit0/4/8，100M=Bit1/5/9）+ ACT（Bit3/7/11）組合。ACT=0 時 LINK=0 浮空、LINK=1 選速 LINK；ACT=1 時選速 LINK+ACT。8201F/FL 僅支援 LED0/1，8201FN 支援 LED0/1/2。

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x11
mdio eth1 write 0x1f 0x00
```

### 5.3 Page7 Register 18 — EEE LEDs Enable（Table 29）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | Reserved | — | — | 保留 |
| 2 | EEE_LED_en2 | RW | 0 | 1=LED2 作 EEE/LPI 指示 |
| 1 | EEE_LED_en1 | RW | 0 | 1=LED1 作 EEE/LPI 指示 |
| 0 | EEE_LED_en0 | RW | 0 | 1=LED0 作 EEE/LPI 指示 |

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x12
mdio eth1 write 0x1f 0x00
```

### 5.4 Page7 Register 19 — Interrupt/WOL/LEDs Function（Table 30）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Reserved | — | — | 保留 |
| 13 | Int_linkchg | RW | 0 | 1=鏈路變化中斷遮蔽（INTB） |
| 12 | Int_dupchg | RW | 0 | 1=雙工變化中斷遮蔽 |
| 11 | Int_anerr | RW | 0 | 1=NWay 錯誤中斷遮蔽 |
| 10 | Rg_led0_wol_sel | RW/LI | 0 | **LED/WOL 選擇（僅 8201F）**：1=WOL 使能，內部弱拉低 RXD[1]，需外部 4.7k 上拉 |
| 9:6 | Reserved | — | — | 保留 |
| 5:4 | LED_sel[1:0] | RW/EFUS | 11 | 傳統 LED：00 ACT_ALL，01 LINKALL/ACT_ALL，10 LINK10/ACT100，11 LINK100/ACT100 |
| 3 | Customized_LED | RW/EFUS | 0 | 1=客製 LED 功能使能 |
| 2:1 | Reserved | — | — | 保留 |
| 0 | En10mlpi | RW | 0 | 1=使能 10M LPI LED 功能 |

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x13
mdio eth1 write 0x1f 0x00
```

### 5.5 Page7 Register 20 — MII TX Isolate（Table 31）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Rg_tx_isolate_en | RW | 0 | 1=TX 空閒時隔離 MII TX 路徑 |
| 14:0 | Reserved | — | — | 保留 |

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x14
mdio eth1 write 0x1f 0x00
```

### 5.6 Page7 Register 24 — Spread Spectrum Clock（Table 32）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:1 | Reserved | — | — | 保留 |
| 0 | Rg_dis_ssc | RW | 0 | 0=SSC 使能，1=SSC 關斷 |

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x18
mdio eth1 write 0x1f 0x00
```

---

## 6. MMD EEE 暫存器（Device 3/7，經 reg13/14 間接）

### 6.1 MMD 對映（Table 33）

| Device | Offset | 訪問 | 名稱 | 描述 |
|:---:|:---:|:---:|------|------|
| 3 | 0x00 | RW | EEEPC1R | EEE PCS Control 1 |
| 3 | 0x01 | RO/LH | EEEPS1R | EEE PCS Status 1 |
| 3 | 0x14 | RO | EEECR | EEE Capability |
| 3 | 0x16 | RC | EEEWER | EEE Wake Error Register |
| 7 | 0x3c | RW | EEEAR | EEE Advertisement |
| 7 | 0x3d | RO | EEELPAR | EEE Link Partner Ability |

### 6.2 MMD3 0x00 — EEEPC1R（Table 34）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RW | 0 | 保留 |
| 10 | Clock Stop Enable | RW | 0 | 1=PHY 收到 LPI 時停 RXC，0=不可停 |
| 9:0 | RSVD | RW | 0 | 保留 |

### 6.3 MMD3 0x01 — EEEPS1R（Table 35）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0 | 保留 |
| 11 | TX LPI Received | RO/LH | 0 | 1=TX PCS 已收到 LPI，0=未收到 |
| 10 | RX LPI Received | RO/LH | 0 | 1=RX PCS 已收到 LPI |
| 9 | TX LPI Indication | RO | 0 | 1=TX PCS 正在接收 LPI |
| 8 | RX LPI Indication | RO | 0 | 1=RX PCS 正在接收 LPI |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | Clock Stop Capable | RO | 1 | 1=MAC 停 TXC 進 LPI，0=TX 不可停 |
| 5:0 | RSVD | RO | 0 | 保留 |

### 6.4 MMD3 0x14 — EEECR（Table 36）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | 保留 |
| 1 | 100Base-TX EEE | RO | 1 | 1=支援 100Base-TX EEE，0=不支援 |
| 0 | RSVD | RO | 1 | 保留 |

### 6.5 MMD3 0x16 — EEEWER（Table 37）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | EEE Wake Error Counter | RC | 0 | 喚醒失敗計數，PHY 未能在規定時間內完成正常喚醒序列時累加 |

### 6.6 MMD7 0x3c — EEEAR（Table 38）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | RSVD | RW | 0 | 保留 |
| 1 | 100Base-TX EEE | RW | 1 | 1=通告 100Base-TX EEE 能力，0=不通告 |
| 0 | RSVD | RW | 0 | 保留 |

### 6.7 MMD7 0x3d — EEELPAR（Table 39）

| Bit | 名稱 | 型別 | 預設 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | 保留 |
| 1 | LP 100Base-TX EEE | RO | 0 | 1=對端支援 100Base-TX EEE，0=不支援 |
| 0 | RSVD | RO | 0 | 保留 |

---

## 7. 測試模式與診斷

### 7.1 回路（Loopback）

— **BMCR Loopback（reg0 bit14）**：MII/RMII 側回路，TXD 直接路由到 RXD。
— **NWay Loopback（Page0 reg31 切頁配合，實際由 reg0 控制）**：協商狀態機回路。
— 旁路控制（Page7 reg19 等）與 reg0 回路組合，可把回路點定位在不同層級。

### 7.2 鏈路診斷

— reg30 bit3:0 SNR：讀 4 bit 訊雜比，評估鏈路質量。
— reg24 PSMR：省電模式控制。
— reg28：auto-MDIX 與強制 MDI/MDIX 控制。

### 7.3 完整測試操作流程

1. 讀 reg2/3 確認身份 0x001cc816。
2. 寫 reg0 bit14=1 使能回路（或按需設定 Page7 暫存器）。
3. 從 MAC 側發已知測試幀。
4. 讀 reg30 低 4 bit SNR 確認訊雜比；觀察中斷（reg30 高 bit）。
5. 測試結束寫 reg0 bit15=1 軟復位恢復預設。

### 7.4 遠端故障（FEFI）

— 光纖模式（reg28 bit5 Fxmode=1）下，BMSR bit4 Remote Fault 反映 in-band FEFI；ANAR bit13 可通告遠端故障能力。

---

## 8. 上電時序與復位

### 8.1 電源軌

| 電源 | 腳位（8201F） | 電壓 | 用途 |
|------|--------------|------|------|
| AVDD33 | 7, 30 | 3.3V | 模擬電源 |
| DVDD33 | 14, 15, 21, 37 | 3.3V | 數字電源 |
| DVDD10 | 28 | 1.1V | 核心（晶片內穩壓器產生） |
| AVDD10OUT | 2 | 1.1V | 電源輸出，接 0.1µF |
| DVDD10OUT | 29 | 1.1V | 電源輸出，接 0.1µF |
| GND | E-PAD | 0V | 模擬/數字地（暴露焊墊） |

### 8.2 硬體復位（PHYRSTB，pin 21）

— 低電平有效，完整復位拉低至少 **10ms**；WOL 使能時該腳需保持高。
— 復位後所有暫存器恢復預設，strap 重新鎖存。

### 8.3 軟體復位

— 寫 reg0 bit15=1，自清除，所有暫存器恢復預設；RW/EFUS、RW/LI 位也回預設。

### 8.4 strap 鎖存

— 上電時 PHYAD（與 LED 複用）、MII/RMII、時脈方向、FXEN、LDO 等 strap 被鎖存。
— Page7 標註 EFUS 的位反映 strap/EFUSE 預設。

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
| 0x0D | MACR | MMD Access Control | WO |
| 0x0E | MAADR | MMD Access Data | RW |
| 0x18 | PSMR | Power Saving Mode | RW |
| 0x1C | Fxmode/Loopback | Fiber/Loopback | RW |
| 0x1E | Intr/SNR | Interrupt Indicators/SNR | RC/RO |
| 0x1F | PAGE_SEL | Page Select | RW |

### 9.2 Page 4 / Page 7

| 頁 | 暫存器 | 位址 | 名稱 |
|:---:|------|------|------|
| 4 | 16 | 0x10 | EEE Capability Enable |
| 4 | 21 | 0x15 | EEE Capability |
| 7 | 16 | 0x10 | RMSR（RMII Mode） |
| 7 | 17 | 0x11 | Customized LEDs |
| 7 | 18 | 0x12 | EEE LEDs Enable |
| 7 | 19 | 0x13 | Interrupt/WOL/LED Function |
| 7 | 20 | 0x14 | MII TX Isolate |
| 7 | 24 | 0x18 | Spread Spectrum Clock |

### 9.3 MMD（間接）

| Device | Offset | 名稱 |
|:---:|:---:|------|
| 3 | 0x00 | EEEPC1R |
| 3 | 0x01 | EEEPS1R |
| 3 | 0x14 | EEECR |
| 3 | 0x16 | EEEWER |
| 7 | 0x3c | EEEAR |
| 7 | 0x3d | EEELPAR |

---

## 10. 設定示例（命令可直接貼上）

### 10.1 確認身份

```bash
mdio eth1 read 0x02     # 0x001c
mdio eth1 read 0x03     # 0xc816 → 0x001cc816
```

### 10.2 切換 RMII 模式

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 write 0x10 0x0008    # Page7 RMSR bit3=1 選 RMII
mdio eth1 write 0x1f 0x00
```

### 10.3 自動協商（通告全部）

```bash
mdio eth1 write 0x04 0x01e1
mdio eth1 write 0x00 0x1300    # AN 使能 + 重啟
mdio eth1 read 0x01            # bit5=1 完成
```

### 10.4 強制 100M 全雙工

```bash
mdio eth1 write 0x00 0x3000    # bit13=1，bit12=0，bit8=1
```

### 10.5 使能 WOL

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 write 0x13 0x0400    # Page7 reg19 bit10=1 WOL 使能
mdio eth1 write 0x1f 0x00
```

### 10.6 客製 LED

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 write 0x13 0x0008    # bit3=1 客製 LED 使能
mdio eth1 write 0x11 0x0000    # 寫 LED_sel 矩陣
mdio eth1 write 0x1f 0x00
```

### 10.7 讀 SNR 與中斷

```bash
mdio eth1 read 0x1e     # 低 4 bit SNR，高 bit 中斷指示
```

### 10.8 軟復位

```bash
mdio eth1 write 0x00 0x8000
```
