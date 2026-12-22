> [English](rtl8201-rtl8211-family-comparison.en.md) · [**简体中文**](rtl8201-rtl8211-family-comparison.md) · [繁體中文](rtl8201-rtl8211-family-comparison.zh-Hant.md)

## 1. 一分钟看懂命名

一颗完整料号形如 `RTL8211FSI-VS-CG`，可拆成三段：

```
RTL 8211 F S I  - VS  - CG
 │    │   │ │  │    │     └ 封装环保属性：CG = Green 无铅环保封装
 │    │   │ │  │    └ 封装/功能版本代码（VB / VL / VS）
 │    │   │ │  └ 温度等级：I = Industrial 工业级；无 I = 商业级
 │    │   │ └ 子系列字母（与前面的 F 连写，如 FS、FD、FI）
 │    │   └ 代次字母：B → C → D → E → F 逐代演进
 │    └ 基础型号：8201 = 百兆，8211 = 千兆
 └ Realtek 厂商标识
```

— **基础型号定速率**：`8201` 永远是百兆，`8211` 永远是千兆。
— **数字后的字母定代次/子系列**：B、C、D、E、F 是迭代顺序；再叠加 L / N / S / D / I 等子变体。
— **短横线后的代码定封装与功能**：`VB` / `VL` / `VS` 是封装或功能版本；末尾 `CG` 表示无铅环保。
— **同一颗 die 可出多个料号**：差异主要在封装、引脚数、供电方式（开关电源 vs LDO）、温度等级、是否带 PTP/SyncE，核心寄存器大体兼容。

---

## 2. 后缀字母含义速查

### 2.1 代次 / 子系列字母（紧跟在 8201 / 8211 之后）

| 字母 | 含义 | 说明 / 例子 |
|------|------|------|
| （无） | 初代 | RTL8201、RTL8211 首代产品 |
| B | 第二代 | RTL8201BL、RTL8211B |
| C | 第三代 | RTL8201CL/CP、RTL8211C/CL |
| D | 第四代 | RTL8211DN；**注意在 F 系列里 D 另有含义，见下** |
| E | 第五代 | RTL8201E、RTL8211E/EG |
| F | 第六代（当前主力） | RTL8201F、RTL8211F |
| L | 精简 / 低引脚 / 低电压变体 | RTL8201BL、RTL8211CL、RTL8211E-VL；具体含义随系列而定 |
| N | 封装/引脚变体 | RTL8211DN、RTL8201FN |
| S | 子系列标识 | 与 F 连写为 **FS**（新一代千兆，带 SGMII/光纤） |
| I | **Industrial 工业级** | RTL8211FI、RTL8211FSI；温度范围更宽，见 §2.3 |
| D（F 系列专用） | **LDO 线性供电版本** | RTL8211**FD**：用 LDO；无 D 的 RTL8211F 用片内开关电源（Switching Regulator） |

> 注意区分两个 D：
> — 作为**代次**的 D：RTL8211**D**N（第四代千兆）。
> — 作为**供电方式**的 D：RTL8211F**D**（F 代的 LDO 版本，datasheet Ordering 明确标注 "LDO model"）。

### 2.2 封装 / 功能版本代码（短横线后，VB / VL / VS）

| 代码 | 含义 | 典型料号 |
|------|------|------|
| VB | 最常见的 **QFN 封装**版本（标准 IO 电压） | RTL8211E-VB、RTL8211F（40QFN）、RTL8201F-VB |
| VL | **低电压 / 不同 IO 电压**版本 | RTL8211E-VL（1.5/1.8V IO，对应 VB 为 3.3/2.5V） |
| VS | **FS 系列专用功能版本**：支持 PTP 精密时间协议（同时带 SyncE），不是普通封装代码 | RTL8211FS-VS、RTL8211FSI-VS |
| EG | E 代的 **64-pin QFN** 大封装版本（VB 为 48-pin） | RTL8211EG-VB |

### 2.3 温度等级与环保尾缀

| 标记 | 含义 |
|------|------|
| 名称含 **I**（FI / FSI / FDI / FSI-VS） | **Industrial 工业级**，datasheet Ordering 标注 "Industrial grade"，典型工作温度 -40°C ~ +85°C |
| 无 I | 商业级（Commercial），典型 0°C ~ +70°C |
| 末尾 **CG** | **Chip Green / Green Package**，无铅（Pb-free）环保封装，符合 RoHS；几乎所有现代料号都带 |
| （老料号可能无 CG） | 早期有铅或未标注环保的版本 |

