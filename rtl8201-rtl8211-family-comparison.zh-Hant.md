> [English](rtl8201-rtl8211-family-comparison.en.md) · [简体中文](rtl8201-rtl8211-family-comparison.md) · [**繁體中文**](rtl8201-rtl8211-family-comparison.zh-Hant.md)

## 1. 一分鐘看懂命名

一顆完整料號形如 `RTL8211FSI-VS-CG`，可拆成三段：

```
RTL 8211 F S I  - VS  - CG
 │    │   │ │  │    │     └ 封裝環保屬性：CG = Green 無鉛環保封裝
 │    │   │ │  │    └ 封裝/功能版本程式碼（VB / VL / VS）
 │    │   │ │  └ 溫度等級：I = Industrial 工業級；無 I = 商業級
 │    │   │ └ 子系列字母（與前面的 F 連寫，如 FS、FD、FI）
 │    │   └ 代次字母：B → C → D → E → F 逐代演進
 │    └ 基礎型號：8201 = 百兆，8211 = 千兆
 └ Realtek 廠商標識
```

— **基礎型號定速率**：`8201` 永遠是百兆，`8211` 永遠是千兆。
— **數字後的字母定代次/子系列**：B、C、D、E、F 是迭代順序；再疊加 L / N / S / D / I 等子變體。
— **短橫線後的程式碼定封裝與功能**：`VB` / `VL` / `VS` 是封裝或功能版本；末尾 `CG` 表示無鉛環保。
— **同一顆 die 可出多個料號**：差異主要在封裝、腳位數、供電方式（開關電源 vs LDO）、溫度等級、是否帶 PTP/SyncE，核心暫存器大體相容。

---

## 2. 字尾字母含義速查

### 2.1 代次 / 子系列字母（緊跟在 8201 / 8211 之後）

| 字母 | 含義 | 說明 / 例子 |
|------|------|------|
| （無） | 初代 | RTL8201、RTL8211 首代產品 |
| B | 第二代 | RTL8201BL、RTL8211B |
| C | 第三代 | RTL8201CL/CP、RTL8211C/CL |
| D | 第四代 | RTL8211DN；**注意在 F 系列裡 D 另有含義，見下** |
| E | 第五代 | RTL8201E、RTL8211E/EG |
| F | 第六代（當前主力） | RTL8201F、RTL8211F |
| L | 精簡 / 低腳位 / 低電壓變體 | RTL8201BL、RTL8211CL、RTL8211E-VL；具體含義隨系列而定 |
| N | 封裝/腳位變體 | RTL8211DN、RTL8201FN |
| S | 子系列標識 | 與 F 連寫為 **FS**（新一代千兆，帶 SGMII/光纖） |
| I | **Industrial 工業級** | RTL8211FI、RTL8211FSI；溫度範圍更寬，見 §2.3 |
| D（F 系列專用） | **LDO 線性供電版本** | RTL8211**FD**：用 LDO；無 D 的 RTL8211F 用晶片內開關電源（Switching Regulator） |

> 注意區分兩個 D：
> — 作為**代次**的 D：RTL8211**D**N（第四代千兆）。
> — 作為**供電方式**的 D：RTL8211F**D**（F 代的 LDO 版本，datasheet Ordering 明確標註 "LDO model"）。

### 2.2 封裝 / 功能版本程式碼（短橫線後，VB / VL / VS）

| 代碼 | 含義 | 典型料號 |
|------|------|------|
| VB | 最常見的 **QFN 封裝**版本（標準 IO 電壓） | RTL8211E-VB、RTL8211F（40QFN）、RTL8201F-VB |
| VL | **低電壓 / 不同 IO 電壓**版本 | RTL8211E-VL（1.5/1.8V IO，對應 VB 為 3.3/2.5V） |
| VS | **FS 系列專用功能版本**：支援 PTP 精密時間協議（同時帶 SyncE），不是普通封裝程式碼 | RTL8211FS-VS、RTL8211FSI-VS |
| EG | E 代的 **64-pin QFN** 大封裝版本（VB 為 48-pin） | RTL8211EG-VB |

### 2.3 溫度等級與環保尾綴

| 標記 | 含義 |
|------|------|
| 名稱含 **I**（FI / FSI / FDI / FSI-VS） | **Industrial 工業級**，datasheet Ordering 標註 "Industrial grade"，典型工作溫度 -40°C ~ +85°C |
| 無 I | 商業級（Commercial），典型 0°C ~ +70°C |
| 末尾 **CG** | **Chip Green / Green Package**，無鉛（Pb-free）環保封裝，符合 RoHS；幾乎所有現代料號都帶 |
| （老料號可能無 CG） | 早期有鉛或未標註環保的版本 |

---

