> [**English**](rtl8221b-register-manual.en.md) · [简体中文](rtl8221b-register-manual.md) · [繁體中文](rtl8221b-register-manual.zh-Hant.md)

> [**English**] · [简体中文](rtl8221b-register-manual.md) · [繁體中文](rtl8221b-register-manual.zh-Hant.md)

## Contents

1. [Overview and firmware](#1-overview-and-firmware)
2. [Management interface and configuration](#2-management-interface-and-configuration)
3. [MMD 1 — PMA/PMD](#3-mmd-1--pmapmd)
4. [MMD 3 — PCS](#4-mmd-3--pcs)
5. [MMD 7 — auto-negotiation](#5-mmd-7--auto-negotiation)
6. [MMD 30 — SerDes](#6-mmd-30--serdes)
7. [MMD 31 — PHY control (direct registers)](#7-mmd-31--phy-control-direct-registers)
8. [Indirect window, RTCT, tests and WOL (vendor DAL supplement)](#8-indirect-window-rtct-tests-and-wol-vendor-dal-supplement)
9. [Power-up sequence (detailed)](#9-power-up-sequence-detailed)
10. [Register map quick reference](#10-register-map-quick-reference)

---

## 1. Overview and firmware

- One chip covers 10BASE-Te, 100BASE-TX, 1000BASE-T and 2.5GBASE-T, compliant with IEEE 802.3 and NBASE-T.
- The MAC interface runs over SerDes, supporting SGMII, HiSGMII and 2500Base-X.
- Digital I/O supports 3.3 V / 1.8 V; MDIO/MDC defaults to 3.3 V.
- On-chip crossover detection and correction, polarity correction, MDI swap, adaptive equalisation, crosstalk/echo cancellation, timing recovery, RFI protection, thermal management, loopback, RTCT cable diagnostics and error correction.

**Firmware: none required, ready as soon as power is up.**

| Item | Verdict |
|------|------|
| Host-loaded firmware | not required |
| request_firmware | none |
| DSP code | fixed in internal ROM, bootstraps itself at power-up |
| External SPI flash | stores custom parameters only, never runtime firmware; the chip works without it |

---

## 2. Management interface and configuration

### 2.1 Two management frame formats

- Clause 22: a 4-bit register address, with direct pages `0x00–0x1f` and paging through `0x1f` for more.
- Clause 45: "MMD number plus 16-bit address" direct addressing, covering the whole space.

### 2.2 Clause 22 paging

- `0x1f` is the page select: write the page number → read/write `0x10–0x1e` inside that page → write `0x0000` back when done.
- In Clause 45, VEND2's `0xa4xx` is the mirror of the Clause 22 pages: `C22 mirror = 0xa400 + 2×register number`.
- `0xa4xx` is only reachable in true Clause 45 mode.

### 2.3 MMD numbers

| MMD | Purpose | MMD | Purpose |
|:---:|------|:---:|------|
| 1 | PMA/PMD | 7 | auto-negotiation |
| 3 | PCS | 30 | SerDes |
| | | 31 | PHY control |

### 2.4 Access types

| Type | Meaning | Type | Meaning |
|------|------|------|------|
| RO | read only | RW | read/write |
| WO | write only | SC | self-clearing |
| LH | latch high | LL | latch low |
| RC | read-cleared | WC | write-cleared |

### 2.5 PHY ID

| Part number | Full ID |
|------|---------|
| VB-CG | `0x001cc849` |
| VM-CG | `0x001cc84a` |
| Generic match | `0x001cc840` |

### 2.6 Basic commands

```sh
# Clause 22 paged read
mdio write <bus> <addr> 0x1f 0xa43
mdio read  <bus> <addr> 0x12
mdio write <bus> <addr> 0x1f 0x0000

# Clause 45 direct read/write
mdio clause45 read  <bus> <addr> 31 0xa434
mdio clause45 write <bus> <addr> 30 0x6a04 0x0503

# Read ID
mdio clause45 read <bus> <addr> 1 0x0002
mdio clause45 read <bus> <addr> 1 0x0003
```

### 2.7 Common configuration flows

**Forced speed**: clear MMD7 `0x0000` bit12 → write MMD1 `0x0000` bit6/13 and bit5:2 → read the status from MMD31 `0xa5b4`.

**Auto-negotiation**: MMD7 `0x0000` bit12=1, bit9 to restart → configure the advertisement in `0x0010`, 2.5G/master-slave in `0x0020` → poll `0x0001` bit5.

**Loopback**: MMD1 `0x0000` bit0 for local / bit1 for remote, MMD3 `0x0000` bit14 for PCS; only one may be set at a time.

**Interrupts**: enable in MMD31 `0xa4d2`, read status in `0xa4d4`; the pin is selected between INTB/PMEB in `0xd05c`.

---

## 3. MMD 1 — PMA/PMD

### 1.0x0000 PMA/PMD Control

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1 = reset, self-clearing |
| 13 | Speed LSB | RW | 0 | combined with bit6 |
| 11 | Low power | RW | 0 | 1 = low power |
| 6 | Speed MSB | RW/SC | 1 | speed select, high bit |
| 5:2 | Speed | RW | `0110` | 0110 = 2.5G |
| 1 | Remote loopback | RW | 0 | remote loopback |
| 0 | Local loopback | RW | 0 | local loopback |

bit6/13 encoding: 11 = 1000M, 01 = 100M, 00 = 10M.

```sh
mdio clause45 write <bus> <addr> 1 0x0000 0x9400   # gigabit plus local loopback
mdio clause45 read  <bus> <addr> 1 0x0000
```

### 1.0x0001 PMA/PMD Status

| Bit | Name | Type | Description |
|:---:|------|:---:|------|
| 7 | PMA Fault | RO | 1 = fault |
| 2 | Receive link | RO/LH | 1 = receive link up |
| 1 | Low-power ability | RO | 1 = low power supported |

```sh
mdio clause45 read <bus> <addr> 1 0x0001
```

### 1.0x0002 / 0x0003 Identifier

- `0x0002`: OUI[21:6] = `0x001c`.
- `0x0003`: bit15:10 OUI[5:0]=`0x32`, bit9:4 model=`0x4`, bit3:0 revision (1 = VB, 2 = VM).

```sh
mdio clause45 read <bus> <addr> 1 0x0002
mdio clause45 read <bus> <addr> 1 0x0003
```

### 1.0x0004 Speed Ability

| Bit | Ability | Default |
|:---:|------|:---:|
| 13 | 2.5G | 1 |
| 6 | 10M | 1 |
| 5 | 100M | 1 |
| 4 | 1000M | 1 |

```sh
mdio clause45 read <bus> <addr> 1 0x0004
```

### 1.0x000b Extended Ability

| Bit | Ability | Default |
|:---:|------|:---:|
| 14 | 2.5G extended | 1 |
| 8 | 10BASE-Te | 1 |
| 7 | 100BASE-TX | 1 |
| 6 | 1000BASE-KX | 1 |
| 5 | 1000BASE-T | 1 |

```sh
mdio clause45 read <bus> <addr> 1 0x000b
```

### 1.0x0015 2.5G Extended Ability

- bit0 = 2.5GBASE-T, default 1.

```sh
mdio clause45 read <bus> <addr> 1 0x0015
```

### 1.0x0081 Multi-G Status

- bit0 = partner information valid.

```sh
mdio clause45 read <bus> <addr> 1 0x0081
```

### 1.0x0082 Pair Swap / Polarity

| Bit | Name | Description |
|:---:|------|------|
| 11 | Pair D polarity | 1 = polarity reversed |
| 10 | Pair C polarity | same |
| 9 | Pair B polarity | same |
| 8 | Pair A polarity | same |
| 0 | MDI/MDI-X | 1 = no crossover, 2 = A/B crossed with C/D |

```sh
mdio clause45 read <bus> <addr> 1 0x0082
```

### 1.0x0083 TX Power Backoff / Short Reach

| Bit | Name | Description |
|:---:|------|------|
| 15:13 | LP backoff | partner backoff 0–14 dB |
| 12:10 | TX backoff | local backoff 0–14 dB |
| 0 | Short reach | 1 = short-reach mode |

Backoff encoding: 111 = 14, 110 = 12, 101 = 10, 100 = 8, 011 = 6, 010 = 4, 001 = 2, 000 = 0 dB.

```sh
mdio clause45 read  <bus> <addr> 1 0x0083
mdio clause45 write <bus> <addr> 1 0x0083 0x2000   # 4 dB backoff
```

### 1.0x0084 Test Mode (standard entry)

| Bit | Name | Description |
|:---:|------|------|
| 15:13 | Test mode | 000 normal, 001–111 modes 1–7 |
| 12:10 | TX test freq | dual-tone / single-tone select |

> This register is the public IEEE standard test entry; the exact write values and purposes of each mode are in [8.3](#83-full-ieee-test-modes-vendor-dal).

### 1.0x0091 / 0x0092 Skew Delay

- `0x0091` bit14:8 = pair B skew delay.
- `0x0092` bit14:8 = pair D, bit7:0 = pair C.

```sh
mdio clause45 read <bus> <addr> 1 0x0091
mdio clause45 read <bus> <addr> 1 0x0092
```

### 1.0x0093 Fast Retrain

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:11 | LP count | RO/LH | — | partner-initiated count |
| 10:6 | LD count | RO/LH/RC | — | locally initiated count |
| 4 | Ability | RO | 0 | 1 = supported |
| 3 | Negotiated | RO | 0 | 1 = negotiated |
| 2:1 | Signal type | RW | — | 01 local fault, 10 link interruption |
| 0 | Enable | RW | 1 | 1 = enabled |

```sh
mdio clause45 read <bus> <addr> 1 0x0093
```

---

## 4. MMD 3 — PCS

### 3.0x0000 PCS Control

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW | 0 | reset |
| 14 | Loopback | RW | 0 | PCS loopback |
| 11 | Low power | RW | 0 | low power |
| 10 | Clock stop | RW | 0 | stop the clock on LPI |
| 6 | Speed | RO | 1 | speed |
| 5:2 | Speed | RO | `0111` | 0111 = 2.5G |

```sh
mdio clause45 write <bus> <addr> 3 0x0000 0x4000   # PCS loopback
mdio clause45 read  <bus> <addr> 3 0x0000
```

### 3.0x0001 PCS Status

| Bit | Name | Description |
|:---:|------|------|
| 11 | Tx LPI received | LPI received on transmit |
| 10 | Rx LPI received | LPI received on receive |
| 9 | Tx LPI indication | TX LPI ongoing |
| 8 | Rx LPI indication | RX LPI ongoing |
| 7 | Fault | fault |
| 6 | Clock stop capable | clock stop supported |
| 2 | Receive link | PCS receive link |

```sh
mdio clause45 read <bus> <addr> 3 0x0001
```

### 3.0x0004 PCS Speed Ability

- bit6 = 2.5G (default 1).

```sh
mdio clause45 read <bus> <addr> 3 0x0004
```

### 3.0x0014 / 0x0015 EEE

| Address | Bit | Ability | Default |
|------|:---:|------|:---:|
| `0x0014` | 2 | 1000BASE-T EEE | 1 |
| `0x0014` | 1 | 100BASE-TX EEE | 1 |
| `0x0015` | 0 | 2.5GBASE-T EEE | 1 |

```sh
mdio clause45 read <bus> <addr> 3 0x0014
mdio clause45 read <bus> <addr> 3 0x0015
```

### 3.0x0016 EEE Wake Error Counter

- bit15:0 = wake-fault count, read-cleared.

```sh
mdio clause45 read <bus> <addr> 3 0x0016
```

---

## 5. MMD 7 — auto-negotiation

### 7.0x0000 AN Control

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | AN reset | RW | 0 | auto-negotiation reset |
| 13 | Ext Next Page | RW | 1 | extended next page |
| 12 | AN enable | RW | 1 | 1 = auto-negotiation, 0 = forced |
| 9 | Restart AN | RW/SC | 0 | restart negotiation |

```sh
mdio clause45 write <bus> <addr> 7 0x0000 0x1200   # enable and restart
mdio clause45 read  <bus> <addr> 7 0x0000
```

### 7.0x0001 AN Status

| Bit | Name | Description |
|:---:|------|------|
| 9 | Parallel detect fault | parallel detection fault |
| 7 | Ext Next Page | extended next page format |
| 6 | Page received | a new page was received |
| 5 | AN complete | negotiation complete |
| 4 | Remote fault | remote fault |
| 3 | AN ability | auto-negotiation supported |
| 2 | Link status | link up |
| 1 | LP AN ability | partner supports auto-negotiation |

```sh
mdio clause45 read <bus> <addr> 7 0x0001
```

### 7.0x0010 AN Advertisement

| Bit | Name | Default | Description |
|:---:|------|:---:|------|
| 15 | Next Page | 0 | next page needed |
| 12 | XNP | 0 | extended next page |
| 11 | Asymmetric PAUSE | 0 | asymmetric PAUSE |
| 10 | PAUSE | 0 | PAUSE frame |
| 8 | 100 Full | 1 | 100M full duplex |
| 7 | 100 Half | 1 | 100M half duplex |
| 6 | 10 Full | 1 | 10M full duplex |
| 5 | 10 Half | 1 | 10M half duplex |
| 4:0 | Selector | `00001` | IEEE 802.3 |

```sh
mdio clause45 write <bus> <addr> 7 0x0010 0x0de1
mdio clause45 read  <bus> <addr> 7 0x0010
```

### 7.0x0013 LP Base Page Ability

- Same layout as `0x0010`, all RO, reflecting the partner.

```sh
mdio clause45 read <bus> <addr> 7 0x0013
```

### 7.0x0016–0x0018 XNP Transmit

| Address | Bit | Field |
|------|:---:|------|
| `0x0016` | 15/13/12/11/10:0 | Next Page / Message / Ack2 / Toggle / data |
| `0x0017` | 15:0 | Code Field 1 |
| `0x0018` | 15:0 | Code Field 2 |

```sh
mdio clause45 write <bus> <addr> 7 0x0016 0x2001
mdio clause45 read  <bus> <addr> 7 0x0017
```

### 7.0x0020 Multi-G Control 1

| Bit | Name | Description |
|:---:|------|------|
| 15 | MS manual enable | manual master/slave |
| 14 | MS config value | 1 = master, 0 = slave |
| 13 | Port type | 1 = multi-port |
| 7 | 2.5G ability | advertise 2.5G |
| 5 | 2.5G Fast retrain | fast retrain |
| 2 | PMA training reset | PMA reset request |
| 0 | Loop timing | loop timing (default 1) |

```sh
mdio clause45 write <bus> <addr> 7 0x0020 0x80e1
mdio clause45 read  <bus> <addr> 7 0x0020
```

### 7.0x0021 Multi-G Status 1

| Bit | Name | Description |
|:---:|------|------|
| 15 | MS manual fault | master/slave manual fault |
| 14 | MS config value | locally resolved as master |
| 13 | Local receiver | local receiver OK |
| 12 | Remote receiver | remote receiver OK |
| 10 | LP loop timing | partner loop timing |
| 5 | LP 2.5G | partner 2.5G |
| 3 | LP 2.5G retrain | partner fast retrain |

```sh
mdio clause45 read <bus> <addr> 7 0x0021
```

### 7.0x003c–0x003f EEE

| Address | Bit | Field | Default |
|------|:---:|------|:---:|
| `0x003c` | 2/1 | 1000T/100TX EEE advertisement | 1 |
| `0x003d` | 2/1 | partner 1000T/100TX EEE | 0 |
| `0x003e` | 0 | 2.5G EEE advertisement | 0 |
| `0x003f` | 0 | partner 2.5G EEE | 0 |

```sh
mdio clause45 read <bus> <addr> 7 0x003c
mdio clause45 read <bus> <addr> 7 0x003d
```

### 7.0x0040 / 0x0041 Multi-G Control/Status 2

| Address | Bit | Field | Default |
|------|:---:|------|:---:|
| `0x0040` | 3 | 2.5G THP Bypass request | 1 |
| `0x0040` | 2 | reserved | 1 |
| `0x0041` | 3 | partner THP Bypass | 0 |

```sh
mdio clause45 read <bus> <addr> 7 0x0040
mdio clause45 read <bus> <addr> 7 0x0041
```

---

## 6. MMD 30 — SerDes

### 30.0x697a SERDES OPTION

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Link down option | RW | 0 | link OK tied to sds_mode |
| 7:0 | SDS option mode | RW | `0x03` | 0 = 2500Base-X/SGMII, 1 = HiSGMII+SGMII, 2 = 2500Base-X, 3 = HiSGMII |

```sh
mdio clause45 write <bus> <addr> 30 0x697a 0x0002
mdio clause45 read  <bus> <addr> 30 0x697a
```

### 30.0x6a04 SerDes Control 1

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 10:8 | MDIO select | RW | `110` | 100 = SGMII, 101 = HiSGMII/2500Base-X |

```sh
mdio clause45 write <bus> <addr> 30 0x6a04 0x0503
```

### 30.0x7580 SerDes Control 3

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | PHY Mode | RW | 0 | 0 = MAC side, 1 = PHY side |
| 6 | Isolation | RW | 0 | isolate the analog block |
| 5 | Force Link Down | RW | 0 | force the link down |
| 4:0 | SERDES Mode | RW | `00001` | 00001 SGMII, 00010 HiSGMII, 00100 2500BASE-X, 11111 off |

```sh
mdio clause45 write <bus> <addr> 30 0x7580 0x0004   # 2500Base-X
mdio clause45 read  <bus> <addr> 30 0x7580
```

### 30.0x7581 SerDes Control 4

| Bit | Name | Description |
|:---:|------|------|
| 4 | Clock Enable | SerDes clock enable |
| 2 | Mac TxRx Idle | PCS deep power saving |
| 1 | Rx Disable | receive off |
| 0 | Tx Disable | transmit off |

```sh
mdio clause45 write <bus> <addr> 30 0x7581 0x0010
mdio clause45 read  <bus> <addr> 30 0x7581
```

### 30.0x7582 SerDes Control 5

| Bit | Name | Description |
|:---:|------|------|
| 14 | EEE Ability | EEE at current speed |
| 13:12 | Speed_h | combined with bit1:0 |
| 11 | 1000M EEE | gigabit EEE |
| 10 | 100M EEE | 100M EEE |
| 9 | AN fault | negotiation fault |
| 8 | Master mode | master mode |
| 7 | AN enable | auto-negotiation |
| 6 | Tx flow | transmit flow control |
| 5 | Rx flow | receive flow control |
| 4 | Link OK | link up |
| 2 | Full duplex | full duplex |
| 1:0 | Speed_l | speed select, low bits |

Speed: 00/00 = 10M, 00/01 = 100M, 00/10 = 1000M, 01/11 = 2.5G Lite, 01/01 = 2.5G.

```sh
mdio clause45 read <bus> <addr> 30 0x7582
```

### 30.0x758b SerDes Control 7

| Bit | Name | Default | Description |
|:---:|------|:---:|------|
| 2 | Reg Reset | 1 | register reset |
| 0 | ResetB | 0 | reset (active low) |

```sh
mdio clause45 write <bus> <addr> 30 0x758b 0x0004
```

### 30.0x758c SerDes Control 8

- bit0 = Signal Detect (RO).

```sh
mdio clause45 read <bus> <addr> 30 0x758c
```

### 30.0x758d SerDes Control 9

| Bit | Name | Type | Description |
|:---:|------|:---:|------|
| 3 | Link Change | WC | link change |
| 2 | All Channel OK | RO | all channels OK |
| 1 | Link OK | RO | link OK |

```sh
mdio clause45 read <bus> <addr> 30 0x758d
```

### SerDes initialisation sequence

Write in this order (magic numbers, observed in the vendor driver's config_init):

```sh
mdio clause45 write <bus> <addr> 30 0x75f3 0x0000
mdio clause45 write <bus> <addr> 30 0x697a <mode>
mdio clause45 write <bus> <addr> 30 0x6a04 0x0503
mdio clause45 write <bus> <addr> 30 0x6f10 0xd455
mdio clause45 write <bus> <addr> 30 0x6f11 0x8020
```

---

## 7. MMD 31 — PHY control (direct registers)

### 31.0xA400 FEDCR

- bit8 = Duplex (0 = half duplex, 1 = full duplex), effective when forcing 100M/10M.

```sh
mdio clause45 write <bus> <addr> 31 0xa400 0x0100
mdio clause45 read  <bus> <addr> 31 0xa400
```

### 31.0xA402 FESR

| Bit | Name | Default |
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

| Bit | Name | Default | Description |
|:---:|------|:---:|------|
| 6 | RX NP location ability | 1 | next-page position can be specified |
| 4 | Parallel Detect Fault | 0 | parallel detection fault |
| 3 | LP Next Page | 0 | partner next page |
| 2 | Local Next Page | 1 | local next page |
| 1 | Page Received | 0 | a new page was received |
| 0 | LP AN capable | 0 | partner auto-negotiation |

```sh
mdio clause45 read <bus> <addr> 31 0xa40c
```

### 31.0xA40E / 0xA410 Next page

- `0xa40e` ANNPTR (transmit): bit15 Next Page, bit13 Message, bit12 Ack2, bit11 Toggle, bit10:0 data.
- `0xa410` ANNPRR (receive): corresponding RO.

```sh
mdio clause45 write <bus> <addr> 31 0xa40e 0x2001
mdio clause45 read  <bus> <addr> 31 0xa410
```

### 31.0xA412 GBCR

| Bit | Name | Description |
|:---:|------|------|
| 15:13 | Giga Test Mode | 000 normal, 001 TM1, 010 TM2, 011 TM3, 100 TM4 |
| 9 | 1000 Full Duplex | advertise gigabit full duplex |

> The write values and purposes of the gigabit test modes are in [8.3](#83-full-ieee-test-modes-vendor-dal).

```sh
mdio clause45 write <bus> <addr> 31 0xa412 0x0200   # advertise gigabit full duplex
```

### 31.0xA414 GANLPAR

- bit11 = partner gigabit full duplex, bit10 = half duplex (RO).

```sh
mdio clause45 read <bus> <addr> 31 0xa414
```

### 31.0xA430 PHYCR1

| Bit | Name | Default | Description |
|:---:|------|:---:|------|
| 13 | PHYAD_0 Enable | 1 | respond to address-0 broadcasts |
| 12 | ALDPS XTAL-OFF | 0 | ALDPS turns off the crystal |
| 9 | MDI Manual Enable | 0 | manual MDI/MDIX |
| 8 | MDI Mode | 1 | 1 = MDI, 0 = MDIX |
| 4 | Preamble Check | 1 | check the preamble |
| 3 | Jabber Enable | 1 | Jabber detection |
| 2 | ALDPS Enable | 0 | power saving when the link is down |

```sh
mdio clause45 write <bus> <addr> 31 0xa430 0x0004
mdio clause45 read  <bus> <addr> 31 0xa430
```

### 31.0xA432 PHYCR2

| Bit | Name | Default | Description |
|:---:|------|:---:|------|
| 13:12 | CLK125_src | 0 | 00 PLL, 01 UTP recovered, 10 fibre recovered, 11 PTP |
| 11 | CLK125_freq | 1 | 0 = 25MHz, 1 = 125MHz |
| 8 | aldps_phymode | 0 | phymode ALDPS |
| 7 | clk125_ssc | 0 | clk125 spread spectrum |
| 6 | ctap_short | 1 | centre tap short |
| 5 | cec_phymode | 0 | phymode CEC |
| 4 | cec10 | 0 | 10M CEC |
| 3 | ssc | 0 | spread-spectrum clock |
| 2 | ceep_tx_phymode | 0 | transmit power saving |
| 0 | en_clk125 | 0 | clk125 output |

```sh
mdio clause45 write <bus> <addr> 31 0xa432 0x0001
mdio clause45 read  <bus> <addr> 31 0xa432
```

### 31.0xA434 PHYSR

| Bit | Name | Default | Description |
|:---:|------|:---:|------|
| 14 | ALDPS State | 0 | power-saving state |
| 13 | MDI Plug | 0 | cable plugged in |
| 12 | AN Enable | 1 | auto-negotiation enabled |
| 11 | Master Mode | 0 | master/slave |
| 10:9 | Speed_h | `10` | speed select, high bits |
| 8 | EEE | 0 | EEE at current speed |
| 7 | Rx Flow | 0 | receive flow control |
| 6 | Tx Flow | 0 | transmit flow control |
| 5:4 | Speed_l | `10` | speed select, low bits |
| 3 | Duplex | 0 | 1 = full duplex |
| 2 | Link | 0 | live link |
| 1 | MDI Crossover | 1 | 1 = MDI, 0 = crossover |
| 0 | Jabber | 0 | Jabber |

Speed: 00/00 = 10M, 00/01 = 100M, 00/10 = 1000M, 01/11 = 2.5G Lite, 01/01 = 2.5G.

```sh
mdio clause45 read <bus> <addr> 31 0xa434
```

### 31.0xA468 PHYSCR

- bit1 = Special Config Done (default 1), bit0 reserved (default 1).

```sh
mdio clause45 read <bus> <addr> 31 0xa468
```

### 31.0xA5B4 FSS forced speed

| bit3:0 | Meaning |
|:---:|------|
| `0010` | 2.5G |
| `0001` | 1000M |
| `0000` | 100M |
| `1000` | 10M |
| `1111` | resolution error |

```sh
mdio clause45 read <bus> <addr> 31 0xa5b4
```

### 31.0xA5EA SANAR1

| Bit | Name | Default |
|:---:|------|:---:|
| 15 | Bypass 2.5G | 0 |
| 14 | Bypass CISCO Fast Retrain | 1 |
| 0 | 2.5G Lite | 0 |

```sh
mdio clause45 write <bus> <addr> 31 0xa5ea 0x0001
mdio clause45 read  <bus> <addr> 31 0xa5ea
```

### 31.0xA5F6 LPSANAR1

- bit0 = partner 2.5G Lite.

```sh
mdio clause45 read <bus> <addr> 31 0xa5f6
```

### 31.0xA654 NANRR

- bit13 = currently on 2.5G NBASE-T, bit12 = CISCO fast retrain.

```sh
mdio clause45 read <bus> <addr> 31 0xa654
```

### 31.0xA6D2 LPSANAR2

- bit10 = partner 2.5G Lite fast retrain, bit8 = THP bypass, bit6 = partner EEE.

```sh
mdio clause45 read <bus> <addr> 31 0xa6d2
```

### 31.0xA6D8 SANAR2

- bit4 = 2.5G Lite EEE, bit3 = retrain THP bypass (default 1), bit0 = fast retrain.

```sh
mdio clause45 write <bus> <addr> 31 0xa6d8 0x0001
mdio clause45 read  <bus> <addr> 31 0xa6d8
```

### 31.0xB54C TSSR temperature settings

| Bit | Name | Default | Description |
|:---:|------|:---:|------|
| 15:6 | over-temp threshold | `0x10bb` | over-temperature threshold |
| 4 | intr at over-temp | 1 | over-temperature interrupt |
| 3 | down-speed at over-temp | 1 | mask 2.5G on over-temperature |
| 0 | Reserved | 1 | reserved |

```sh
mdio clause45 write <bus> <addr> 31 0xb54c 0x80d1
mdio clause45 read  <bus> <addr> 31 0xb54c
```

### 31.0xBD84 TSRR temperature result

- bit9:0 = signed temperature (s10.1.1, needs conversion to degrees Celsius).

```sh
mdio clause45 read <bus> <addr> 31 0xbd84
```

### 31.0xD030 LCR1

- bit11:8 = LED2 speed, bit7:4 = LED1, bit3:0 = LED0 (0000 = 10M, 0001 = 100M, 0010 = 1G, 0101 = 2.5G, 1011 = 2.5G Lite).

```sh
mdio clause45 read <bus> <addr> 31 0xd030
```

### 31.0xD032 / D034 / D036 LCR2/3/4

- For LED0/1/2 respectively: bit6 = 2.5G Lite, bit5 = 2.5G, bit2 = 1G, bit1 = 100M, bit0 = 10M.

```sh
mdio clause45 read <bus> <addr> 31 0xd032
mdio clause45 read <bus> <addr> 31 0xd034
mdio clause45 read <bus> <addr> 31 0xd036
```

### 31.0xD040 LCR6

| Bit | Name | Default | Description |
|:---:|------|:---:|------|
| 15 | Blink Speed Up | 0 | speed up blinking |
| 14 | LED Reset | 0 | reset the LED |
| 13:12 | EEE LPI On Time | `11` | 20/100/200/400 ms |
| 11:10 | Blink Duty | `10` | 12.5/25/50/75% |
| 9:8 | Blink Freq | `10` | 20/40/60/40 ms |
| 5 | Mode B Select | 0 | mode A/B |
| 4 | 10M LPI | 1 | 10M pseudo LPI |
| 2:0 | LED2/1/0 act | 1 | blink on speed match |

```sh
mdio clause45 write <bus> <addr> 31 0xd040 0x321f
mdio clause45 read  <bus> <addr> 31 0xd040
```

### 31.0xD044 LCR7

- bit6/5/4 = LED2/1/0 enable, bit2/1/0 = polarity (0 = active low, 1 = active high).

```sh
mdio clause45 write <bus> <addr> 31 0xd044 0x00f8
mdio clause45 read  <bus> <addr> 31 0xd044
```

### 31.0xD046 LCR8

- bit2/1/0 = LED2/1/0 traffic indication.

```sh
mdio clause45 read <bus> <addr> 31 0xd046
```

### 31.0xD05C INTBCR

- bit0 = INTB/PMEB select (0 = INTB, 1 = PMEB).

```sh
mdio clause45 write <bus> <addr> 31 0xd05c 0x0001
```

### 31.0xE400 PTP_CTL

| Bit | Name | Description |
|:---:|------|------|
| 12 | UDP_CHKSUM | auto-correct the UDP checksum |
| 11 | P_DRFU_2STEP | PDelay Resp Follow Up |
| 10 | P_DR_2STEP | PDelay Response two-step |
| 9 | DR_2STEP | Delay Response two-step |
| 8 | FU_2STEP | Follow Up two-step |
| 7 | P_DR_1STEP | PDelay Response one-step |
| 6 | SYNC_1STEP | Sync one-step |
| 5 | AVB 802.1AS | AVB standard |
| 4 | PTPv2 L2 | layer-2 packets |
| 3 | PTPv2 UDP/IPv4 | IPv4 |
| 2 | PTPv2 UDP/IPv6 | IPv6 |
| 1 | PTPv1 | v1 |
| 0 | PTP_Enable | master switch |

```sh
mdio clause45 write <bus> <addr> 31 0xe400 0x0043
mdio clause45 read  <bus> <addr> 31 0xe400
```

### 31.0xE402 / E404 PTP interrupts

- `0xe402` enable: bit3 Tx, bit2 Rx, bit1 TrigGen, bit0 EventCap.
- `0xe404` status (RC).

```sh
mdio clause45 write <bus> <addr> 31 0xe402 0x000c
mdio clause45 read  <bus> <addr> 31 0xe404
```

### 31.0xE406 SYNCE_CTL

- bit0 = SyncE enable.

```sh
mdio clause45 write <bus> <addr> 31 0xe406 0x0001
```

### 31.0xE408 PTP_GEN_CFG

- bit0 = IBTR clear mode (0 = clear on write, 1 = clear on read).

```sh
mdio clause45 write <bus> <addr> 31 0xe408 0x0001
```

### 31.0xE410 PTP_CLK_CFG

| Bit | Name | Description |
|:---:|------|------|
| 6:5 | clkin freq sel | 00 = 25MHz, 01 = 10MHz |
| 4 | clkin enable | external clock input |
| 3:1 | clkadj mode | 001 direct read/write, 100 increment, 101 decrement, 110 rate |
| 0 | clkadj set | trigger (SC) |

```sh
mdio clause45 write <bus> <addr> 31 0xe410 0x0002
```

### 31.0xE412–E41A Time configuration

| Address | Field |
|------|------|
| `0xe412` | nanoseconds [15:0] |
| `0xe414` | nanoseconds [29:16] |
| `0xe416` | seconds [15:0] |
| `0xe418` | seconds [31:16] |
| `0xe41a` | seconds [47:32] |

```sh
mdio clause45 write <bus> <addr> 31 0xe412 0x0000
mdio clause45 write <bus> <addr> 31 0xe416 0x0001
```

### 31.0xE420 PTP_TAI_CFG

| Bit | Name | Description |
|:---:|------|------|
| 8 | trig mode | 0 = single pulse, 1 = periodic |
| 6 | event rf detect | rising/falling edge |
| 5 | event overwrite | overwrite enable (default 1) |
| 4:3 | gpio num | target GPIO1588 |
| 2:1 | func sel | 01 trigger, 10 event, 11 read time |
| 0 | cfg set | commit (SC) |

```sh
mdio clause45 write <bus> <addr> 31 0xe420 0x0022
```

### 31.0xE424 PTP_TAI_STA

- func/en/notify/err status of GPIO15880–3.

```sh
mdio clause45 read <bus> <addr> 31 0xe424
```

### 31.0xE426–E42C TAI timestamps

| Address | Field |
|------|------|
| `0xe426` | nanoseconds low |
| `0xe428` | nanoseconds high |
| `0xe42a` | seconds low |
| `0xe42c` | seconds high |

```sh
mdio clause45 read <bus> <addr> 31 0xe426
```

### 31.0xE430 PTP_TRX_TS_STA

| Bit | Name | Description |
|:---:|------|------|
| 15:12 | txts sync/dlyreq/pdlyreq/pdlyresp | transmit ready |
| 11:8 | rxts sync/dlyreq/pdlyreq/pdlyresp | receive ready |
| 4 | overwrite | overwrite enable |
| 2:1 | msgtype | packet type |
| 0 | trxts read | read timestamp (SC) |

```sh
mdio clause45 read <bus> <addr> 31 0xe430
```

### 31.0xE432–E438 Trigger pulses

- Pulse count and width (in 40 ns units).

```sh
mdio clause45 write <bus> <addr> 31 0xe434 0x0001
```

### 31.0xE440–E444 Timestamp information

| Address | Field |
|------|------|
| `0xe440` | transport-specific/packet type/version |
| `0xe442` | source port hash |
| `0xe444` | sequence number |

```sh
mdio clause45 read <bus> <addr> 31 0xe440
```

### 31.0xE446–E44E Transmit/receive timestamps

| Address | Field |
|------|------|
| `0xe446` | nanoseconds low |
| `0xe448` | nanoseconds high |
| `0xe44a` | seconds low |
| `0xe44c` | seconds middle |
| `0xe44e` | seconds high |

```sh
mdio clause45 read <bus> <addr> 31 0xe446
```

### 31.0xE450 SyncE Lock

- bit3 = SyncE lock enable.

```sh
mdio clause45 write <bus> <addr> 31 0xe450 0x0008
```

### 31.0xE500 PTP clock input

| Bit | Name | Description |
|:---:|------|------|
| 15 | clkin select | 0 = GPIO15881 |
| 14 | clkin en internal | internal clock |
| 13:12 | clkin freq internal | 00 = 10MHz, 01 = 25MHz |
| 11 | clk follow sys | follow the system clock |
| 10 | force clk ext | debounce the external clock |
| 9 | cl en internal | internal PTP circuitry |
| 8 | tr dll en | transmit DLL |
| 7 | tr dll swap | DLL swap |
| 6 | ptp dll swap | PTP DLL swap |
| 5 | fulldup en | drop on full duplex |
| 4 | no eee en | drop without EEE |
| 3 | linkok en | drop on link up |
| 2:0 | rateadj kf | tracking ratio 2^(-19+kf) |

```sh
mdio clause45 write <bus> <addr> 31 0xe500 0x2000
mdio clause45 read  <bus> <addr> 31 0xe500
```

---

## 8. Indirect window, RTCT, tests and WOL (vendor DAL supplement)

> This chapter comes from the Realtek vendor DAL driver (the `Rtl8226b_*` APIs). Chapter 8 of the public datasheet only lists direct registers, while the deeper analog/test/cable-diagnostic functions are reached through an indirect window; the mainline OpenWrt realtek driver mostly does not implement them. Each entry is marked with its source and availability.

### 8.1 Indirect access window (0xA436 / 0xA438)

#### 8.1.1 Window mechanism

In MMD31 the chip provides a pair of indirect registers as the single entry point to the internal DSP/analog subsystem registers and the microcode RAM:

| Address | Name | Purpose |
|------|------|------|
| `0xA436` | indirect address/index | write the 16-bit index of the target indirect register |
| `0xA438` | indirect data | read/write the 16-bit data here once the index is set |

Access flow: write `0xA436 = index` → read/write `0xA438`. When writing the same index repeatedly, just keep writing `0xA438` (the address is held).

```sh
mdio clause45 write <bus> <addr> 31 0xa436 0x8029
mdio clause45 read  <bus> <addr> 31 0xa438
```

#### 8.1.2 Patch/microcode control registers (direct MMD31)

The locking, request and ready status of microcode patches are managed by these direct registers:

| Address | Key bits | Purpose |
|------|:---:|------|
| `0xA420` | bit1:0 | ready status; =3 means the registers are accessible (poll before boot) |
| `0xA46A` | — | Lock Main: write `0x0302` to lock, `0x0300` to release |
| `0xB800` | bit6 | patch ready (1 = patch engine ready) |
| `0xB820` | bit4 | patch request (1 = issue a patch request) |
| `0xB820` | bit7 | NC/UC select (1 = NC&UC stage, 0 = UC stage) |
| `0xB82E` | bit0 | patch lock (used with the patch key) |
| `0xB892` | bit15:8 | data RAM address/control (clear to 0) |
| `0xB896` | bit0 | data RAM write enable (0 → write data → 1) |

Patch key: `A436=0x8024`, `A438=0x3701`.

#### 8.1.3 Full indirect address table (indices written to A436)

Grouped by address range, with meaning and the flow in which it appears; entries the vendor left unnamed are marked with the microcode table they belong to.

**A0xx (n0/n1 microcode)**

| Index | Meaning/belonging | Index | Meaning/belonging |
|:---:|------|:---:|------|
| `0xA008` | n0 parameter | `0xA084` | n1 parameter |
| `0xA012` | n0/n1 | `0xA086` | n1 parameter |
| `0xA014` | n0/n1 | `0xA088` | n1 parameter |
| `0xA016` | n0/n1 | `0xA08C` | n1 parameter |
| `0xA082` | n1 parameter | `0xA08E` | n1 parameter |

**A1xx (n2 microcode)**

| Index | Belonging | Index | Belonging |
|:---:|------|:---:|------|
| `0xA100` | n2 | `0xA108` | n2 |
| `0xA102` | n2 | `0xA10A` | n2 |
| `0xA104` | n2 | `0xA10C` | n2 |
| `0xA106` | n2 | `0xA10E` | n2 |
| | | `0xA110` | n2 |

**80xx (functions/results/control)**

| Index | Meaning | Index | Meaning |
|:---:|------|:---:|------|
| `0x8011` | Green/power-saving entry | `0x8057` | initialisation parameter |
| `0x8015` | function parameter | `0x805D` | initialisation parameter |
| `0x801E` | patch version (read) | `0x8062/63` | initialisation parameter |
| `0x8024` | patch key address | `0x8068/69` | initialisation parameter |
| `0x8027` | RTCT status | `0x806E/6F` | initialisation parameter |
| `0x8029` | RTCT result A | `0x8075` | initialisation parameter |
| `0x802D` | RTCT result B | `0x807B` | initialisation parameter |
| `0x8031` | RTCT result C | `0x8170` | internal configuration |
| `0x8035` | RTCT result D | `0x817D` | temperature enable/status |
| `0x8044/4A` | initialisation parameter | | |
| `0x8051` | initialisation parameter | | |

**8Fxx (parameters):** `0x8FF4/8FF6/8FF8/8FFA/8FFC/8FFE`, the initialisation parameter sequence.

**B8xx (OCP registers reached through the indirect window):**
`0xB818/81A/81C/81E`, `0xB832`, `0xB850/852`, `0xB860/862/864`, `0xB878/87E`, `0xB884/886/888/88A/88C`.

#### 8.1.4 Microcode patch loading flow

The vendor `Rtl8226b_phy_init` runs in a fixed order:

1. Poll `A420` bit1:0 = 3 (ready).
2. Set `A436=0x801E`, read `A438`; if it equals `0x0019` the patch is already applied, so exit.
3. Set `B820` bit4=1 to issue the request, wait for `B800` bit6=1.
4. Write the key: `A436=0x8024/A438=0x3701`; `A436=0xB82E/A438=0x0001`.
5. Set `B820` bit7=1 to enter the NC&UC stage, loading **n0 → n1 → n2 → uc2** in order.
6. Set `B820` bit7=0, load **uc**.
7. Set `B896` bit0=0, `B892=0`, load **data**, then set `B896` bit0=1.
8. Clear the key/lock (`A436=0/A438=0`, `B82E` bit0=0).
9. Set `B820` bit4=0, wait for `B800` bit6=0.
10. Set `A46A=0x0302` to lock, run the normal patches (XG INRX, CHNEST, internal switches, SDS, isram, etc.).
11. Set `A46A=0x0300` to release, write the version `A436=0x801E/A438=0x0019`.
12. Set `A400=0x9200` to trigger a PHY reset and restart negotiation.

#### 8.1.5 Full microcode table data (ramcode copied line by line)

The tables below are the vendor `MMD_REG` arrays, with elements `{ dev, addr, value }`: dev is fixed at 31 (MMD31), addr is either `0xa436` (index) or `0xa438` (data), and value is what is written; consecutive `0xa438` lines mean sequential writes under the same index. This is the complete raw sequence, with nothing removed.

**n0 (Rtl8226b_n0_ramcode)**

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

**n1 (Rtl8226b_n1_ramcode)**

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

**n2 (Rtl8226b_n2_ramcode)**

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

**uc2 (Rtl8226b_uc2_ramcode)**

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

**uc (Rtl8226b_uc_ramcode)**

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

**data (Rtl8226b_data_ramcode)**

(empty table; the vendor source contains no entries)

**isram_patch (Rtl8226b_isram_patch)**

(empty table; the vendor source contains no entries)

> The sequence above is the vendor-internal DSP/analog microcode and parameters. The vendor provides no symbol names or bit-level definitions; it is kept here in full and in original order, without guessing field meanings.

### 8.2 RTCT cable diagnostics (Realtek Cable Test)

RTCT is Realtek's proprietary TDR (time-domain reflectometry), which can tell whether each pair is open or shorted and how far away the fault is.

**Availability**: not listed in the public datasheet; **mainline OpenWrt does not support it (`ethtool --cable-test` returns unsupported)**; the vendor DAL / direct MDIO works.

**Control register `0xA422` (bit by bit)**

| Bit | Name | Description |
|:---:|------|------|
| 15 | rtct_done | 1 = complete (write 0 to clear before starting) |
| 7 | RTCT_CH_D | select pair D |
| 6 | RTCT_CH_C | select pair C |
| 5 | RTCT_CH_B | select pair B |
| 4 | RTCT_CH_A | select pair A |
| 0 | RTCT_ENABLE | start (SC) |

**Start flow (offline, no link)**

1. Read `0xA434` to confirm the link state.
2. Write `0xA422` bit15=0 to clear the done flag, then wait 1 ms for the chip to reset its state.
3. Select pairs with bit4–7 (multiple allowed; A=bit4, B=bit5, C=bit6, D=bit7).
4. Set bit0=1 to start.
5. Poll bit15 until rtct_done=1.

**Offline results: length and status are read from two groups of indirect addresses**

| Pair | Length index (A436) | Status index (A436) |
|:---:|:---:|:---:|
| A | `0x8029` | `0x8027` |
| B | `0x802D` | `0x802B` |
| C | `0x8031` | `0x802F` |
| D | `0x8035` | `0x8033` |

— Length conversion (offline): write the length index, then read A438,

\[
\text{length (cm)} = \frac{\text{phydata} \times 100}{80}
\]

— Status conversion (offline): write the status index, then read A438, per the table below (vendor `Rtl8226b_rtctResult_convert`):

| Raw value | Status | Meaning |
|:---:|------|------|
| `0x60` | Normal | normal (pair intact) |
| `0x48` | Open | open circuit |
| `0x50` | Short | short circuit |
| `0x42` | Mismatch Open | mismatch — open |
| `0x44` | Mismatch Short | mismatch — short |

**Online (link up) mode: read registers directly by speed**

| Speed | Register | Field | Length formula |
|:---:|:---:|:---:|------|
| 100M | `0xA880` | bit7:0 | rxLen = txLen = (phydata & 0xff) × 100 |
| 1G | `0xA880` | bit7:0 | channelLen = (phydata & 0xff) × 100 |
| 2.5G | `0xACBA` | bit9:2 | channelLen = ((phydata & 0x3fc) >> 2) × 100 |
| 10M | — | — | RTCT not supported |

**Full commands (offline, four pairs)**

```sh
# Start: clear done + select ABCD + enable
mdio clause45 write <bus> <addr> 31 0xa422 0x00f1
mdio clause45 read  <bus> <addr> 31 0xa422          # poll bit15=1

# Channel A length and status
mdio clause45 write <bus> <addr> 31 0xa436 0x8029
mdio clause45 read  <bus> <addr> 31 0xa438          # raw length, ×100/80 gives cm
mdio clause45 write <bus> <addr> 31 0xa436 0x8027
mdio clause45 read  <bus> <addr> 31 0xa438          # status, look up 0x60/48/50/42/44

# Other pairs: B=802D/802B, C=8031/802F, D=8035/8033
```

```sh
# Online 2.5G length
mdio clause45 read <bus> <addr> 31 0xacba           # (bit9:2)>>2 ×100
```

### 8.3 Full IEEE test modes (vendor DAL)

**2.5G tests — MMD1 `0x0084` (public standard entry, write values from the vendor DAL)**

| Write value | Test | Purpose |
|:---:|------|------|
| `0x8400` | TONE1 | transmit test tone 1 |
| `0x8800` | TONE2 | test tone 2 |
| `0x9000` | TONE3 | test tone 3 |
| `0x9400` | TONE4 | test tone 4 |
| `0x9800` | TONE5 | test tone 5 |
| `0xA400` | TM5 | test mode 5 |
| `0xC400` | TM6 | test mode 6 |
| `0x0000` | exit | return to normal |

**Gigabit tests — MMD31 `0xA412` bit15:13**

| Write value | Test | Purpose |
|:---:|------|------|
| `0x2000` | TM1 | transmit waveform |
| `0x4000` | TM2 | master-mode jitter |
| `0x8000` | TM3 | slave-mode jitter |
| `0x0000` | TM4/exit | transmit distortion / exit |

**Other test/analog direct registers**

| Address | Typical value | Purpose | Public/private |
|------|------|------|:---:|
| `31.0xC804` | `0x0115` | test auxiliary control | private |
| `31.0xBD2C` | — | 1G test channel/reset | private |
| `31.0xBD32` | — | 1G test channel select | private |
| `31.0xC842` | bit2 | PHY-mode EEE test | private |

```sh
mdio clause45 write <bus> <addr> 1 0x0084 0x8400
mdio clause45 write <bus> <addr> 31 0xa412 0x2000
mdio clause45 write <bus> <addr> 31 0xc804 0x0115
```

### 8.4 Additional VEND1 (MMD30) registers

| Address | Key field | Purpose | Public/private |
|------|------|------|:---:|
| `30.0x6A21` | bit5 | MDI swap (1 = swap) | private |
| `30.0x7587` | — | SerDes AN lock (write `0x0003`) | private |
| `30.0x7588` | — | SerDes AN ready (write `0x0002`) | private |
| `30.0x7589` | — | AN parameters: `0x70d0` enable / `0x71d0` disable | private |

```sh
mdio clause45 write <bus> <addr> 30 0x6a21 0x0020
mdio clause45 write <bus> <addr> 30 0x7588 0x0002
mdio clause45 write <bus> <addr> 30 0x7589 0x70d0
mdio clause45 write <bus> <addr> 30 0x7587 0x0003
```

### 8.5 WOL register group (MMD31, detailed)

| Address | Purpose | Public/private |
|------|------|:---:|
| from `0xD800` | wake-frame masks (multiple groups) | functional description |
| `0xD8A0` | WOL master control | private |
| `0xD8A2` | WOL event status | private |
| `0xD8C0 / C2 / C4` | target MAC address | private |
| `0xD8C6 / C8 / CA / CC` | multicast address | private |
| `0xD05C` | INTB/PMEB pin select (bit0) | private |

WOL conditions: a Magic Packet needs 6×`FF` plus 16× the target MAC, with no CRC error; up to 8 long wake frames are supported (128 mask bytes, CRC16 polynomial x16+x12+x5+1). Only 1000BASE-T/100BASE-TX/10BASE-Te are supported, not 2.5G.

```sh
mdio clause45 write <bus> <addr> 31 0xd05c 0x0001
mdio clause45 write <bus> <addr> 31 0xd8a0 0x0001
mdio clause45 write <bus> <addr> 31 0xd8c0 0x1234
mdio clause45 read  <bus> <addr> 31 0xd8a2
```

### 8.6 Other analog/patch registers

| Address | Typical value | Purpose | Public/private |
|------|------|------|:---:|
| `31.0xA662` | bit1:0 | temperature/power-saving control | private |
| `31.0xA442` | — | down-speed enable | private |
| `31.0xA428` | — | Giga Lite configuration | private |
| `31.0xAC46` | `0xb794` | XG INRX parameter patch | private |
| `31.0xA5D4` | `0x0081` | internal parameter | private |
| `31.0xA46A` | `0x0300` | release lock | private |
| `31.0xBF84` | `0xac00` | internal configuration | private |
| `31.0xD12C` | `0x8000` | internal function switch | private |
| `31.0xD144` | `0x8000` | internal function switch | private |
| `31.0xD146` | `0x8000` | internal function switch | private |

> The vendor driver's complete `ramcode` (the five `MMD_REG` tables n0/n1/n2/uc2/uc, with data/isram as empty tables) is copied in full in **8.1.5**, including every indirect address and write value; these are internal microcode/parameter patch sequences, written into the indirect window in order.

### 8.7 Three-tier availability comparison

| Capability | Public datasheet | Mainline OpenWrt driver | Vendor DAL / direct MDIO |
|------|:---:|:---:|:---:|
| direct registers (speed/auto-negotiation/EEE/LED/interrupt/PTP) | yes | yes | yes |
| indirect window 0xA436/0xA438 | not expanded | partial | full |
| RTCT cable diagnostics | not listed | unsupported | supported |
| 2.5G/gigabit test modes | partial | partial | full |
| additional VEND1 registers | not listed | unsupported | full |
| WOL register group | functional description | partial | full |

---

## 9. Power-up sequence (detailed)

### 9.1 Power rails

| Rail | Voltage | Tolerance | Main loads |
|------|------|:---:|------|
| VDD33 | 3.3 V | ±5% | I/O, analog, MDIO, crystal circuitry |
| VDD18 | 1.8 V | ±5% | digital I/O (optional 1.8V level) |
| VDD095 | 0.95 V | ±5% | core digital logic |

- The 0.95 V can be generated by an internal or external SWR controlled by the chip through pin 46 (POW_EXT_SWR), so no separate regulator is needed.
- Each power pin needs a decoupling capacitor placed nearby (typically 0.1 µF plus a bulk capacitor), with analog and digital supplies filtered separately.

### 9.2 Power sequencing (critical)

- Strict order: **3.3 V before 1.8 V** — at no point may the 3.3V rail fall below the 1.8V rail, to prevent internal latch-up.
- The 0.95 V is enabled by the SWR after the 3.3V rail is established.
- The ON/OFF switching interval of the SWR must be **> 50 ms**, and the output must fall to 0 V when switched off.
- Power-down follows the reverse order, ensuring no reverse bias occurs.

### 9.3 Reset

- PHYRSTB is the active-low reset pin (Schmitt trigger, with internal pull-up).
- A full reset: hold it low for **at least 10 ms**; after the 0.95V rail rises, waiting **68 ms** before release is recommended.
- During reset all registers return to their defaults and MDIO is not accessible.
- Once reset is released, the internal state machine starts initialising.

### 9.4 Reference clock

- A 25 MHz crystal or external oscillator connects to the XTAL pins and must meet the frequency accuracy and load-capacitance requirements.
- The crystal starts after power-up, and the internal PLL derives the clocks for every speed from it.
- CLKOUT can output 25 MHz (configured by PHYCR2/strap), for use by the external MAC.

### 9.5 Power-up timing parameters (Table 143)

| Symbol | Description | Min | Typ | Max | Unit |
|:---:|------|:---:|:---:|:---:|:---:|
| t1 | 3.3V rise time | 0.5 | — | 10 | ms |
| t2 | 0.95V SWR enable (bypass) | 0 | — | — | ms |
| t3 | 0.95V rise time | 0.5 | — | 5 | ms |
| t4 | ON/OFF interval | 50 | — | — | ms |
| t5 | core logic ready | — | — | 55 | ms |

- Rise time is measured from 0 V to 90% of the target voltage.
- **After t5 (max 55 ms) registers can be accessed over MDC/MDIO** (with no SPI flash present).

### 9.6 Power-up flow summary

1. 3.3V powers up (established within t1).
2. 1.8V comes up after the 3.3V.
3. The SWR is enabled and the 0.95V rises (t3).
4. The crystal starts and the PLL locks.
5. PHYRSTB is released and internal initialisation runs.
6. After t5 MDIO is accessible and configuration begins.

---

## 10. Register map quick reference

### MMD 1

| Address | Name | Address | Name |
|------|------|------|------|
| `0x0000` | Control | `0x0083` | Backoff/Short |
| `0x0001` | Status | `0x0084` | Test Mode |
| `0x0002/3` | identifier | `0x0091/92` | Skew Delay |
| `0x0004` | Speed Ability | `0x0093` | Fast Retrain |
| `0x000b` | Ext Ability | | |
| `0x0015` | 2.5G Ext | | |
| `0x0081/82` | Multi-G / Pair | | |

### MMD 3

`0x0000` Control, `0x0001` Status, `0x0004` Speed, `0x0014/15` EEE, `0x0016` Wake Error.

### MMD 7

`0x0000/01` Control/Status, `0x0010/13` Advert/LP, `0x0016–18` XNP, `0x0020/21` Multi-G, `0x003c–3f` EEE, `0x0040/41` Multi-G2.

### MMD 30

| Address | Name | Address | Name |
|------|------|------|------|
| `0x697a` | SDS Option | `0x7582` | Control 5 |
| `0x6a04` | Control 1 | `0x7587/88/89` | AN (see 8.4) |
| `0x6a21` | MDI Swap (8.4) | `0x758b` | Control 7 |
| `0x7580` | Control 3 | `0x758c/d` | Control 8/9 |
| `0x7581` | Control 4 | | |

### MMD 31 (direct registers)

| Address | Name | Address | Name |
|------|------|------|------|
| `0xa400/02` | FEDCR/FESR | `0xa6d2/d8` | SANAR |
| `0xa40c` | ANER | `0xb54c` | TSSR |
| `0xa40e/10` | NP | `0xbd84` | TSRR |
| `0xa412/14` | GBCR/GANLPAR | `0xd030–46` | LED |
| `0xa430/32/34` | PHYCR/PHYSR | `0xd05c` | INTBCR |
| `0xa468` | PHYSCR | `0xe400–08` | PTP |
| `0xa5b4` | FSS | `0xe410–1a` | clock/time |
| `0xa5ea/f6` | SANAR1 | `0xe420–38` | TAI/Trig |
| `0xa654` | NANRR | `0xe440–4e` | timestamps |
| | | `0xe450/e500` | SyncE/clock input |

### MMD 31 (indirect/RTCT/test/WOL, see chapter 8)

| Address | Name | Address | Name |
|------|------|------|------|
| `0xa422` | RTCT control | `0xc804/42` | test |
| `0xa428` | Giga Lite | `0xbd2c/32` | 1G test |
| `0xa436/38` | indirect window | `0xbf84` | internal |
| `0xa442` | down-speed | `0xd12c/44/46` | internal |
| `0xa46a` | release lock | `0xd800–cc` | WOL |
| `0xa662` | temperature/power saving | | |
| `0xa5d4` | internal parameter | | |
| `0xac46` | INRX | | |