---

## 3. RTL8201 百兆家族（10/100M）

### 3.1 家族总览

百兆线分两大阶段：
— **早期 MII/SNI 阶段**：RTL8201（初代）→ BL → CL/CP，LQFP 封装，MAC 接口为 MII（或 SNI 精简接口）。
— **后期 MII/RMII 阶段**：RTL8201F/FL/FN，改用 QFN/LQFP，MAC 接口增加 **RMII**，集成 WOL/EEE/auto-MDIX，PHY ID 统一为 0x001cc816。

### 3.2 变体对照表

| 料号 | PHY ID | 封装 | MAC 接口 | LED | 关键特性 / 备注 |
|------|--------|------|----------|-----|-----------------|
| RTL8201（初代，含 RTL8201L） | 早期 ID | 48-pin LQFP | MII / SNI | — | 首代百兆 PHY |
| RTL8201BL | 早期 ID | 48-pin LQFP | MII / SNI | — | 与初代 pin-to-pin 兼容 |
| RTL8201CL | 早期 ID | LQFP | MII / SNI | — | 独立 datasheet（约 39 页） |
| RTL8201CP | **0x00008201** | LQFP | MII / SNI | — | 带 auto crossover；**OUI 与新款不同**，主线仍支持 |
| RTL8201F-VB-CG | **0x001cc816** | **32-pin QFN** | MII / RMII | 2 | 最小封装；co-layout RTL8201E-VC |
| RTL8201FL-VB-CG | **0x001cc816** | **48-pin LQFP** | MII / RMII | 2 | co-layout RTL8201EL |
| RTL8201FN-VB-CG | **0x001cc816** | **48-pin QFN** | MII / RMII | **3** | 引脚最多、3 LED；co-layout RTL8211D-VB / RTL8211E-VB / RTL8201EN |

### 3.3 F / FL / FN 三者到底差在哪

三者**同一颗 die、同一 PHY ID（0x001cc816）、同一 Rev 1.4 datasheet**，区别只在封装与 LED：

— **RTL8201F**：32-pin QFN，最小，2 个网络状态 LED。
— **RTL8201FL**：48-pin LQFP（传统鸥翼引脚），2 LED；需要 LQFP 焊接/走线时选它。
— **RTL8201FN**：48-pin QFN，3 个网络状态 LED，引脚最全；常与千兆 RTL8211E 等做 co-layout（同一 PCB 焊盘可换焊不同 PHY）。

共同特性（datasheet Features）：
— 支持 IEEE 802.3u（100Base-TX）/ 802.3（10Base-T），全/半双工。
— MII 与 RMII 双接口，支持自动协商、auto-MDIX（自动线序交叉）、自动极性校正。
— 支持 **WOL（PMEB 引脚）、EEE（802.3az）、中断功能、Link Down 省电**。
— 25MHz 外部晶振/OSC，也支持 50MHz 外部 OSC 时钟输入给 MAC。
— 1.1V 内核由片内开关稳压器产生，外部供 3.3V；0.11µm CMOS 工艺。

### 3.4 为什么 8201CP 的 PHY ID 看起来"不一样"

— 新款 Realtek PHY 的 OUI（厂商标识）是 `0x001cc`，所以 8201F 是 `0x001cc816`。
— 老款 **RTL8201CP 用的是 `0x00008201`**（不同的 ID 编码，非标准 OUI 形式）。
— 主线驱动用 `PHY_ID_MATCH_EXACT(0x00008201)` 专门匹配它，名字为 "RTL8201CP Ethernet"。看到这个 ID 即可判定为老款 CP，而不是 F 系列。

---

## 4. RTL8211 千兆家族（10/100/1000M）

### 4.1 家族总览与代际演进

| 代次 | 代表料号 | PHY ID | 封装 / 工艺要点 |
|------|----------|--------|-----------------|
| 初代 | RTL8211 | 0x001cc910 | 早期千兆 |
| 二代 | RTL8211B | 0x001cc912 | — |
| 三代 | RTL8211C / CL | 0x001cc913 | C=64 QFN，CL=48 LQFP；**首次集成片内开关稳压器**，0.11µm |
| 四代 | RTL8211DN | 0x001cc914 | — |
| 五代 | RTL8211E / E-VL / EG | 0x001cc915 | 48 QFN（VB）/ 低电压（VL）/ 64 QFN（EG），Rev 1.6 |
| 六代 | RTL8211F / FD / FI / F-VD | 0x001cc916（F-VD 为 0x001cc878） | **40 QFN，55nm 新工艺**；F=开关电源，FD=LDO，FI=工业级 |
| 新一代 | RTL8211FS / FSI / VS | 独立 Rev 1.3 datasheet | 48 QFN；**新增 SGMII 与光纤模式**，VS 带 PTP/SyncE |