## 3. RTL8201 百兆家族（10/100M）

### 3.1 家族總覽

百兆線分兩大階段：
— **早期 MII/SNI 階段**：RTL8201（初代）→ BL → CL/CP，LQFP 封裝，MAC 介面為 MII（或 SNI 精簡介面）。
— **後期 MII/RMII 階段**：RTL8201F/FL/FN，改用 QFN/LQFP，MAC 介面增加 **RMII**，整合 WOL/EEE/auto-MDIX，PHY ID 統一為 0x001cc816。

### 3.2 變體對照表

| 料號 | PHY ID | 封裝 | MAC 介面 | LED | 關鍵特性 / 備註 |
|------|--------|------|----------|-----|-----------------|
| RTL8201（初代，含 RTL8201L） | 早期 ID | 48-pin LQFP | MII / SNI | — | 首代百兆 PHY |
| RTL8201BL | 早期 ID | 48-pin LQFP | MII / SNI | — | 與初代 pin-to-pin 相容 |
| RTL8201CL | 早期 ID | LQFP | MII / SNI | — | 獨立 datasheet（約 39 頁） |
| RTL8201CP | **0x00008201** | LQFP | MII / SNI | — | 帶 auto crossover；**OUI 與新款不同**，主線仍支援 |
| RTL8201F-VB-CG | **0x001cc816** | **32-pin QFN** | MII / RMII | 2 | 最小封裝；co-layout RTL8201E-VC |
| RTL8201FL-VB-CG | **0x001cc816** | **48-pin LQFP** | MII / RMII | 2 | co-layout RTL8201EL |
| RTL8201FN-VB-CG | **0x001cc816** | **48-pin QFN** | MII / RMII | **3** | 腳位最多、3 LED；co-layout RTL8211D-VB / RTL8211E-VB / RTL8201EN |

### 3.3 F / FL / FN 三者到底差在哪

三者**同一顆 die、同一 PHY ID（0x001cc816）、同一 Rev 1.4 datasheet**，區別只在封裝與 LED：

— **RTL8201F**：32-pin QFN，最小，2 個網路狀態 LED。
— **RTL8201FL**：48-pin LQFP（傳統鷗翼腳），2 LED；需要 LQFP 焊接/佈線時選它。
— **RTL8201FN**：48-pin QFN，3 個網路狀態 LED，腳位最全；常與千兆 RTL8211E 等做 co-layout（同一 PCB 焊墊可換焊不同 PHY）。

共同特性（datasheet Features）：
— 支援 IEEE 802.3u（100Base-TX）/ 802.3（10Base-T），全/半雙工。
— MII 與 RMII 雙介面，支援自動協商、auto-MDIX（自動線序交叉）、自動極性校正。
— 支援 **WOL（PMEB 腳位）、EEE（802.3az）、中斷功能、Link Down 省電**。
— 25MHz 外部晶振/OSC，也支援 50MHz 外部 OSC 時脈輸入給 MAC。
— 1.1V 核心由晶片內交換式穩壓器產生，外部供 3.3V；0.11µm CMOS 製程。

### 3.4 為什麼 8201CP 的 PHY ID 看起來"不一樣"

— 新款 Realtek PHY 的 OUI（廠商標識）是 `0x001cc`，所以 8201F 是 `0x001cc816`。
— 老款 **RTL8201CP 用的是 `0x00008201`**（不同的 ID 編碼，非標準 OUI 形式）。
— 主線驅動用 `PHY_ID_MATCH_EXACT(0x00008201)` 專門匹配它，名字為 "RTL8201CP Ethernet"。看到這個 ID 即可判定為老款 CP，而不是 F 系列。

---

## 4. RTL8211 千兆家族（10/100/1000M）

### 4.1 家族總覽與代際演進

| 代次 | 代表料號 | PHY ID | 封裝 / 製程要點 |
|------|----------|--------|-----------------|
| 初代 | RTL8211 | 0x001cc910 | 早期千兆 |
| 二代 | RTL8211B | 0x001cc912 | — |
| 三代 | RTL8211C / CL | 0x001cc913 | C=64 QFN，CL=48 LQFP；**首次整合晶片內交換式穩壓器**，0.11µm |
| 四代 | RTL8211DN | 0x001cc914 | — |
| 五代 | RTL8211E / E-VL / EG | 0x001cc915 | 48 QFN（VB）/ 低電壓（VL）/ 64 QFN（EG），Rev 1.6 |
| 六代 | RTL8211F / FD / FI / F-VD | 0x001cc916（F-VD 為 0x001cc878） | **40 QFN，55nm 新製程**；F=開關電源，FD=LDO，FI=工業級 |
| 新一代 | RTL8211FS / FSI / VS | 獨立 Rev 1.3 datasheet | 48 QFN；**新增 SGMII 與光纖模式**，VS 帶 PTP/SyncE |

