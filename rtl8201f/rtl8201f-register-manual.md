> [English](rtl8201f-register-manual.en.md) · [**简体中文**](rtl8201f-register-manual.md) · [繁體中文](rtl8201f-register-manual.zh-Hant.md)

## 目录

1. [概述与固件](#1-概述与固件)
2. [管理接口与配置方式](#2-管理接口与配置方式)
3. [Page 0 寄存器（标准 + 私有）](#3-page-0-寄存器标准--私有)
4. [Page 4 — EEE 能力寄存器](#4-page-4--eee-能力寄存器)
5. [Page 7 — RMII / 定制 LED / 中断 / WOL / SSC](#5-page-7--rmii--定制-led--中断--wol--ssc)
6. [MMD EEE 寄存器（Device 3/7，经 reg13/14 间接）](#6-mmd-eee-寄存器device-37经-reg1314-间接)
7. [测试模式与诊断](#7-测试模式与诊断)
8. [上电时序与复位](#8-上电时序与复位)
9. [寄存器地址速查表](#9-寄存器地址速查表)
10. [配置示例（命令可直接粘贴）](#10-配置示例命令可直接粘贴)

---

## 1. 概述与固件

### 1.1 芯片定位与三封装差异

RTL8201F 系列是 Realtek 百兆 PHY，集成 10Base-T/100Base-TX，支持 auto-MDIX，MII/RMII 双 MAC 接口。三个料号同 die、同 PHY ID、同一份 datasheet：

| 料号 | 封装 | LED | co-layout |
|------|------|-----|-----------|
| RTL8201F-VB-CG | 32-pin QFN | 2 | RTL8201E-VC |
| RTL8201FL-VB-CG | 48-pin LQFP | 2 | RTL8201EL |
| RTL8201FN-VB-CG | 48-pin QFN | 3 | RTL8211D-VB / RTL8211E-VB / RTL8201EN |

— 共性：MII/RMII、自动协商、auto-MDIX、自动极性校正、WOL（PMEB）、EEE（802.3az）、中断、Link Down 省电。
— 时钟：25MHz 外部晶振/OSC，支持 50MHz 外部 OSC 给 MAC；1.1V 内核由片内开关稳压器产生，外部供 3.3V；0.11µm 工艺。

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
| 2（PHYID1） | OUI 第 6–21 bit | `0x001c` |
| 3（PHYID2） | OUI_LSB + Model + Revision | `0xc816` |
| 拼接 32 位 | 完整 PHY ID | **`0x001cc816`** |

reg3 内部编码：bit15:10 OUI_LSB=`110010`，bit9:4 Model Number=`000001`，bit3:0 Revision=`0110`，拼得 0xC816。

— 主线驱动：`PHY_ID_MATCH_EXACT(0x001cc816)`，名称 "RTL8201F Fast Ethernet"。

---

## 2. 管理接口与配置方式

### 2.1 C22 管理帧

| 字段 | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| 长度 | 2 | 2 | 5 | 5 | 2 | 16 |
| 读 | 01 | 10 | 地址 | 地址 | Z0 | 数据 |
| 写 | 01 | 01 | 地址 | 地址 | 10 | 数据 |

— ST=01 为 C22；OP=10 读、01 写；数据 16 bit。

### 2.2 分页机制（关键）

本芯片通过 **Register 31（0x1F）PAGE_SEL[7:0]** 切换页：

| 页 | 用途 | 关键寄存器 |
|----|------|-----------|
| Page 0 | 标准 IEEE + 部分私有 | 0–6 标准、13 MACR、14 MAADR、24 PSMR、28 Fiber/Loopback、30 中断/SNR、31 PAGE_SEL |
| Page 4 | EEE 能力 | 16 EEE Capability Enable、21 EEE Capability |
| Page 7 | RMII、定制 LED、中断/WOL、SSC | 16 RMSR、17 定制 LED、18 EEE LED、19 中断/WOL/LED、20 TX Isolate、24 SSC |

切页方法：写 reg31 = 目标页号，再读写该页内寄存器；访问完写回 0。

```bash
mdio eth1 write 0x1f 0x07     # 切到 Page 7
mdio eth1 read  0x10          # 现在读 Page7 reg16（RMSR）
mdio eth1 write 0x1f 0x00     # 回到 Page 0
```

### 2.3 MMD 间接访问（C45 over C22）

— Page 0 的 **reg13 MACR（MMD Access Control）** 与 **reg14 MAADR（MMD Access Address Data）** 提供 MMD 访问，用于 EEE 寄存器（Device 3/7）。
— Function 字段（reg13 bit15:14）：00=地址模式，01=数据（无自增），10=数据（读写均自增），11=数据（仅写自增）。
— 流程：写 MACR=00 + DEVAD，写 MAADR 建立地址；再写 MACR=01 + DEVAD，通过 MAADR 读写数据。

### 2.4 访问类型

| 缩写 | 含义 |
|------|------|
| RO | 只读 |
| RW | 读写 |
| RC | 读后清零 |
| LH | 锁存高 |
| SC | 自清零 |
| EFUS | 与 EFUSE/strap 相关，写受限 |
| RW/LI | 带内部弱上下拉的读写位 |

注：RW/EFUS 与 RW/LI 类型在软复位（reg0 bit15=1）后回到默认值。

---

## 3. Page 0 寄存器（标准 + 私有）

### 3.1 Register 0 — BMCR（Basic Mode Control，Table 11）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1=软复位，所有寄存器恢复默认；自清零 |
| 14 | Loopback | RW | 0 | 1=使能环回，TXD[3:0] 路由到接收通路 |
| 13 | Speed Selection | RW | 1 | 1=100Mbps，0=10Mbps；协商后反映速率；100Base-FX 下只读 |
| 12 | Auto Negotiation Enable | RW | 1 | 1=使能 NWay；0=关闭，由 bit13/bit8 决定速率双工 |
| 11 | Power Down | RW | 0 | 1=掉电（含内部晶振），MDC/MDIO 仍可访问；0=正常 |
| 10 | Isolate | RW | 0 | 1=电气隔离 PHY 与 MII/GMII/RGMII/RMII，仍响应 MDC/MDIO |
| 9 | Restart Auto Negotiation | RW/SC | 0 | 1=重启 NWay；0=正常 |
| 8 | Duplex Mode | RW | 1 | 1=全双工，0=半双工；协商后反映双工 |
| 7 | Collision Test | RW | 0 | 1=碰撞测试，使 COL 在 TXEN 后 512 bit 内断言 |
| 6 | Speed Selection[1] | RW | 0 | 速率选择辅助位，配合 bit13 |
| 5:0 | Reserved | — | — | 保留 |

默认值：bit13/12/8=1 → `0x3100`。

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000   # 软复位
```

### 3.2 Register 1 — BMSR（Basic Mode Status，Table 12）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | T4 支持（本芯片不支持，恒 0） |
| 14 | 100Base_TX_FD | RO | 1 | 1=支持 100Base-TX 全双工 |
| 13 | 100Base_TX_HD | RO | 1 | 1=支持 100Base-TX 半双工 |
| 12 | 10Base_T_FD | RO | 1 | 1=支持 10Base-T 全双工 |
| 11 | 10Base_T_HD | RO | 1 | 1=支持 10Base-T 半双工 |
| 10:7 | Reserved | RO | — | 保留 |
| 6 | MF Preamble Suppression | RO | 1 | 1=接受前导抑制；复位后首个事务至少 32 个前导位 |
| 5 | Auto Negotiation Complete | RO | 0 | 1=协商完成，0=未完成 |
| 4 | Remote Fault | RC | 0 | 1=检测到远端故障（读后清零）；100Base-FX 下为 in-band FEFI |
| 3 | Auto-Negotiation Ability | RO | 1 | 1=能做自动协商，0=不能 |
| 2 | Link Status | RO | 0 | 1=链路建立，0=失败；指示自上次读以来是否掉线，需读两次确认 |
| 1 | Jabber Detect | RO | 0 | 1=检测到 Jabber，0=未检测 |
| 0 | Extended Capability | RO | 1 | 1=有扩展寄存器能力（恒 1） |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1（Table 13）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI | RO | 0x001c | OUI 第 6–21 bit |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2（Table 14）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI 第 0–5 bit |
| 9:4 | Model Number | RO | 000001 | 型号编号 |
| 3:0 | Revision Number | RO | 0110 | 版本号 |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR（Auto-Negotiation Advertising，Table 15）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 1=发下一页，0=主页能力数据 |
| 14 | Acknowledge | RO | 0 | 1=确认收到对端能力字（本端不主动置位） |
| 13 | Remote Fault | RW | 0 | 1=通告远端故障能力 |
| 12 | Reserved | — | — | 保留 |
| 11 | Asymmetric PAUSE | RW | 0 | 1=支持非对称 PAUSE |
| 10 | PAUSE | RW | 0 | 1=支持对称 PAUSE |
| 9 | 100Base-T4 | RO | 0 | 恒 0 |
| 8 | 100Base-TX-FD | RW | 1 | 1=支持 100Base-TX 全双工 |
| 7 | 100Base-TX | RW | 1 | 1=支持 100Base-TX 半双工 |
| 6 | 10Base-T-FD | RW | 1 | 1=支持 10Base-T 全双工 |
| 5 | 10Base-T | RW | 1 | 1=支持 10Base-T 半双工 |
| 4:0 | Selector Field | RO | 00001 | 仅 00001=CSMA/CD（802.3） |

```bash
mdio eth1 read 0x04
mdio eth1 write 0x04 0x01E1
```

### 3.6 Register 5 — ANLPAR（Link Partner Ability，Table 16）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | 对端 Next Page 位 |
| 14 | Acknowledge | RO | 0 | 对端确认位 |
| 13 | Remote Fault | RO | 0 | 对端远端故障 |
| 12 | Reserved | RO | — | 保留 |
| 11 | Asymmetric Pause | RO | 0 | 对端非对称 PAUSE |
| 10 | Pause | RO | 0 | 对端 PAUSE |
| 9 | 100Base-T4 | RO | 0 | 对端 T4 |
| 8 | 100Base-TX-FD | RO | 0 | 对端 100TX 全双工 |
| 7 | 100Base-TX | RO | 0 | 对端 100TX 半双工；并行检测时也置 1 |
| 6 | 10Base-T-FD | RO | 0 | 对端 10 全双工 |
| 5 | 10Base-T | RO | 0 | 对端 10 半双工；10M 并行检测时置 1 |
| 4:0 | Selector Field | RO | 00001 | 对端选择子 |

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER（Auto-Negotiation Expansion，Table 17）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:5 | Reserved | — | — | 保留 |
| 4 | Parallel Detection Fault | RC | 0 | 1=并行检测检测到故障，0=无故障 |
| 3 | Link Partner Next Page Ability | RO | 0 | 1=对端支持 Next Page |
| 2 | Local Next Page Ability | RO | 0 | 本端 Next Page 能力 |
| 1 | Page Received | RC | 0 | 1=收到新页，0=未收到 |
| 0 | Link Partner AN Ability | RO | 0 | 1=对端支持自动协商，0=不支持 |

```bash
mdio eth1 read 0x06
```

### 3.8 Register 13 — MACR（MMD Access Control，Table 18）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00=地址，01=数据无自增，10=数据读写自增，11=数据仅写自增 |
| 13:5 | RSVD | RO | 000000000 | 保留 |
| 4:0 | DEVAD | WO | 00000 | MMD 设备地址（3、7） |

```bash
mdio eth1 read 0x0d
mdio eth1 write 0x0d 0x0003   # 地址模式，DEVAD=3
```

### 3.9 Register 14 — MAADR（MMD Access Address Data，Table 19）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | 地址模式=MMD 寄存器地址；数据模式=读写数据 |

```bash
mdio eth1 read 0x0e
mdio eth1 write 0x0e 0x0014
```

### 3.10 Register 24 — PSMR（Power Saving Mode，Table 20）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Enpwrsave | RW | 1 | 1=使能省电模式；软复位后回默认 |
| 14:0 | Reserved | — | — | 保留 |

注：RMII 输出模式需要 CLK 时，必须禁用 LDPS。

```bash
mdio eth1 read 0x18
mdio eth1 write 0x18 0x8000
```

### 3.11 Register 28 — Fiber Mode and Loopback（Table 21）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:6 | Reserved | — | — | 保留 |
| 5 | Fxmode | RW | 0 | 1=使能 Fiber Mode，0=UTP |
| 4:3 | Reserved | — | — | 保留 |
| 2 | En_autoMDIX | RW | 1 | 1=使能 auto-MDIX，0=关闭 |
| 1 | Force_MDI | RW | 1 | auto-MDIX 关闭时：1=强制 MDI，0=强制 MDIX |
| 0 | Reserved | — | — | 保留 |

```bash
mdio eth1 read 0x1c
mdio eth1 write 0x1c 0x0004
```

### 3.12 Register 30 — Interrupt Indicators and SNR Display（Table 22）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Anerr | RC | 0 | 1=自动协商错误中断 |
| 14 | Spdchg | RC | 0 | 1=速率模式变化中断 |
| 13 | Duplexchg | RC | 0 | 1=双工模式变化中断 |
| 12 | Reserved | — | — | 保留 |
| 11 | Linkstatuschg | RC | 0 | 1=链路状态变化中断 |
| 10:4 | Reserved | — | — | 保留 |
| 3:0 | SNR_O | RO | 0000 | 4 bit 信噪比显示值 |

```bash
mdio eth1 read 0x1e
```

### 3.13 Register 31 — Page Select（Table 23）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:8 | Reserved | — | — | 内部测试保留 |
| 7:0 | PAGE_SEL | RW | 00000000 | 页地址 0x00–0xFF |

```bash
mdio eth1 read 0x1f
mdio eth1 write 0x1f 0x0004
```

---

## 4. Page 4 — EEE 能力寄存器

### 4.1 Page4 Register 16 — EEE Capability Enable（Table 24）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Reserved | — | — | 保留 |
| 13 | EEE_10_cap | RW | 1 | 1=使能 EEE 10M 能力 |
| 12 | EEE_nway_en | RW/EFUS | 1 | 1=NWay 中使能 EEE 能力交换 |
| 11:10 | Reserved | — | — | 保留 |
| 9 | Tx_quiet_en | RW/EFUS | 1 | 1=TX 静态时关断 100TX 电源（EEE 推荐） |
| 8 | Rx_quiet_en | RW/EFUS | 1 | 1=RX 静态时关断 100RX 电源（EEE 推荐） |
| 7:0 | Reserved | — | — | 保留 |

```bash
mdio eth1 write 0x1f 0x04
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x00
```

### 4.2 Page4 Register 21 — EEE Capability（Table 25）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Reserved | — | — | 保留 |
| 12 | Rg_dis_ldvt | RW | 0 | 1=关断模拟线路驱动器 |
| 11:1 | Reserved | — | — | 保留 |
| 0 | EEE_100_cap | RO | 0 | NWay 结果，1=对端支持 EEE 100M |

```bash
mdio eth1 write 0x1f 0x04
mdio eth1 read 0x15
mdio eth1 write 0x1f 0x00
```

---

## 5. Page 7 — RMII / 定制 LED / 中断 / WOL / SSC

### 5.1 Page7 Register 16 — RMSR（RMII Mode Setting，Table 26）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | Reserved | — | — | 保留 |
| 12 | Rg_rmiiclkdir | RW/LI | 0 | RMII 模式 TXC 类型：0=Output，1=Input |
| 11:8 | Rg_rmit_tx_offset | RW/EFUS | 1111 | 调整 RMII TX 接口时序 |
| 7:4 | Rg_rmiirx_offset | RW/EFUS | 1111 | 调整 RMII RX 接口时序 |
| 3 | RMII Mode | RW/LI | 0 | 0=MII，1=RMII |
| 2 | Rg_rmiirxdi_sel | RW/EFUS | 0 | 0=CRS/CRS_DV 作 RXDV，1=CRS_DV 作 RXDV |
| 1 | Rg_rmiirxdsel | RW/EFUS | 1 | 0=仅 RMII data，1=带 SSD Error 的 RX data |
| 0 | Reserved | — | — | 保留 |

注：外部 25/50MHz 时钟接入 CKXTAL2 时，本寄存器写 0x7FB。

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x00
```

### 5.2 Page7 Register 17 — Customized LEDs Setting（Table 27/28）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | Reserved | — | — | 保留 |
| 11:8 | LED_sel2 | RW/EFUS | 0000 | LED2 定制（需 reg19 bit3 使能） |
| 7:4 | LED_sel1 | RW/EFUS | 0000 | LED1 定制 |
| 3:0 | LED_sel0 | RW/EFUS | 0000 | LED0 定制 |

定制 LED 矩阵（Table 27）：每个 LED 由 LINK（10M=Bit0/4/8，100M=Bit1/5/9）+ ACT（Bit3/7/11）组合。ACT=0 时 LINK=0 浮空、LINK=1 选速 LINK；ACT=1 时选速 LINK+ACT。8201F/FL 仅支持 LED0/1，8201FN 支持 LED0/1/2。

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x11
mdio eth1 write 0x1f 0x00
```

### 5.3 Page7 Register 18 — EEE LEDs Enable（Table 29）

| Bit | 名称 | 类型 | 默认 | 描述 |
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

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:14 | Reserved | — | — | 保留 |
| 13 | Int_linkchg | RW | 0 | 1=链路变化中断屏蔽（INTB） |
| 12 | Int_dupchg | RW | 0 | 1=双工变化中断屏蔽 |
| 11 | Int_anerr | RW | 0 | 1=NWay 错误中断屏蔽 |
| 10 | Rg_led0_wol_sel | RW/LI | 0 | **LED/WOL 选择（仅 8201F）**：1=WOL 使能，内部弱拉低 RXD[1]，需外部 4.7k 上拉 |
| 9:6 | Reserved | — | — | 保留 |
| 5:4 | LED_sel[1:0] | RW/EFUS | 11 | 传统 LED：00 ACT_ALL，01 LINKALL/ACT_ALL，10 LINK10/ACT100，11 LINK100/ACT100 |
| 3 | Customized_LED | RW/EFUS | 0 | 1=定制 LED 功能使能 |
| 2:1 | Reserved | — | — | 保留 |
| 0 | En10mlpi | RW | 0 | 1=使能 10M LPI LED 功能 |

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x13
mdio eth1 write 0x1f 0x00
```

### 5.5 Page7 Register 20 — MII TX Isolate（Table 31）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15 | Rg_tx_isolate_en | RW | 0 | 1=TX 空闲时隔离 MII TX 路径 |
| 14:0 | Reserved | — | — | 保留 |

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x14
mdio eth1 write 0x1f 0x00
```

### 5.6 Page7 Register 24 — Spread Spectrum Clock（Table 32）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:1 | Reserved | — | — | 保留 |
| 0 | Rg_dis_ssc | RW | 0 | 0=SSC 使能，1=SSC 关断 |

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 read 0x18
mdio eth1 write 0x1f 0x00
```

---

## 6. MMD EEE 寄存器（Device 3/7，经 reg13/14 间接）

### 6.1 MMD 映射（Table 33）

| Device | Offset | 访问 | 名称 | 描述 |
|:---:|:---:|:---:|------|------|
| 3 | 0x00 | RW | EEEPC1R | EEE PCS Control 1 |
| 3 | 0x01 | RO/LH | EEEPS1R | EEE PCS Status 1 |
| 3 | 0x14 | RO | EEECR | EEE Capability |
| 3 | 0x16 | RC | EEEWER | EEE Wake Error Register |
| 7 | 0x3c | RW | EEEAR | EEE Advertisement |
| 7 | 0x3d | RO | EEELPAR | EEE Link Partner Ability |

### 6.2 MMD3 0x00 — EEEPC1R（Table 34）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RW | 0 | 保留 |
| 10 | Clock Stop Enable | RW | 0 | 1=PHY 收到 LPI 时停 RXC，0=不可停 |
| 9:0 | RSVD | RW | 0 | 保留 |

### 6.3 MMD3 0x01 — EEEPS1R（Table 35）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0 | 保留 |
| 11 | TX LPI Received | RO/LH | 0 | 1=TX PCS 已收到 LPI，0=未收到 |
| 10 | RX LPI Received | RO/LH | 0 | 1=RX PCS 已收到 LPI |
| 9 | TX LPI Indication | RO | 0 | 1=TX PCS 正在接收 LPI |
| 8 | RX LPI Indication | RO | 0 | 1=RX PCS 正在接收 LPI |
| 7 | RSVD | RO | 0 | 保留 |
| 6 | Clock Stop Capable | RO | 1 | 1=MAC 停 TXC 进 LPI，0=TX 不可停 |
| 5:0 | RSVD | RO | 0 | 保留 |

### 6.4 MMD3 0x14 — EEECR（Table 36）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | 保留 |
| 1 | 100Base-TX EEE | RO | 1 | 1=支持 100Base-TX EEE，0=不支持 |
| 0 | RSVD | RO | 1 | 保留 |

### 6.5 MMD3 0x16 — EEEWER（Table 37）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:0 | EEE Wake Error Counter | RC | 0 | 唤醒失败计数，PHY 未能在规定时间内完成正常唤醒序列时累加 |

### 6.6 MMD7 0x3c — EEEAR（Table 38）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:13 | RSVD | RW | 0 | 保留 |
| 1 | 100Base-TX EEE | RW | 1 | 1=通告 100Base-TX EEE 能力，0=不通告 |
| 0 | RSVD | RW | 0 | 保留 |

### 6.7 MMD7 0x3d — EEELPAR（Table 39）

| Bit | 名称 | 类型 | 默认 | 描述 |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | 保留 |
| 1 | LP 100Base-TX EEE | RO | 0 | 1=对端支持 100Base-TX EEE，0=不支持 |
| 0 | RSVD | RO | 0 | 保留 |

---

## 7. 测试模式与诊断

### 7.1 环回（Loopback）

— **BMCR Loopback（reg0 bit14）**：MII/RMII 侧环回，TXD 直接路由到 RXD。
— **NWay Loopback（Page0 reg31 切页配合，实际由 reg0 控制）**：协商状态机环回。
— 旁路控制（Page7 reg19 等）与 reg0 环回组合，可把环回点定位在不同层级。

### 7.2 链路诊断

— reg30 bit3:0 SNR：读 4 bit 信噪比，评估链路质量。
— reg24 PSMR：省电模式控制。
— reg28：auto-MDIX 与强制 MDI/MDIX 控制。

### 7.3 完整测试操作流程

1. 读 reg2/3 确认身份 0x001cc816。
2. 写 reg0 bit14=1 使能环回（或按需配置 Page7 寄存器）。
3. 从 MAC 侧发已知测试帧。
4. 读 reg30 低 4 bit SNR 确认信噪比；观察中断（reg30 高 bit）。
5. 测试结束写 reg0 bit15=1 软复位恢复默认。

### 7.4 远端故障（FEFI）

— 光纤模式（reg28 bit5 Fxmode=1）下，BMSR bit4 Remote Fault 反映 in-band FEFI；ANAR bit13 可通告远端故障能力。

---

## 8. 上电时序与复位

### 8.1 电源轨

| 电源 | 引脚（8201F） | 电压 | 用途 |
|------|--------------|------|------|
| AVDD33 | 7, 30 | 3.3V | 模拟电源 |
| DVDD33 | 14, 15, 21, 37 | 3.3V | 数字电源 |
| DVDD10 | 28 | 1.1V | 内核（片内稳压器产生） |
| AVDD10OUT | 2 | 1.1V | 电源输出，接 0.1µF |
| DVDD10OUT | 29 | 1.1V | 电源输出，接 0.1µF |
| GND | E-PAD | 0V | 模拟/数字地（暴露焊盘） |

### 8.2 硬件复位（PHYRSTB，pin 21）

— 低电平有效，完整复位拉低至少 **10ms**；WOL 使能时该脚需保持高。
— 复位后所有寄存器恢复默认，strap 重新锁存。

### 8.3 软件复位

— 写 reg0 bit15=1，自清零，所有寄存器恢复默认；RW/EFUS、RW/LI 位也回默认。

### 8.4 strap 锁存

— 上电时 PHYAD（与 LED 复用）、MII/RMII、时钟方向、FXEN、LDO 等 strap 被锁存。
— Page7 标注 EFUS 的位反映 strap/EFUSE 默认。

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
| 0x0D | MACR | MMD Access Control | WO |
| 0x0E | MAADR | MMD Access Data | RW |
| 0x18 | PSMR | Power Saving Mode | RW |
| 0x1C | Fxmode/Loopback | Fiber/Loopback | RW |
| 0x1E | Intr/SNR | Interrupt Indicators/SNR | RC/RO |
| 0x1F | PAGE_SEL | Page Select | RW |

### 9.2 Page 4 / Page 7

| 页 | 寄存器 | 地址 | 名称 |
|:---:|------|------|------|
| 4 | 16 | 0x10 | EEE Capability Enable |
| 4 | 21 | 0x15 | EEE Capability |
| 7 | 16 | 0x10 | RMSR（RMII Mode） |
| 7 | 17 | 0x11 | Customized LEDs |
| 7 | 18 | 0x12 | EEE LEDs Enable |
| 7 | 19 | 0x13 | Interrupt/WOL/LED Function |
| 7 | 20 | 0x14 | MII TX Isolate |
| 7 | 24 | 0x18 | Spread Spectrum Clock |

### 9.3 MMD（间接）

| Device | Offset | 名称 |
|:---:|:---:|------|
| 3 | 0x00 | EEEPC1R |
| 3 | 0x01 | EEEPS1R |
| 3 | 0x14 | EEECR |
| 3 | 0x16 | EEEWER |
| 7 | 0x3c | EEEAR |
| 7 | 0x3d | EEELPAR |

---

## 10. 配置示例（命令可直接粘贴）

### 10.1 确认身份

```bash
mdio eth1 read 0x02     # 0x001c
mdio eth1 read 0x03     # 0xc816 → 0x001cc816
```

### 10.2 切换 RMII 模式

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 write 0x10 0x0008    # Page7 RMSR bit3=1 选 RMII
mdio eth1 write 0x1f 0x00
```

### 10.3 自动协商（通告全部）

```bash
mdio eth1 write 0x04 0x01e1
mdio eth1 write 0x00 0x1300    # AN 使能 + 重启
mdio eth1 read 0x01            # bit5=1 完成
```

### 10.4 强制 100M 全双工

```bash
mdio eth1 write 0x00 0x3000    # bit13=1，bit12=0，bit8=1
```

### 10.5 使能 WOL

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 write 0x13 0x0400    # Page7 reg19 bit10=1 WOL 使能
mdio eth1 write 0x1f 0x00
```

### 10.6 定制 LED

```bash
mdio eth1 write 0x1f 0x07
mdio eth1 write 0x13 0x0008    # bit3=1 定制 LED 使能
mdio eth1 write 0x11 0x0000    # 写 LED_sel 矩阵
mdio eth1 write 0x1f 0x00
```

### 10.7 读 SNR 与中断

```bash
mdio eth1 read 0x1e     # 低 4 bit SNR，高 bit 中断指示
```

### 10.8 软复位

```bash
mdio eth1 write 0x00 0x8000
```
