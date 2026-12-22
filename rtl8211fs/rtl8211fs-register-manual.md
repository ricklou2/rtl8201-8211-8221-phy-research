> [English](rtl8211fs-register-manual.en.md) · [**简体中文**](rtl8211fs-register-manual.md) · [繁體中文](rtl8211fs-register-manual.zh-Hant.md)

## 目录

1. [概述与固件](#1-概述与固件)
2. [管理接口与配置方式](#2-管理接口与配置方式)
3. [UTP 标准寄存器（Page 0，0–15）](#3-utp-标准寄存器page-0015)
4. [UTP 分页私有寄存器（0xa42/0xa43/0xa46/0xd04/0xd08/0xd40）](#4-utp-分页私有寄存器)
5. [PTP 寄存器组（Page 0xe40–0xe44，VS only）](#5-ptp-寄存器组page-0xe400xe44vs-only)
6. [Fiber 寄存器（独立空间，0–15）](#6-fiber-寄存器独立空间015)
7. [SERDES/SGMII 寄存器（0xde1/0xd08/0xdc0）](#7-serdessgmii-寄存器0xde10xd080xdc0)
8. [MMD EEE 寄存器（Device 3/7）](#8-mmd-eee-寄存器device-37)
9. [测试模式与诊断](#9-测试模式与诊断)
10. [上电时序与复位](#10-上电时序与复位)
11. [寄存器地址速查表](#11-寄存器地址速查表)
12. [配置示例（命令可直接粘贴）](#12-配置示例命令可直接粘贴)

---

## 1. 概述与固件

### 1.1 芯片定位与四料号

RTL8211FS 是 Realtek "Precision Transceiver"（精密收发器），48-pin QFN，在 8211F 基础上新增 **SGMII 接口、SerDes、光纤（Fiber）模式**，VS 版新增 **PTP（IEEE 1588 硬件时间戳）与 SyncE**。

| 料号 | 封装 | 温度 | PTP/SyncE | 备注 |
|------|------|------|-----------|------|
| RTL8211FS-CG | 48-pin QFN | 商业 | 无 | 标准 |
| RTL8211FSI-CG | 48-pin QFN | 工业级 | 无 | 工业 |
| RTL8211FS-VS-CG | 48-pin QFN | 商业 | **有** | 精密时间 |
| RTL8211FSI-VS-CG | 48-pin QFN | 工业级 | **有** | 工业+精密 |

— 后缀：I=Industrial 工业级，VS=PTP/SyncE 版本，CG=Green 无铅。
— 工作模式（CFG_MODE[2:0]）：UTP↔RGMII、UTP↔SGMII、SGMII(PHY)↔RGMII(MAC)、SGMII(MAC)↔RGMII(PHY)、Fiber↔RGMII、UTP↔RGMII（媒体自动检测）、UTP↔Fiber（媒体转换）。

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

— FS 有独立 PHY ID（datasheet 内 PHYID 寄存器，model/revision 字段），具体值以 datasheet Rev 1.3 为准；其编码沿用 Realtek OUI 0x001c 体系。
— 注意：v6.18 主线驱动未对 FS 做独立 EXACT 匹配，厂商一般提供专用驱动或在更新内核中支持。

---

## 2. 管理接口与配置方式

### 2.1 C22 管理帧

| 字段 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 长度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 读 | 01 | 10 | 地址 | 地址 | Z0 | 数据 |
| 写 | 01 | 01 | 地址 | 地址 | 10 | 数据 |

### 2.2 单级分页机制

通过 **reg31（PAGSR）bit11:0** 切换页（实际 8 bit 页号），默认页 `0xa42`。访问标准寄存器 0–15 时 reg31 写 0 或 0xa42。

| 页 | 用途 |
|------|------|
| 0x00 / 0xa42 | 标准寄存器 0–15；0xa42 含 INER(reg18) |
| 0xa43 | PHYCR1/PHYCR2/PHYSR/INSR/PAGSR |
| 0xa46 | PHYSCR |
| 0xd04 | LCR、EEELCR、FLCR（LED） |
| 0xd08 | MIICR + SGMII ANAR/ANARSEL |
| 0xd40 | INTBCR |
| 0xdc0 | SGMII ANLPAR |
| 0xde1 | SERDES INER/INSR |
| 0xe40–0xe44 | PTP（VS only） |

### 2.3 MMD 间接访问

reg13 MACR（Function bit15:14 + DEVAD bit4:0）+ reg14 MAADR，访问 MMD Device 3/7。Function：00=地址，01=数据无自增，10=读写自增，11=仅写自增。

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

## 3. UTP 标准寄存器（Page 0，0–15）

### 3.1 Register 0 — BMCR（Table 25）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1=软复位，自清零 |
| 14 | Loopback | RW | 0 | 1=PCS 环回 |
| 13 | Speed[0] | RW | 0 | 速率低位 |
| 12 | ANE | RW | 1 | 1=自动协商使能 |
| 11 | PWD | RW | 0 | 1=掉电 |
| 10 | Isolate | RW | 0 | 1=隔离 |
| 9 | Restart_AN | RW/SC | 0 | 1=重启协商 |
| 8 | Duplex | RW | 0 | 1=全双工 |
| 7 | Collision Test | RW | 0 | 碰撞测试 |
| 6 | Speed[1] | RW | 1 | 速率高位 |
| 5 | Uni-directional enable | RW | 0 | 单向发送 |
| 4:0 | RSVD | RO | 00000 | 保留 |

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000
```

### 3.2 Register 1 — BMSR（Table 26）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | 恒 0 |
| 14 | 100TX(full) | RO | 1 | 100TX 全双工能力 |
| 13 | 100TX(half) | RO | 1 | 100TX 半双工能力 |
| 12 | 10(full) | RO | 1 | 10 全双工能力 |
| 11 | 10(half) | RO | 1 | 10 半双工能力 |
| 10 | 10Base-T2(full) | RO | 0 | 恒 0 |
| 9 | 10Base-T2(half) | RO | 0 | 恒 0 |
| 8 | Ext Status | RO | 1 | 支持 reg15 |
| 7 | Uni-directional ability | RO | 0 | 单向能力 |
| 6 | Preamble Suppression | RO | 0 | 前导抑制 |
| 5 | AN Complete | RO | 0 | 协商完成 |
| 4 | Remote Fault | RC/LH | 0 | 远端故障 |
| 3 | AN Ability | RO | 1 | 协商能力 |
| 2 | Link Status | RO | 0 | 链路，读两次确认 |
| 1 | Jabber Detect | RC/LH | 0 | Jabber |
| 0 | Extended Capability | RO | 1 | 恒 1 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（Table 27）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI_MSB | RO | 0x001c | OUI bit3:18 |

### 3.4 Register 3 — PHYID2（Table 28）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI bit19:24 |
| 9:4 | Model Number | RO | — | 型号编号 |
| 3:0 | Revision Number | RO | — | 版本号 |

### 3.5 Register 4 — ANAR（Table 29）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NextPage | RW | 0 | 下一页 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Remote Fault | RW | 0 | 远端故障 |
| 12 | RSVD | RO | 0 | 保留 |
| 11 | Asymmetric PAUSE | RW | 0 | 非对称 PAUSE |
| 10 | PAUSE | RW | 0 | PAUSE |
| 9 | T4 | RO | 0 | 恒 0 |
| 8 | 100TX(Full) | RW | 1 | 100TX 全双工 |
| 7 | 100TX(Half) | RW | 1 | 100TX 半双工 |
| 6 | 10(Full) | RW | 1 | 10 全双工 |
| 5 | 10(Half) | RW | 1 | 10 半双工 |
| 4:0 | Selector Field | RO | 00001 | IEEE 802.3 |

### 3.6 Register 5 — ANLPAR（Table 30）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 对端 Next Page |
| 14 | ACK | RO | 0 | 对端确认 |
| 13 | Remote Fault | RO | 0 | 对端远端故障 |
| 12 | RSVD | RO | 0 | 保留 |
| 11:5 | Technology Ability | RO | 0000000 | 对端能力 |
| 4:0 | Selector Field | RO | 00000 | 对端选择子 |

### 3.7 Register 6 — ANER（Table 31）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:7 | RSVD | RO | — | 保留 |
| 6 | RX NP location ability | RO | 1 | 下一页存储位置 |
| 5 | RX NP location | RO | 1 | 1=对端下一页存 reg8 |
| 4 | Parallel Detection Fault | RC/LH | 0 | 并行检测故障 |
| 3 | LP Next Page Able | RO | 0 | 对端 Next Page |
| 2 | Local Next Page Able | RO | 1 | 本端 Next Page |
| 1 | Page Received | RC/LH | 0 | 收到新 LCW |
| 0 | LP AN capable | RO | 0 | 对端协商能力 |

### 3.8 Register 7 — ANNPTR（Table 32）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 还有更多页 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Message Page | RW | 1 | 1=消息页 |
| 12 | Acknowledge 2 | RW | 0 | 遵守消息 |
| 11 | Toggle | RO | 0 | Toggle |
| 10:0 | Message Field | RW | 0x001 | 消息内容 |

### 3.9 Register 8 — ANNPRR（Table 33）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 对端 bit15 |
| 14 | Acknowledge | RO | 0 | 对端 bit14 |
| 13 | Message Page | RO | 0 | 对端 bit13 |
| 12 | Acknowledge 2 | RO | 0 | 对端 bit12 |
| 11 | Toggle | RO | 0 | 对端 bit11 |
| 10:0 | Message Field | RO | 0x00 | 对端 bit10:0 |

### 3.10 Register 9 — GBCR（Table 34）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Test Mode | RW | 000 | 测试模式 |
| 12 | MS Manual Enable | RW | 0 | 手动主从 |
| 11 | MS Config Value | RW | 0 | 1=MASTER |
| 10 | Port Type | RW | 0 | 1=优选 MASTER |
| 9 | 1000T Full Duplex | RW | 1 | 1000T 全双工 |
| 8 | RSVD | RW | 0 | 保留 |
| 7:0 | RSVD | RO | 0 | 保留 |

### 3.11 Register 10 — GBSR（Table 35）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | MS Config Fault | RO/LH | 0 | 主从故障 |
| 14 | MS Resolution | RO | 0 | 1=MASTER |
| 13 | Local Receiver Status | RO | 0 | 本地接收器 |
| 12 | Remote Receiver Status | RO | 0 | 对端接收器 |
| 11 | LP 1000T FD | RO | 0 | 对端 1000T 全双工 |
| 10 | LP 1000T HD | RO | 0 | 对端 1000T 半双工 |
| 9:8 | RSVD | RO | 00 | 保留 |
| 7:0 | Idle Error Count | RO/RC | 0x00 | Idle 错误计数 |

### 3.12 Register 13 — MACR（Table 36）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00 地址，01 数据，10 自增，11 仅写自增 |
| 13:5 | RSVD | RO | 000000000 | 保留 |
| 4:0 | DEVAD | WO | 00000 | MMD 设备地址 |

### 3.13 Register 14 — MAADR（Table 37）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | 地址/数据 |

### 3.14 Register 15 — GBESR（Table 38）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 1000X FD | RO | 0 | 1000X 全双工 |
| 14 | 1000X HD | RO | 0 | 1000X 半双工 |
| 13 | 1000T FD | RO | 1 | 1000T 全双工 |
| 12 | 1000T HD | RO | 1 | 1000T 半双工 |
| 11:0 | RSVD | RO | 0x000 | 保留 |

---

## 4. UTP 分页私有寄存器

### 4.1 Page 0xa42 Register 18 — INER（Table 39）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | — | 保留 |
| 10 | Jabber Interrupt | RW | 0 | Jabber |
| 9 | ALDPS State Change | RW | 0 | ALDPS 状态 |
| 8 | RSVD | RO | 0 | 保留 |
| 7 | PME (WOL) | RW | 0 | WOL/PME |
| 6 | RSVD | RO | 0 | 保留 |
| 5 | PHY Register Accessible | RW | 1 | 寄存器可访问 |
| 4 | Link Status Change | RW | 0 | 链路变化 |
| 3 | AN Completed | RW | 0 | 协商完成 |
| 2 | Page Received | RW | 0 | 收到页 |
| 1 | RSVD | RO | 0 | 保留 |
| 0 | AN Error | RW | 0 | 协商错误 |

```bash
mdio eth1 write 0x1f 0x0a42
mdio eth1 read 0x12
mdio eth1 write 0x1f 0x0000
```

### 4.2 Page 0xa43 Register 24 — PHYCR1（Table 40）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 13 | PHYAD_0 Enable | RW | 1 | 响应地址 0 |
| 12 | ALDPS XTAL-OFF | RW | 0 | 省电关 XTAL |
| 9 | MDI Manual Enable | RW | 0 | 手动 MDI |
| 8 | MDI Mode | RW | 1 | 1=MDI，0=MDIX |
| 7 | TX CRS Enable | RW | 0 | 发送断言 CRS |
| 6 | PHYAD Non-zero Detect | RW | 0 | 锁存非零地址 |
| 4 | Preamble Check | RW | 1 | 检查前导 |
| 3 | Jabber Detection | RW | 1 | Jabber 检测 |
| 2 | ALDPS Enable | RW | 0 | Link Down 省电 |
| 1 | ALDPS PLL-OFF | RW | 0 | 省电关 PLL |

### 4.3 Page 0xa43 Register 25 — PHYCR2（Table 41）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 13:12 | CLKOUT SSC Capability | RW | 00 | 11=CLKOUT 带 SSC |
| 11 | CLKOUT Frequency | RW | 1 | 1=125MHz，0=25MHz |
| 7 | CLKOUT SSC Enable | RW | 0 | CLKOUT 扩频 |
| 6 | RSVD | RO | 1 | 保留 |
| 5 | PHY-mode EEE | RW | 1 | PHY 模式 EEE |
| 3 | SYSCLK SSC Enable | RW | 0 | 系统时钟扩频 |
| 1 | RXC Enable | RW | 1 | RXC 输出 |
| 0 | CLKOUT Enable | RW | 1 | CLKOUT 输出 |

### 4.4 Page 0xa43 Register 26 — PHYSR（Table 42）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 14 | ALDPS State | RO | 0 | 省电状态 |
| 13 | MDI Plug | RO | 0 | 网线插入 |
| 12 | NWay Enable | RO | 1 | 协商使能 |
| 11 | Master Mode | RO | 0 | 1=Master |
| 8 | EEE capability | RO | 0 | 当前速率 EEE |
| 7 | Rxflow | RO | 0 | Rx 流控 |
| 6 | Txflow | RO | 0 | Tx 流控 |
| 5:4 | Speed | RO | 00 | 10=1000，01=100，00=10 |
| 3 | Duplex | RO | 0 | 1=全双工 |
| 2 | Link (Real Time) | RO | 0 | 实时链路 |
| 1 | MDI Crossover | RO | 1 | 1=MDI |
| 0 | Jabber | RO | 0 | 实时 Jabber |

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x1a
mdio eth1 write 0x1f 0x0000
```

### 4.5 Page 0xa43 Register 29 — INSR（Table 43）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 10 | Jabber | RO/RC | 0 | Jabber |
| 9 | ALDPS State Change | RO/RC | 0 | 省电变化 |
| 7 | PME (WOL) | RO/RC | 0 | WOL 事件 |
| 5 | PHY Register Accessible | RO/RC | 0 | 可访问 |
| 4 | Link Status Change | RO/RC | 0 | 链路变化 |
| 3 | AN Completed | RO/RC | 0 | 协商完成 |
| 2 | Page Received | RO/RC | 0 | 收到 LCW |
| 0 | AN Error | RO/RC | 0 | 协商错误 |

### 4.6 Page 0xa43 Register 31 — PAGSR（Table 44）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0000 | 保留 |
| 11:0 | PageSel | RW | 0xa42 | 页选择 |

### 4.7 Page 0xa46 Register 20 — PHYSCR（Table 45）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 1 | PHY Special Config Done | RW | 0 | 特殊配置完成 |
| 其余 | RSVD | RO | — | 保留 |

### 4.8 Page 0xd04 — LED 寄存器（LCR/EEELCR/FLCR）

LCR（reg16，Table 46）：bit15 LED_MODE，bit14/13/11/10 LED2 活动/1000/100/10，bit9/8/6/5 LED1，bit4/3/1/0 LED0，每个 LED 有 ACT 与 LINK1000/100/10 位。

EEELCR（reg17，Table 47）：bit3/2/1 分别使能 LED2/1/0 的 EEE 指示，默认全 1。

FLCR（reg18，Table 48，Fiber LED）：bit15/13/12/10 对应 LED2/1/0 的 Common Mode 与 Media Select，bit14/11/8 为 Media Select（0=UTP 状态，1=SERDES 状态）。

```bash
mdio eth1 write 0x1f 0x0d04
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x0000
```

### 4.9 Page 0xd08 Register 21 — MIICR（Table 49）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 6 | RGMII In-band CRS | RW | 0 | in-band CRS |
| 其余 | RSVD | RO | — | 保留 |

### 4.10 Page 0xd40 Register 22 — INTBCR（Table 50）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 5 | INTB/PMEB Selection | RW | 0 | 1=PMEB，0=INTB |
| 其余 | RSVD | RO | — | 保留 |

---

## 5. PTP 寄存器组（Page 0xe40–0xe44，VS only）

仅 RTL8211FS-VS / FSI-VS 有。所有 PTP 寄存器改完后需写 reg0 bit15 软复位才生效。

### 5.1 Page 0xe40 — PTP 总控与中断

**PTP_CTL（reg0x10，Table 51）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 0 | PTP_Enable | RW | 1 | 1=PTP 使能，改后需软复位 |

**PTP_INER（reg0x11，Table 52）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 3 | Tx Timestamp Interrupt | RW | 0 | 发送时间戳就绪 |
| 2 | Rx Timestamp Interrupt | RW | 0 | 接收时间戳就绪 |
| 1 | TrigGen Interrupt | RW | 0 | 触发产生完成 |
| 0 | EventCap Interrupt | RW | 0 | 事件捕获就绪 |

**PTP_INSR（reg0x12，Table 53）**：bit3/2/1/0 对应上述中断状态，RO/RC，默认 0。

**SYNCE_CTL（reg0x13，Table 54）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 0 | SyncE Enable | RW | 0 | 1=SyncE 使能，改后需软复位 |

### 5.2 Page 0xe41 — 时钟配置与本地时间

**PTP_CLK_CFG（reg0x10，Table 55）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 16:6:5 | ptp_clkin_freq_sel | RW | 0 | 00=125MHz，01=10MHz，10=25MHz |
| 4 | ptp_clkin_en | RW | 0 | 1=GPIO0 作 PTP CLKIN |
| 3:1 | ptp_clkadj_mod | RW | 0 | 时钟调整模式，见下 |
| 0 | ptp_clkadj_mod_set | RW/SC | 0 | 1=激活所选调整模式 |

ptp_clkadj_mod：000 无功能，001 Direct Write（直接写本地时间），010 Direct Read，011 Increment Step，100 Decrement Step，101 Rate Adjustment（速率调整，A2 补码），110 Rate Read，111 Rate Write。

**时间配置寄存器（写本地时间/调整量）**

| 寄存器 | 地址 | 字段 | 描述 |
|------|:---:|------|------|
| PTP_CFG_NS_LO | 0x11 | ns[15:0] | 纳秒低 16 位 |
| PTP_CFG_NS_HI | 0x12 | ns[29:16]，bit24 符号 | 纳秒高位，bit24=1 高速率 |
| PTP_CFG_S_LO | 0x13 | s[15:0] | 秒低 16 位 |
| PTP_CFG_S_MI | 0x14 | s[31:16] | 秒中 16 位 |
| PTP_CFG_S_HI | 0x15 | s[47:32] | 秒高 16 位 |

### 5.3 Page 0xe42 — TAI 应用接口与触发

**PTP_TAI_CFG（reg0x10，Table 61）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 9:8 | trig_mod_sel | RW | 00 | 00 单上升沿，01 单下降沿，10 单脉冲，11 周期脉冲 |
| 7 | trig_iflate | RW | 0 | 允许早于当前时间的立即触发 |
| 6 | evnt_rf_det | RW | 0 | 事件捕获 0=上升沿，1=下降沿 |
| 5 | evnt_overwr_en | RW | 1 | 事件时间戳覆盖 |
| 4:3 | tai_gpio_num | RW | 00 | GPIO 编号 |
| 2:1 | tai_func_sel | RW | 00 | 00 禁用，01 触发，10 事件捕获，11 时间读写 |
| 0 | tai_cfg_set | RW/SC | 0 | 1=激活 TAI 配置 |

**PTP_TRIG_CFG（reg0x11，Table 62）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 13:12 | pulse_dc | RW | 00 | 占空比：00 0%，01 25%，10 50%，11 75% |
| 11:10 | pulse_amt_unit | RW | 00 | 00 纳秒，01 微秒，10 毫秒，11 秒 |
| 9:0 | pulse_amt | RW | 0 | 周期/脉宽，须 >0 |

**PTP_TAI_STA（reg0x12，Table 63）**：bit15/14/13/12 反映 GPIO0 功能/使能/通知/错误，bit11–8 反映 GPIO1。

**TAI 时间戳（reg0x13–0x16）**：TAI_TS_NS_LO/HI、TAI_TS_S_LO/HI，字段同本地时间。

### 5.4 Page 0xe43 — 收发时间戳状态

**PTP_TRX_TS_STA（reg0x10，Table 68/69）**

| Bit | 名称 | 类型 | 描述 |
|:---:|------|:---:|------|
| 15 | txts_sync_rdy | RO | Sync 发送时间戳就绪 |
| 14 | txts_dlyreq_rdy | RO | Delay_Request 发送 |
| 13 | txts_pdlyreq_rdy | RO | PDelay_Request 发送 |
| 12 | txts_pdlyrsp_rdy | RO | PDelay_Response 发送 |
| 11 | rts_sync_rdy | RO | Sync 接收 |
| 10 | rts_dlyreq_rdy | RO | Delay_Request 接收 |
| 9 | rts_pdlyreq_rdy | RO | PDelay_Request 接收 |
| 8 | rts_pdlyrsp_rdy | RO | PDelay_Response 接收 |
| 4 | trxts_overwr_en | RW | 时间戳覆盖使能 |
| 3:2 | trxts_msgtype_sel | RW | 00 Sync，01 Delay_Req，10 PDelay_Req，11 PDelay_Rsp |
| 1 | trxts_sel | RW | 0=Tx，1=Rx |
| 0 | trxts_rd | RW/SC | 1=发起时间戳读 |

### 5.5 Page 0xe44 — 收发时间戳数据

| 寄存器 | 地址 | 字段 |
|------|:---:|------|
| PTP_TRX_TS_INFO | 0x10 | transspec(bit15:12)、msgtype(11:8)、ptpver(3:0) |
| PTP_TRX_TS_SH | 0x11 | 源端口 Hash（srcash） |
| PTP_TRX_TS_SID | 0x12 | 序列号 seqid |
| PTP_TRX_TS_NS_LO/HI | 0x13/0x14 | 纳秒 [15:0]/[29:16] |
| PTP_TRX_TS_S_LO/MI/HI | 0x15/0x16/0x17 | 秒 [15:0]/[31:16]/[47:32] |

读取流程：先在 0xe43 选 msgtype/Tx-Rx 并写 trxts_rd=1，再到 0xe44 依次读 info/seqid/ns/s 拼出完整时间戳。

---

## 6. Fiber 寄存器（独立空间，0–15）

仅当 MDI 选为 Fiber 模式有效。与 UTP 寄存器独立编址。

### 6.1 Fiber BMCR（reg0，Table 83）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 软复位 |
| 14 | Loopback | RW | 0 | 环回 |
| 12 | ANE | RW | 0 | 100Base-FX 无协商，须 0 |
| 11 | PWD | RW | 0 | 掉电 |
| 9 | Restart_AN | RW/SC | 0 | 重启 |
| 8 | Duplex | RW | 0 | 双工 |
| 6 | Speed[1] | RW | 1 | 速率位 |
| 5 | Uni-directional | RW | 0 | 单向发送 |

### 6.2 Fiber BMSR（reg1，Table 84）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 14 | 100Base-FX(Full) | RO | 0 | 100FX 全双工 |
| 13 | 100Base-FX(Half) | RO | 0 | 100FX 半双工 |
| 8 | Extended Status | RO | 1 | 恒 1 |
| 5 | AN Complete | RO | 0 | 协商完成 |
| 4 | Remote Fault | RC/LH | 0 | 远端故障 |
| 3 | AN Ability | RO | 1 | 协商能力 |
| 2 | Link Status | RO | 0 | 链路 |
| 1 | Jabber | RC/LH | 0 | Jabber |
| 0 | Extended Capability | RO | 1 | 恒 1 |

### 6.3 1000Base-X 协商寄存器

**1000Base-X ANAR（reg4，Table 85）**：bit15 Next Page，bit13:12 Remote Fault（00 Link OK，01 Link Failure，10 Off Line，11 AN Error），bit8:7 PAUSE（00 无，01 对称，10 非对称，11 都支持），bit6 Half Duplex，bit5 Full Duplex（默认 1）。

**1000Base-X ANLPAR（reg5，Table 86）**：bit15 Next Page，bit14 ACK，bit13:12 Remote Fault，bit8:7 PAUSE，bit6 Half，bit5 Full。

**Fiber ESR（reg0x0f，Table 87）**：bit15 1000X FD（默认 1），bit14 1000X HD（默认 0）。

---

## 7. SERDES/SGMII 寄存器（0xde1/0xd08/0xdc0）

### 7.1 Page 0xde1 — SERDES 中断

**SERDES INER（reg0x11，Table 88）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 7 | Fiber Speed Changed | RW | 0 | 速率变化 |
| 6 | Fiber Duplex Changed | RW | 0 | 双工变化 |
| 5 | Fiber/SGMII Signal Detection Changed | RW | 0 | 信号检测变化 |
| 4 | Fiber/SGMII Link Status Change | RW | 0 | 链路状态变化 |
| 0 | Fiber/SGMII AN Error | RW | 0 | 协商错误 |

**SERDES INSR（reg0x12，Table 89）**：bit7/6/5/4/0 对应状态，RO/RC。

### 7.2 Page 0xd08 — SGMII 自动协商

**SGMII ANARSEL（reg0x14，Table 90）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 11 | En_Select Link Info | RW | 0 | 1=由寄存器选链路信息 |
| 10 | RSVD | RO | 0 | 保留 |
| 9:8 | Select Link Info | RW | 00 | 01=SGMII ANAR |

**SGMII ANAR（reg0x10，Table 91）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 3 | Link Status | RW | 0 | 1=链路 |
| 2 | Duplex | RW | 0 | 1=全双工 |
| 1:0 | Speed | RW | 00 | 00=10M，01=100M，10=1000M |

### 7.3 Page 0xdc0 — SGMII 对端能力

**SGMII ANLPAR（reg0x15，Table 92）**

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Link Status | RO | 0 | 1=链路 |
| 12 | Duplex | RO | 0 | 1=全双工 |
| 11:10 | Speed | RO | 00 | 00=10M，01=100M，10=1000M |

---

## 8. MMD EEE 寄存器（Device 3/7）

### 8.1 MMD 映射（Table 22）

| Device | Offset | 访问 | 名称 |
|:---:|:---:|:---:|------|
| 3 | 0x00 | RW | PC1R |
| 3 | 0x01 | RO/LH | PS1R |
| 3 | 0x14 | RO | EEECR |
| 3 | 0x16 | RC | EEEWER |
| 7 | 0x3c | RW | EEEAR |
| 7 | 0x3d | RO | EEELPAR |

### 8.2 MMD3 0x00 — PC1R（Table 77）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 10 | Clock Stop Enable | RW | 0 | 1=收 LPI 停 RXC |

### 8.3 MMD3 0x01 — PS1R（Table 78）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 11 | TX LPI Received | RO/LH | 0 | 发送 LPI |
| 10 | RX LPI Received | RO/LH | 0 | 接收 LPI |
| 9 | TX LPI Indication | RO | 0 | 正在 TX LPI |
| 8 | RX LPI Indication | RO | 0 | 正在 RX LPI |
| 6 | Clock Stop Capable | RO | 1 | 可停 TXC |

### 8.4 MMD3 0x14 — EEECR（Table 79）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 2 | 1000Base-T EEE | RO | 1 | 1000T EEE |
| 1 | 100Base-TX EEE | RO | 1 | 100TX EEE |

### 8.5 MMD3 0x16 — EEEWER（Table 80）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Wake Error Counter | RC | 0 | 唤醒失败计数 |

### 8.6 MMD7 0x3c — EEEAR（Table 81）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 2 | 1000Base-T EEE | RW | 1 | 通告 1000T EEE |
| 1 | 100Base-TX EEE | RW | 1 | 通告 100TX EEE |

### 8.7 MMD7 0x3d — EEELPAR（Table 82）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 2 | LP 1000T EEE | RO | 0 | 对端 1000T EEE |
| 1 | LP 100TX EEE | RO | 0 | 对端 100TX EEE |

---

## 9. 测试模式与诊断

### 9.1 环回与隔离

— reg0 bit14 Loopback；bit10 Isolate。
— Fiber 模式有独立 Fiber BMCR 环回位。

### 9.2 诊断计数与状态

— reg10 Idle Error Count。
— PHYSR（0xa43）：实时链路/速率/双工/MDI。
— SERDES INSR（0xde1）：光纤侧信号/链路/速率变化。
— PTP_TRX_TS_STA（0xe43）：各报文类型时间戳就绪。

### 9.3 完整测试流程

1. 读 reg2/3 确认身份。
2. 写 reg9 bit15:13 选测试模式。
3. 示波器量 MDI 或读 reg10 计数。
4. 写 reg0 bit15=1 复位恢复。

---

## 10. 上电时序与复位

### 10.1 电源

— 系统供 3.3V/1A，片内开关稳压器产生 1.0V；RGMII IO 默认 3.3V，支持 2.5/1.8/1.5V。

### 10.2 硬件复位（PHYRSTB）

— 低有效，拉低至少 10ms，再等至少 50ms 内部稳定后才能访问寄存器。

### 10.3 软件复位

— reg0 bit15=1 自清零；PTP/SyncE/CLK 配置改动后必须软复位才生效。

---

## 11. 寄存器地址速查表

### 11.1 UTP 标准（Page 0）

| 地址 | 缩写 | 名称 |
|------|------|------|
| 0x00 | BMCR | 基本控制 |
| 0x01 | BMSR | 基本状态 |
| 0x02/0x03 | PHYID1/2 | ID |
| 0x04 | ANAR | 协商通告 |
| 0x05 | ANLPAR | 对端能力 |
| 0x06 | ANER | 协商扩展 |
| 0x07/0x08 | ANNPTR/ANNPRR | 下一页 |
| 0x09 | GBCR | 千兆控制 |
| 0x0A | GBSR | 千兆状态 |
| 0x0D/0x0E | MACR/MAADR | MMD 间接 |
| 0x0F | GBESR | 扩展状态 |

### 11.2 UTP 分页

| 页 | 地址 | 名称 |
|------|------|------|
| 0xa42 | 0x12 | INER |
| 0xa43 | 0x18/0x19/0x1a/0x1d/0x1f | PHYCR1/2/PHYSR/INSR/PAGSR |
| 0xa46 | 0x14 | PHYSCR |
| 0xd04 | 0x10/0x11/0x12 | LCR/EEELCR/FLCR |
| 0xd08 | 0x15 | MIICR |
| 0xd40 | 0x16 | INTBCR |

### 11.3 PTP（VS）

| 页 | 内容 |
|------|------|
| 0xe40 | PTP_CTL/INER/INSR/SYNCE_CTL |
| 0xe41 | CLK_CFG + 时间配置 |
| 0xe42 | TAI_CFG/TRIG_CFG/TAI_STA + TAI 时间戳 |
| 0xe43 | TRX_TS_STA |
| 0xe44 | TRX_TS INFO/SH/SID/NS/S |

### 11.4 Fiber / SERDES

| 空间 | 地址 | 名称 |
|------|------|------|
| Fiber | 0/1/4/5/0x0f | BMCR/BMSR/ANAR/ANLPAR/ESR |
| 0xde1 | 0x11/0x12 | SERDES INER/INSR |
| 0xd08 | 0x10/0x14 | SGMII ANAR/ANARSEL |
| 0xdc0 | 0x15 | SGMII ANLPAR |

---

## 12. 配置示例（命令可直接粘贴）

### 12.1 确认身份

```bash
mdio eth1 read 0x02
mdio eth1 read 0x03
```

### 12.2 自动协商（通告全部）

```bash
mdio eth1 write 0x04 0x00e1
mdio eth1 write 0x09 0x0200
mdio eth1 write 0x00 0x1300
mdio eth1 read 0x01
```

### 12.3 强制 100M 全双工

```bash
mdio eth1 write 0x00 0x2100
```

### 12.4 使能 PTP（VS）

```bash
mdio eth1 write 0x1f 0x0e40
mdio eth1 write 0x10 0x0001    # PTP_Enable
mdio eth1 write 0x1f 0x0000
mdio eth1 write 0x00 0x8000    # 软复位生效
```

### 12.5 读接收 Sync 时间戳

```bash
mdio eth1 write 0x1f 0x0e43
mdio eth1 write 0x10 0x0002    # Rx + Sync
mdio eth1 write 0x10 0x0003    # trxts_rd=1
mdio eth1 write 0x1f 0x0e44
mdio eth1 read 0x13            # ns low
mdio eth1 read 0x15            # s low
mdio eth1 write 0x1f 0x0000
```

### 12.6 软复位

```bash
mdio eth1 write 0x00 0x8000
```
