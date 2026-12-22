> [English](rtl8211e-register-manual.en.md) · [**简体中文**](rtl8211e-register-manual.md) · [繁體中文](rtl8211e-register-manual.zh-Hant.md)

## 目录

1. [概述与固件](#1-概述与固件)
2. [管理接口与配置方式](#2-管理接口与配置方式)
3. [Page 0 标准寄存器（0–15）](#3-page-0-标准寄存器015)
4. [Page 0 私有寄存器（16–31）](#4-page-0-私有寄存器1631)
5. [扩展页寄存器（ExtPage 44/45）](#5-扩展页寄存器extpage-4445)
6. [MMD EEE 寄存器（Device 3/7）](#6-mmd-eee-寄存器device-37)
7. [测试模式与诊断](#7-测试模式与诊断)
8. [上电时序与复位](#8-上电时序与复位)
9. [寄存器地址速查表](#9-寄存器地址速查表)
10. [配置示例（命令可直接粘贴）](#10-配置示例命令可直接粘贴)

---

## 1. 概述与固件

### 1.1 芯片定位与三封装差异

RTL8211E 是 Realtek 千兆 PHY，集成 10Base-T/100Base-TX/1000Base-T，支持 RGMII/GMII，自动协商、auto-MDIX、EEE、WOL、中断。

| 料号 | 封装 | IO 电压 | 备注 |
|------|------|---------|------|
| RTL8211E-VB-CG | 48-pin QFN | 3.3/2.5V | 最常用 |
| RTL8211E-VL-CG | 48-pin QFN | 1.5/1.8V | 低电压 IO 版 |
| RTL8211EG-VB-CG | 64-pin QFN | 3.3/2.5V | 大封装、引脚更多 |

— 同 PHY ID 0x001cc915，同一份 datasheet。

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

| 寄存器 | 字段 | 值 |
|--------|------|----|
| 2（PHYID1） | OUI_MSB | `0x001c` |
| 3（PHYID2） | OUI_LSB + Model + Revision | `0xc915` |
| 拼接 32 位 | 完整 PHY ID | **`0x001cc915`** |

reg3 内部编码：bit15:10 OUI_LSB=`110010`，bit9:4 Model=`010001`，bit3:0 Revision=`0101`，拼得 0xC915。

— 主线驱动：`PHY_ID_MATCH_EXACT(0x001cc915)`，名称 "RTL8211E Gigabit Ethernet"。

---

## 2. 管理接口与配置方式

### 2.1 C22 管理帧

| 字段 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 长度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 读 | 01 | 10 | 地址 | 地址 | Z0 | 数据 |
| 写 | 01 | 01 | 地址 | 地址 | 10 | 数据 |

— ST=01 为 C22；OP=10 读、01 写；数据 16 bit。

### 2.2 双级分页机制（关键）

**第一级：PAGSEL（reg31，bit2:0，3 bit）**

| bit2:0 | 选中页 |
|:---:|--------|
| 000 | Page 0（默认，标准寄存器） |
| 001 | Page 1 |
| 010 | Page 2 |
| 011 | Page 3 |
| 100 | Page 4 |
| 101 | Page 5 |
| 110 | Page 6 |
| 111 | **Extension page（扩展页）** |

**第二级：EPAGSR（reg30，bit7:0）**，仅当 PAGSEL=111 时有效，给出 8 bit 扩展页号。

datasheet Table 22 公开的扩展页：

| ExtPage | Offset | 名称 | 用途 |
|:---:|:---:|------|------|
| 44（0x2c） | 26（0x1a） | LACR | LED 动作控制 |
| 44（0x2c） | 28（0x1c） | LCR | LED 控制 |
| 45（0x2d） | 24（0x18） | ACCR | 自动交叉控制 |

**关于 ExtPage 0xa4（RGMII 延迟）：** 主线驱动 `realtek_main.c` 通过扩展页 0xa4、reg28（0x1c）配置 RGMII TX/RX 延迟（bit13 总控、bit12 TX、bit11 RX），但公开 Rev1.6 datasheet 的 ExtPage mapping 未列出该页，故此处不展开其逐 bit 表，只记录驱动实际用法。

驱动访问扩展页的标准流程：

```c
oldpage = phy_select_page(phydev, 0x07);          // 1. PAGSEL=111 进扩展页
__phy_write(phydev, 0x1e, ext_page);              // 2. EPAGSR=目标扩展页
__phy_modify(phydev, regnum, mask, set);          // 3. 改该页寄存器
phy_restore_page(phydev, oldpage, ret);           // 4. 恢复原页
```

### 2.3 MMD 间接访问（C45 over C22）

— reg13 MACR（Function bit15:14 + DEVAD bit4:0）+ reg14 MAADR（16 bit 地址/数据），访问 MMD Device 3/7 的 EEE 寄存器。
— Function：00=地址，01=数据无自增，10=数据读写自增，11=数据仅写自增。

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

### 3.1 Register 0 — BMCR（Basic Mode Control，Table 23）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1=PHY 软复位，reg0/1 恢复默认；自清零 |
| 14 | Loopback | RW | 0 | 1=使能 PCS 环回，0=关闭 |
| 13 | Speed[0] | RW | 0 | 速率选择低位，见下表 |
| 12 | ANE | RW | 1 | 1=使能自动协商，0=关闭 |
| 11 | PWD | RW | 0 | 1=掉电（仅管理接口与逻辑工作），0=正常 |
| 10 | Isolate | RW | 0 | 1=RGMII/GMII 隔离（MDC/MDIO 仍活），0=正常 |
| 9 | Restart_AN | RW/SC | 0 | 1=重启自动协商，0=正常 |
| 8 | Duplex | RW | 1 | 1=全双工，0=半双工；仅强制模式有效 |
| 7 | Collision Test | RW | 0 | 1=碰撞测试使能，0=正常 |
| 6 | Speed[1] | RW | 1 | 速率选择高位 |
| 5:0 | RSVD | RO | 000000 | 保留 |

强制模式速率选择（bit6/13）：

| Speed[1] | Speed[0] | 速率 |
|:---:|:---:|------|
| 1 | 1 | 保留 |
| 1 | 0 | 保留 |
| 0 | 1 | 100Mbps |
| 0 | 0 | 10Mbps |

默认：bit12/8/6=1 → `0x1140`。

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000
```

### 3.2 Register 1 — BMSR（Basic Mode Status，Table 24）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | T4 不支持，恒 0 |
| 14 | 100Base-TX(full) | RO | 1 | 1=能做 100Base-TX 全双工 |
| 13 | 100Base-TX(half) | RO | 1 | 1=能做 100Base-TX 半双工 |
| 12 | 10Base-T(full) | RO | 1 | 1=能做 10Base-T 全双工 |
| 11 | 10Base-T(half) | RO | 1 | 1=能做 10Base-T 半双工 |
| 10 | 10Base-T2(full) | RO | 0 | T2 全双工不支持，恒 0 |
| 9 | 10Base-T2(half) | RO | 0 | T2 半双工不支持，恒 0 |
| 8 | 1000Base-T Ext Status | RO | 1 | 1=支持扩展状态寄存器 reg15，恒 1 |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | Preamble Suppression | RO | 1 | 1=永久接受前导抑制帧 |
| 5 | Auto-Negotiation Complete | RO | 0 | 1=协商完成（reg5/6/8 有效），0=未完成 |
| 4 | Remote Fault | RC | 0 | 1=远端故障（读或复位清零），0=无故障 |
| 3 | Auto-Negotiation Ability | RO | 1 | 1=能做自动协商，0=不能 |
| 2 | Link Status | RO | 0 | 1=链路建立，0=未建立；指示自上次读以来是否掉线，需读两次 |
| 1 | Jabber Detect | RC | 0 | 1=检测到 Jabber，0=未检测 |
| 0 | Extended Capability | RO | 1 | 1=有扩展寄存器能力，恒 1 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（Table 25）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI_MSB | RO | 0x001c | OUI bit3:18，Realtek OUI=0x001cc732 |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2（Table 26）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI bit19:24 |
| 9:4 | Model Number | RO | 010001 | 厂商型号编号 |
| 3:0 | Revision Number | RO | 0101 | 版本号 |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR（AN Advertisement，Table 27）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | NextPage | RW | 0 | 1=需要额外下一页，0=不需要 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Remote Fault | RW | 0 | 1=置 Remote Fault 位，0=无 |
| 12 | RSVD | RO | 0 | 保留 |
| 11 | Asymmetric PAUSE | RW | 0 | 1=支持非对称 PAUSE，0=不支持 |
| 10 | PAUSE | RW | 1 | 1=支持 PAUSE 帧，0=不支持 |
| 9 | 100Base-T4 | RO | 0 | 恒 0 |
| 8 | 100Base-TX(Full) | RW | 1 | 1=通告 100TX 全双工，0=不通告 |
| 7 | 100Base-TX(Half) | RW | 1 | 1=通告 100TX 半双工，0=不通告 |
| 6 | 10Base-T(Full) | RW | 1 | 1=通告 10 全双工，0=不通告 |
| 5 | 10Base-T(Half) | RW | 1 | 1=通告 10 半双工，0=不通告 |
| 4:0 | Selector Field | RO | 00001 | 00001=IEEE 802.3 |

注：若通告 1000Base-T，所需下一页自动发送，reg4 bit15 应保持 0。

```bash
mdio eth1 read 0x04
mdio eth1 write 0x04 0x0DE1
```

### 3.6 Register 5 — ANLPAR（Link Partner Ability，Table 28）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 对端 Next Page 指示 |
| 14 | ACK | RO | 0 | 对端确认 |
| 13 | Remote Fault | RO | 0 | 对端远端故障 |
| 12 | RSVD | RO | 0 | 保留 |
| 11:5 | Technology Ability Field | RO | 0000000 | 对端能力 bit12:5 |
| 4:0 | Selector Field | RO | 00000 | 对端选择子 bit4:0 |

注：reg5 仅在 reg1 bit5 协商完成后有效。

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER（AN Expansion，Table 29）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:5 | RSVD | RO | 0x0000 | 保留 |
| 4 | Parallel Detection Fault | RC | 0 | 1=并行检测故障，0=无故障 |
| 3 | Link Partner Next Pageable | RO | 0 | 1=对端支持 Next Page，0=不支持 |
| 2 | Local Next Pageable | RO | 1 | 本端支持 Next Page（恒 1） |
| 1 | Page Received | RC | 0 | 1=收到新 LCW，0=未收到 |
| 0 | Link Partner AN capable | RO | 0 | 1=对端支持自动协商，0=不支持 |

```bash
mdio eth1 read 0x06
```

### 3.8 Register 7 — ANNPTR（Next Page TX，Table 30）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 1=还有更多页要发，0=无 |
| 14 | RSVD | RO | 0 | 保留 |
| 13 | Message Page | RW | 1 | 1=消息页，0=非格式页 |
| 12 | Acknowledge 2 | RW | 0 | 1=本端能遵守消息，0=不能 |
| 11 | Toggle | RO | 0 | Toggle 位 |
| 10:0 | Message/Unformatted Field | RW | 0x001 | 消息/非格式页内容 |

```bash
mdio eth1 read 0x07
```

### 3.9 Register 8 — ANNPRR（Next Page RX，Table 31）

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

### 3.10 Register 9 — GBCR（1000Base-T Control，Table 32）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Test Mode | RW | 000 | 测试模式选择，见下表 |
| 12 | MASTER/SLAVE Manual Enable | RW | 0 | 1=手动主从配置，0=自动 |
| 11 | MASTER/SLAVE Config Value | RW | 0 | 1=手动配 MASTER，0=手动配 SLAVE |
| 10 | Port Type | RW | 0 | 1=优选多端口(MASTER)，0=优选单端口(SLAVE) |
| 9 | 1000Base-T Full Duplex | RW | 1 | 1=通告 1000T 全双工，0=不通告 |
| 8 | RSVD | RW | 0 | 保留 |
| 7:0 | RSVD | RO | 0 | 保留 |

Test Mode 编码：000 正常；001 测试1 TX Jitter；010 测试2 TX Jitter（MASTER）；011 测试3 TX Jitter（SLAVE）；100 测试4 TX Distortion；101/110/111 保留。

注：bit11/10 在 bit12=0 时被忽略。

```bash
mdio eth1 read 0x09
```

### 3.11 Register 10 — GBSR（1000Base-T Status，Table 33）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | MASTER/SLAVE Config Fault | RO/RC | 0 | 1=主从配置故障，0=无故障 |
| 14 | MASTER/SLAVE Config Resolution | RO | 0 | 1=本端 resolve 为 MASTER，0=SLAVE |
| 13 | Local Receiver Status | RO | 0 | 1=本地接收器 OK，0=不 OK |
| 12 | Remote Receiver Status | RO | 0 | 1=对端接收器 OK，0=不 OK |
| 11 | LP 1000Base-T FD Capability | RO | 0 | 1=对端能做 1000T 全双工，0=不能 |
| 10 | LP 1000Base-T HD Capability | RO | 0 | 1=对端能做 1000T 半双工，0=不能 |
| 9:8 | RSVD | RO | 00 | 保留 |
| 7:0 | Idle Error Count | RO/RC | 0x00 | Idle 错误计数（MSB），到 0xff 停止 |

注：reg10 仅在 reg6 bit1=1 后有效。

```bash
mdio eth1 read 0x0a
```

### 3.12 Register 13 — MACR（MMD Access Control，Table 34）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00 地址，01 数据无自增，10 数据读写自增，11 数据仅写自增 |
| 13:5 | RSVD | RO | 000000000 | 保留 |
| 4:0 | DEVAD | WO | 00000 | MMD 设备地址 |

```bash
mdio eth1 read 0x0d
```

### 3.13 Register 14 — MAADR（MMD Access Data，Table 35）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | 地址模式=MMD 寄存器地址，数据模式=读写数据 |

```bash
mdio eth1 read 0x0e
```

### 3.14 Register 15 — GBESR（1000Base-T Ext Status，Table 36）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 1000Base-X FD | RO | 0 | 1=能做 1000X 全双工，0=不能 |
| 14 | 1000Base-X HD | RO | 0 | 1=能做 1000X 半双工，0=不能 |
| 13 | 1000Base-T FD | RO | 1 | 1=能做 1000T 全双工，0=不能 |
| 12 | 1000Base-T HD | RO | 1 | 1=能做 1000T 半双工，0=不能 |
| 11:0 | RSVD | RO | 0x000 | 保留 |

```bash
mdio eth1 read 0x0f
```

---

## 4. Page 0 私有寄存器（16–31）

### 4.1 Register 16 — PHYCR（PHY Specific Control，Table 37）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Disable RXC | RW | 0 | 1=关闭 RXC 时钟输出，0=使能 |
| 14:12 | Select FPR Fail | RW | 000 | 'LPRFAIL'（10M Link Pulse Receive Status）选择信号 |
| 11 | Assert CRS on Transmit | RW | 1 | 1=发送时断言 CRS（GMII），0=从不断言 |
| 10 | Force Link Good | RW | 0 | 1=强制链路良好，0=正常 |
| 9:8 | RSVD | RW | 01 | 保留 |
| 7 | RSVD | RW | 0 | 保留 |
| 6 | Enable Crossover | RW | 1 | 1=使能自动交叉，0=关闭（PHY 复位 bit15=1 后） |
| 5 | MDI Mode | RW | 1 | 自动交叉关闭时：0=MDI，1=MDIX |
| 4 | Disable CLK125 | RW | 0 | 1=CLK125 保持低，0=CLK125 翻转使能 |
| 3:1 | RSVD | RW | 111 | 保留 |
| 0 | Disable Jabber | RW | 0 | 1=关闭 Jabber，0=使能 |

关闭自动交叉的两种方法：① reg16 bit6=0 + 设 bit5；② ExtPage45 reg24 bit5=1 + 设 reg16 bit5。

```bash
mdio eth1 read 0x10
mdio eth1 write 0x10 0x0040
```

### 4.2 Register 17 — PHYSR（PHY Specific Status，Table 38）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Speed | RO | 01 | 10=1000M，01=100M，00=10M |
| 13 | Duplex | RO | 0 | 1=全双工，0=半双工 |
| 12 | Page Received | RC | 0 | 1=收到新页，0=未收到 |
| 11 | Speed and Duplex Resolved | RO | 0 | 1=速率双工已 resolve，0=未 resolve |
| 10 | Link (Real Time) | RO | 0 | 1=实时链路 OK，0=不 OK |
| 9:7 | RSVD | RO | 000 | 保留 |
| 6 | MDI Crossover Status | RO | 0 | 1=MDI 交叉，0=MDI |
| 5:2 | RSVD | RW | 0000 | 保留 |
| 1 | pre_linkok | RO | 0 | 1=本地接收器 OK，0=不 OK |
| 0 | Jabber (Real Time) | RO | 0 | 1=实时 Jabber，0=无 Jabber |

```bash
mdio eth1 read 0x11
```

### 4.3 Register 18 — INER（Interrupt Enable，Table 39）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Auto-Negotiation Error Interrupt | RW | 1 | 1=使能，0=屏蔽 |
| 14:13 | RSVD | RW | 00 | 保留 |
| 12 | Page Received Interrupt | RW | 1 | 1=使能，0=屏蔽 |
| 11 | Auto-Negotiation Completed Interrupt | RW | 1 | 1=使能，0=屏蔽 |
| 10 | Link Status Change Interrupt | RW | 1 | 1=使能，0=屏蔽 |
| 9 | Symbol Error Interrupt | RW | 1 | 1=使能，0=屏蔽 |
| 8 | False Carrier Interrupt | RW | 1 | 1=使能，0=屏蔽 |
| 7:1 | RSVD | RW | 0000000 | 保留 |
| 0 | Jabber Interrupt | RW | 1 | 1=使能，0=屏蔽 |

注：reg19 对应位始终反映中断行为，reg18 只屏蔽 INTB 引脚事件。

```bash
mdio eth1 read 0x12
```

### 4.4 Register 19 — INSR（Interrupt Status，Table 40）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Auto-Negotiation Error | RC | 0 | 1=自动协商错误，0=无 |
| 14:13 | RSVD | RO | 00 | 保留 |
| 12 | Page Received | RC | 0 | 1=收到新 LCW，0=未收到 |
| 11 | Auto-Negotiation Completed | RC | 0 | 1=协商完成，0=未完成 |
| 10 | Link Status Change | RC | 0 | 1=链路变化，0=未变化 |
| 9 | Symbol Error | RC | 0 | 1=符号错误，0=无 |
| 8 | False Carrier | RC | 0 | 1=假载波，0=无 |
| 7:1 | RSVD | RO | 0000000 | 保留 |
| 0 | Jabber | RC | 0 | 1=检测到 Jabber，0=无 |

```bash
mdio eth1 read 0x13
```

### 4.5 Register 24 — RXERC（Receive Error Counter，Table 41）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Receive Error Count | RC | 0x0000 | 接收错误计数，读后清零 |

```bash
mdio eth1 read 0x18
```

### 4.6 Register 27 — LDPSR（Link Down Power Saving，Table 42）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:1 | RSVD | RO | 0 | 保留 |
| 0 | Power Save Mode | RO | 0 | 1=进入 Link Down 省电（插网线后 21ms 反映），0=未进入 |

```bash
mdio eth1 read 0x1b
```

### 4.7 Register 30 — EPAGSR（Extension Page Select，Table 43）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:8 | RSVD | RO | 0 | 保留 |
| 7:0 | ExtPageSel | RW | 0x00 | 扩展页选择（HEX），仅 reg31 bit2:0=111 时有效 |

```bash
mdio eth1 read 0x1e
```

### 4.8 Register 31 — PAGSEL（Page Select，Table 44）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RO | 0 | 保留 |
| 2:0 | PageSel | RW | 000 | 000 Page0 … 110 Page6，111 Extension page |

```bash
mdio eth1 read 0x1f
```

---

## 5. 扩展页寄存器（ExtPage 44/45）

访问前置：写 reg31=0x0007 进扩展页，写 reg30=目标 ExtPage，再读写；结束写 reg31=0。

### 5.1 ExtPage 44（0x2c）reg26（0x1a）— LACR（LED Action Control，Table 51）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:7 | RSVD | RO | 0 | 保留 |
| 6:4 | LEDActCtrl | RW | 101 | LED 闪烁模式设置，1=闪烁，0=稳定 |
| 3:0 | RSVD | RO | 0 | 保留 |

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002c
mdio eth1 read 0x1a
mdio eth1 write 0x1f 0x0000
```

### 5.2 ExtPage 44（0x2c）reg28（0x1c）— LCR（LED Control，Table 52）

| Bit | 名称 | 类型 | 默认 | 描述 |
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

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:6 | RSVD | RO | 0 | 保留 |
| 5 | Disable Crossover | RW | 0 | 1=关闭自动交叉，由 reg16 bit5 决定 MDI/MDIX，0=使能 |
| 4:0 | RSVD | RO | 0 | 保留 |

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002d
mdio eth1 read 0x18
mdio eth1 write 0x1f 0x0000
```

---

## 6. MMD EEE 寄存器（Device 3/7）

### 6.1 MMD 映射（Table 21）

| Device | Offset | 访问 | 名称 |
|:---:|:---:|:---:|------|
| 3 | 0x00 | RW | PC1R（PCS Control 1） |
| 3 | 0x01 | RO/LH | PS1R（PCS Status 1） |
| 3 | 0x14 | RO | EEECR（EEE Capability） |
| 3 | 0x16 | RC | EEEWER（EEE Wake Error） |
| 7 | 0x3c | RW | EEEAR（EEE Advertisement） |
| 7 | 0x3d | RO | EEELPAR（EEE Link Partner Ability） |

### 6.2 MMD3 0x00 — PC1R（Table 45）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RW | 0 | 保留 |
| 10 | Clock Stop Enable | RW | 0 | 1=PHY 在 LPI 停 RXC，0=RXC 不可停 |
| 9:0 | RSVD | RW | 0 | 保留 |

### 6.3 MMD3 0x01 — PS1R（Table 46）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0 | 保留 |
| 11 | TX LPI Received | RO/LH | 0 | 1=TX PCS 已收到 LPI，0=未收到 |
| 10 | RX LPI Received | RO/LH | 0 | 1=RX PCS 已收到 LPI，0=未收到 |
| 9 | TX LPI Indication | RO | 0 | 1=TX PCS 正在接收 LPI，0=否 |
| 8 | RX LPI Indication | RO | 0 | 1=RX PCS 正在接收 LPI，0=否 |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | Clock Stop Capable | RO | 1 | 1=MAC 可停 TXC 进 LPI，0=TXC 不可停 |
| 5:0 | RSVD | RO | 0 | 保留 |

### 6.4 MMD3 0x14 — EEECR（Table 47）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RO | 0 | 保留 |
| 2 | 1000BASE-T EEE | RO | 1 | 1=支持 1000T EEE，0=不支持 |
| 1 | 100BASE-TX EEE | RO | 1 | 1=支持 100TX EEE，0=不支持 |
| 0 | RSVD | RO | 0 | 保留 |

### 6.5 MMD3 0x16 — EEEWER（Table 48）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | EEE Wake Error Counter | RC | 0 | 唤醒失败计数，PHY 未能在规定时间完成正常唤醒序列时累加 |

### 6.6 MMD7 0x3c — EEEAR（Table 49）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RW | 0 | 保留 |
| 2 | 1000BASE-T EEE | RW | 1 | 1=通告 1000T EEE，0=不通告 |
| 1 | 100BASE-TX EEE | RW | 1 | 1=通告 100TX EEE，0=不通告 |
| 0 | RSVD | RW | 0 | 保留 |

### 6.7 MMD7 0x3d — EEELPAR（Table 50）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | 保留 |
| 1 | LP 1000BASE-T EEE | RO | 0 | 1=对端支持 1000T EEE，0=不支持 |
| 0 | LP 100BASE-TX EEE | RO | 0 | 1=对端支持 100TX EEE，0=不支持 |

---

## 7. 测试模式与诊断

### 7.1 环回（Loopback）

— **BMCR Loopback（reg0 bit14）**：PCS 侧环回。
— **PHYCR Force Link Good（reg16 bit10）**：强制链路良好，配合环回验证内部通路。
— 关闭自动交叉（reg16 bit6 或 ExtPage45 ACCR bit5）可固定 MDI/MDIX。

### 7.2 诊断计数

— reg24 RXERC：接收错误计数（读后清零）。
— reg10 Idle Error Count：Idle 错误计数。
— reg17 PHYSR：实时链路/速率/双工/接收器状态。

### 7.3 完整测试操作流程

1. 读 reg2/3 确认身份 0x001cc915。
2. 写 reg9 bit15:13 选测试模式（如 100=TX Distortion）。
3. 按需写 reg16 bit10=1 强制链路良好。
4. 用示波器在 MDI 侧量测，或发测试帧后读 reg24/reg10 计数。
5. 测试结束写 reg0 bit15=1 软复位恢复默认。

### 7.4 远端故障

— reg1 bit4 Remote Fault 反映对端故障；reg4 bit13 可通告本端远端故障。

---

## 8. 上电时序与复位

### 8.1 电源轨

| 电源 | 用途 |
|------|------|
| AVDD33 | 模拟 3.3V |
| DVDD33 | 数字 3.3V |
| 2.5V/1.8V/1.5V | IO 供电（按料号） |

### 8.2 硬件复位

— RESETB 低电平有效，完整复位需拉低足够时间，复位后 strap 锁存、寄存器恢复默认。

### 8.3 软件复位

— 写 reg0 bit15=1，自清零，reg0/1 恢复默认；复位后从掉电恢复时会自动重启协商。

### 8.4 strap 锁存

— 上电时外部 AN[1:0]、CONFIG 引脚决定速率/双工/AN 默认；reg31/reg30 配合可进入扩展页。

---

## 9. 寄存器地址速查表

### 9.1 Page 0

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
| 0x10 | PHYCR | PHY Specific Control | RW |
| 0x11 | PHYSR | PHY Specific Status | RO |
| 0x12 | INER | Interrupt Enable | RW |
| 0x13 | INSR | Interrupt Status | RO |
| 0x18 | RXERC | Receive Error Counter | RC |
| 0x1B | LDPSR | Link Down Power Saving | RO |
| 0x1E | EPAGSR | Extension Page Select | RW |
| 0x1F | PAGSEL | Page Select | RW |

### 9.2 扩展页 / MMD

| 空间 | 地址 | 名称 |
|------|------|------|
| ExtPage 0x2c | 0x1a | LACR |
| ExtPage 0x2c | 0x1c | LCR |
| ExtPage 0x2d | 0x18 | ACCR |
| MMD3 | 0x00/0x01/0x14/0x16 | PC1R/PS1R/EEECR/EEEWER |
| MMD7 | 0x3c/0x3d | EEEAR/EEELPAR |

---

## 10. 配置示例（命令可直接粘贴）

### 10.1 确认身份

```bash
mdio eth1 read 0x02     # 0x001c
mdio eth1 read 0x03     # 0xc915 → 0x001cc915
```

### 10.2 自动协商（通告全部）

```bash
mdio eth1 write 0x04 0x0de1
mdio eth1 write 0x09 0x0200    # 通告 1000T 全双工
mdio eth1 write 0x00 0x1300    # AN 使能 + 重启
mdio eth1 read 0x01            # bit5=1 完成
```

### 10.3 强制 100M 全双工

```bash
mdio eth1 write 0x00 0x0100    # bit8=1，bit12=0，bit6=0/bit13=0 → 100M
```

### 10.4 配置 RGMII 延迟（驱动扩展页 0xa4，datasheet 未公开 bit 表）

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x00a4
mdio eth1 write 0x1c 0x3000    # 驱动：bit13 总控 + bit12 TX + bit11 RX
mdio eth1 write 0x1f 0x0000
```

### 10.5 关闭自动交叉并固定 MDI

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002d
mdio eth1 write 0x18 0x0020    # ACCR bit5=1
mdio eth1 write 0x1f 0x0000
mdio eth1 write 0x10 0x0000    # PHYCR bit6=0，bit5=0 → MDI
```

### 10.6 读错误计数

```bash
mdio eth1 read 0x18     # RXERC，读后清零
mdio eth1 read 0x1b     # LDPSR 省电状态
```

### 10.7 软复位

```bash
mdio eth1 write 0x00 0x8000
```