### 4.2 完整變體對照表

| 料號 | PHY ID | 封裝 | 供電方式 | 溫度 | 特殊功能 / 備註 |
|------|--------|------|----------|------|-----------------|
| RTL8211 | 0x001cc910 | — | — | 商業 | 初代千兆 |
| RTL8211B | 0x001cc912 | — | — | 商業 | 第二代 |
| RTL8211C | 0x001cc913 | 64-pin QFN | 晶片內交換式穩壓器 | 商業 | 三代，大封裝 |
| RTL8211CL | 0x001cc913 | 48-pin LQFP | 晶片內交換式穩壓器 | 商業 | C 的 LQFP 精簡版 |
| RTL8211DN | 0x001cc914 | — | — | 商業 | 第四代 |
| RTL8211E-VB-CG | 0x001cc915 | 48-pin QFN | 3.3/2.5V IO | 商業 | 五代主力，RGMII/GMII |
| RTL8211E-VL-CG | 0x001cc915 | 48-pin QFN | **1.5/1.8V 低電壓 IO** | 商業 | VB 的低電壓版 |
| RTL8211EG-VB-CG | 0x001cc915 | **64-pin QFN** | 3.3/2.5V | 商業 | 大封裝、腳位更多 |
| RTL8211F-CG | 0x001cc916 | **40-pin QFN** | **交換式穩壓器（Switching Regulator）** | 商業 | 六代，55nm，MP 量產 |
| RTL8211FD-CG | 0x001cc916 | 40-pin QFN | **LDO 線性供電** | 商業 | F 的 LDO 版本，MP |
| RTL8211FI-CG | 0x001cc916 | 40-pin QFN | 交換式穩壓器 | **工業級** | F 的工業級 |
| RTL8211FDI-CG | 0x001cc916 | 40-pin QFN | LDO | **工業級** | FD 的工業級 |
| RTL8211F-VD | **0x001cc878** | — | — | 商業 | **缺少 PHYCR2 暫存器**，驅動專門處理（見 §4.4） |
| RTL8211FS-CG | 見 FS datasheet | 48-pin QFN | 晶片內交換式穩壓器 | 商業 | 新增 SGMII/光纖，MP |
| RTL8211FSI-CG | 見 FS datasheet | 48-pin QFN | 晶片內交換式穩壓器 | **工業級** | FS 的工業級 |
| RTL8211FS-VS-CG | 見 FS datasheet | 48-pin QFN | 晶片內交換式穩壓器 | 商業 | **支援 PTP（+SyncE）** |
| RTL8211FSI-VS-CG | 見 FS datasheet | 48-pin QFN | 晶片內交換式穩壓器 | **工業級** | 工業級 + PTP/SyncE |

### 4.3 E 代內部：VB / VL / EG 區別

三者同一 PHY ID（0x001cc915）、同一 Rev 1.6 datasheet：

— **E-VB**：48-pin QFN，IO 電壓 3.3V/2.5V，最常用。
— **E-VL**：48-pin QFN，IO 電壓降到 **1.5V/1.8V**，用於低電壓 MAC 介面場景；與 VB 的核心差異是供電/IO 電平。
— **EG-VB**：**64-pin QFN**，封裝更大、引出更多腳位，功能擴充空間更大。

### 4.4 F-VD 為什麼特殊（驅動裡的真實邏輯）

驅動原始碼（`realtek_main.c`）：

```c
#define RTL_8211FVD_PHYID   0x001cc878
...
priv->has_phycr2 = !(phy_id == RTL_8211FVD_PHYID);
```

— 普通 F 系列 PHY ID 是 `0x001cc916`，**F-VD 是獨立 ID `0x001cc878`**。
— 驅動用 `has_phycr2` 標記：**只有 F-VD 這顆沒有 PHYCR2（PHY Specific Control Register 2）**，其餘 F 系列都有。
— 後續程式碼在訪問 PHYCR2 前先判斷 `if (!priv->has_phycr2) return;`，避免對 F-VD 讀寫不存在的暫存器。
— 結論：F-VD 是 F 的替代/升級料號，**軟體上唯一需要特殊處理的就是缺 PHYCR2**，其餘暫存器相容。

### 4.5 F 代內部：F / FD / FI 怎麼選

— **供電方式**：F（含 FI）用**晶片內交換式穩壓器（Switching Regulator）**，效率高但有開關噪聲；**FD（含 FDI）改用 LDO 線性供電**，噪聲低、電源更乾淨，適合對 EMI/模擬噪聲敏感的設計。
— **溫度等級**：帶 I 的 FI / FDI 是**工業級（-40~85°C）**；不帶 I 的 F / FD 是商業級。
— 四種組合齊全：F（開關+商業）、FD（LDO+商業）、FI（開關+工業）、FDI（LDO+工業），均為 40-pin QFN、同一 PHY ID。

