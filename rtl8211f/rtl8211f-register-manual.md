> [English](rtl8211f-register-manual.en.md) · [**简体中文**](rtl8211f-register-manual.md) · [繁體中文](rtl8211f-register-manual.zh-Hant.md)

## 目录

1. [概述与固件](#1-概述与固件)
2. [管理接口与配置方式](#2-管理接口与配置方式)
3. [Page 0 标准寄存器（0–15）](#3-page-0-标准寄存器015)
4. [Page 0xa42 / 0xa43 核心私有寄存器](#4-page-0xa42--0xa43-核心私有寄存器)
5. [其他分页寄存器（0xa46 / 0xd04 / 0xd08 / 0xd40）](#5-其他分页寄存器0xa46--0xd04--0xd08--0xd40)
6. [WOL 寄存器组（驱动 0xd8a / 0xd8c，datasheet 未公开 bit 表）](#6-wol-寄存器组驱动-0xd8a--0xd8cdatasheet-未公开-bit-表)
7. [MMD EEE 寄存器（Device 3/7）](#7-mmd-eee-寄存器device-37)
8. [测试模式与诊断](#8-测试模式与诊断)
9. [上电时序与复位](#9-上电时序与复位)
10. [寄存器地址速查表](#10-寄存器地址速查表)
11. [配置示例（命令可直接粘贴）](#11-配置示例命令可直接粘贴)

---

## 1. 概述与固件

### 1.1 芯片定位与变体

RTL8211F 是 Realtek 千兆 PHY，55nm 工艺，40-pin QFN，集成 10/100/1000M，支持 RGMII、自动协商、auto-MDIX、EEE、WOL、中断。

| 料号 | 供电方式 | 温度 | 备注 |
|------|----------|------|------|
| RTL8211F-CG | 片内开关稳压器 | 商业 | 标准 |
| RTL8211FD-CG | LDO 线性供电 | 商业 | 低噪声 |
| RTL8211FI-CG | 开关稳压器 | 工业级 | 工业 |
| RTL8211FDI-CG | LDO | 工业级 | 工业低噪声 |
| RTL8211F-VD | — | 商业 | 独立 PHY ID，**缺 PHYCR2** |

### 1.2 固件情况

— **不需要任何外部固件/ramcode**。纯硬件 PHY，无 MCU、无 SPI Flash、无需要下载的微码。
— 配置通过硬件 strap 或 MDIO 寄存器完成，掉电丢失。

| 项目 | 结论 |
|------|------|
| 主机加载固件 | 不需要 |
| request_firmware | 无 |
| 内部 MCU / DSP | 无 MCU，纯状态机 |
| 外部 SPI Flash | 无 |

### 1.3 PHY ID

| 料号 | reg2 | reg3 | 拼接 |
|------|------|------|------|
| F/FD/FI/FDI | `0x001c` | `0xc916` | **`0x001cc916`** |
| F-VD | `0x001c` | `0xc878` | **`0x001cc878`** |

reg3（916）内部：bit15:10 OUI_LSB=`110010`，bit9:4 Model=`010001`，bit3:0 Revision=`0110`。

— 主线驱动：`PHY_ID_MATCH_EXACT(0x001cc916)` 与 `PHY_ID_MATCH_EXACT(0x001cc878)`。
— F-VD：`priv->has_phycr2 = !(phy_id == 0x001cc878)`，F-VD 无 PHYCR2，访问前判断 `if (!priv->has_phycr2) return;`。

---

## 2. 管理接口与配置方式

### 2.1 C22 管理帧

| 字段 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 长度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 读 | 01 | 10 | 地址 | 地址 | Z0 | 数据 |
| 写 | 01 | 01 | 地址 | 地址 | 10 | 数据 |

### 2.2 单级分页机制（关键）

本芯片通过 **reg31（PAGSR）bit11:0** 切换页（实际有效位为 8 bit 页号），默认页 `0xa42`。访问 IEEE 标准寄存器 0–15 时，reg31 写 0 或 0xa42。

datasheet 寄存器映射涉及的主要页：

| 页 | 用途 |
|------|------|
| 0x00 / 0xa42 | 标准寄存器 0–15；0xa42 还含 INER(reg18) |
| 0xa43 | PHYCR1/PHYCR2/PHYSR/INSR/PAGSR |
| 0xa46 | PHYSCR |
| 0xd04 | LCR、EEELCR（LED） |
| 0xd08 | MIICR（含驱动 TXCR/RXCR，RGMII 延迟） |
| 0xd40 | INTBCR |
| 0xd8a / 0xd8c | WOL 事件/物理地址（驱动使用，datasheet 未公开 bit 表） |

切页方法：写 reg31 = 目标页，再读写该页寄存器；结束写回 0xa42 或 0。

### 2.3 MMD 间接访问

— reg13 MACR（Function bit15:14 + DEVAD bit4:0）+ reg14 MAADR（16 bit），访问 MMD Device 3/7 的 EEE 寄存器。
— Function：00=地址，01=数据无自增，10=读写自增，11=仅写自增。

### 2.4 访问类型

| 缩写 | 含义 |
|------|------|
| RO | 只读 |
| RW | 读写 |
| RC | 读后清零 |
| LH | 锁存高 |
| SC | 自清零 |
| WO | 只写 |

---

## 3. Page 0 标准寄存器（0–15）

### 3.1 Register 0 — BMCR（Table 22）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1=PHY 软复位，reg0/1 恢复默认；自清零 |
| 14 | Loopback | RW | 0 | 1=PCS 环回（RGMII TX 路由到 RX），0=关闭 |
| 13 | Speed[0] | RW | 0 | 速率低位，强制模式配合 bit6 |
| 12 | ANE | RW | 1 | 1=使能自动协商，0=关闭 |
| 11 | PWD | RW | 0 | 1=掉电（仅管理接口与逻辑活），0=正常 |
| 10 | Isolate | RW | 0 | 1=RGMII 隔离（MDC/MDIO 仍活），0=正常 |
| 9 | Restart_AN | RW/SC | 0 | 1=重启协商，0=正常 |
| 8 | Duplex | RW | 0 | 1=全双工，0=半双工；仅强制模式有效 |
| 7 | Collision Test | RW | 0 | 1=碰撞测试，0=正常 |
| 6 | Speed[1] | RW | 1 | 速率高位 |
| 5 | Uni-directional enable | RW | 0 | 1=允许无视链路单向发送，0=仅链路建立时发送 |
| 4:0 | RSVD | RO | 00000 | 保留 |

强制速率（bit6/13）：11/10 保留，01=100M，00=10M。

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000
```

### 3.2 Register 1 — BMSR（Table 23）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | 不支持，恒 0 |
| 14 | 100Base-TX(full) | RO | 1 | 1=能做 100TX 全双工 |
| 13 | 100Base-TX(half) | RO | 1 | 1=能做 100TX 半双工 |
| 12 | 10Base-T(full) | RO | 1 | 1=能做 10 全双工 |
| 11 | 10Base-T(half) | RO | 1 | 1=能做 10 半双工 |
| 10 | 10Base-T2(full) | RO | 0 | 不支持，恒 0 |
| 9 | 10Base-T2(half) | RO | 0 | 不支持，恒 0 |
| 8 | 1000Base-T Ext Status | RO | 1 | 1=支持 reg15 扩展状态，恒 1 |
| 7 | Uni-directional ability | RO | 0 | 单向能力 |
| 6 | Preamble Suppression | RO | 0 | 0=默认不接受前导抑制 |
| 5 | Auto-Negotiation Complete | RO | 0 | 1=协商完成（reg5/6/8 有效），0=未完成 |
| 4 | Remote Fault | RC/LH | 0 | 1=远端故障（读/复位清零），0=无 |
| 3 | Auto-Negotiation Ability | RO | 1 | 1=能做协商，0=不能 |
| 2 | Link Status | RO | 0 | 1=链路建立，0=失败；需读两次确认当前状态 |
| 1 | Jabber Detect | RC/LH | 0 | 1=检测到 Jabber，0=未检测 |
| 0 | Extended Capability | RO | 1 | 1=有扩展能力，恒 1 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（Table 24）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI_MSB | RO | 0x001c | OUI bit3:18，Realtek OUI=0x001cc732 |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2（Table 25）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI bit19:24 |
| 9:4 | Model Number | RO | 010001 | 型号编号 |
| 3:0 | Revision Number | RO | 0110 | 版本号 |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR（Table 26）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NextPage | RW | 0 | 1=需要额外下一页，0=不需要 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Remote Fault | RW | 0 | 1=置 Remote Fault，0=无 |
| 12 | RSVD | RO | 0 | 保留 |
| 11 | Asymmetric PAUSE | RW | 0 | 1=支持非对称 PAUSE，0=不支持 |
| 10 | PAUSE | RW | 0 | 1=支持 PAUSE 帧，0=不支持 |
| 9 | 100Base-T4 | RO | 0 | 恒 0 |
| 8 | 100Base-TX(Full) | RW | 1 | 1=通告 100TX 全双工，0=不通告 |
| 7 | 100Base-TX(Half) | RW | 1 | 1=通告 100TX 半双工，0=不通告 |
| 6 | 10Base-T(Full) | RW | 1 | 1=通告 10 全双工，0=不通告 |
| 5 | 10Base-T(Half) | RW | 1 | 1=通告 10 半双工，0=不通告 |
| 4:0 | Selector Field | RO | 00001 | 00001=IEEE 802.3 |

```bash
mdio eth1 read 0x04
```

### 3.6 Register 5 — ANLPAR（Table 27）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 对端 Next Page |
| 14 | ACK | RO | 0 | 对端确认 |
| 13 | Remote Fault | RO | 0 | 对端远端故障 |
| 12 | RSVD | RO | 0 | 保留 |
| 11:5 | Technology Ability Field | RO | 0000000 | 对端能力 bit11:5 |
| 4:0 | Selector Field | RO | 00000 | 对端选择子 |

注：reg5 仅在 reg1 bit5 协商完成后有效。

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER（Table 28）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:7 | RSVD | RO | — | 保留 |
| 6 | RX NP location ability | RO | 1 | 1=接收下一页存储位置由 bit6:5 指定 |
| 5 | RX NP location | RO | 1 | 1=对端下一页存 reg8，0=存 reg5 |
| 4 | Parallel Detection Fault | RC/LH | 0 | 1=并行检测故障，0=无故障 |
| 3 | Link Partner Next Page Able | RO | 0 | 1=对端支持 Next Page，0=不支持 |
| 2 | Local Next Page Able | RO | 1 | 本端支持 Next Page（恒 1） |
| 1 | Page Received | RC/LH | 0 | 1=收到新 LCW，0=未收到 |
| 0 | Link Partner AN capable | RO | 0 | 1=对端支持协商，0=不支持 |

```bash
mdio eth1 read 0x06
```

### 3.8 Register 7 — ANNPTR（Table 29）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 1=还有更多页，0=无 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Message Page | RW | 1 | 1=消息页，0=非格式页 |
| 12 | Acknowledge 2 | RW | 0 | 1=本端能遵守消息，0=不能 |
| 11 | Toggle | RO | 0 | Toggle 位 |
| 10:0 | Message/Unformatted Field | RW | 0x001 | 消息/非格式内容 |

```bash
mdio eth1 read 0x07
```

### 3.9 Register 8 — ANNPRR（Table 30）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 对端 LCW bit15 |
| 14 | Acknowledge | RO | 0 | 对端 LCW bit14 |
| 13 | Message Page | RO | 0 | 对端 LCW bit13 |
| 12 | Acknowledge 2 | RO | 0 | 对端 LCW bit12 |
| 11 | Toggle | RO | 0 | 对端 LCW bit11 |
| 10:0 | Message/Unformatted Field | RO | 0x00 | 对端 LCW bit10:0 |

```bash
mdio eth1 read 0x08
```

### 3.10 Register 9 — GBCR（Table 31）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Test Mode | RW | 000 | 测试模式，见下 |
| 12 | MASTER/SLAVE Manual Enable | RW | 0 | 1=手动主从，0=自动 |
| 11 | MASTER/SLAVE Config Value | RW | 0 | 1=手动 MASTER，0=手动 SLAVE |
| 10 | Port Type | RW | 0 | 1=优选多端口(MASTER)，0=单端口(SLAVE) |
| 9 | 1000Base-T Full Duplex | RW | 1 | 1=通告 1000T 全双工，0=不通告 |
| 8 | RSVD | RW | 0 | 保留 |
| 7:0 | RSVD | RO | 0 | 保留 |

Test Mode：000 正常；001 测试1 TX Jitter；010 测试2 TX Jitter（MASTER）；011 测试3 TX Jitter（SLAVE）；100 测试4 TX Distortion；101/110/111 保留。

```bash
mdio eth1 read 0x09
```

### 3.11 Register 10 — GBSR（Table 32）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | MASTER/SLAVE Config Fault | RO/LH | 0 | 1=主从配置故障，0=无 |
| 14 | MASTER/SLAVE Config Resolution | RO | 0 | 1=本端 resolve 为 MASTER，0=SLAVE |
| 13 | Local Receiver Status | RO | 0 | 1=本地接收器 OK，0=不 OK |
| 12 | Remote Receiver Status | RO | 0 | 1=对端接收器 OK，0=不 OK |
| 11 | LP 1000Base-T FD Capability | RO | 0 | 1=对端能做 1000T 全双工，0=不能 |
| 10 | LP 1000Base-T HD Capability | RO | 0 | 1=对端能做 1000T 半双工，0=不能 |
| 9:8 | RSVD | RO | 00 | 保留 |
| 7:0 | Idle Error Count | RO/RC | 0x00 | Idle 错误计数，到 0xff 停止 |

```bash
mdio eth1 read 0x0a
```

### 3.12 Register 13 — MACR（Table 33）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00 地址，01 数据无自增，10 读写自增，11 仅写自增 |
| 13:5 | RSVD | RO | 000000000 | 保留 |
| 4:0 | DEVAD | WO | 00000 | MMD 设备地址 |

### 3.13 Register 14 — MAADR（Table 34）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | 地址模式=MMD 地址，数据模式=读写数据 |

### 3.14 Register 15 — GBESR（Table 35）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 1000Base-X FD | RO | 0 | 1=能做 1000X 全双工，0=不能 |
| 14 | 1000Base-X HD | RO | 0 | 1=能做 1000X 半双工，0=不能 |
| 13 | 1000Base-T FD | RO | 1 | 1=能做 1000T 全双工，0=不能 |
| 12 | 1000Base-T HD | RO | 1 | 1=能做 1000T 半双工，0=不能 |
| 11:0 | RSVD | RO | 0x000 | 保留 |

---

## 4. Page 0xa42 / 0xa43 核心私有寄存器

### 4.1 Page 0xa42 Register 18 — INER（Interrupt Enable，Table 36）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | — | 保留 |
| 10 | Jabber Interrupt | RW | 0 | 1=使能 Jabber 中断，0=屏蔽 |
| 9 | ALDPS State Change Interrupt | RW | 0 | 1=使能 ALDPS 状态变化中断，0=屏蔽 |
| 8 | RSVD | RO | 0 | 保留 |
| 7 | PME (Power Management Event of WOL) | RW | 0 | 1=使能 WOL/PME 中断，0=屏蔽 |
| 6 | RSVD | RO | 0 | 保留 |
| 5 | PHY Register Accessible Interrupt | RW | 1 | 1=使能 PHY 寄存器可访问中断，0=屏蔽 |
| 4 | Link Status Change Interrupt | RW | 0 | 1=使能链路变化中断，0=屏蔽 |
| 3 | Auto-Negotiation Completed Interrupt | RW | 0 | 1=使能协商完成中断，0=屏蔽 |
| 2 | Page Received Interrupt | RW | 0 | 1=使能收到页中断，0=屏蔽 |
| 1 | RSVD | RO | 0 | 保留 |
| 0 | Auto-Negotiation Error Interrupt | RW | 0 | 1=使能协商错误中断，0=屏蔽 |

注：reg29（INSR）对应位始终反映中断行为，INER 只屏蔽 INTB 引脚事件。

```bash
mdio eth1 write 0x1f 0x0a42
mdio eth1 read 0x12
mdio eth1 write 0x1f 0x0000
```

### 4.2 Page 0xa43 Register 24 — PHYCR1（PHY Specific Control 1，Table 37）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 24:14 | RSVD | RO | — | 保留 |
| 13 | PHYAD_0 Enable | RW | 1 | 1=响应地址 0（广播），MDC/MDIO 会响应 |
| 12 | ALDPS XTAL-OFF Enable | RW | 0 | 1=ALDPS 模式关 XTAL（bit2=1 时有效），0=不关 |
| 11:10 | RSVD | RO | 00 | 保留 |
| 9 | MDI Mode Manual Configuration Enable | RW | 0 | 1=手动 MDI 配置，0=自动 |
| 8 | MDI Mode | RW | 1 | 1=MDI，0=MDIX（bit9=1 时有效） |
| 7 | TX CRS Enable | RW | 0 | 1=发送时断言 CRS，0=从不断言 |
| 6 | PHYAD Non-zero Detect | RW | 0 | 1=地址 0 锁存首个非零 PHYAD，0=不锁存 |
| 5 | RSVD | RO | 0 | 保留 |
| 4 | Preamble Check Enable | RW | 1 | 1=接收 MDC/MDIO 时检查前导，0=不检查 |
| 3 | Jabber Detection Enable | RW | 1 | 1=使能 Jabber 检测，0=关闭 |
| 2 | ALDPS Enable | RW | 0 | 1=使能 Link Down Power Saving，0=关闭 |
| 1 | ALDPS PLL-OFF Enable | RW | 0 | 1=ALDPS 关 PLL（bit2=1 时），0=不关 |
| 0 | RSVD | RO | 0 | 保留 |

关闭自动交叉并固定 MDI/MDIX：先写 bit9=1、bit8=1(MDI)/0(MDIX)，再写 reg0 bit15=1 做 PHY 复位。

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x18
mdio eth1 write 0x1f 0x0000
```

### 4.3 Page 0xa43 Register 25 — PHYCR2（PHY Specific Control 2，Table 38）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 25:14 | RSVD | RO | — | 保留 |
| 13:12 | CLKOUT SSC Capability Select | RW | 00 | 00=普通 CLKOUT，11=CLKOUT 带 SSC，其他保留 |
| 11 | CLKOUT Frequency Select | RW | 1 | 1=125MHz，0=25MHz |
| 10:8 | RSVD | RO | 000 | 保留 |
| 7 | CLKOUT SSC Enable | RW | 0 | 1=CLKOUT 扩频时钟使能，0=关闭 |
| 6 | RSVD | RO | 1 | 保留 |
| 5 | PHY-mode EEE Enable | RW | 1 | 1=PHY 模式使能 EEE，0=关闭 |
| 4 | RSVD | RO | 0 | 保留 |
| 3 | SYSCLK SSC Enable | RW | 0 | 1=系统时钟 SSC 使能，0=关闭 |
| 2 | RSVD | RO | 0 | 保留 |
| 1 | RXC Enable | RW | 1 | 1=RXC 时钟输出使能，0=关闭 |
| 0 | CLKOUT Enable | RW | 1 | 1=CLKOUT 输出使能，0=关闭 |

注：设置这些位后应发一次 PHY 复位（reg0 bit15=1）。F-VD 无此寄存器。

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x19
mdio eth1 write 0x1f 0x0000
```

### 4.4 Page 0xa43 Register 26 — PHYSR（PHY Specific Status，Table 39）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | RSVD | RO | 0 | 保留 |
| 14 | ALDPS State | RO | 0 | 1=进入 Link Down 省电（3 秒后反映），0=未进入 |
| 13 | MDI Plug | RO | 0 | 1=已插网线，0=未插 |
| 12 | NWay Enable | RO | 1 | 1=自动协商使能，0=关闭 |
| 11 | Master Mode | RO | 0 | 1=主从模式中为 Master，0=Slave |
| 10:9 | RSVD | RO | 00 | 保留 |
| 8 | EEE capability | RO | 0 | 1=本端与对端当前速率都支持 EEE，0=否 |
| 7 | Rxflow Enable | RO | 0 | 1=Rx 流控使能，0=关闭 |
| 6 | Txflow Enable | RO | 0 | 1=Tx 流控使能，0=关闭 |
| 5:4 | Speed | RO | 00 | 11=保留，10=1000M，01=100M，00=10M |
| 3 | Duplex | RO | 0 | 1=全双工，0=半双工 |
| 2 | Link (Real Time) | RO | 0 | 1=实时链路 OK，0=不 OK |
| 1 | MDI Crossover Status | RO | 1 | 1=MDI，0=MDI 交叉 |
| 0 | Jabber (Real Time) | RO | 0 | 1=实时 Jabber，0=无 |

注：bit11 仅千兆模式有效；bit8 在 10M 时指示设备 EEE 能力。

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x1a
mdio eth1 write 0x1f 0x0000
```

### 4.5 Page 0xa43 Register 29 — INSR（Interrupt Status，Table 40）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | 00000 | 保留 |
| 10 | Jabber | RO/RC | 0 | 1=检测到 Jabber，0=未检测 |
| 9 | ALDPS State Change | RO/RC | 0 | 1=ALDPS 状态变化，0=未变化 |
| 8 | RSVD | RO | 0 | 保留 |
| 7 | PME (WOL Event) | RO/RC | 0 | 1=WOL 事件发生，0=未发生 |
| 6 | RSVD | RO | 0 | 保留 |
| 5 | PHY Register Accessible | RO/RC | 0 | 1=可通过 MDC/MDIO 访问，0=不能 |
| 4 | Link Status Change | RO/RC | 0 | 1=链路变化，0=未变化 |
| 3 | Auto-Negotiation Completed | RO/RC | 0 | 1=协商完成，0=未完成 |
| 2 | Page Received | RO/RC | 0 | 1=收到新 LCW，0=未收到 |
| 1 | RSVD | RO | 0 | 保留 |
| 0 | Auto-Negotiation Error | RO/RC | 0 | 1=协商错误，0=无错误 |

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x1d
mdio eth1 write 0x1f 0x0000
```

### 4.6 Page 0xa43 Register 31 — PAGSR（Page Select，Table 41）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0000 | 保留 |
| 11:0 | PageSel | RW | 0xa42 | 页选择（HEX） |

---

## 5. 其他分页寄存器（0xa46 / 0xd04 / 0xd08 / 0xd40）

### 5.1 Page 0xa46 Register 20 — PHYSCR（PHY Special Config，Table 42）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 20:2 | RSVD | RO | — | 保留 |
| 1 | PHY Special Config Done | RW | 0 | 1=指示特殊 PHY 参数配置已完成，0=未完成 |
| 0 | RSVD | RO | 0 | 保留 |

```bash
mdio eth1 write 0x1f 0x0a46
mdio eth1 read 0x14
mdio eth1 write 0x1f 0x0000
```

### 5.2 Page 0xd04 Register 16 — LCR（LED Control，Table 43）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | LED_MODE | RW | 0 | 0=LED 模式 A，1=LED 模式 B |
| 14 | LED2_ACT | RW | 1 | 1=LED2 收发活动指示，0=关闭 |
| 13 | LED2_LINK_1000 | RW | 1 | 1=LED2 指示 1000M，0=关闭 |
| 12 | RSVD | RO | 0 | 保留 |
| 11 | LED2_LINK_100 | RW | 0 | 1=LED2 指示 100M，0=关闭 |
| 10 | LED2_LINK_10 | RW | 0 | 1=LED2 指示 10M，0=关闭 |
| 9 | LED1_ACT | RW | 1 | 1=LED1 收发活动，0=关闭 |
| 8 | LED1_LINK_1000 | RW | 0 | 1=LED1 指示 1000M，0=关闭 |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | LED1_LINK_100 | RW | 1 | 1=LED1 指示 100M，0=关闭 |
| 5 | LED1_LINK_10 | RW | 0 | 1=LED1 指示 10M，0=关闭 |
| 4 | LED0_ACT | RW | 1 | 1=LED0 收发活动，0=关闭 |
| 3 | LED0_LINK_1000 | RW | 0 | 1=LED0 指示 1000M，0=关闭 |
| 2 | RSVD | RO | 0 | 保留 |
| 1 | LED0_LINK_100 | RW | 1 | 1=LED0 指示 100M，0=关闭 |
| 0 | LED0_LINK_10 | RW | 1 | 1=LED0 指示 10M，0=关闭 |

```bash
mdio eth1 write 0x1f 0x0d04
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x0000
```

### 5.3 Page 0xd04 Register 17 — EEELCR（EEE LED Control，Table 44）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 17:4 | RSVD | RO | — | 保留 |
| 3 | LED2 EEE Enable | RW | 1 | 1=LED2 作 EEE 指示，0=关闭 |
| 2 | LED1 EEE Enable | RW | 1 | 1=LED1 作 EEE 指示，0=关闭 |
| 1 | LED0 EEE Enable | RW | 1 | 1=LED0 作 EEE 指示，0=关闭 |
| 0 | RSVD | RO | 0 | 保留 |

### 5.4 Page 0xd08 Register 21 — MIICR（MII Control，Table 45）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 21:7 | RSVD | RO | — | 保留 |
| 6 | RGMII In-band CRS Enable | RW | 0 | 1=在 RGMII RX flow 使能 in-band CRS，0=关闭 |
| 5:0 | RSVD | RO | 000000 | 保留 |

**RGMII 延迟（驱动，同页 0xd08）：**
— TXCR = reg17（0x11），bit8 `TX_DELAY`：1=TX 内部延迟 2ns，0=不延迟。
— RXCR = reg21（0x15），bit3 `RX_DELAY`：1=RX 内部延迟，0=不延迟。

```bash
mdio eth1 write 0x1f 0x0d08
mdio eth1 read 0x15
mdio eth1 write 0x1f 0x0000
```

### 5.5 Page 0xd40 Register 22 — INTBCR（INTB Pin Control，Table 46）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 22:6 | RSVD | RO | — | 保留 |
| 5 | INTB/PMEB Selection | RW | 0 | 1=引脚 31 作 PMEB，0=作 INTB |
| 4:0 | RSVD | RO | 00000 | 保留 |

```bash
mdio eth1 write 0x1f 0x0d40
mdio eth1 read 0x16
mdio eth1 write 0x1f 0x0000
```

---

## 6. WOL 寄存器组（驱动 0xd8a / 0xd8c，datasheet 未公开 bit 表）

公开 datasheet 寄存器章节未列这两页，以下定义全部来自主线驱动 `realtek_main.c` 宏与 `rtl8211f_set_wol()`，不额外推测 bit。

### 6.1 Page 0xd8a — WOL 事件与复位

| 寄存器 | Bit | 名称 | 描述 |
|:---:|:---:|------|------|
| 16（0x10） | 12 | WOL_EVENT_MAGIC | 1=使能 Magic Packet 匹配，0=关闭 |
| 17（0x11） | 15 | WOL_RG_RSTB | 1=解除 WOL 复位，0=WOL 处于复位 |
| 17（0x11） | 12:0 | WOL_RMSQ | 最大包长设置，驱动写 `0x1fff` |

### 6.2 Page 0xd8c — 物理地址（Magic Packet 目标 MAC）

| 寄存器 | 名称 | 内容 |
|:---:|------|------|
| 16（0x10） | PHYSICAL_ADDR_WORD0 | MAC[1]:MAC[0] |
| 17（0x11） | PHYSICAL_ADDR_WORD1 | MAC[3]:MAC[2] |
| 18（0x12） | PHYSICAL_ADDR_WORD2 | MAC[5]:MAC[4] |

### 6.3 驱动配置流程（Magic Packet）

1. 切页 0xd8c，依次写 reg16/17/18 = 本机 MAC 三个 WORD。
2. 切页 0xd8a，写 reg16 = BIT(12) 使能 Magic 匹配。
3. 写 reg17 = 0x1fff（最大包长 + bit15 解除 WOL 复位）。
4. 关闭时：reg16 写 0，并清 reg17 bit15 把 WOL 放回复位。

---

## 7. MMD EEE 寄存器（Device 3/7）

### 7.1 MMD 映射（Table 21）

| Device | Offset | 访问 | 名称 |
|:---:|:---:|:---:|------|
| 3 | 0x00 | RW | PC1R（PCS Control 1） |
| 3 | 0x01 | RO/LH | PS1R（PCS Status 1） |
| 3 | 0x14 | RO | EEECR（EEE Capability） |
| 3 | 0x16 | RC | EEEWER（EEE Wake Error） |
| 7 | 0x3c | RW | EEEAR（EEE Advertisement） |
| 7 | 0x3d | RO | EEELPAR（EEE Link Partner Ability） |

### 7.2 MMD3 0x00 — PC1R（Table 47）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RW | 0 | 保留 |
| 10 | Clock Stop Enable | RW | 0 | 1=PHY 收 LPI 时停 RXC，0=RXC 不可停 |
| 9:0 | RSVD | RW | 0 | 保留 |

### 7.3 MMD3 0x01 — PS1R（Table 48）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0 | 保留 |
| 11 | TX LPI Received | RO/LH | 0 | 1=TX PCS 已收 LPI，0=未收 |
| 10 | RX LPI Received | RO/LH | 0 | 1=RX PCS 已收 LPI，0=未收 |
| 9 | TX LPI Indication | RO | 0 | 1=TX PCS 正在收 LPI，0=否 |
| 8 | RX LPI Indication | RO | 0 | 1=RX PCS 正在收 LPI，0=否 |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | Clock Stop Capable | RO | 1 | 1=MAC 可停 TXC 进 LPI，0=不可停 |
| 5:0 | RSVD | RO | 0 | 保留 |

### 7.4 MMD3 0x14 — EEECR（Table 49）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RO | 0 | 保留 |
| 2 | 1000Base-T EEE | RO | 1 | 1=支持 1000T EEE，0=不支持 |
| 1 | 100Base-TX EEE | RO | 1 | 1=支持 100TX EEE，0=不支持 |
| 0 | RSVD | RO | 0 | 保留 |

### 7.5 MMD3 0x16 — EEEWER（Table 50）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | EEE Wake Error Counter | RC | 0 | 唤醒失败计数，PHY 未在规定时间完成正常唤醒序列时累加 |

### 7.6 MMD7 0x3c — EEEAR（Table 51）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RW | 0 | 保留 |
| 2 | 1000Base-T EEE | RW | 1 | 1=通告 1000T EEE，0=不通告 |
| 1 | 100Base-TX EEE | RW | 1 | 1=通告 100TX EEE，0=不通告 |
| 0 | RSVD | RW | 0 | 保留 |

### 7.7 MMD7 0x3d — EEELPAR（Table 52）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | 保留 |
| 1 | LP 1000Base-T EEE | RO | 0 | 1=对端支持 1000T EEE，0=不支持 |
| 0 | LP 100Base-TX EEE | RO | 0 | 1=对端支持 100TX EEE，0=不支持 |

---

## 8. 测试模式与诊断

### 8.1 环回

— reg0 bit14 Loopback：PCS/RGMII 侧环回。
— reg0 bit10 Isolate：隔离 RGMII 但保留 MDC/MDIO。

### 8.2 诊断计数

— reg10 Idle Error Count：千兆 Idle 错误。
— reg26 PHYSR：实时链路/速率/双工/MDI 插拔/接收器状态。
— reg29 INSR：中断事件锁存。

### 8.3 完整测试流程

1. 读 reg2/3 确认身份。
2. 写 reg9 bit15:13 选测试模式（如 100=TX Distortion）。
3. 用示波器在 MDI 量测波形；或发测试帧后读 reg10 计数。
4. 结束写 reg0 bit15=1 软复位恢复默认。

### 8.4 强制 100M 协商关闭 quirk

驱动 `rtl8211_config_aneg`：100M 且关协商时写 reg23=0x2138、reg14=0x0260；否则 reg23=0x2108、reg14=0（原厂 quirk，无更多说明）。

---

## 9. 上电时序与复位

### 9.1 电源与稳压器

— 系统供 3.3V/1A；1.0V 内核由片内开关稳压器（8211F/I）或 LDO（8211FD/I）产生，REG_OUT/LDO_OUT 只接 DVDD10/AVDD10，不对外供电。
— RGMII IO 标准 3.3V，支持 2.5/1.8/1.5V 降 EMI。

### 9.2 硬件复位（PHYRSTB）

— 低电平有效，完整复位拉低至少 10ms（内部稳压器 Tgap），再等至少 50ms 内部电路稳定后才能访问寄存器。
— 复位后所有寄存器恢复默认。

### 9.3 软件复位

— 写 reg0 bit15=1，自清零，reg0/1 恢复默认；从掉电恢复时自动重启协商。

---

## 10. 寄存器地址速查表

### 10.1 Page 0（标准）

| 地址 | 缩写 | 名称 | 类型 |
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

### 10.2 各分页

| 页 | 地址 | 缩写 | 名称 |
|------|------|------|------|
| 0xa42 | 0x12 | INER | Interrupt Enable |
| 0xa43 | 0x18 | PHYCR1 | PHY Control 1 |
| 0xa43 | 0x19 | PHYCR2 | PHY Control 2（F-VD 无） |
| 0xa43 | 0x1a | PHYSR | PHY Status |
| 0xa43 | 0x1d | INSR | Interrupt Status |
| 0xa43 | 0x1f | PAGSR | Page Select |
| 0xa46 | 0x14 | PHYSCR | PHY Special Config |
| 0xd04 | 0x10 | LCR | LED Control |
| 0xd04 | 0x11 | EEELCR | EEE LED Control |
| 0xd08 | 0x11 | TXCR | TX Delay（bit8） |
| 0xd08 | 0x15 | RXCR/MIICR | RX Delay（bit3）/ In-band CRS（bit6） |
| 0xd40 | 0x16 | INTBCR | INTB/PMEB Select |
| 0xd8a | 0x10/0x11 | — | WOL Events / RST（驱动） |
| 0xd8c | 0x10–0x12 | — | Physical Address（驱动） |

### 10.3 MMD

| Device | Offset | 名称 |
|:---:|:---:|------|
| 3 | 0x00/0x01/0x14/0x16 | PC1R/PS1R/EEECR/EEEWER |
| 7 | 0x3c/0x3d | EEEAR/EEELPAR |

---

## 11. 配置示例（命令可直接粘贴）

### 11.1 确认身份

```bash
mdio eth1 read 0x02     # 0x001c
mdio eth1 read 0x03     # 0xc916 或 0xc878(F-VD)
```

### 11.2 自动协商（通告全部）

```bash
mdio eth1 write 0x04 0x00e1
mdio eth1 write 0x09 0x0200    # 1000T 全双工
mdio eth1 write 0x00 0x1300    # AN 使能 + 重启
mdio eth1 read 0x01            # bit5=1 完成
```

### 11.3 强制 100M 全双工

```bash
mdio eth1 write 0x00 0x2100    # bit13=1，bit8=1，bit12=0
```

### 11.4 配置 RGMII TX/RX 延迟

```bash
mdio eth1 write 0x1f 0x0d08
mdio eth1 write 0x11 0x0100    # TXCR bit8=1 TX delay
mdio eth1 write 0x15 0x0008    # RXCR bit3=1 RX delay
mdio eth1 write 0x1f 0x0000
```

### 11.5 使能 WOL Magic Packet

```bash
mdio eth1 write 0x1f 0x0d8c
# 以 MAC 00:1c:c9:16:00:01 为例，按 WORD = MAC[2n+1]:MAC[2n] 拼
mdio eth1 write 0x10 0x1c00    # MAC WORD0 = MAC[1]:MAC[0]
mdio eth1 write 0x11 0x16c9    # WORD1 = MAC[3]:MAC[2]
mdio eth1 write 0x12 0x0100    # WORD2 = MAC[5]:MAC[4]
mdio eth1 write 0x1f 0x0d8a
mdio eth1 write 0x10 0x1000    # bit12 MAGIC
mdio eth1 write 0x11 0x9fff    # RMSQ + bit15 解除复位
mdio eth1 write 0x1f 0x0000
```

### 11.6 软复位

```bash
mdio eth1 write 0x00 0x8000
```
