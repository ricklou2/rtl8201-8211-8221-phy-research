> [English](rtl8201cp-register-manual.en.md) · [**简体中文**](rtl8201cp-register-manual.md) · [繁體中文](rtl8201cp-register-manual.zh-Hant.md)

## 目录

1. [概述与固件](#1-概述与固件)
2. [管理接口与配置方式](#2-管理接口与配置方式)
3. [标准 Clause 22 寄存器（0–6）](#3-标准-clause-22-寄存器06)
4. [私有 / 扩展寄存器（16–19、25）](#4-私有--扩展寄存器161925)
5. [测试模式与诊断](#5-测试模式与诊断)
6. [上电时序与复位](#6-上电时序与复位)
7. [寄存器地址速查表](#7-寄存器地址速查表)
8. [配置示例（命令可直接粘贴）](#8-配置示例命令可直接粘贴)

---

## 1. 概述与固件

### 1.1 芯片定位

— RTL8201CP 是 Realtek 经典百兆 PHY，单芯片集成 10Base-T 与 100Base-TX/100Base-FX，48-pin，用于 10/100M 快速以太网。
— 物理层功能：4B/5B 编解码、加扰/解扰（Scrambling/De-scrambling）、NRZ→NRZI→MLT-3 转换、时钟与数据恢复、自适应均衡（Adaptive Equalization）、自动极性校正。
— MAC 接口：**MII（18 信号，25MHz/2.5MHz）**，并支持 **7 线 SNI（Serial Network Interface，仅 10Mbps）**。
— 支持 IEEE 802.3u clause 28 自动协商（NWay）、流控（PAUSE）、auto crossover、硬件/MDIO 可配置速率/双工/协商能力。
— 光纤模式下支持远端故障指示 FEFI（Far End Fault Indication）。

### 1.2 固件情况

— **不需要任何外部固件/ramcode**。RTL8201CP 是纯硬件 PHY，上电后内部状态机自行工作，无 MCU、无 SPI Flash、无需要下载的微码。
— 所有配置通过硬件 strap（上电时锁存）或 MDIO 读写寄存器完成，掉电丢失，需重新配置（或由 strap 提供默认值）。

| 项目 | 结论 |
|------|------|
| 主机加载固件 | 不需要 |
| request_firmware | 无 |
| 内部 MCU / DSP 代码 | 无 MCU，纯状态机硬件实现 |
| 外部 SPI Flash | 无 |

### 1.3 PHY ID

| 寄存器 | 字段 | 值 |
|--------|------|----|
| 2（PHYID1） | 高 16 位 | `0x0000` |
| 3（PHYID2） | 低 16 位 | `0x8201` |
| 拼接 32 位 | 完整 PHY ID | **`0x00008201`** |

— 主线驱动：`PHY_ID_MATCH_EXACT(0x00008201)`，名称 "RTL8201CP Ethernet"。
— 本芯片 OUI 编码与新款 Realtek（0x001ccxxxx）不同，看到 `0x00008201` 即可判定为老款 8201CP。

---

## 2. 管理接口与配置方式

### 2.1 C22 管理帧结构

MDIO 一帧 64 个 MDC 周期，字段顺序：

| 字段 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 长度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 读 | 01 | 10 | 地址 | 地址 | Z0 | 数据 |
| 写 | 01 | 01 | 地址 | 地址 | 10 | 数据 |

— ST=01 表示 Clause 22；OP=10 读、OP=01 写。
— PHYAD 由 strap 决定（PHYAD[4:0]，与 LED 引脚复用），REGAD 为寄存器地址（0–31）。
— 数据宽度固定 16 bit。

### 2.2 访问类型

| 缩写 | 含义 |
|------|------|
| RO | Read Only 只读 |
| RW | Read/Write 读写 |
| RC | Read-Cleared 读后清零 |
| LH | Latch High 锁存高（故障状态保持，读后更新） |
| SC | Self-Clearing 自清零（写 1 触发后自动回 0） |

### 2.3 无分页机制

— RTL8201CP **没有页选择寄存器**（没有 0x1F PAGE_SEL），所有寄存器直接通过 5 bit REGAD 寻址，地址 0–31。
— 其中 16/17/18/19/25 是 Realtek 私有/扩展寄存器，仍在同一地址空间，无需切页。

### 2.4 设备上的访问命令

前提：内核启用 `CONFIG_MDIO_BUS` / mdio-netlink，用户态有 `mdio` 工具。以下 `eth1` 为 MAC 对应的 netdev，PHY 地址以 `0` 为例，实际按总线与 PHYAD 替换。

```bash
# 读寄存器（C22）
mdio eth1 read 0x00          # 读 PHY 0 的 BMCR
mdio eth1 read 0x01          # BMSR
mdio eth1 read 0x10          # 私有寄存器 16（NSR）

# 写寄存器
mdio eth1 write 0x00 0x1000  # 写 BMCR，bit12=1 使能自动协商
mdio eth1 write 0x00 0x8000  # 软复位（bit15）
```

ethtool 通用查看：

```bash
ethtool eth1                 # 速率/双工/协商
ethtool -i eth1              # 驱动与 PHY 信息
ethtool --phy-statistics eth1
```

### 2.5 标准配置流程

1. 读寄存器 2/3 确认 PHY ID = 0x00008201。
2. 配置寄存器 4（ANAR）：通告能力（速率/双工/PAUSE）。
3. 写寄存器 0 bit12=1 使能自动协商，再写 bit9=1 重启协商（或软复位）。
4. 轮询寄存器 1 bit5（Auto-Negotiation Complete）直到为 1。
5. 读寄存器 0 bit13（速率）、bit8（双工）获取协商结果，或读 BMSR。

---

## 3. 标准 Clause 22 寄存器（0–6）

### 3.1 Register 0 — BMCR（Basic Mode Control Register）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW, SC | 0 | 1=软复位，把所有寄存器恢复默认；自清零。0=正常 |
| 14 | Loopback | RW | 0 | 1=使能环回，发送 nibble TXD[3:0] 路由到接收数据通路；0=正常 |
| 13 | Spd_Set | RW | 0 | 速率选择：1=100Mbps，0=10Mbps。协商完成后反映速率状态；100Base-FX 模式下只读 |
| 12 | Auto Negotiation Enable | RW | 1 | 1=使能 NWay；0=关闭，由 bit13、bit8 决定速率/双工。100Base-FX 下只读 |
| 11 | Power Down | RW | 0 | 1=掉电（含内部晶振），MDC/MDIO 仍可访问；0=正常 |
| 10 | Reserved | — | — | 保留 |
| 9 | Restart Auto Negotiation | RW, SC | 0 | 1=重启 NWay 自动协商；0=正常 |
| 8 | Duplex Mode | RW | 0 | 协商关闭时设双工：1=全双工，0=半双工；协商完成后反映双工状态 |
| 7:0 | Reserved | — | — | 保留 |

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000   # 软复位
mdio eth1 write 0x00 0x1200   # 使能 AN 并重启协商
```

### 3.2 Register 1 — BMSR（Basic Mode Status Register）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | 1=支持 T4（本芯片不支持，恒 0） |
| 14 | 100Base-TX_FD | RO | 1 | 1=支持 100Base-TX 全双工 |
| 13 | 100Base-TX_HD | RO | 1 | 1=支持 100Base-TX 半双工 |
| 12 | 10Base-T_FD | RO | 1 | 1=支持 10Base-T 全双工 |
| 11 | 10Base-T_HD | RO | 1 | 1=支持 10Base-T 半双工 |
| 10:7 | Reserved | RO | — | 保留 |
| 6 | MF Preamble Suppression | RO | 1 | 1=接受前导抑制帧；复位后首个事务至少需 32 个前导位，之后一个 idle bit 即可 |
| 5 | Auto Negotiation Complete | RO | 0 | 1=协商完成，0=未完成 |
| 4 | Remote Fault | RO, LH | 0 | 1=检测到远端故障（锁存高，读后更新）；100Base-FX 下见 §5.4 FEFI |
| 3 | Auto Negotiation Ability | RO | 1 | 1=支持自动协商，0=不支持 |
| 2 | Link Status | RO, LL | 0 | 1=链路建立，0=链路失败（链路从有变无时刻锁存，读后更新） |
| 1 | Jabber Detect | RO, LH | 0 | 1=检测到 Jabber，0=未检测 |
| 0 | Extended Capability | RO | 1 | 1=有扩展寄存器能力 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（PHY Identifier Register 1）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | PHYID1 | RO | 0x0000 | PHY 标识高 16 位 |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2（PHY Identifier Register 2）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | PHYID2 | RO | 0x8201 | PHY 标识低 16 位 |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR（Auto-Negotiation Advertising Register）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NP | RO | 0 | Next Page 位：0=发送主页能力数据，1=发送下一页 |
| 14 | ACK | RO | 0 | 1=确认收到链路伙伴能力数据字（本端不主动置位） |
| 13 | RF | RW | 0 | 1=通告远端故障检测能力，0=不通告 |
| 12 | Reserved | — | — | 保留 |
| 11 | TXFC | RW | 0 | 1=本端支持 TX 流控（PAUSE） |
| 10 | RXFC | RW | 0 | 1=本端支持 RX 流控 |
| 9 | T4 | RO | 0 | 100Base-T4 支持（本芯片恒 0） |
| 8 | TXFD | RW | 1 | 1=支持 100Base-TX 全双工 |
| 7 | TX | RW | 1 | 1=支持 100Base-TX 半双工 |
| 6 | 10FD | RW | 1 | 1=支持 10Base-T 全双工 |
| 5 | 10 | RW | 1 | 1=支持 10Base-T 半双工 |
| 4:0 | Selector | RW | 00001 | 选择子字段，仅 00001=CSMA/CD（IEEE 802.3），无其他协议 |

```bash
mdio eth1 read 0x04
mdio eth1 write 0x04 0x01E1   # 通告 10/100 全/半双工
```

### 3.6 Register 5 — ANLPAR（Auto-Negotiation Link Partner Ability Register）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NP | RO | 0 | 链路伙伴 Next Page 位 |
| 14 | ACK | RO | 0 | 链路伙伴确认位 |
| 13 | RF | RO | 0 | 链路伙伴远端故障 |
| 12 | Reserved | RO | — | 保留 |
| 11 | TXFC | RO | 0 | 链路伙伴 TX 流控 |
| 10 | RXFC | RO | 0 | 链路伙伴 RX 流控 |
| 9 | T4 | RO | 0 | 链路伙伴 T4 |
| 8 | TXFD | RO | 0 | 链路伙伴 100TX 全双工 |
| 7 | 100BASE-TX | RO | 0 | 链路伙伴 100TX 半双工；并行检测建立链路时也置 1 |
| 6 | 10FD | RO | 0 | 链路伙伴 10 全双工 |
| 5 | 10Base-T | RO | 0 | 链路伙伴 10 半双工；10Base-T 并行检测建立链路时置 1 |
| 4:0 | Selector | RO | 00000 | 链路伙伴选择子 |

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER（Auto-Negotiation Expansion Register）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:5 | Reserved | — | — | 保留 |
| 4 | MLF | RO | 0 | 1=发生多链路故障（Multiple Link Fault），0=无故障 |
| 3 | LP_NP_ABLE | RO | 0 | 1=链路伙伴支持 Next Page，0=不支持 |
| 2 | NP_ABLE | RO | 0 | 本端能否发送额外 Next Page（内部使用） |
| 1 | PAGE_RX | RO, LH | 0 | 收到新 LCW 代码字页时置 1，读寄存器 5 时自动清零 |
| 0 | LP_NW_ABLE | RO | 0 | 1=链路伙伴支持 NWay 自动协商，0=不支持 |

```bash
mdio eth1 read 0x06
```

---

## 4. 私有 / 扩展寄存器（16–19、25）

### 4.1 Register 16 — NSR（NWay Setup Register）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | Reserved | — | — | 保留 |
| 11 | ENNWLE | RW | 0 | 1=LED4 引脚指示链路脉冲（link pulse） |
| 10 | Testfun | RW | 0 | 1=自动协商使用内部定时器（测试用途） |
| 9 | NWLPBK | RW | 0 | 1=NWay 进入环回模式 |
| 8:3 | Reserved | — | — | 保留 |
| 2 | FLAGABD | RO | 0 | 1=自动协商经历能力检测（Ability Detect）状态 |
| 1 | FLAGPDF | RO | 0 | 1=自动协商经历并行检测故障（Parallel Detect Fault）状态 |
| 0 | FLAGLSC | RO | 0 | 1=自动协商经历链路状态检查（Link Status Check）状态 |

```bash
mdio eth1 read 0x10
```

### 4.2 Register 17 — LBREMR（Loopback, Bypass, Receiver Error Mask Register）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | RPTR | RW | 0 | 1=进入中继器（repeater）模式 |
| 14 | BP_4B5B | RW | 0 | 1=旁路 4B/5B 与 5B/4B 编码器 |
| 13 | BP_SCR | RW | 0 | 1=旁路加扰/解扰器（scrambler/descrambler） |
| 12 | LDPS | RW | 0 | 1=进入 Link Down Power Saving 模式 |
| 11 | AnalogOFF | RW | 0 | 1=关断发射机和接收机的模拟功能 |
| 10 | Reserved | — | 0 | 保留 |
| 9 | LB | RW | 0 | 1=使能 DSP Loopback |
| 8 | F_Link_10 | RW | 1 | 诊断时强制 10Mbps 良好链路 |
| 7 | F_Link_100 | RW | 1 | 诊断时强制 100Mbps 良好链路 |
| 6 | JBNK | RW | 1 | 1=10Base-T 下使能 Jabber 功能 |
| 5 | CODE_err | RW | 0 | 1=使能 code 错误检测被报告 |
| 4 | PME_err | RW | 0 | 1=使能 pre-mature 结束错误被报告 |
| 3 | LINK_err | RW | 0 | 1=使能 link 错误检测被报告 |
| 2 | PKT_err | RW | 0 | 1=使能因 722ms 超时导致的分组错误被报告 |
| 1 | FXMODE | RO | 0 | 1=当前为 Fiber Mode，0=非光纤模式 |
| 0 | RMIIMODE | RO | 0 | 1=当前为 RMII 模式（本芯片实际为 MII/SNI，正常读 0） |

```bash
mdio eth1 read 0x11
```

### 4.3 Register 18 — REC（RX_ER Counter）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | RXERCNT | RO | 0x0000 | 16 bit 计数器，每收到一个无效分组加 1；链路建立期间有效 |

```bash
mdio eth1 read 0x12
```

### 4.4 Register 19 — SNR Display Register

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:4 | Reserved | — | — | Realtek 测试模式内部使用，未经 Realtek 许可不得更改 |
| 3:0 | SNR | RW | 0000 | 4 bit 信噪比（Signal-to-Noise Ratio）显示值 |

```bash
mdio eth1 read 0x13
```

### 4.5 Register 25 — Test Register

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | Test | — | — | 内部测试保留 |
| 11:7 | PHYAD[4:0] | RO | 00001 | 回读外部 PHY 地址配置引脚（strap）锁存的 PHY 地址 |
| 6:2 | Test | — | — | 内部测试保留 |
| 1 | LINK10 | RO | 0 | 1=10Base-T 链路建立，0=未建立 |
| 0 | LINK100 | RO | 0 | 1=100Base-FX 或 100Base-TX 链路建立，0=未建立 |

```bash
mdio eth1 read 0x19
```

---

## 5. 测试模式与诊断

### 5.1 环回（Loopback）

本芯片提供多级环回，通过不同寄存器位组合，环回点从 MAC 侧到模拟前端依次深入：

— **BMCR Loopback（reg0 bit14）**：标准 MII 侧环回，TXD[3:0] 直接路由到 RXD，不经过物理链路。
— **NWay Loopback（reg16 bit9 NWLPBK）**：协商状态机环回。
— **DSP Loopback（reg17 bit9 LB）**：DSP 侧环回，更靠近模拟前端。
— 旁路控制（reg17）：BP_4B5B（旁路编解码）、BP_SCR（旁路加扰）、AnalogOFF（关模拟），用于把环回点定位在不同层级。

### 5.2 强制链路诊断

— reg17 bit8 F_Link_10、bit7 F_Link_100：默认均为 1，强制对应速率良好链路，用于在不接对端时验证内部数据通路。
— reg19 SNR：读取 4 bit 信噪比，评估链路质量。
— reg18 REC：统计无效分组数，配合环回做误码/丢包测试。

### 5.3 完整测试操作流程

以验证内部发送→接收数据通路为例：

1. 读 reg2/3 确认身份。
2. 写 reg17 配置旁路与环回点（如 `BP_SCR=1` 旁路加扰）。
3. 写 reg17 bit9 `LB=1` 使能 DSP 环回，或写 reg0 bit14 使能 MII 环回。
4. 从 MAC 侧发送已知测试帧。
5. 读 reg18（REC）确认无 RX_ER 累加；读 reg19（SNR）确认信噪比。
6. 测试结束写 reg17 恢复 0，再写 reg0 bit15 软复位恢复默认。

### 5.4 中继器模式

— reg17 bit15 RPTR=1 进入 repeater 模式，用于中继器/集线器应用。

### 5.5 远端故障（FEFI）

— 光纤模式下，BMSR bit4 Remote Fault 反映 FEFI；ANAR bit13 可设置是否通告远端故障能力。
— 100Base-FX 模式检测到 in-band 信号 Far-End-Fault 时，BMSR bit4 锁存为 1。

---

## 6. 上电时序与复位

### 6.1 电源轨

| 电源 | 引脚 | 电压 | 用途 |
|------|------|------|------|
| AVDD33 | 36 | 3.3V | 模拟电源 |
| DVDD33 | 14, 48 | 3.3V | 数字电源 |
| AGND | 29, 35 | 0V | 模拟地 |
| DGND | 11, 17, 45 | 0V | 数字地 |

— 模拟/数字电源均为 3.3V，AGND/DGND 应在低阻大面积地平面汇接，各电源引脚就近放 0.1µF 去耦电容。

### 6.2 硬件复位（RESETB，pin 42）

— RESETB 低电平有效。完整复位需拉低至少 **10ms**。
— 复位释放后所有寄存器恢复默认值，strap 重新锁存。

### 6.3 软件复位

— 写 BMCR bit15=1 触发软复位，该位自清零，复位期间所有寄存器恢复默认。

### 6.4 上电 strap 锁存

— 上电/复位时，PHYAD[4:0]（与 LED 引脚复用）等配置被锁存，决定默认 PHY 地址与工作模式。
— reg25 bit11:7 可回读 strap 锁存的 PHY 地址。

### 6.5 电源反馈引脚

— PWFBIN（pin 8）/PWFB OUT（pin 32）为电源反馈引脚。PWFB OUT 接 22µF 钽电容（频率补偿）+ 0.1µF 去耦电容，经磁珠接到 3.3V；PWFBIN 为电源转换反馈输入。

---

## 7. 寄存器地址速查表

| 地址 | 缩写 | 名称 | 类型 |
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

## 8. 配置示例（命令可直接粘贴）

### 8.1 确认芯片身份

```bash
mdio eth1 read 0x02    # 期望 0x0000
mdio eth1 read 0x03    # 期望 0x8201 → 0x00008201 = RTL8201CP
```

### 8.2 使能自动协商并通告全部能力

```bash
mdio eth1 write 0x04 0x01E1   # 通告 10/100 全/半双工
mdio eth1 write 0x00 0x1200   # bit12=1 使能 AN，bit9=1 重启协商
mdio eth1 read 0x01           # bit5=1 表示完成
```

### 8.3 强制 100M 全双工（关闭协商）

```bash
mdio eth1 write 0x00 0x2000   # bit13=1（100M），bit12=0（关协商），bit8=1（全双工）
```

### 8.4 进入 MII 环回

```bash
mdio eth1 write 0x00 0x4000   # bit14=1 loopback
```

### 8.5 掉电与恢复

```bash
mdio eth1 write 0x00 0x0800   # bit11=1 power down
mdio eth1 write 0x00 0x0000   # 恢复正常
```

### 8.6 读诊断信息

```bash
mdio eth1 read 0x13    # SNR 信噪比（低 4 bit）
mdio eth1 read 0x12    # RX_ER 无效分组计数
mdio eth1 read 0x19    # Test：bit0=100M link，bit1=10M link
```

### 8.7 软复位

```bash
mdio eth1 write 0x00 0x8000   # bit15=1，自清零
```