### 4.2 完整变体对照表

| 料号 | PHY ID | 封装 | 供电方式 | 温度 | 特殊功能 / 备注 |
|------|--------|------|----------|------|-----------------|
| RTL8211 | 0x001cc910 | — | — | 商业 | 初代千兆 |
| RTL8211B | 0x001cc912 | — | — | 商业 | 第二代 |
| RTL8211C | 0x001cc913 | 64-pin QFN | 片内开关稳压器 | 商业 | 三代，大封装 |
| RTL8211CL | 0x001cc913 | 48-pin LQFP | 片内开关稳压器 | 商业 | C 的 LQFP 精简版 |
| RTL8211DN | 0x001cc914 | — | — | 商业 | 第四代 |
| RTL8211E-VB-CG | 0x001cc915 | 48-pin QFN | 3.3/2.5V IO | 商业 | 五代主力，RGMII/GMII |
| RTL8211E-VL-CG | 0x001cc915 | 48-pin QFN | **1.5/1.8V 低电压 IO** | 商业 | VB 的低电压版 |
| RTL8211EG-VB-CG | 0x001cc915 | **64-pin QFN** | 3.3/2.5V | 商业 | 大封装、引脚更多 |
| RTL8211F-CG | 0x001cc916 | **40-pin QFN** | **开关稳压器（Switching Regulator）** | 商业 | 六代，55nm，MP 量产 |
| RTL8211FD-CG | 0x001cc916 | 40-pin QFN | **LDO 线性供电** | 商业 | F 的 LDO 版本，MP |
| RTL8211FI-CG | 0x001cc916 | 40-pin QFN | 开关稳压器 | **工业级** | F 的工业级 |
| RTL8211FDI-CG | 0x001cc916 | 40-pin QFN | LDO | **工业级** | FD 的工业级 |
| RTL8211F-VD | **0x001cc878** | — | — | 商业 | **缺少 PHYCR2 寄存器**，驱动专门处理（见 §4.4） |
| RTL8211FS-CG | 见 FS datasheet | 48-pin QFN | 片内开关稳压器 | 商业 | 新增 SGMII/光纤，MP |
| RTL8211FSI-CG | 见 FS datasheet | 48-pin QFN | 片内开关稳压器 | **工业级** | FS 的工业级 |
| RTL8211FS-VS-CG | 见 FS datasheet | 48-pin QFN | 片内开关稳压器 | 商业 | **支持 PTP（+SyncE）** |
| RTL8211FSI-VS-CG | 见 FS datasheet | 48-pin QFN | 片内开关稳压器 | **工业级** | 工业级 + PTP/SyncE |

### 4.3 E 代内部：VB / VL / EG 区别

三者同一 PHY ID（0x001cc915）、同一 Rev 1.6 datasheet：

— **E-VB**：48-pin QFN，IO 电压 3.3V/2.5V，最常用。
— **E-VL**：48-pin QFN，IO 电压降到 **1.5V/1.8V**，用于低电压 MAC 接口场景；与 VB 的核心差异是供电/IO 电平。
— **EG-VB**：**64-pin QFN**，封装更大、引出更多引脚，功能扩展空间更大。

### 4.4 F-VD 为什么特殊（驱动里的真实逻辑）

驱动源码（`realtek_main.c`）：

```c
#define RTL_8211FVD_PHYID   0x001cc878
...
priv->has_phycr2 = !(phy_id == RTL_8211FVD_PHYID);
```

— 普通 F 系列 PHY ID 是 `0x001cc916`，**F-VD 是独立 ID `0x001cc878`**。
— 驱动用 `has_phycr2` 标记：**只有 F-VD 这颗没有 PHYCR2（PHY Specific Control Register 2）**，其余 F 系列都有。
— 后续代码在访问 PHYCR2 前先判断 `if (!priv->has_phycr2) return;`，避免对 F-VD 读写不存在的寄存器。
— 结论：F-VD 是 F 的替代/升级料号，**软件上唯一需要特殊处理的就是缺 PHYCR2**，其余寄存器兼容。

