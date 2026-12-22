> [English](rtl8221b-register-manual.en.md) · [**简体中文**](rtl8221b-register-manual.md) · [繁體中文](rtl8221b-register-manual.zh-Hant.md)

> [English](rtl8221b-register-manual.en.md) · [**简体中文**] · [繁體中文](rtl8221b-register-manual.zh-Hant.md)

## 目录

1. [概述与固件](#1-概述与固件)
2. [管理接口与配置方式](#2-管理接口与配置方式)
3. [MMD 1 — PMA/PMD](#3-mmd-1--pmapmd)
4. [MMD 3 — PCS](#4-mmd-3--pcs)
5. [MMD 7 — 自协商](#5-mmd-7--自协商)
6. [MMD 30 — SerDes](#6-mmd-30--serdes)
7. [MMD 31 — PHY 控制（直接寄存器）](#7-mmd-31--phy-控制直接寄存器)
8. [间接窗口、RTCT、测试与 WOL（原厂 DAL 补充）](#8-间接窗口rtct测试与-wol原厂-dal-补充)
9. [上电时序（详细）](#9-上电时序详细)
10. [寄存器地址速查](#10-寄存器地址速查)

---

## 1. 概述与固件

- 单芯片兼容 10BASE-Te、100BASE-TX、1000BASE-T、2.5GBASE-T，符合 IEEE 802.3 与 NBASE-T。
- MAC 接口走 SerDes，支持 SGMII、HiSGMII、2500Base-X。
- 数字 I/O 支持 3.3 V / 1.8 V；MDIO/MDC 默认 3.3 V。
- 内置交叉检测与校正、极性校正、MDI 交换、自适应均衡、串扰/回声消除、定时恢复、RFI 防护、热管理、环回、RTCT 线缆诊断、错误校正。

**固件：免固件，上电即用。**

| 项目 | 结论 |
|------|------|
| 主机加载固件 | 不需要 |
| request_firmware | 无 |
| DSP 代码 | 固化内部 ROM，上电自举 |
| 外部 SPI Flash | 仅存自定义参数，不存运行固件，不焊也能工作 |

---

## 2. 管理接口与配置方式

### 2.1 两种管理帧

- Clause 22：4 位寄存器地址，直接页 `0x00–0x1f`，更多用 `0x1f` 分页。
- Clause 45：「MMD 编号 + 16 位地址」直接寻址，覆盖全部空间。

### 2.2 C22 分页

- `0x1f` 为页选择：写页号 → 读写页内 `0x10–0x1e` → 用完写回 `0x0000`。
- C45 中 VEND2 的 `0xa4xx` 是 C22 分页镜像：`C22 镜像 = 0xa400 + 2×寄存器号`。
- `0xa4xx` 仅真 C45 模式可访问。

### 2.3 MMD 编号

| MMD | 用途 | MMD | 用途 |
|:---:|------|:---:|------|
| 1 | PMA/PMD | 7 | 自协商 |
| 3 | PCS | 30 | SerDes |
| | | 31 | PHY 控制 |

### 2.4 访问类型

| 类型 | 含义 | 类型 | 含义 |
|------|------|------|------|
| RO | 只读 | RW | 读写 |
| WO | 只写 | SC | 自清零 |
| LH | 高锁存 | LL | 低锁存 |
| RC | 读清零 | WC | 写清零 |

### 2.5 PHY ID

| 料号 | 完整 ID |
|------|---------|
| VB-CG | `0x001cc849` |
| VM-CG | `0x001cc84a` |
| 通用匹配 | `0x001cc840` |

### 2.6 基本命令

```sh
# C22 分页读
mdio write <bus> <addr> 0x1f 0xa43
mdio read  <bus> <addr> 0x12
mdio write <bus> <addr> 0x1f 0x0000

# C45 直接读写
mdio clause45 read  <bus> <addr> 31 0xa434
mdio clause45 write <bus> <addr> 30 0x6a04 0x0503

# 读 ID
mdio clause45 read <bus> <addr> 1 0x0002
mdio clause45 read <bus> <addr> 1 0x0003
```

### 2.7 常用配置流程

**强制速率**：关 MMD7 `0x0000` bit12 → 写 MMD1 `0x0000` bit6/13 与 bit5:2 → 状态读 MMD31 `0xa5b4`。

**自协商**：MMD7 `0x0000` bit12=1、bit9 重启 → `0x0010` 配通告、`0x0020` 配 2.5G/主从 → 轮询 `0x0001` bit5。

**环回**：MMD1 `0x0000` bit0 本地 / bit1 远端，MMD3 `0x0000` bit14 PCS；同时只能设一个。

**中断**：MMD31 `0xa4d2` 使能、`0xa4d4` 读状态，引脚由 `0xd05c` 选 INTB/PMEB。

---

## 3. MMD 1 — PMA/PMD

### 1.0x0000 PMA/PMD Control

| Bit | 名称 | 类型 | 默认 | 说明 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1=复位，自清零 |
| 13 | Speed LSB | RW | 0 | 与 bit6 组合 |
| 11 | Low power | RW | 0 | 1=低功耗 |
| 6 | Speed MSB | RW/SC | 1 | 速率高位 |
| 5:2 | Speed | RW | `0110` | 0110=2.5G |
| 1 | Remote loopback | RW | 0 | 远端环回 |
| 0 | Local loopback | RW | 0 | 本地环回 |

bit6/13 编码：11=1000M，01=100M，00=10M。

```sh
mdio clause45 write <bus> <addr> 1 0x0000 0x9400   # 千兆+本地环回
mdio clause45 read  <bus> <addr> 1 0x0000
```

### 1.0x0001 PMA/PMD Status

| Bit | 名称 | 类型 | 说明 |
|:---:|------|:---:|------|
| 7 | PMA Fault | RO | 1=故障 |
| 2 | Receive link | RO/LH | 1=接收链路建立 |
| 1 | Low-power ability | RO | 1=支持低功耗 |

```sh
mdio clause45 read <bus> <addr> 1 0x0001
```

### 1.0x0002 / 0x0003 标识

- `0x0002`：OUI[21:6] = `0x001c`。
- `0x0003`：bit15:10 OUI[5:0]=`0x32`，bit9:4 模型=`0x4`，bit3:0 版本（1=VB，2=VM）。

```sh
mdio clause45 read <bus> <addr> 1 0x0002
mdio clause45 read <bus> <addr> 1 0x0003
```

### 1.0x0004 Speed Ability

| Bit | 能力 | 默认 |
|:---:|------|:---:|
| 13 | 2.5G | 1 |
| 6 | 10M | 1 |
| 5 | 100M | 1 |
| 4 | 1000M | 1 |

```sh
mdio clause45 read <bus> <addr> 1 0x0004
```

### 1.0x000b Extended Ability

| Bit | 能力 | 默认 |
|:---:|------|:---:|
| 14 | 2.5G 扩展 | 1 |
| 8 | 10BASE-Te | 1 |
| 7 | 100BASE-TX | 1 |
| 6 | 1000BASE-KX | 1 |
| 5 | 1000BASE-T | 1 |

```sh
mdio clause45 read <bus> <addr> 1 0x000b
```

### 1.0x0015 2.5G Extended Ability

- bit0 = 2.5GBASE-T，默认 1。

```sh
mdio clause45 read <bus> <addr> 1 0x0015
```

### 1.0x0081 Multi-G Status

- bit0 = 对端信息有效。

```sh
mdio clause45 read <bus> <addr> 1 0x0081
```

### 1.0x0082 Pair Swap / Polarity

| Bit | 名称 | 说明 |
|:---:|------|------|
| 11 | Pair D polarity | 1=极性反转 |
| 10 | Pair C polarity | 同上 |
| 9 | Pair B polarity | 同上 |
| 8 | Pair A polarity | 同上 |
| 0 | MDI/MDI-X | 1=无交叉，2=A/B 与 C/D 交叉 |

```sh
mdio clause45 read <bus> <addr> 1 0x0082
```

### 1.0x0083 TX Power Backoff / Short Reach

| Bit | 名称 | 说明 |
|:---:|------|------|
| 15:13 | LP backoff | 对端回退 0–14 dB |
| 12:10 | TX backoff | 本地回退 0–14 dB |
| 0 | Short reach | 1=短距模式 |

回退编码：111=14，110=12，101=10，100=8，011=6，010=4，001=2，000=0 dB。

```sh
mdio clause45 read  <bus> <addr> 1 0x0083
mdio clause45 write <bus> <addr> 1 0x0083 0x2000   # 回退 4 dB
```

### 1.0x0084 Test Mode（标准入口）

| Bit | 名称 | 说明 |
|:---:|------|------|
| 15:13 | Test mode | 000 正常，001–111 模式 1–7 |
| 12:10 | TX test freq | 双音/单音选择 |

> 该寄存器是 IEEE 标准测试入口（公开）；各模式的具体写入值与用途见 [8.3](#83-完整-ieee-测试模式原厂-dal)。

### 1.0x0091 / 0x0092 Skew Delay

- `0x0091` bit14:8 = 线对 B 斜延时。
- `0x0092` bit14:8 = 线对 D，bit7:0 = 线对 C。

```sh
mdio clause45 read <bus> <addr> 1 0x0091
mdio clause45 read <bus> <addr> 1 0x0092
```

### 1.0x0093 Fast Retrain

| Bit | 名称 | 类型 | 默认 | 说明 |
|:---:|------|:---:|:---:|------|
| 15:11 | LP count | RO/LH | — | 对端发起次数 |
| 10:6 | LD count | RO/LH/RC | — | 本地发起次数 |
| 4 | Ability | RO | 0 | 1=支持 |
| 3 | Negotiated | RO | 0 | 1=已协商 |
| 2:1 | Signal type | RW | — | 01 本地故障，10 链路中断 |
| 0 | Enable | RW | 1 | 1=使能 |

```sh
mdio clause45 read <bus> <addr> 1 0x0093
```

---

## 4. MMD 3 — PCS

### 3.0x0000 PCS Control

| Bit | 名称 | 类型 | 默认 | 说明 |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW | 0 | 复位 |
| 14 | Loopback | RW | 0 | PCS 环回 |
| 11 | Low power | RW | 0 | 低功耗 |
| 10 | Clock stop | RW | 0 | LPI 停时钟 |
| 6 | Speed | RO | 1 | 速率 |
| 5:2 | Speed | RO | `0111` | 0111=2.5G |

```sh
mdio clause45 write <bus> <addr> 3 0x0000 0x4000   # PCS 环回
mdio clause45 read  <bus> <addr> 3 0x0000
```

### 3.0x0001 PCS Status

| Bit | 名称 | 说明 |
|:---:|------|------|
| 11 | Tx LPI received | 发送收到 LPI |
| 10 | Rx LPI received | 接收收到 LPI |
| 9 | Tx LPI indication | 发送 LPI 中 |
| 8 | Rx LPI indication | 接收 LPI 中 |
| 7 | Fault | 故障 |
| 6 | Clock stop capable | 支持停时钟 |
| 2 | Receive link | PCS 接收链路 |

```sh
mdio clause45 read <bus> <addr> 3 0x0001
```

### 3.0x0004 PCS Speed Ability

- bit6 = 2.5G（默认 1）。

```sh
mdio clause45 read <bus> <addr> 3 0x0004
```

### 3.0x0014 / 0x0015 EEE

| 地址 | Bit | 能力 | 默认 |
|------|:---:|------|:---:|
| `0x0014` | 2 | 1000BASE-T EEE | 1 |
| `0x0014` | 1 | 100BASE-TX EEE | 1 |
| `0x0015` | 0 | 2.5GBASE-T EEE | 1 |

```sh
mdio clause45 read <bus> <addr> 3 0x0014
mdio clause45 read <bus> <addr> 3 0x0015
```

### 3.0x0016 EEE Wake Error Counter

- bit15:0 = 唤醒故障计数，读清零。

```sh
mdio clause45 read <bus> <addr> 3 0x0016
```

---

## 5. MMD 7 — 自协商

### 7.0x0000 AN Control

| Bit | 名称 | 类型 | 默认 | 说明 |
|:---:|------|:---:|:---:|------|
| 15 | AN reset | RW | 0 | 自协商复位 |
| 13 | Ext Next Page | RW | 1 | 扩展下一页 |
| 12 | AN enable | RW | 1 | 1=自协商，0=强制 |
| 9 | Restart AN | RW/SC | 0 | 重启协商 |

```sh
mdio clause45 write <bus> <addr> 7 0x0000 0x1200   # 使能并重启
mdio clause45 read  <bus> <addr> 7 0x0000
```

### 7.0x0001 AN Status

| Bit | 名称 | 说明 |
|:---:|------|------|
| 9 | Parallel detect fault | 并行检测故障 |
| 7 | Ext Next Page | 扩展下一页格式 |
| 6 | Page received | 收到新页 |
| 5 | AN complete | 协商完成 |
| 4 | Remote fault | 远端故障 |
| 3 | AN ability | 支持自协商 |
| 2 | Link status | 链路建立 |
| 1 | LP AN ability | 对端支持自协商 |

```sh
mdio clause45 read <bus> <addr> 7 0x0001
```

### 7.0x0010 AN Advertisement

| Bit | 名称 | 默认 | 说明 |
|:---:|------|:---:|------|
| 15 | Next Page | 0 | 需下一页 |
| 12 | XNP | 0 | 扩展下一页 |
| 11 | Asymmetric PAUSE | 0 | 非对称暂停 |
| 10 | PAUSE | 0 | 暂停帧 |
| 8 | 100 Full | 1 | 百兆全双工 |
| 7 | 100 Half | 1 | 百兆半双工 |
| 6 | 10 Full | 1 | 10M 全双工 |
| 5 | 10 Half | 1 | 10M 半双工 |
| 4:0 | Selector | `00001` | IEEE 802.3 |

```sh
mdio clause45 write <bus> <addr> 7 0x0010 0x0de1
mdio clause45 read  <bus> <addr> 7 0x0010
```

### 7.0x0013 LP Base Page Ability

- 布局同 `0x0010`，全 RO，反映对端。

```sh
mdio clause45 read <bus> <addr> 7 0x0013
```

### 7.0x0016–0x0018 XNP Transmit

| 地址 | Bit | 字段 |
|------|:---:|------|
| `0x0016` | 15/13/12/11/10:0 | Next Page / Message / Ack2 / Toggle / 数据 |
| `0x0017` | 15:0 | Code Field 1 |
| `0x0018` | 15:0 | Code Field 2 |

```sh
mdio clause45 write <bus> <addr> 7 0x0016 0x2001
mdio clause45 read  <bus> <addr> 7 0x0017
```

### 7.0x0020 Multi-G Control 1

| Bit | 名称 | 说明 |
|:---:|------|------|
| 15 | MS manual enable | 手动主从 |
| 14 | MS config value | 1=主，0=从 |
| 13 | Port type | 1=多端口 |
| 7 | 2.5G ability | 通告 2.5G |
| 5 | 2.5G Fast retrain | 快速重训 |
| 2 | PMA training reset | PMA 复位请求 |
| 0 | Loop timing | 环回定时（默认 1） |

```sh
mdio clause45 write <bus> <addr> 7 0x0020 0x80e1
mdio clause45 read  <bus> <addr> 7 0x0020
```

### 7.0x0021 Multi-G Status 1

| Bit | 名称 | 说明 |
|:---:|------|------|
| 15 | MS manual fault | 主从手动故障 |
| 14 | MS config value | 本地解析为主 |
| 13 | Local receiver | 本地接收 OK |
| 12 | Remote receiver | 远端接收 OK |
| 10 | LP loop timing | 对端环回定时 |
| 5 | LP 2.5G | 对端 2.5G |
| 3 | LP 2.5G retrain | 对端快速重训 |

```sh
mdio clause45 read <bus> <addr> 7 0x0021
```

### 7.0x003c–0x003f EEE

| 地址 | Bit | 字段 | 默认 |
|------|:---:|------|:---:|
| `0x003c` | 2/1 | 1000T/100TX EEE 通告 | 1 |
| `0x003d` | 2/1 | 对端 1000T/100TX EEE | 0 |
| `0x003e` | 0 | 2.5G EEE 通告 | 0 |
| `0x003f` | 0 | 对端 2.5G EEE | 0 |

```sh
mdio clause45 read <bus> <addr> 7 0x003c
mdio clause45 read <bus> <addr> 7 0x003d
```

### 7.0x0040 / 0x0041 Multi-G Control/Status 2

| 地址 | Bit | 字段 | 默认 |
|------|:---:|------|:---:|
| `0x0040` | 3 | 2.5G THP Bypass 请求 | 1 |
| `0x0040` | 2 | 保留 | 1 |
| `0x0041` | 3 | 对端 THP Bypass | 0 |

```sh
mdio clause45 read <bus> <addr> 7 0x0040
mdio clause45 read <bus> <addr> 7 0x0041
```

---

## 6. MMD 30 — SerDes

### 30.0x697a SERDES OPTION

| Bit | 名称 | 类型 | 默认 | 说明 |
|:---:|------|:---:|:---:|------|
| 15 | Link down option | RW | 0 | 链路 OK 关联 sds_mode |
| 7:0 | SDS option mode | RW | `0x03` | 0=2500Base-X/SGMII，1=HiSGMII+SGMII，2=2500Base-X，3=HiSGMII |

```sh
mdio clause45 write <bus> <addr> 30 0x697a 0x0002
mdio clause45 read  <bus> <addr> 30 0x697a
```

### 30.0x6a04 SerDes Control 1

| Bit | 名称 | 类型 | 默认 | 说明 |
|:---:|------|:---:|:---:|------|
| 10:8 | MDIO select | RW | `110` | 100=SGMII，101=HiSGMII/2500Base-X |

```sh
mdio clause45 write <bus> <addr> 30 0x6a04 0x0503
```

### 30.0x7580 SerDes Control 3

| Bit | 名称 | 类型 | 默认 | 说明 |
|:---:|------|:---:|:---:|------|
| 15 | PHY Mode | RW | 0 | 0=MAC 侧，1=PHY 侧 |
| 6 | Isolation | RW | 0 | 隔离模拟单元 |
| 5 | Force Link Down | RW | 0 | 强制链路断 |
| 4:0 | SERDES Mode | RW | `00001` | 00001 SGMII，00010 HiSGMII，00100 2500BASE-X，11111 关闭 |

```sh
mdio clause45 write <bus> <addr> 30 0x7580 0x0004   # 2500Base-X
mdio clause45 read  <bus> <addr> 30 0x7580
```

### 30.0x7581 SerDes Control 4

| Bit | 名称 | 说明 |
|:---:|------|------|
| 4 | Clock Enable | SerDes 时钟使能 |
| 2 | Mac TxRx Idle | PCS 深度省电 |
| 1 | Rx Disable | 关接收 |
| 0 | Tx Disable | 关发送 |

```sh
mdio clause45 write <bus> <addr> 30 0x7581 0x0010
mdio clause45 read  <bus> <addr> 30 0x7581
```

### 30.0x7582 SerDes Control 5

| Bit | 名称 | 说明 |
|:---:|------|------|
| 14 | EEE Ability | 当前速率 EEE |
| 13:12 | Speed_h | 与 bit1:0 组合 |
| 11 | 1000M EEE | 千兆 EEE |
| 10 | 100M EEE | 百兆 EEE |
| 9 | AN fault | 协商故障 |
| 8 | Master mode | 主模式 |
| 7 | AN enable | 自协商 |
| 6 | Tx flow | 发送流控 |
| 5 | Rx flow | 接收流控 |
| 4 | Link OK | 链路建立 |
| 2 | Full duplex | 全双工 |
| 1:0 | Speed_l | 速率低位 |

速率：00/00=10M，00/01=100M，00/10=1000M，01/11=2.5G Lite，01/01=2.5G。

```sh
mdio clause45 read <bus> <addr> 30 0x7582
```

### 30.0x758b SerDes Control 7

| Bit | 名称 | 默认 | 说明 |
|:---:|------|:---:|------|
| 2 | Reg Reset | 1 | 寄存器复位 |
| 0 | ResetB | 0 | 复位（低有效） |

```sh
mdio clause45 write <bus> <addr> 30 0x758b 0x0004
```

### 30.0x758c SerDes Control 8

- bit0 = Signal Detect（RO）。

```sh
mdio clause45 read <bus> <addr> 30 0x758c
```

### 30.0x758d SerDes Control 9

| Bit | 名称 | 类型 | 说明 |
|:---:|------|:---:|------|
| 3 | Link Change | WC | 链路变化 |
| 2 | All Channel OK | RO | 全部通道 OK |
| 1 | Link OK | RO | 链路 OK |

```sh
mdio clause45 read <bus> <addr> 30 0x758d
```

### SerDes 初始化序列

按顺序写入（魔法数字，原厂驱动 config_init 实测）：

```sh
mdio clause45 write <bus> <addr> 30 0x75f3 0x0000
mdio clause45 write <bus> <addr> 30 0x697a <mode>
mdio clause45 write <bus> <addr> 30 0x6a04 0x0503
mdio clause45 write <bus> <addr> 30 0x6f10 0xd455
mdio clause45 write <bus> <addr> 30 0x6f11 0x8020
```

---

## 7. MMD 31 — PHY 控制（直接寄存器）

### 31.0xA400 FEDCR

- bit8 = Duplex（0=半双工，1=全双工），强制百兆/10M 时有效。

```sh
mdio clause45 write <bus> <addr> 31 0xa400 0x0100
mdio clause45 read  <bus> <addr> 31 0xa400
```

### 31.0xA402 FESR

| Bit | 名称 | 默认 |
|:---:|------|:---:|
| 14 | 100 Full | 1 |
| 13 | 100 Half | 1 |
| 12 | 10 Full | 1 |
| 11 | 10 Half | 1 |
| 8 | 1000 Ext Status | 1 |
| 7 | Uni-directional | 1 |
| 5 | AN Complete | 0 |
| 4 | Remote Fault | 0 |
| 3 | AN Ability | 1 |
| 2 | Link Status | 0 |
| 1 | Jabber | 0 |
| 0 | Extended Cap | 1 |

```sh
mdio clause45 read <bus> <addr> 31 0xa402
```

### 31.0xA40C ANER

| Bit | 名称 | 默认 | 说明 |
|:---:|------|:---:|------|
| 6 | RX NP location ability | 1 | 可指定下一页位置 |
| 4 | Parallel Detect Fault | 0 | 并行检测故障 |
| 3 | LP Next Page | 0 | 对端下一页 |
| 2 | Local Next Page | 1 | 本地下一页 |
| 1 | Page Received | 0 | 收到新页 |
| 0 | LP AN capable | 0 | 对端自协商 |

```sh
mdio clause45 read <bus> <addr> 31 0xa40c
```

### 31.0xA40E / 0xA410 下一页

- `0xa40e` ANNPTR（发）：bit15 Next Page、bit13 Message、bit12 Ack2、bit11 Toggle、bit10:0 数据。
- `0xa410` ANNPRR（收）：对应 RO。

```sh
mdio clause45 write <bus> <addr> 31 0xa40e 0x2001
mdio clause45 read  <bus> <addr> 31 0xa410
```

### 31.0xA412 GBCR

| Bit | 名称 | 说明 |
|:---:|------|------|
| 15:13 | Giga Test Mode | 000 正常，001 TM1，010 TM2，011 TM3，100 TM4 |
| 9 | 1000 Full Duplex | 通告千兆全双工 |

> 千兆测试模式的写入值与用途见 [8.3](#83-完整-ieee-测试模式原厂-dal)。

```sh
mdio clause45 write <bus> <addr> 31 0xa412 0x0200   # 通告千兆全双工
```

### 31.0xA414 GANLPAR

- bit11 = 对端千兆全双工，bit10 = 半双工（RO）。

```sh
mdio clause45 read <bus> <addr> 31 0xa414
```

### 31.0xA430 PHYCR1

| Bit | 名称 | 默认 | 说明 |
|:---:|------|:---:|------|
| 13 | PHYAD_0 Enable | 1 | 响应地址 0 广播 |
| 12 | ALDPS XTAL-OFF | 0 | ALDPS 关晶振 |
| 9 | MDI Manual Enable | 0 | 手动 MDI/MDIX |
| 8 | MDI Mode | 1 | 1=MDI，0=MDIX |
| 4 | Preamble Check | 1 | 校验前导码 |
| 3 | Jabber Enable | 1 | Jabber 检测 |
| 2 | ALDPS Enable | 0 | 链路断开节能 |

```sh
mdio clause45 write <bus> <addr> 31 0xa430 0x0004
mdio clause45 read  <bus> <addr> 31 0xa430
```

### 31.0xA432 PHYCR2

| Bit | 名称 | 默认 | 说明 |
|:---:|------|:---:|------|
| 13:12 | CLK125_src | 0 | 00 PLL，01 UTP 恢复，10 光纤恢复，11 PTP |
| 11 | CLK125_freq | 1 | 0=25MHz，1=125MHz |
| 8 | aldps_phymode | 0 | phymode ALDPS |
| 7 | clk125_ssc | 0 | clk125 扩频 |
| 6 | ctap_short | 1 | 中央抽头短接 |
| 5 | cec_phymode | 0 | phymode CEC |
| 4 | cec10 | 0 | 10M CEC |
| 3 | ssc | 0 | 扩频时钟 |
| 2 | ceep_tx_phymode | 0 | 发射节能 |
| 0 | en_clk125 | 0 | clk125 输出 |

```sh
mdio clause45 write <bus> <addr> 31 0xa432 0x0001
mdio clause45 read  <bus> <addr> 31 0xa432
```

### 31.0xA434 PHYSR

| Bit | 名称 | 默认 | 说明 |
|:---:|------|:---:|------|
| 14 | ALDPS State | 0 | 节能状态 |
| 13 | MDI Plug | 0 | 已插网线 |
| 12 | AN Enable | 1 | 自协商使能 |
| 11 | Master Mode | 0 | 主/从 |
| 10:9 | Speed_h | `10` | 速率高位 |
| 8 | EEE | 0 | 当前速率 EEE |
| 7 | Rx Flow | 0 | 接收流控 |
| 6 | Tx Flow | 0 | 发送流控 |
| 5:4 | Speed_l | `10` | 速率低位 |
| 3 | Duplex | 0 | 1=全双工 |
| 2 | Link | 0 | 实时链路 |
| 1 | MDI Crossover | 1 | 1=MDI，0=交叉 |
| 0 | Jabber | 0 | Jabber |

速率：00/00=10M，00/01=100M，00/10=1000M，01/11=2.5G Lite，01/01=2.5G。

```sh
mdio clause45 read <bus> <addr> 31 0xa434
```

### 31.0xA468 PHYSCR

- bit1 = Special Config Done（默认 1），bit0 保留（默认 1）。

```sh
mdio clause45 read <bus> <addr> 31 0xa468
```

### 31.0xA5B4 FSS 强制速率

| bit3:0 | 含义 |
|:---:|------|
| `0010` | 2.5G |
| `0001` | 1000M |
| `0000` | 100M |
| `1000` | 10M |
| `1111` | 解析错误 |

```sh
mdio clause45 read <bus> <addr> 31 0xa5b4
```

### 31.0xA5EA SANAR1

| Bit | 名称 | 默认 |
|:---:|------|:---:|
| 15 | Bypass 2.5G | 0 |
| 14 | Bypass CISCO Fast Retrain | 1 |
| 0 | 2.5G Lite | 0 |

```sh
mdio clause45 write <bus> <addr> 31 0xa5ea 0x0001
mdio clause45 read  <bus> <addr> 31 0xa5ea
```

### 31.0xA5F6 LPSANAR1

- bit0 = 对端 2.5G Lite。

```sh
mdio clause45 read <bus> <addr> 31 0xa5f6
```

### 31.0xA654 NANRR

- bit13 = 当前为 2.5GNBASE-T，bit12 = CISCO 快速重训。

```sh
mdio clause45 read <bus> <addr> 31 0xa654
```

### 31.0xA6D2 LPSANAR2

- bit10 = 对端 2.5G Lite 快速重训，bit8 = 旁路 THP，bit6 = 对端 EEE。

```sh
mdio clause45 read <bus> <addr> 31 0xa6d2
```

### 31.0xA6D8 SANAR2

- bit4 = 2.5G Lite EEE，bit3 = 重训旁路 THP（默认 1），bit0 = 快速重训。

```sh
mdio clause45 write <bus> <addr> 31 0xa6d8 0x0001
mdio clause45 read  <bus> <addr> 31 0xa6d8
```

### 31.0xB54C TSSR 温度设置

| Bit | 名称 | 默认 | 说明 |
|:---:|------|:---:|------|
| 15:6 | over-temp threshold | `0x10bb` | 过温阈值 |
| 4 | intr at over-temp | 1 | 过温中断 |
| 3 | down-speed at over-temp | 1 | 过温屏蔽 2.5G |
| 0 | Reserved | 1 | 保留 |

```sh
mdio clause45 write <bus> <addr> 31 0xb54c 0x80d1
mdio clause45 read  <bus> <addr> 31 0xb54c
```

### 31.0xBD84 TSRR 温度结果

- bit9:0 = 有符号温度（s10.1.1，需换算摄氏度）。

```sh
mdio clause45 read <bus> <addr> 31 0xbd84
```

### 31.0xD030 LCR1

- bit11:8 = LED2 速率，bit7:4 = LED1，bit3:0 = LED0（0000=10M，0001=100M，0010=1G，0101=2.5G，1011=2.5G Lite）。

```sh
mdio clause45 read <bus> <addr> 31 0xd030
```

### 31.0xD032 / D034 / D036 LCR2/3/4

- 分别对应 LED0/1/2：bit6=2.5G Lite，bit5=2.5G，bit2=1G，bit1=100M，bit0=10M。

```sh
mdio clause45 read <bus> <addr> 31 0xd032
mdio clause45 read <bus> <addr> 31 0xd034
mdio clause45 read <bus> <addr> 31 0xd036
```

### 31.0xD040 LCR6

| Bit | 名称 | 默认 | 说明 |
|:---:|------|:---:|------|
| 15 | Blink Speed Up | 0 | 加快闪烁 |
| 14 | LED Reset | 0 | 复位 LED |
| 13:12 | EEE LPI On Time | `11` | 20/100/200/400 ms |
| 11:10 | Blink Duty | `10` | 12.5/25/50/75% |
| 9:8 | Blink Freq | `10` | 20/40/60/40 ms |
| 5 | Mode B Select | 0 | 模式 A/B |
| 4 | 10M LPI | 1 | 10M 假 LPI |
| 2:0 | LED2/1/0 act | 1 | 速率匹配闪烁 |

```sh
mdio clause45 write <bus> <addr> 31 0xd040 0x321f
mdio clause45 read  <bus> <addr> 31 0xd040
```

### 31.0xD044 LCR7

- bit6/5/4 = LED2/1/0 使能，bit2/1/0 = 极性（0=低有效，1=高有效）。

```sh
mdio clause45 write <bus> <addr> 31 0xd044 0x00f8
mdio clause45 read  <bus> <addr> 31 0xd044
```

### 31.0xD046 LCR8

- bit2/1/0 = LED2/1/0 流量指示。

```sh
mdio clause45 read <bus> <addr> 31 0xd046
```

### 31.0xD05C INTBCR

- bit0 = INTB/PMEB 选择（0=INTB，1=PMEB）。

```sh
mdio clause45 write <bus> <addr> 31 0xd05c 0x0001
```

### 31.0xE400 PTP_CTL

| Bit | 名称 | 说明 |
|:---:|------|------|
| 12 | UDP_CHKSUM | 自动校正 UDP 校验和 |
| 11 | P_DRFU_2STEP | PDelay Resp Follow Up |
| 10 | P_DR_2STEP | PDelay Response 两步 |
| 9 | DR_2STEP | Delay Response 两步 |
| 8 | FU_2STEP | Follow Up 两步 |
| 7 | P_DR_1STEP | PDelay Response 单步 |
| 6 | SYNC_1STEP | Sync 单步 |
| 5 | AVB 802.1AS | AVB 标准 |
| 4 | PTPv2 L2 | 二层报文 |
| 3 | PTPv2 UDP/IPv4 | IPv4 |
| 2 | PTPv2 UDP/IPv6 | IPv6 |
| 1 | PTPv1 | v1 |
| 0 | PTP_Enable | 总开关 |

```sh
mdio clause45 write <bus> <addr> 31 0xe400 0x0043
mdio clause45 read  <bus> <addr> 31 0xe400
```

### 31.0xE402 / E404 PTP 中断

- `0xe402` 使能：bit3 Tx、bit2 Rx、bit1 TrigGen、bit0 EventCap。
- `0xe404` 状态（RC）。

```sh
mdio clause45 write <bus> <addr> 31 0xe402 0x000c
mdio clause45 read  <bus> <addr> 31 0xe404
```

### 31.0xE406 SYNCE_CTL

- bit0 = SyncE 使能。

```sh
mdio clause45 write <bus> <addr> 31 0xe406 0x0001
```

### 31.0xE408 PTP_GEN_CFG

- bit0 = IBTR 清除模式（0=写清，1=读清）。

```sh
mdio clause45 write <bus> <addr> 31 0xe408 0x0001
```

### 31.0xE410 PTP_CLK_CFG

| Bit | 名称 | 说明 |
|:---:|------|------|
| 6:5 | clkin freq sel | 00=25MHz，01=10MHz |
| 4 | clkin enable | 外部时钟输入 |
| 3:1 | clkadj mode | 001 直接读写，100 增量，101 减量，110 速率 |
| 0 | clkadj set | 触发（SC） |

```sh
mdio clause45 write <bus> <addr> 31 0xe410 0x0002
```

### 31.0xE412–E41A 时间配置

| 地址 | 字段 |
|------|------|
| `0xe412` | 纳秒[15:0] |
| `0xe414` | 纳秒[29:16] |
| `0xe416` | 秒[15:0] |
| `0xe418` | 秒[31:16] |
| `0xe41a` | 秒[47:32] |

```sh
mdio clause45 write <bus> <addr> 31 0xe412 0x0000
mdio clause45 write <bus> <addr> 31 0xe416 0x0001
```

### 31.0xE420 PTP_TAI_CFG

| Bit | 名称 | 说明 |
|:---:|------|------|
| 8 | trig mode | 0=单脉冲，1=周期 |
| 6 | event rf detect | 上升/下降沿 |
| 5 | event overwrite | 覆盖使能（默认 1） |
| 4:3 | gpio num | 目标 GPIO1588 |
| 2:1 | func sel | 01 触发，10 事件，11 读时间 |
| 0 | cfg set | 下发（SC） |

```sh
mdio clause45 write <bus> <addr> 31 0xe420 0x0022
```

### 31.0xE424 PTP_TAI_STA

- GPIO15880–3 的 func/en/notify/err 状态。

```sh
mdio clause45 read <bus> <addr> 31 0xe424
```

### 31.0xE426–E42C TAI 时间戳

| 地址 | 字段 |
|------|------|
| `0xe426` | 纳秒低 |
| `0xe428` | 纳秒高 |
| `0xe42a` | 秒低 |
| `0xe42c` | 秒高 |

```sh
mdio clause45 read <bus> <addr> 31 0xe426
```

### 31.0xE430 PTP_TRX_TS_STA

| Bit | 名称 | 说明 |
|:---:|------|------|
| 15:12 | txts sync/dlyreq/pdlyreq/pdlyresp | 发送就绪 |
| 11:8 | rxts sync/dlyreq/pdlyreq/pdlyresp | 接收就绪 |
| 4 | overwrite | 覆盖使能 |
| 2:1 | msgtype | 报文类型 |
| 0 | trxts read | 读时间戳（SC） |

```sh
mdio clause45 read <bus> <addr> 31 0xe430
```

### 31.0xE432–E438 触发脉冲

- 脉冲数量与宽度（40 ns 单位）。

```sh
mdio clause45 write <bus> <addr> 31 0xe434 0x0001
```

### 31.0xE440–E444 时间戳信息

| 地址 | 字段 |
|------|------|
| `0xe440` | 传输特定/报文类型/版本 |
| `0xe442` | 源端口哈希 |
| `0xe444` | 序列号 |

```sh
mdio clause45 read <bus> <addr> 31 0xe440
```

### 31.0xE446–E44E 收发时间戳

| 地址 | 字段 |
|------|------|
| `0xe446` | 纳秒低 |
| `0xe448` | 纳秒高 |
| `0xe44a` | 秒低 |
| `0xe44c` | 秒中 |
| `0xe44e` | 秒高 |

```sh
mdio clause45 read <bus> <addr> 31 0xe446
```

### 31.0xE450 SyncE Lock

- bit3 = SyncE 锁定使能。

```sh
mdio clause45 write <bus> <addr> 31 0xe450 0x0008
```

### 31.0xE500 PTP 时钟输入

| Bit | 名称 | 说明 |
|:---:|------|------|
| 15 | clkin select | 0=GPIO15881 |
| 14 | clkin en internal | 内部时钟 |
| 13:12 | clkin freq internal | 00=10MHz，01=25MHz |
| 11 | clk follow sys | 跟随系统时钟 |
| 10 | force clk ext | 外部时钟去抖 |
| 9 | cl en internal | 内部 PTP 电路 |
| 8 | tr dll en | 发送 DLL |
| 7 | tr dll swap | DLL 交换 |
| 6 | ptp dll swap | PTP DLL 交换 |
| 5 | fulldup en | 全双工丢弃 |
| 4 | no eee en | 无 EEE 丢弃 |
| 3 | linkok en | 链路建立丢弃 |
| 2:0 | rateadj kf | 跟踪比 2^(-19+kf) |

```sh
mdio clause45 write <bus> <addr> 31 0xe500 0x2000
mdio clause45 read  <bus> <addr> 31 0xe500
```

---

## 8. 间接窗口、RTCT、测试与 WOL（原厂 DAL 补充）

> 本章内容来自 Realtek 原厂 DAL 驱动（`Rtl8226b_*` API）。公开 Datasheet 第 8 章只列直接寄存器，更深的模拟/测试/线缆诊断通过间接窗口寻址；主线 OpenWrt realtek 驱动大多未实现。每条标注来源与可用性。

### 8.1 间接访问窗口（0xA436 / 0xA438）

#### 8.1.1 窗口机制

芯片在 MMD31 提供一对间接寄存器，作为内部 DSP/模拟子系统寄存器与微码 RAM 的统一入口：

| 地址 | 名称 | 作用 |
|------|------|------|
| `0xA436` | 间接地址/索引 | 写目标间接寄存器的 16 位索引 |
| `0xA438` | 间接数据 | 索引写好后在此读写 16 位数据 |

访问流程：写 `0xA436 = 索引` → 读/写 `0xA438`。连续写同一索引时只需反复写 `0xA438`（地址保持）。

```sh
mdio clause45 write <bus> <addr> 31 0xa436 0x8029
mdio clause45 read  <bus> <addr> 31 0xa438
```

#### 8.1.2 补丁/微码控制寄存器（直接 MMD31）

微码补丁的加锁、请求、就绪由下面这些直接寄存器管理：

| 地址 | 关键 bit | 作用 |
|------|:---:|------|
| `0xA420` | bit1:0 | 就绪状态，=3 表示寄存器可访问（启动前轮询） |
| `0xA46A` | — | Lock Main：写 `0x0302` 加锁，`0x0300` 释放 |
| `0xB800` | bit6 | patch ready（1=补丁引擎就绪） |
| `0xB820` | bit4 | patch request（1=发起补丁请求） |
| `0xB820` | bit7 | NC/UC 选择（1=NC&UC 阶段，0=UC 阶段） |
| `0xB82E` | bit0 | patch lock（配合 patch key） |
| `0xB892` | bit15:8 | 数据 RAM 地址/控制（清 0） |
| `0xB896` | bit0 | 数据 RAM 写使能（0→写 data→1） |

补丁 key：`A436=0x8024`、`A438=0x3701`。

#### 8.1.3 完整间接地址表（写入 A436 的索引）

按地址段分组，标注含义与出现流程；原厂未命名的标注其所属微码表。

**A0xx（n0/n1 微码）**

| 索引 | 含义/所属 | 索引 | 含义/所属 |
|:---:|------|:---:|------|
| `0xA008` | n0 参数 | `0xA084` | n1 参数 |
| `0xA012` | n0/n1 | `0xA086` | n1 参数 |
| `0xA014` | n0/n1 | `0xA088` | n1 参数 |
| `0xA016` | n0/n1 | `0xA08C` | n1 参数 |
| `0xA082` | n1 参数 | `0xA08E` | n1 参数 |

**A1xx（n2 微码）**

| 索引 | 所属 | 索引 | 所属 |
|:---:|------|:---:|------|
| `0xA100` | n2 | `0xA108` | n2 |
| `0xA102` | n2 | `0xA10A` | n2 |
| `0xA104` | n2 | `0xA10C` | n2 |
| `0xA106` | n2 | `0xA10E` | n2 |
| | | `0xA110` | n2 |

**80xx（功能/结果/控制）**

| 索引 | 含义 | 索引 | 含义 |
|:---:|------|:---:|------|
| `0x8011` | Green/节能入口 | `0x8057` | 初始化参数 |
| `0x8015` | 功能参数 | `0x805D` | 初始化参数 |
| `0x801E` | 补丁版本（读） | `0x8062/63` | 初始化参数 |
| `0x8024` | patch key 地址 | `0x8068/69` | 初始化参数 |
| `0x8027` | RTCT 状态 | `0x806E/6F` | 初始化参数 |
| `0x8029` | RTCT 结果 A | `0x8075` | 初始化参数 |
| `0x802D` | RTCT 结果 B | `0x807B` | 初始化参数 |
| `0x8031` | RTCT 结果 C | `0x8170` | 内部配置 |
| `0x8035` | RTCT 结果 D | `0x817D` | 温度使能/状态 |
| `0x8044/4A` | 初始化参数 | | |
| `0x8051` | 初始化参数 | | |

**8Fxx（参数）：** `0x8FF4/8FF6/8FF8/8FFA/8FFC/8FFE`，初始化参数序列。

**B8xx（通过间接窗口访问的 OCP 寄存器）：**
`0xB818/81A/81C/81E`、`0xB832`、`0xB850/852`、`0xB860/862/864`、`0xB878/87E`、`0xB884/886/888/88A/88C`。

#### 8.1.4 微码补丁加载流程

原厂 `Rtl8226b_phy_init` 按固定顺序执行：

1. 轮询 `A420` bit1:0=3（就绪）。
2. `A436=0x801E`，读 `A438`；若等于 `0x0019` 表示已打补丁，直接退出。
3. `B820` bit4=1 发请求，等 `B800` bit6=1。
4. 写 key：`A436=0x8024/A438=0x3701`；`A436=0xB82E/A438=0x0001`。
5. `B820` bit7=1 进入 NC&UC 阶段，依次加载 **n0 → n1 → n2 → uc2**。
6. `B820` bit7=0，加载 **uc**。
7. `B896` bit0=0、`B892=0`，加载 **data**，再置 `B896` bit0=1。
8. 清 key/lock（`A436=0/A438=0`，`B82E` bit0=0）。
9. `B820` bit4=0，等 `B800` bit6=0。
10. `A46A=0x0302` 加锁，执行正常补丁（XG INRX、CHNEST、内部开关、SDS、isram 等）。
11. `A46A=0x0300` 释放，写版本 `A436=0x801E/A438=0x0019`。
12. `A400=0x9200` 触发 PHY 复位并重启协商。

#### 8.1.5 微码表完整数据（ramcode 逐条复制）

下列各表为原厂 `MMD_REG` 数组，元素 `{ dev, addr, value }`：dev 固定 31（MMD31），addr 为 `0xa436`（索引）或 `0xa438`（数据），value 为写入值；连续 `0xa438` 行表示同一索引下顺序写入。以下为完整原始序列，未做删减。

**n0（Rtl8226b_n0_ramcode）**

```c
{ 31, 0xa436, 0XA016, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa436, 0XA012, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa436, 0XA014, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8010, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X801a, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8024, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802f, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8051, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8057, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8063, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8068, },
    { 31, 0xa438, 0Xd093, },
    { 31, 0xa438, 0Xd1c4, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X135c, },
    { 31, 0xa438, 0Xd704, },
    { 31, 0xa438, 0X5fbc, },
    { 31, 0xa438, 0Xd504, },
    { 31, 0xa438, 0Xc9f1, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0fc9, },
    { 31, 0xa438, 0Xbb50, },
    { 31, 0xa438, 0Xd505, },
    { 31, 0xa438, 0Xa202, },
    { 31, 0xa438, 0Xd504, },
    { 31, 0xa438, 0X8c0f, },
    { 31, 0xa438, 0Xd500, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X1519, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X1548, },
    { 31, 0xa438, 0X2f70, },
    { 31, 0xa438, 0X802a, },
    { 31, 0xa438, 0X2f73, },
    { 31, 0xa438, 0X156a, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X155c, },
    { 31, 0xa438, 0Xd505, },
    { 31, 0xa438, 0Xa202, },
    { 31, 0xa438, 0Xd500, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X1551, },
    { 31, 0xa438, 0Xc0c1, },
    { 31, 0xa438, 0Xc0c0, },
    { 31, 0xa438, 0Xd05a, },
    { 31, 0xa438, 0Xd1ba, },
    { 31, 0xa438, 0Xd701, },
    { 31, 0xa438, 0X2529, },
    { 31, 0xa438, 0X022a, },
    { 31, 0xa438, 0Xd0a7, },
    { 31, 0xa438, 0Xd1b9, },
    { 31, 0xa438, 0Xa208, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X080e, },
    { 31, 0xa438, 0Xd701, },
    { 31, 0xa438, 0X408b, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0a65, },
    { 31, 0xa438, 0Xf003, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0a6b, },
    { 31, 0xa438, 0Xd701, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0920, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0915, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0909, },
    { 31, 0xa438, 0X228f, },
    { 31, 0xa438, 0X8038, },
    { 31, 0xa438, 0X9801, },
    { 31, 0xa438, 0Xd71e, },
    { 31, 0xa438, 0X5d61, },
    { 31, 0xa438, 0Xd701, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X022a, },
    { 31, 0xa438, 0X2005, },
    { 31, 0xa438, 0X091a, },
    { 31, 0xa438, 0X3bd9, },
    { 31, 0xa438, 0X0919, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0916, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X14c5, },
    { 31, 0xa438, 0Xd703, },
    { 31, 0xa438, 0X3181, },
    { 31, 0xa438, 0X8061, },
    { 31, 0xa438, 0X60ad, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X135c, },
    { 31, 0xa438, 0Xd703, },
    { 31, 0xa438, 0X5fba, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0cc7, },
    { 31, 0xa438, 0Xd096, },
    { 31, 0xa438, 0Xd1a9, },
    { 31, 0xa438, 0Xd503, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0c94, },
	{ 31, 0xa438, 0Xa802, },
    { 31, 0xa438, 0Xa301, },
    { 31, 0xa438, 0Xa801, },
    { 31, 0xa438, 0Xc004, },
    { 31, 0xa438, 0Xd710, },
    { 31, 0xa438, 0X4000, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X1e79, },
    { 31, 0xa436, 0XA026, },
    { 31, 0xa438, 0X1e78, },
    { 31, 0xa436, 0XA024, },
    { 31, 0xa438, 0X0c93, },
    { 31, 0xa436, 0XA022, },
    { 31, 0xa438, 0X0cc5, },
    { 31, 0xa436, 0XA020, },
    { 31, 0xa438, 0X0915, },
    { 31, 0xa436, 0XA006, },
    { 31, 0xa438, 0X020a, },
    { 31, 0xa436, 0XA004, },
    { 31, 0xa438, 0X155b, },
    { 31, 0xa436, 0XA002, },
    { 31, 0xa438, 0X1542, },
    { 31, 0xa436, 0XA000, },
    { 31, 0xa438, 0X0fc7, },
    { 31, 0xa436, 0XA008, },
    { 31, 0xa438, 0Xff00, },
```

**n1（Rtl8226b_n1_ramcode）**

```c
{ 31, 0xa436, 0XA016, },
    { 31, 0xa438, 0X0010, },
    { 31, 0xa436, 0XA012, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa436, 0XA014, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8010, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X801d, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X6090, },
    { 31, 0xa438, 0X60d1, },
    { 31, 0xa438, 0Xc95c, },
    { 31, 0xa438, 0Xf007, },
    { 31, 0xa438, 0X60b1, },
    { 31, 0xa438, 0Xc95a, },
    { 31, 0xa438, 0Xf004, },
    { 31, 0xa438, 0Xc956, },
    { 31, 0xa438, 0Xf002, },
    { 31, 0xa438, 0Xc94e, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X00cd, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X6090, },
    { 31, 0xa438, 0X60d1, },
    { 31, 0xa438, 0Xc95c, },
    { 31, 0xa438, 0Xf007, },
    { 31, 0xa438, 0X60b1, },
    { 31, 0xa438, 0Xc95a, },
    { 31, 0xa438, 0Xf004, },
    { 31, 0xa438, 0Xc956, },
    { 31, 0xa438, 0Xf002, },
    { 31, 0xa438, 0Xc94e, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X022a, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0132, },
    { 31, 0xa436, 0XA08E, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA08C, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA08A, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA088, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA086, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA084, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA082, },
    { 31, 0xa438, 0X012f, },
    { 31, 0xa436, 0XA080, },
    { 31, 0xa438, 0X00cc, },
    { 31, 0xa436, 0XA090, },
    { 31, 0xa438, 0X0103, },
```

**n2（Rtl8226b_n2_ramcode）**

```c
{ 31, 0xa436, 0XA016, },
    { 31, 0xa438, 0X0020, },
    { 31, 0xa436, 0XA012, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa436, 0XA014, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8010, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8020, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802a, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8035, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X803c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X803c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X803c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X803c, },
    { 31, 0xa438, 0Xd107, },
    { 31, 0xa438, 0Xd042, },
    { 31, 0xa438, 0Xa404, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X09df, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X5fb4, },
    { 31, 0xa438, 0X8280, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X6065, },
    { 31, 0xa438, 0Xd125, },
    { 31, 0xa438, 0Xf002, },
    { 31, 0xa438, 0Xd12b, },
    { 31, 0xa438, 0Xd040, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X077f, },
    { 31, 0xa438, 0X0cf0, },
    { 31, 0xa438, 0X0c50, },
    { 31, 0xa438, 0Xd104, },
    { 31, 0xa438, 0Xd040, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0aa8, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X5fb4, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0a2e, },
    { 31, 0xa438, 0Xcb9b, },
    { 31, 0xa438, 0Xd110, },
    { 31, 0xa438, 0Xd040, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0b7b, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X09df, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X5fb4, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X081b, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X09df, },
    { 31, 0xa438, 0Xd704, },
    { 31, 0xa438, 0X7fb8, },
    { 31, 0xa438, 0Xa718, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X074e, },
    { 31, 0xa436, 0XA10E, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA10C, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA10A, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA108, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA106, },
    { 31, 0xa438, 0X074d, },
    { 31, 0xa436, 0XA104, },
    { 31, 0xa438, 0X0818, },
    { 31, 0xa436, 0XA102, },
    { 31, 0xa438, 0X0a2c, },
    { 31, 0xa436, 0XA100, },
    { 31, 0xa438, 0X077e, },
    { 31, 0xa436, 0XA110, },
    { 31, 0xa438, 0X000f, },
```

**uc2（Rtl8226b_uc2_ramcode）**

```c
{ 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8625, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0X3daf, },
    { 31, 0xa438, 0X8689, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X69af, },
    { 31, 0xa438, 0X8887, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X9caf, },
    { 31, 0xa438, 0X889c, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X9caf, },
    { 31, 0xa438, 0X889c, },
    { 31, 0xa438, 0Xbf86, },
    { 31, 0xa438, 0X49d7, },
    { 31, 0xa438, 0X0040, },
    { 31, 0xa438, 0X0277, },
    { 31, 0xa438, 0X7daf, },
    { 31, 0xa438, 0X2727, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7205, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7208, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X71f3, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X71f6, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7229, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X722c, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7217, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X721a, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X721d, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7211, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7220, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7214, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X722f, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7223, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7232, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7226, },
    { 31, 0xa438, 0Xf8f9, },
    { 31, 0xa438, 0Xfae0, },
    { 31, 0xa438, 0X85b3, },
    { 31, 0xa438, 0X3802, },
    { 31, 0xa438, 0Xad27, },
    { 31, 0xa438, 0X02ae, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X8830, },
    { 31, 0xa438, 0X1f66, },
    { 31, 0xa438, 0Xef65, },
    { 31, 0xa438, 0Xbfc2, },
    { 31, 0xa438, 0X1f1a, },
    { 31, 0xa438, 0X96f7, },
    { 31, 0xa438, 0X05ee, },
    { 31, 0xa438, 0Xffd2, },
    { 31, 0xa438, 0X00da, },
    { 31, 0xa438, 0Xf605, },
    { 31, 0xa438, 0Xbfc2, },
    { 31, 0xa438, 0X2f1a, },
    { 31, 0xa438, 0X96f7, },
    { 31, 0xa438, 0X05ee, },
    { 31, 0xa438, 0Xffd2, },
    { 31, 0xa438, 0X00db, },
    { 31, 0xa438, 0Xf605, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4202, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1b03, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4502, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1a03, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4802, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xbfc2, },
    { 31, 0xa438, 0X3f1a, },
    { 31, 0xa438, 0X96f7, },
    { 31, 0xa438, 0X05ee, },
    { 31, 0xa438, 0Xffd2, },
    { 31, 0xa438, 0X00da, },
    { 31, 0xa438, 0Xf605, },
    { 31, 0xa438, 0Xbfc2, },
    { 31, 0xa438, 0X4f1a, },
    { 31, 0xa438, 0X96f7, },
    { 31, 0xa438, 0X05ee, },
    { 31, 0xa438, 0Xffd2, },
    { 31, 0xa438, 0X00db, },
    { 31, 0xa438, 0Xf605, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4b02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1b03, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4e02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1a03, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5102, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef56, },
    { 31, 0xa438, 0Xd020, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5402, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5702, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5a02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0Xa0ef, },
    { 31, 0xa438, 0X0348, },
    { 31, 0xa438, 0X0a28, },
    { 31, 0xa438, 0X05ef, },
    { 31, 0xa438, 0X201b, },
    { 31, 0xa438, 0X01ad, },
    { 31, 0xa438, 0X2735, },
    { 31, 0xa438, 0X1f44, },
    { 31, 0xa438, 0Xe085, },
    { 31, 0xa438, 0X88e1, },
    { 31, 0xa438, 0X8589, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5d02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe085, },
    { 31, 0xa438, 0X8ee1, },
    { 31, 0xa438, 0X858f, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6002, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe085, },
    { 31, 0xa438, 0X94e1, },
    { 31, 0xa438, 0X8595, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6302, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe085, },
    { 31, 0xa438, 0X9ae1, },
    { 31, 0xa438, 0X859b, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6602, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X3cbf, },
    { 31, 0xa438, 0X883f, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X9cad, },
    { 31, 0xa438, 0X2835, },
    { 31, 0xa438, 0X1f44, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xf8e1, },
    { 31, 0xa438, 0X8ff9, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5d02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xfae1, },
    { 31, 0xa438, 0X8ffb, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6002, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xfce1, },
    { 31, 0xa438, 0X8ffd, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6302, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xfee1, },
    { 31, 0xa438, 0X8fff, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6602, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X3ce1, },
    { 31, 0xa438, 0X85a1, },
    { 31, 0xa438, 0X1b21, },
    { 31, 0xa438, 0Xad37, },
    { 31, 0xa438, 0X341f, },
    { 31, 0xa438, 0X44e0, },
    { 31, 0xa438, 0X858a, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X8bbf, },
    { 31, 0xa438, 0X885d, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X8590, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X91bf, },
    { 31, 0xa438, 0X8860, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X8596, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X97bf, },
    { 31, 0xa438, 0X8863, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X859c, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X9dbf, },
    { 31, 0xa438, 0X8866, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7dae, },
    { 31, 0xa438, 0X401f, },
    { 31, 0xa438, 0X44e0, },
    { 31, 0xa438, 0X858c, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X8dbf, },
    { 31, 0xa438, 0X885d, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X8592, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X93bf, },
    { 31, 0xa438, 0X8860, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X8598, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X99bf, },
    { 31, 0xa438, 0X8863, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X859e, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X9fbf, },
    { 31, 0xa438, 0X8866, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7dae, },
    { 31, 0xa438, 0X0ce1, },
    { 31, 0xa438, 0X85b3, },
    { 31, 0xa438, 0X3904, },
    { 31, 0xa438, 0Xac2f, },
    { 31, 0xa438, 0X04ee, },
    { 31, 0xa438, 0X85b3, },
    { 31, 0xa438, 0X00af, },
    { 31, 0xa438, 0X39d9, },
    { 31, 0xa438, 0X22ac, },
    { 31, 0xa438, 0Xeaf0, },
    { 31, 0xa438, 0Xacf6, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xfaf0, },
    { 31, 0xa438, 0Xacf8, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xfcf0, },
    { 31, 0xa438, 0Xad00, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xfef0, },
    { 31, 0xa438, 0Xacf0, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xf4f0, },
    { 31, 0xa438, 0Xacf2, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xb0f0, },
    { 31, 0xa438, 0Xacae, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xacf0, },
    { 31, 0xa438, 0Xacaa, },
    { 31, 0xa438, 0Xa100, },
    { 31, 0xa438, 0X0ce1, },
    { 31, 0xa438, 0X8ff7, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X8402, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xaf26, },
    { 31, 0xa438, 0Xe9e1, },
    { 31, 0xa438, 0X8ff6, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X8402, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xaf26, },
    { 31, 0xa438, 0Xf520, },
    { 31, 0xa438, 0Xac86, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X3f02, },
    { 31, 0xa438, 0X6e9c, },
    { 31, 0xa438, 0Xad28, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X3324, },
    { 31, 0xa438, 0Xad38, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X32e6, },
    { 31, 0xa438, 0Xaf32, },
    { 31, 0xa438, 0Xfb00, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ff6, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X0705, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ff8, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X19cc, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ffa, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X28e3, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ffc, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X1047, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ffe, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X0a45, },
    { 31, 0xa436, 0Xb85e, },
    { 31, 0xa438, 0X271E, },
    { 31, 0xa436, 0Xb860, },
    { 31, 0xa438, 0X3846, },
    { 31, 0xa436, 0Xb862, },
    { 31, 0xa438, 0X26E6, },
    { 31, 0xa436, 0Xb864, },
    { 31, 0xa438, 0X32E3, },
    { 31, 0xa436, 0Xb886, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb888, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb88a, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb88c, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb838, },
    { 31, 0xa438, 0X000f, },
```

**uc（Rtl8226b_uc_ramcode）**

```c
{ 31, 0xa436, 0X846e, },
    { 31, 0xa438, 0Xaf84, },
    { 31, 0xa438, 0X86af, },
    { 31, 0xa438, 0X8690, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0Xa4af, },
    { 31, 0xa438, 0X86a4, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0Xa4af, },
    { 31, 0xa438, 0X86a4, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0Xa4af, },
    { 31, 0xa438, 0X86a4, },
    { 31, 0xa438, 0Xee82, },
    { 31, 0xa438, 0X5f00, },
    { 31, 0xa438, 0X0284, },
    { 31, 0xa438, 0X90af, },
    { 31, 0xa438, 0X0441, },
    { 31, 0xa438, 0Xf8e0, },
    { 31, 0xa438, 0X8ff3, },
    { 31, 0xa438, 0Xa000, },
    { 31, 0xa438, 0X0502, },
    { 31, 0xa438, 0X84a4, },
    { 31, 0xa438, 0Xae06, },
    { 31, 0xa438, 0Xa001, },
    { 31, 0xa438, 0X0302, },
    { 31, 0xa438, 0X84c8, },
    { 31, 0xa438, 0Xfc04, },
    { 31, 0xa438, 0Xf8f9, },
    { 31, 0xa438, 0Xef59, },
    { 31, 0xa438, 0Xe080, },
    { 31, 0xa438, 0X15ad, },
    { 31, 0xa438, 0X2702, },
    { 31, 0xa438, 0Xae03, },
    { 31, 0xa438, 0Xaf84, },
    { 31, 0xa438, 0Xc3bf, },
    { 31, 0xa438, 0X53ca, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8ad, },
    { 31, 0xa438, 0X2807, },
    { 31, 0xa438, 0X0285, },
    { 31, 0xa438, 0X2cee, },
    { 31, 0xa438, 0X8ff3, },
    { 31, 0xa438, 0X01ef, },
    { 31, 0xa438, 0X95fd, },
    { 31, 0xa438, 0Xfc04, },
    { 31, 0xa438, 0Xf8f9, },
    { 31, 0xa438, 0Xfaef, },
    { 31, 0xa438, 0X69bf, },
    { 31, 0xa438, 0X53ca, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8ac, },
    { 31, 0xa438, 0X2822, },
    { 31, 0xa438, 0Xd480, },
    { 31, 0xa438, 0X00bf, },
    { 31, 0xa438, 0X8684, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X8687, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X868a, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X868d, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9ee, },
    { 31, 0xa438, 0X8ff3, },
    { 31, 0xa438, 0X00af, },
    { 31, 0xa438, 0X8526, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xf4e1, },
    { 31, 0xa438, 0X8ff5, },
    { 31, 0xa438, 0Xe28f, },
    { 31, 0xa438, 0Xf6e3, },
    { 31, 0xa438, 0X8ff7, },
    { 31, 0xa438, 0X1b45, },
    { 31, 0xa438, 0Xac27, },
    { 31, 0xa438, 0X0eee, },
    { 31, 0xa438, 0X8ff4, },
    { 31, 0xa438, 0X00ee, },
    { 31, 0xa438, 0X8ff5, },
    { 31, 0xa438, 0X0002, },
    { 31, 0xa438, 0X852c, },
    { 31, 0xa438, 0Xaf85, },
    { 31, 0xa438, 0X26e0, },
    { 31, 0xa438, 0X8ff4, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xf52c, },
    { 31, 0xa438, 0X0001, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xf4e5, },
    { 31, 0xa438, 0X8ff5, },
    { 31, 0xa438, 0Xef96, },
    { 31, 0xa438, 0Xfefd, },
    { 31, 0xa438, 0Xfc04, },
    { 31, 0xa438, 0Xf8f9, },
    { 31, 0xa438, 0Xef59, },
    { 31, 0xa438, 0Xbf53, },
    { 31, 0xa438, 0X2202, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xa18b, },
    { 31, 0xa438, 0X02ae, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X85da, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X7202, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xf8e5, },
    { 31, 0xa438, 0X8ff9, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X7502, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfae5, },
    { 31, 0xa438, 0X8ffb, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X7802, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfce5, },
    { 31, 0xa438, 0X8ffd, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X7b02, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfee5, },
    { 31, 0xa438, 0X8fff, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X6c02, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xa102, },
    { 31, 0xa438, 0X13ee, },
    { 31, 0xa438, 0X8ffc, },
    { 31, 0xa438, 0X80ee, },
    { 31, 0xa438, 0X8ffd, },
    { 31, 0xa438, 0X00ee, },
    { 31, 0xa438, 0X8ffe, },
    { 31, 0xa438, 0X80ee, },
    { 31, 0xa438, 0X8fff, },
    { 31, 0xa438, 0X00af, },
    { 31, 0xa438, 0X8599, },
    { 31, 0xa438, 0Xa101, },
    { 31, 0xa438, 0X0cbf, },
    { 31, 0xa438, 0X534c, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8a1, },
    { 31, 0xa438, 0X0303, },
    { 31, 0xa438, 0Xaf85, },
    { 31, 0xa438, 0X77bf, },
    { 31, 0xa438, 0X5322, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8a1, },
    { 31, 0xa438, 0X8b02, },
    { 31, 0xa438, 0Xae03, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0X64e0, },
    { 31, 0xa438, 0X8ff8, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xf9bf, },
    { 31, 0xa438, 0X8684, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9e0, },
    { 31, 0xa438, 0X8ffa, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xfbbf, },
    { 31, 0xa438, 0X8687, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9e0, },
    { 31, 0xa438, 0X8ffc, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xfdbf, },
    { 31, 0xa438, 0X868a, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9e0, },
    { 31, 0xa438, 0X8ffe, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xffbf, },
    { 31, 0xa438, 0X868d, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9af, },
    { 31, 0xa438, 0X867f, },
    { 31, 0xa438, 0Xbf53, },
    { 31, 0xa438, 0X2202, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xa144, },
    { 31, 0xa438, 0X3cbf, },
    { 31, 0xa438, 0X547b, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8e4, },
    { 31, 0xa438, 0X8ff8, },
    { 31, 0xa438, 0Xe58f, },
    { 31, 0xa438, 0Xf9bf, },
    { 31, 0xa438, 0X547e, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8e4, },
    { 31, 0xa438, 0X8ffa, },
    { 31, 0xa438, 0Xe58f, },
    { 31, 0xa438, 0Xfbbf, },
    { 31, 0xa438, 0X5481, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8e4, },
    { 31, 0xa438, 0X8ffc, },
    { 31, 0xa438, 0Xe58f, },
    { 31, 0xa438, 0Xfdbf, },
    { 31, 0xa438, 0X5484, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8e4, },
    { 31, 0xa438, 0X8ffe, },
    { 31, 0xa438, 0Xe58f, },
    { 31, 0xa438, 0Xffbf, },
    { 31, 0xa438, 0X5322, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8a1, },
    { 31, 0xa438, 0X4448, },
    { 31, 0xa438, 0Xaf85, },
    { 31, 0xa438, 0Xa7bf, },
    { 31, 0xa438, 0X5322, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8a1, },
    { 31, 0xa438, 0X313c, },
    { 31, 0xa438, 0Xbf54, },
    { 31, 0xa438, 0X7b02, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xf8e5, },
    { 31, 0xa438, 0X8ff9, },
    { 31, 0xa438, 0Xbf54, },
    { 31, 0xa438, 0X7e02, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfae5, },
    { 31, 0xa438, 0X8ffb, },
    { 31, 0xa438, 0Xbf54, },
    { 31, 0xa438, 0X8102, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfce5, },
    { 31, 0xa438, 0X8ffd, },
    { 31, 0xa438, 0Xbf54, },
    { 31, 0xa438, 0X8402, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfee5, },
    { 31, 0xa438, 0X8fff, },
    { 31, 0xa438, 0Xbf53, },
    { 31, 0xa438, 0X2202, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xa131, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X85a7, },
    { 31, 0xa438, 0Xd480, },
    { 31, 0xa438, 0X00bf, },
    { 31, 0xa438, 0X8684, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X8687, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X868a, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X868d, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9ef, },
    { 31, 0xa438, 0X95fd, },
    { 31, 0xa438, 0Xfc04, },
    { 31, 0xa438, 0Xf0d1, },
    { 31, 0xa438, 0X2af0, },
    { 31, 0xa438, 0Xd12c, },
    { 31, 0xa438, 0Xf0d1, },
    { 31, 0xa438, 0X44f0, },
    { 31, 0xa438, 0Xd146, },
    { 31, 0xa438, 0Xbf86, },
    { 31, 0xa438, 0Xa102, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xbf86, },
    { 31, 0xa438, 0Xa102, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xd101, },
    { 31, 0xa438, 0Xaf06, },
    { 31, 0xa438, 0Xa570, },
    { 31, 0xa438, 0Xce42, },
    { 31, 0xa436, 0Xb818, },
    { 31, 0xa438, 0X043d, },
    { 31, 0xa436, 0Xb81a, },
    { 31, 0xa438, 0X06a3, },
    { 31, 0xa436, 0Xb81c, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb81e, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb850, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb852, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb878, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb884, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb832, },
    { 31, 0xa438, 0X0003, },
```

**data（Rtl8226b_data_ramcode）**

（空表，原厂源码中无任何条目）

**isram_patch（Rtl8226b_isram_patch）**

（空表，原厂源码中无任何条目）

> 上述序列为原厂内部 DSP/模拟微码与参数，原厂未提供符号名与逐 bit 定义；此处按原始顺序完整保留，未推测字段含义。

### 8.2 RTCT 线缆诊断（Realtek Cable Test）

RTCT 是 Realtek 私有 TDR（时域反射），可判断各线对开路/短路/距离。

**可用性**：公开 Datasheet 未列；**主线 OpenWrt 不支持（`ethtool --cable-test` 返回不支持）**；原厂 DAL / 直接 MDIO 可用。

**控制寄存器 `0xA422`（逐 bit）**

| Bit | 名称 | 说明 |
|:---:|------|------|
| 15 | rtct_done | 1=完成（启动前写 0 清除） |
| 7 | RTCT_CH_D | 选线对 D |
| 6 | RTCT_CH_C | 选线对 C |
| 5 | RTCT_CH_B | 选线对 B |
| 4 | RTCT_CH_A | 选线对 A |
| 0 | RTCT_ENABLE | 启动（SC） |

**启动流程（离线，无链路）**

1. 读 `0xA434` 确认链路状态。
2. 写 `0xA422` bit15=0 清完成标志，等待 1ms 让芯片复位状态。
3. bit4–7 选线对（可多选，A=bit4、B=bit5、C=bit6、D=bit7）。
4. bit0=1 启动。
5. 轮询 bit15 直到 rtct_done=1。

**离线结果：长度与状态分两组间接地址读取**

| 线对 | 长度索引（A436） | 状态索引（A436） |
|:---:|:---:|:---:|
| A | `0x8029` | `0x8027` |
| B | `0x802D` | `0x802B` |
| C | `0x8031` | `0x802F` |
| D | `0x8035` | `0x8033` |

— 长度换算（离线）：写长度索引后读 A438，

\[
\text{长度(cm)} = \frac{\text{phydata} \times 100}{80}
\]

— 状态换算（离线）：写状态索引后读 A438，按下表（原厂 `Rtl8226b_rtctResult_convert`）：

| 原始值 | 状态 | 含义 |
|:---:|------|------|
| `0x60` | Normal | 正常（线对完好） |
| `0x48` | Open | 开路 |
| `0x50` | Short | 短路 |
| `0x42` | Mismatch Open | 不匹配—开路 |
| `0x44` | Mismatch Short | 不匹配—短路 |

**在线（有链路）模式：按速率直接读寄存器**

| 速率 | 寄存器 | 字段 | 长度公式 |
|:---:|:---:|:---:|------|
| 100M | `0xA880` | bit7:0 | rxLen = txLen = (phydata & 0xff) × 100 |
| 1G | `0xA880` | bit7:0 | channelLen = (phydata & 0xff) × 100 |
| 2.5G | `0xACBA` | bit9:2 | channelLen = ((phydata & 0x3fc) >> 2) × 100 |
| 10M | — | — | 不支持 RTCT |

**完整命令（离线四线对）**

```sh
# 启动：清 done + 选 ABCD + 使能
mdio clause45 write <bus> <addr> 31 0xa422 0x00f1
mdio clause45 read  <bus> <addr> 31 0xa422          # 轮询 bit15=1

# 通道 A 长度与状态
mdio clause45 write <bus> <addr> 31 0xa436 0x8029
mdio clause45 read  <bus> <addr> 31 0xa438          # 长度原始值，×100/80 得 cm
mdio clause45 write <bus> <addr> 31 0xa436 0x8027
mdio clause45 read  <bus> <addr> 31 0xa438          # 状态，查 0x60/48/50/42/44 表

# 其余线对：B=802D/802B，C=8031/802F，D=8035/8033
```

```sh
# 在线 2.5G 长度
mdio clause45 read <bus> <addr> 31 0xacba           # (bit9:2)>>2 ×100
```

### 8.3 完整 IEEE 测试模式（原厂 DAL）

**2.5G 测试 — MMD1 `0x0084`（公开标准入口，写入值为原厂 DAL）**

| 写入值 | 测试项 | 用途 |
|:---:|------|------|
| `0x8400` | TONE1 | 发射测试音 1 |
| `0x8800` | TONE2 | 测试音 2 |
| `0x9000` | TONE3 | 测试音 3 |
| `0x9400` | TONE4 | 测试音 4 |
| `0x9800` | TONE5 | 测试音 5 |
| `0xA400` | TM5 | 测试模式 5 |
| `0xC400` | TM6 | 测试模式 6 |
| `0x0000` | 退出 | 恢复正常 |

**千兆测试 — MMD31 `0xA412` bit15:13**

| 写入值 | 测试项 | 用途 |
|:---:|------|------|
| `0x2000` | TM1 | 发射波形 |
| `0x4000` | TM2 | 主模式抖动 |
| `0x8000` | TM3 | 从模式抖动 |
| `0x0000` | TM4/退出 | 发射失真/退出 |

**其他测试/模拟直接寄存器**

| 地址 | 典型值 | 用途 | 公开/私有 |
|------|------|------|:---:|
| `31.0xC804` | `0x0115` | 测试辅助控制 | 私有 |
| `31.0xBD2C` | — | 1G 测试通道/复位 | 私有 |
| `31.0xBD32` | — | 1G 测试通道选择 | 私有 |
| `31.0xC842` | bit2 | PHY-mode EEE 测试 | 私有 |

```sh
mdio clause45 write <bus> <addr> 1 0x0084 0x8400
mdio clause45 write <bus> <addr> 31 0xa412 0x2000
mdio clause45 write <bus> <addr> 31 0xc804 0x0115
```

### 8.4 额外 VEND1（MMD30）寄存器

| 地址 | 关键字段 | 用途 | 公开/私有 |
|------|------|------|:---:|
| `30.0x6A21` | bit5 | MDI swap（1=交换） | 私有 |
| `30.0x7587` | — | SerDes AN 锁定（写 `0x0003`） | 私有 |
| `30.0x7588` | — | SerDes AN 准备（写 `0x0002`） | 私有 |
| `30.0x7589` | — | AN 参数：`0x70d0` 使能 / `0x71d0` 关闭 | 私有 |

```sh
mdio clause45 write <bus> <addr> 30 0x6a21 0x0020
mdio clause45 write <bus> <addr> 30 0x7588 0x0002
mdio clause45 write <bus> <addr> 30 0x7589 0x70d0
mdio clause45 write <bus> <addr> 30 0x7587 0x0003
```

### 8.5 WOL 寄存器组（MMD31，详细）

| 地址 | 用途 | 公开/私有 |
|------|------|:---:|
| `0xD800` 起 | Wake Frame 掩码（多组） | 功能描述 |
| `0xD8A0` | WOL 总控制 | 私有 |
| `0xD8A2` | WOL 事件状态 | 私有 |
| `0xD8C0 / C2 / C4` | 目标 MAC 地址 | 私有 |
| `0xD8C6 / C8 / CA / CC` | 多播地址 | 私有 |
| `0xD05C` | INTB/PMEB 引脚选择（bit0） | 私有 |

WOL 条件：Magic Packet 需 6×`FF` + 16×目标 MAC，且无 CRC 错误；支持 8 个长唤醒帧（128 掩码字节，CRC16 多项式 x16+x12+x5+1）。仅支持 1000BASE-T/100BASE-TX/10BASE-Te，2.5G 不支持。

```sh
mdio clause45 write <bus> <addr> 31 0xd05c 0x0001
mdio clause45 write <bus> <addr> 31 0xd8a0 0x0001
mdio clause45 write <bus> <addr> 31 0xd8c0 0x1234
mdio clause45 read  <bus> <addr> 31 0xd8a2
```

### 8.6 其他模拟/补丁寄存器

| 地址 | 典型值 | 用途 | 公开/私有 |
|------|------|------|:---:|
| `31.0xA662` | bit1:0 | 温度/节能控制 | 私有 |
| `31.0xA442` | — | 降速（down speed）使能 | 私有 |
| `31.0xA428` | — | Giga Lite 配置 | 私有 |
| `31.0xAC46` | `0xb794` | XG INRX 参数补丁 | 私有 |
| `31.0xA5D4` | `0x0081` | 内部参数 | 私有 |
| `31.0xA46A` | `0x0300` | 释放锁定 | 私有 |
| `31.0xBF84` | `0xac00` | 内部配置 | 私有 |
| `31.0xD12C` | `0x8000` | 内部功能开关 | 私有 |
| `31.0xD144` | `0x8000` | 内部功能开关 | 私有 |
| `31.0xD146` | `0x8000` | 内部功能开关 | 私有 |

> 原厂驱动的完整 `ramcode`（n0/n1/n2/uc2/uc 五组 `MMD_REG` 表，data/isram 为空表）已在 **8.1.5 逐条完整复制**，包括全部间接地址与写入值；这些是内部微码/参数补丁序列，按表依次写入间接窗口。

### 8.7 三档接口可用性对照表

| 能力 | 公开 Datasheet | 主线 OpenWrt 驱动 | 原厂 DAL / 直接 MDIO |
|------|:---:|:---:|:---:|
| 直接寄存器（速率/自协商/EEE/LED/中断/PTP） | 有 | 有 | 有 |
| 间接窗口 0xA436/0xA438 | 未展开 | 部分 | 完整 |
| RTCT 线缆诊断 | 未列 | 不支持 | 支持 |
| 2.5G/千兆测试模式 | 部分 | 部分 | 完整 |
| 额外 VEND1 寄存器 | 未列 | 不支持 | 完整 |
| WOL 寄存器组 | 功能描述 | 部分 | 完整 |

---

## 9. 上电时序（详细）

### 9.1 电源轨

| 电源 | 电压 | 容差 | 主要供电对象 |
|------|------|:---:|------|
| VDD33 | 3.3 V | ±5% | I/O、模拟、MDIO、晶振电路 |
| VDD18 | 1.8 V | ±5% | 数字 I/O（可选 1.8V 档） |
| VDD095 | 0.95 V | ±5% | 核心数字逻辑 |

- 0.95 V 可由芯片通过引脚 46（POW_EXT_SWR）控制内部/外部 SWR 产生，无需独立稳压器。
- 各电源引脚需就近放置去耦电容（典型 0.1 µF +  Bulk 电容），模拟电源与数字电源分开滤波。

### 9.2 电源顺序（关键）

- 严格顺序：**3.3 V 先于 1.8 V**——任何时刻 3.3V 不得低于 1.8V，防止内部器件闩锁（latch-up）。
- 0.95 V 在 3.3V 建立后由 SWR 使能产生。
- 电源开关（SWR）ON/OFF 切换间隔必须 **> 50 ms**，关断时输出须降到 0 V。
- 掉电按相反顺序，确保不出现反向偏置。

### 9.3 复位

- PHYRSTB 为低有效复位脚（施密特触发，带内部上拉）。
- 完整复位：拉低**至少 10 ms**；推荐在 0.95V 上升后等待 **68 ms** 再释放。
- 复位期间所有寄存器恢复默认值，MDIO 不可访问。
- 复位释放后内部状态机开始初始化。

### 9.4 参考时钟

- 25 MHz 晶振/外部振荡器接 XTAL 引脚，需满足频率精度与负载电容要求。
- 上电后晶振起振，内部 PLL 据此生成各速率时钟。
- CLKOUT 可输出 25 MHz（由 PHYCR2/拉带配置），供外部 MAC 使用。

### 9.5 上电时序参数（Table 143）

| 符号 | 描述 | 最小 | 典型 | 最大 | 单位 |
|:---:|------|:---:|:---:|:---:|:---:|
| t1 | 3.3V 上升时间 | 0.5 | — | 10 | ms |
| t2 | 0.95V SWR 使能（旁路） | 0 | — | — | ms |
| t3 | 0.95V 上升时间 | 0.5 | — | 5 | ms |
| t4 | ON/OFF 间隔 | 50 | — | — | ms |
| t5 | 核心逻辑就绪 | — | — | 55 | ms |

- 上升时间按 0 V 到目标电压 90% 计。
- **t5（最大 55 ms）之后即可通过 MDC/MDIO 访问寄存器**（无 SPI Flash 情形）。

### 9.6 上电流程小结

1. 3.3V 上电（t1 内建立）。
2. 1.8V 在 3.3V 之后建立。
3. SWR 使能，0.95V 上升（t3）。
4. 晶振起振、PLL 锁定。
5. PHYRSTB 释放，内部初始化。
6. t5 后 MDIO 可访问，开始配置。

---

## 10. 寄存器地址速查

### MMD 1

| 地址 | 名称 | 地址 | 名称 |
|------|------|------|------|
| `0x0000` | Control | `0x0083` | Backoff/Short |
| `0x0001` | Status | `0x0084` | Test Mode |
| `0x0002/3` | 标识 | `0x0091/92` | Skew Delay |
| `0x0004` | Speed Ability | `0x0093` | Fast Retrain |
| `0x000b` | Ext Ability | | |
| `0x0015` | 2.5G Ext | | |
| `0x0081/82` | Multi-G / Pair | | |

### MMD 3

`0x0000` Control、`0x0001` Status、`0x0004` Speed、`0x0014/15` EEE、`0x0016` Wake Error。

### MMD 7

`0x0000/01` Control/Status、`0x0010/13` Advert/LP、`0x0016–18` XNP、`0x0020/21` Multi-G、`0x003c–3f` EEE、`0x0040/41` Multi-G2。

### MMD 30

| 地址 | 名称 | 地址 | 名称 |
|------|------|------|------|
| `0x697a` | SDS Option | `0x7582` | Control 5 |
| `0x6a04` | Control 1 | `0x7587/88/89` | AN（详见 8.4） |
| `0x6a21` | MDI Swap（8.4） | `0x758b` | Control 7 |
| `0x7580` | Control 3 | `0x758c/d` | Control 8/9 |
| `0x7581` | Control 4 | | |

### MMD 31（直接寄存器）

| 地址 | 名称 | 地址 | 名称 |
|------|------|------|------|
| `0xa400/02` | FEDCR/FESR | `0xa6d2/d8` | SANAR |
| `0xa40c` | ANER | `0xb54c` | TSSR |
| `0xa40e/10` | NP | `0xbd84` | TSRR |
| `0xa412/14` | GBCR/GANLPAR | `0xd030–46` | LED |
| `0xa430/32/34` | PHYCR/PHYSR | `0xd05c` | INTBCR |
| `0xa468` | PHYSCR | `0xe400–08` | PTP |
| `0xa5b4` | FSS | `0xe410–1a` | 时钟/时间 |
| `0xa5ea/f6` | SANAR1 | `0xe420–38` | TAI/Trig |
| `0xa654` | NANRR | `0xe440–4e` | 时间戳 |
| | | `0xe450/e500` | SyncE/时钟输入 |

### MMD 31（间接/RTCT/测试/WOL，详见第 8 章）

| 地址 | 名称 | 地址 | 名称 |
|------|------|------|------|
| `0xa422` | RTCT 控制 | `0xc804/42` | 测试 |
| `0xa428` | Giga Lite | `0xbd2c/32` | 1G 测试 |
| `0xa436/38` | 间接窗口 | `0xbf84` | 内部 |
| `0xa442` | 降速 | `0xd12c/44/46` | 内部 |
| `0xa46a` | 释放锁定 | `0xd800–cc` | WOL |
| `0xa662` | 温度/节能 | | |
| `0xa5d4` | 内部参数 | | |
| `0xac46` | INRX | | |