### 4.6 FS 代相對 F 的升級

— 封裝從 40-pin QFN 回到 **48-pin QFN**。
— **新增 SGMII 序列 MAC 介面**（F 只有 RGMII/GMII），並支援 **SerDes / 光纖（Fiber）模式**，可做電口↔光口、SGMII↔RGMII 橋接。
— **VS 版本新增 PTP 精密時間協議（IEEE 1588，硬體時間戳）與 SyncE 同步乙太網路**；普通 FS 不帶，只有 VS 帶。datasheet 目錄裡 PTP 章節明確標註 "(RTL8211FS(I)-VS Only)"。
— 仍保留 WOL、EEE、中斷、晶片內交換式穩壓器、RGMII 等 F 代特性。
— 料號矩陣：FS / FSI（是否工業級）× 是否 VS（是否帶 PTP），共 4 個料號。

---

## 5. E → F 的關鍵暫存器/上電遷移（選型易踩坑）

F 相對 E 不只是製程升級，部分暫存器位置和上電預設值發生變化（datasheet/PCN 交叉確認）：

| 專案 | RTL8211E | RTL8211F |
|------|----------|----------|
| 狀態暫存器 PHYSR1 | 頁內直接位址 0x11 | 遷移到 **page 0xA43、位址 0x1A** |
| 中斷狀態 INSR | 位址 0x13 | 遷移到 **page 0xA43、位址 0x1D** |
| 中斷使能 INER 上電預設 | 基本全開 | 預設**只使能 "PHY Register Accessible"**，其餘需手動開 |
| 晶片內穩壓器 | 可按設定關閉 | **不可關閉**，上電時序要求改變 |
| 製程 | 較老 | 55nm，封裝縮到 40 QFN |

— 含義：把 E 上的暫存器初始化程式碼直接搬到 F 可能失效，必須按新的分頁（page select 0x1F / 0x1E）重新定位。
— F 系列常用分頁：`0xA43`（PHYCR/PHYSR/INSR）、`0xD04`（LED）、`0xD08`（RGMII TX/RX）、`0xD8A`（WOL）、`0xD8C`（實體位址）。

---

## 6. 全家族 PHY ID 彙總（驅動識別用）

| PHY ID | 對應型號 | 驅動匹配方式 |
|--------|----------|--------------|
| 0x00008201 | RTL8201CP（老款百兆） | EXACT |
| 0x001cc816 | RTL8201F/FL/FN（百兆） | EXACT |
| 0x001cc910 | RTL8211（初代千兆） | EXACT |
| 0x001cc912 | RTL8211B | EXACT |
| 0x001cc913 | RTL8211C / CL | EXACT |
| 0x001cc914 | RTL8211DN | EXACT |
| 0x001cc915 | RTL8211E / E-VL / EG | EXACT |
| 0x001cc916 | RTL8211F / FD / FI | EXACT |
| 0x001cc878 | RTL8211F-VD（缺 PHYCR2） | EXACT |
| — | RTL8211FS / FSI / VS | 見獨立 datasheet（Rev 1.3） |

> 實時讀取 PHY ID 的方法（Clause 22）：讀暫存器 2（PHYID1，高 16 位）與暫存器 3（PHYID2，低 16 位），拼接成 32 位 ID。
> 裝置上可直接用 `mdio` 工具（mdio-netlink）或 `ethtool` 檢視；具體命令在後續暫存器控制手冊裡逐條給出。

---

## 7. 選型決策速查

— 只要**百兆、板子空間極小**：RTL8201F（32 QFN）。
— 百兆但要**傳統 LQFP 易焊接**：RTL8201FL（48 LQFP）。
— 百兆且要**多 LED / 與千兆料 co-layout**：RTL8201FN（48 QFN，3 LED）。
— 千兆、常規 RGMII、成本敏感：**RTL8211F（40 QFN，開關電源）**。
— 千兆、**怕開關電源噪聲/EMI**：RTL8211**FD**（LDO 版本）。
— 千兆、**寬溫工業環境**：帶 I 的 **FI / FDI**。
— 千兆、需要**低電壓 1.5/1.8V IO**：RTL8211E-**VL**。
— 千兆、需要**SGMII / 光纖 / 電口光口橋接**：**RTL8211FS**。
— 千兆、需要 **IEEE 1588 PTP 硬體時間戳 / SyncE**：RTL8211FS-**VS**（工業場景選 FSI-VS）。
— 老設計/老主機板上見到的：8201CP、8211B/C/DN 等，按 PHY ID 對號入座。