### 4.5 F 代内部：F / FD / FI 怎么选

— **供电方式**：F（含 FI）用**片内开关稳压器（Switching Regulator）**，效率高但有开关噪声；**FD（含 FDI）改用 LDO 线性供电**，噪声低、电源更干净，适合对 EMI/模拟噪声敏感的设计。
— **温度等级**：带 I 的 FI / FDI 是**工业级（-40~85°C）**；不带 I 的 F / FD 是商业级。
— 四种组合齐全：F（开关+商业）、FD（LDO+商业）、FI（开关+工业）、FDI（LDO+工业），均为 40-pin QFN、同一 PHY ID。

### 4.6 FS 代相对 F 的升级

— 封装从 40-pin QFN 回到 **48-pin QFN**。
— **新增 SGMII 串行 MAC 接口**（F 只有 RGMII/GMII），并支持 **SerDes / 光纤（Fiber）模式**，可做电口↔光口、SGMII↔RGMII 桥接。
— **VS 版本新增 PTP 精密时间协议（IEEE 1588，硬件时间戳）与 SyncE 同步以太网**；普通 FS 不带，只有 VS 带。datasheet 目录里 PTP 章节明确标注 "(RTL8211FS(I)-VS Only)"。
— 仍保留 WOL、EEE、中断、片内开关稳压器、RGMII 等 F 代特性。
— 料号矩阵：FS / FSI（是否工业级）× 是否 VS（是否带 PTP），共 4 个料号。

---

## 5. E → F 的关键寄存器/上电迁移（选型易踩坑）

F 相对 E 不只是工艺升级，部分寄存器位置和上电默认值发生变化（datasheet/PCN 交叉确认）：

| 项目 | RTL8211E | RTL8211F |
|------|----------|----------|
| 状态寄存器 PHYSR1 | 页内直接地址 0x11 | 迁移到 **page 0xA43、地址 0x1A** |
| 中断状态 INSR | 地址 0x13 | 迁移到 **page 0xA43、地址 0x1D** |
| 中断使能 INER 上电默认 | 基本全开 | 默认**只使能 "PHY Register Accessible"**，其余需手动开 |
| 片内稳压器 | 可按配置关闭 | **不可关闭**，上电时序要求改变 |
| 工艺 | 较老 | 55nm，封装缩到 40 QFN |

— 含义：把 E 上的寄存器初始化代码直接搬到 F 可能失效，必须按新的分页（page select 0x1F / 0x1E）重新定位。
— F 系列常用分页：`0xA43`（PHYCR/PHYSR/INSR）、`0xD04`（LED）、`0xD08`（RGMII TX/RX）、`0xD8A`（WOL）、`0xD8C`（物理地址）。

---

## 6. 全家族 PHY ID 汇总（驱动识别用）

| PHY ID | 对应型号 | 驱动匹配方式 |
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
| — | RTL8211FS / FSI / VS | 见独立 datasheet（Rev 1.3） |

> 实时读取 PHY ID 的方法（Clause 22）：读寄存器 2（PHYID1，高 16 位）与寄存器 3（PHYID2，低 16 位），拼接成 32 位 ID。
> 设备上可直接用 `mdio` 工具（mdio-netlink）或 `ethtool` 查看；具体命令在后续寄存器控制手册里逐条给出。

---

## 7. 选型决策速查

— 只要**百兆、板子空间极小**：RTL8201F（32 QFN）。
— 百兆但要**传统 LQFP 易焊接**：RTL8201FL（48 LQFP）。
— 百兆且要**多 LED / 与千兆料 co-layout**：RTL8201FN（48 QFN，3 LED）。
— 千兆、常规 RGMII、成本敏感：**RTL8211F（40 QFN，开关电源）**。
— 千兆、**怕开关电源噪声/EMI**：RTL8211**FD**（LDO 版本）。
— 千兆、**宽温工业环境**：带 I 的 **FI / FDI**。
— 千兆、需要**低电压 1.5/1.8V IO**：RTL8211E-**VL**。
— 千兆、需要**SGMII / 光纤 / 电口光口桥接**：**RTL8211FS**。
— 千兆、需要 **IEEE 1588 PTP 硬件时间戳 / SyncE**：RTL8211FS-**VS**（工业场景选 FSI-VS）。
— 老设计/老主板上见到的：8201CP、8211B/C/DN 等，按 PHY ID 对号入座。
