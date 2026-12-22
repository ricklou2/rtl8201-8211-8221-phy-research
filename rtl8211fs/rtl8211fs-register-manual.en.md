> [**English**](rtl8211fs-register-manual.en.md) · [简体中文](rtl8211fs-register-manual.md) · [繁體中文](rtl8211fs-register-manual.zh-Hant.md)

> [**English**] · [简体中文](rtl8211fs-register-manual.md) · [繁體中文](rtl8211fs-register-manual.zh-Hant.md)

## Contents

1. [Overview and firmware](#1-overview-and-firmware)
2. [Management interface and configuration](#2-management-interface-and-configuration)
3. [UTP standard registers (page 0, 0–15)](#3-utp-standard-registers-page-0-015)
4. [UTP paged private registers (0xa42/0xa43/0xa46/0xd04/0xd08/0xd40)](#4-utp-paged-private-registers)
5. [PTP register group (page 0xe40–0xe44, VS only)](#5-ptp-register-group-page-0xe400xe44-vs-only)
6. [Fibre registers (separate space, 0–15)](#6-fibre-registers-separate-space-015)
7. [SERDES/SGMII registers (0xde1/0xd08/0xdc0)](#7-serdessgmii-registers-0xde10xd080xdc0)
8. [MMD EEE registers (Device 3/7)](#8-mmd-eee-registers-device-37)
9. [Test modes and diagnostics](#9-test-modes-and-diagnostics)
10. [Power-up sequence and reset](#10-power-up-sequence-and-reset)
11. [Register map quick reference](#11-register-map-quick-reference)
12. [Configuration examples (paste-ready)](#12-configuration-examples-paste-ready)

---

## 1. Overview and firmware

### 1.1 What the chip is, and the four part numbers

The RTL8211FS is Realtek's "Precision Transceiver": 48-pin QFN, adding **SGMII, SerDes and fibre mode** on top of the 8211F, with the VS versions adding **PTP (IEEE 1588 hardware timestamping) and SyncE**.

| Part number | Package | Temperature | PTP/SyncE | Notes |
|------|------|------|-----------|------|
| RTL8211FS-CG | 48-pin QFN | commercial | no | standard |
| RTL8211FSI-CG | 48-pin QFN | industrial | no | industrial |
| RTL8211FS-VS-CG | 48-pin QFN | commercial | **yes** | precision time |
| RTL8211FSI-VS-CG | 48-pin QFN | industrial | **yes** | industrial plus precision |

— Suffixes: I = industrial, VS = PTP/SyncE version, CG = green/lead-free.
— Operating modes (CFG_MODE[2:0]): UTP↔RGMII, UTP↔SGMII, SGMII (PHY)↔RGMII (MAC), SGMII (MAC)↔RGMII (PHY), fibre↔RGMII, UTP↔RGMII with media auto-detect, UTP↔fibre media conversion.

### 1.2 Firmware

— **No external firmware or ramcode is required.** Pure hardware PHY: no MCU, no SPI flash, no microcode to download.
— Configuration comes from hardware straps or MDIO register writes, and is lost on power loss.

| Item | Verdict |
|------|------|
| Host-loaded firmware | not required |
| request_firmware | none |
| Internal MCU / DSP | no MCU, state machines only |
| External SPI flash | none |

### 1.3 PHY ID

— The FS has its own PHY ID (the PHYID registers in the datasheet, with model/revision fields); the exact value follows datasheet Rev 1.3, encoded within Realtek's OUI 0x001c scheme.
— Note: the v6.18 mainline driver has no separate EXACT match for the FS; vendors normally supply a dedicated driver, or support arrives in a later kernel.

---

## 2. Management interface and configuration

### 2.1 Clause 22 management frame

| Field | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| Length | 2 | 2 | 5 | 5 | 2 | 16 |
| Read | 01 | 10 | address | address | Z0 | data |
| Write | 01 | 01 | address | address | 10 | data |

### 2.2 Single-level paging

Pages are switched through **reg31 (PAGSR) bit11:0** (an 8-bit page number in practice), with page `0xa42` as the default. For the standard registers 0–15, write 0 or 0xa42 to reg31.

| Page | Purpose |
|------|------|
| 0x00 / 0xa42 | standard registers 0–15; 0xa42 also holds INER (reg18) |
| 0xa43 | PHYCR1/PHYCR2/PHYSR/INSR/PAGSR |
| 0xa46 | PHYSCR |
| 0xd04 | LCR, EEELCR, FLCR (LEDs) |
| 0xd08 | MIICR plus SGMII ANAR/ANARSEL |
| 0xd40 | INTBCR |
| 0xdc0 | SGMII ANLPAR |
| 0xde1 | SERDES INER/INSR |
| 0xe40–0xe44 | PTP (VS only) |

### 2.3 Indirect MMD access

reg13 MACR (Function bit15:14 + DEVAD bit4:0) plus reg14 MAADR reach MMD Device 3/7. Function: 00 = address, 01 = data without auto-increment, 10 = auto-increment on read/write, 11 = write-only auto-increment.

### 2.4 Access types

| Abbreviation | Meaning |
|------|------|
| RO | read only |
| RW | read/write |
| RC | read-cleared |
| LH | latch high |
| SC | self-clearing |
| WO | write only |

---

## 3. UTP standard registers (page 0, 0–15)

### 3.1 Register 0 — BMCR (Table 25)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1 = soft reset, self-clearing |
| 14 | Loopback | RW | 0 | 1 = PCS loopback |
| 13 | Speed[0] | RW | 0 | speed select, low bit |
| 12 | ANE | RW | 1 | 1 = auto-negotiation enabled |
| 11 | PWD | RW | 0 | 1 = power down |
| 10 | Isolate | RW | 0 | 1 = isolate |
| 9 | Restart_AN | RW/SC | 0 | 1 = restart negotiation |
| 8 | Duplex | RW | 0 | 1 = full duplex |
| 7 | Collision Test | RW | 0 | collision test |
| 6 | Speed[1] | RW | 1 | speed select, high bit |
| 5 | Uni-directional enable | RW | 0 | transmit regardless of link |
| 4:0 | RSVD | RO | 00000 | reserved |

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000
```

### 3.2 Register 1 — BMSR (Table 26)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | always 0 |
| 14 | 100TX(full) | RO | 1 | 100TX full duplex capable |
| 13 | 100TX(half) | RO | 1 | 100TX half duplex capable |
| 12 | 10(full) | RO | 1 | 10 full duplex capable |
| 11 | 10(half) | RO | 1 | 10 half duplex capable |
| 10 | 10Base-T2(full) | RO | 0 | always 0 |
| 9 | 10Base-T2(half) | RO | 0 | always 0 |
| 8 | Ext Status | RO | 1 | reg15 supported |
| 7 | Uni-directional ability | RO | 0 | unidirectional capability |
| 6 | Preamble Suppression | RO | 0 | preamble suppression |
| 5 | AN Complete | RO | 0 | negotiation complete |
| 4 | Remote Fault | RC/LH | 0 | remote fault |
| 3 | AN Ability | RO | 1 | negotiation capability |
| 2 | Link Status | RO | 0 | link; read twice to confirm |
| 1 | Jabber Detect | RC/LH | 0 | jabber |
| 0 | Extended Capability | RO | 1 | always 1 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1 (Table 27)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI_MSB | RO | 0x001c | OUI bits 3:18 |

### 3.4 Register 3 — PHYID2 (Table 28)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI bits 19:24 |
| 9:4 | Model Number | RO | — | model number |
| 3:0 | Revision Number | RO | — | revision |

### 3.5 Register 4 — ANAR (Table 29)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | NextPage | RW | 0 | next page |
| 14 | RSVD | RO | 0 | reserved |
| 13 | Remote Fault | RW | 0 | remote fault |
| 12 | RSVD | RO | 0 | reserved |
| 11 | Asymmetric PAUSE | RW | 0 | asymmetric PAUSE |
| 10 | PAUSE | RW | 0 | PAUSE |
| 9 | T4 | RO | 0 | always 0 |
| 8 | 100TX(Full) | RW | 1 | 100TX full duplex |
| 7 | 100TX(Half) | RW | 1 | 100TX half duplex |
| 6 | 10(Full) | RW | 1 | 10 full duplex |
| 5 | 10(Half) | RW | 1 | 10 half duplex |
| 4:0 | Selector Field | RO | 00001 | IEEE 802.3 |

### 3.6 Register 5 — ANLPAR (Table 30)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | link partner Next Page |
| 14 | ACK | RO | 0 | link partner acknowledge |
| 13 | Remote Fault | RO | 0 | link partner remote fault |
| 12 | RSVD | RO | 0 | reserved |
| 11:5 | Technology Ability | RO | 0000000 | link partner abilities |
| 4:0 | Selector Field | RO | 00000 | link partner selector |

### 3.7 Register 6 — ANER (Table 31)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:7 | RSVD | RO | — | reserved |
| 6 | RX NP location ability | RO | 1 | next-page storage location |
| 5 | RX NP location | RO | 1 | 1 = partner next page lands in reg8 |
| 4 | Parallel Detection Fault | RC/LH | 0 | parallel detection fault |
| 3 | LP Next Page Able | RO | 0 | link partner Next Page |
| 2 | Local Next Page Able | RO | 1 | local Next Page |
| 1 | Page Received | RC/LH | 0 | new LCW received |
| 0 | LP AN capable | RO | 0 | link partner negotiation capability |

### 3.8 Register 7 — ANNPTR (Table 32)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | more pages to come |
| 14 | RSVD | RO | 0 | reserved |
| 13 | Message Page | RW | 1 | 1 = message page |
| 12 | Acknowledge 2 | RW | 0 | can comply with the message |
| 11 | Toggle | RO | 0 | toggle |
| 10:0 | Message Field | RW | 0x001 | message contents |

### 3.9 Register 8 — ANNPRR (Table 33)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | partner bit15 |
| 14 | Acknowledge | RO | 0 | partner bit14 |
| 13 | Message Page | RO | 0 | partner bit13 |
| 12 | Acknowledge 2 | RO | 0 | partner bit12 |
| 11 | Toggle | RO | 0 | partner bit11 |
| 10:0 | Message Field | RO | 0x00 | partner bits 10:0 |

### 3.10 Register 9 — GBCR (Table 34)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:13 | Test Mode | RW | 000 | test mode |
| 12 | MS Manual Enable | RW | 0 | manual master/slave |
| 11 | MS Config Value | RW | 0 | 1 = MASTER |
| 10 | Port Type | RW | 0 | 1 = prefer MASTER |
| 9 | 1000T Full Duplex | RW | 1 | 1000T full duplex |
| 8 | RSVD | RW | 0 | reserved |
| 7:0 | RSVD | RO | 0 | reserved |

### 3.11 Register 10 — GBSR (Table 35)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | MS Config Fault | RO/LH | 0 | master/slave fault |
| 14 | MS Resolution | RO | 0 | 1 = MASTER |
| 13 | Local Receiver Status | RO | 0 | local receiver |
| 12 | Remote Receiver Status | RO | 0 | remote receiver |
| 11 | LP 1000T FD | RO | 0 | partner 1000T full duplex |
| 10 | LP 1000T HD | RO | 0 | partner 1000T half duplex |
| 9:8 | RSVD | RO | 00 | reserved |
| 7:0 | Idle Error Count | RO/RC | 0x00 | idle error count |

### 3.12 Register 13 — MACR (Table 36)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00 address, 01 data, 10 auto-increment, 11 write-only auto-increment |
| 13:5 | RSVD | RO | 000000000 | reserved |
| 4:0 | DEVAD | WO | 00000 | MMD device address |

### 3.13 Register 14 — MAADR (Table 37)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | address or data |

### 3.14 Register 15 — GBESR (Table 38)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | 1000X FD | RO | 0 | 1000X full duplex |
| 14 | 1000X HD | RO | 0 | 1000X half duplex |
| 13 | 1000T FD | RO | 1 | 1000T full duplex |
| 12 | 1000T HD | RO | 1 | 1000T half duplex |
| 11:0 | RSVD | RO | 0x000 | reserved |

---

## 4. UTP paged private registers

### 4.1 Page 0xa42 Register 18 — INER (Table 39)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | — | reserved |
| 10 | Jabber Interrupt | RW | 0 | jabber |
| 9 | ALDPS State Change | RW | 0 | ALDPS state |
| 8 | RSVD | RO | 0 | reserved |
| 7 | PME (WOL) | RW | 0 | WOL/PME |
| 6 | RSVD | RO | 0 | reserved |
| 5 | PHY Register Accessible | RW | 1 | register accessible |
| 4 | Link Status Change | RW | 0 | link change |
| 3 | AN Completed | RW | 0 | negotiation complete |
| 2 | Page Received | RW | 0 | page received |
| 1 | RSVD | RO | 0 | reserved |
| 0 | AN Error | RW | 0 | negotiation error |

```bash
mdio eth1 write 0x1f 0x0a42
mdio eth1 read 0x12
mdio eth1 write 0x1f 0x0000
```

### 4.2 Page 0xa43 Register 24 — PHYCR1 (Table 40)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 13 | PHYAD_0 Enable | RW | 1 | respond to address 0 |
| 12 | ALDPS XTAL-OFF | RW | 0 | crystal off in power saving |
| 9 | MDI Manual Enable | RW | 0 | manual MDI |
| 8 | MDI Mode | RW | 1 | 1 = MDI, 0 = MDIX |
| 7 | TX CRS Enable | RW | 0 | assert CRS on transmit |
| 6 | PHYAD Non-zero Detect | RW | 0 | latch a non-zero address |
| 4 | Preamble Check | RW | 1 | check the preamble |
| 3 | Jabber Detection | RW | 1 | jabber detection |
| 2 | ALDPS Enable | RW | 0 | link-down power saving |
| 1 | ALDPS PLL-OFF | RW | 0 | PLL off in power saving |

### 4.3 Page 0xa43 Register 25 — PHYCR2 (Table 41)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 13:12 | CLKOUT SSC Capability | RW | 00 | 11 = CLKOUT with SSC |
| 11 | CLKOUT Frequency | RW | 1 | 1 = 125MHz, 0 = 25MHz |
| 7 | CLKOUT SSC Enable | RW | 0 | CLKOUT spread spectrum |
| 6 | RSVD | RO | 1 | reserved |
| 5 | PHY-mode EEE | RW | 1 | EEE in PHY mode |
| 3 | SYSCLK SSC Enable | RW | 0 | system-clock spread spectrum |
| 1 | RXC Enable | RW | 1 | RXC output |
| 0 | CLKOUT Enable | RW | 1 | CLKOUT output |

### 4.4 Page 0xa43 Register 26 — PHYSR (Table 42)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 14 | ALDPS State | RO | 0 | power-save state |
| 13 | MDI Plug | RO | 0 | cable plugged |
| 12 | NWay Enable | RO | 1 | negotiation enabled |
| 11 | Master Mode | RO | 0 | 1 = master |
| 8 | EEE capability | RO | 0 | EEE at the current speed |
| 7 | Rxflow | RO | 0 | RX flow control |
| 6 | Txflow | RO | 0 | TX flow control |
| 5:4 | Speed | RO | 00 | 10 = 1000, 01 = 100, 00 = 10 |
| 3 | Duplex | RO | 0 | 1 = full duplex |
| 2 | Link (Real Time) | RO | 0 | real-time link |
| 1 | MDI Crossover | RO | 1 | 1 = MDI |
| 0 | Jabber | RO | 0 | real-time jabber |

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x1a
mdio eth1 write 0x1f 0x0000
```

### 4.5 Page 0xa43 Register 29 — INSR (Table 43)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 10 | Jabber | RO/RC | 0 | jabber |
| 9 | ALDPS State Change | RO/RC | 0 | power-save change |
| 7 | PME (WOL) | RO/RC | 0 | WOL event |
| 5 | PHY Register Accessible | RO/RC | 0 | accessible |
| 4 | Link Status Change | RO/RC | 0 | link change |
| 3 | AN Completed | RO/RC | 0 | negotiation complete |
| 2 | Page Received | RO/RC | 0 | LCW received |
| 0 | AN Error | RO/RC | 0 | negotiation error |

### 4.6 Page 0xa43 Register 31 — PAGSR (Table 44)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0000 | reserved |
| 11:0 | PageSel | RW | 0xa42 | page select |

### 4.7 Page 0xa46 Register 20 — PHYSCR (Table 45)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 1 | PHY Special Config Done | RW | 0 | special configuration done |
| others | RSVD | RO | — | reserved |

### 4.8 Page 0xd04 — LED registers (LCR/EEELCR/FLCR)

LCR (reg16, Table 46): bit15 LED_MODE, bits 14/13/11/10 LED2 activity/1000/100/10, bits 9/8/6/5 LED1, bits 4/3/1/0 LED0 — each LED has an ACT bit plus LINK1000/100/10 bits.

EEELCR (reg17, Table 47): bits 3/2/1 enable EEE indication on LED2/1/0, all defaulting to 1.

FLCR (reg18, Table 48, fibre LED): bits 15/13/12/10 are the common-mode and media-select bits for LED2/1/0, with bits 14/11/8 as media select (0 = UTP state, 1 = SERDES state).

```bash
mdio eth1 write 0x1f 0x0d04
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x0000
```

### 4.9 Page 0xd08 Register 21 — MIICR (Table 49)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 6 | RGMII In-band CRS | RW | 0 | in-band CRS |
| others | RSVD | RO | — | reserved |

### 4.10 Page 0xd40 Register 22 — INTBCR (Table 50)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 5 | INTB/PMEB Selection | RW | 0 | 1 = PMEB, 0 = INTB |
| others | RSVD | RO | — | reserved |

---

## 5. PTP register group (page 0xe40–0xe44, VS only)

Only the RTL8211FS-VS / FSI-VS have these. Every PTP register change needs a soft reset (reg0 bit15) before it takes effect.

### 5.1 Page 0xe40 — PTP control and interrupts

**PTP_CTL (reg 0x10, Table 51)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 0 | PTP_Enable | RW | 1 | 1 = PTP enabled; soft reset required after a change |

**PTP_INER (reg 0x11, Table 52)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 3 | Tx Timestamp Interrupt | RW | 0 | TX timestamp ready |
| 2 | Rx Timestamp Interrupt | RW | 0 | RX timestamp ready |
| 1 | TrigGen Interrupt | RW | 0 | trigger generation done |
| 0 | EventCap Interrupt | RW | 0 | event capture ready |

**PTP_INSR (reg 0x12, Table 53)**: bits 3/2/1/0 mirror those interrupts, RO/RC, default 0.

**SYNCE_CTL (reg 0x13, Table 54)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 0 | SyncE Enable | RW | 0 | 1 = SyncE enabled; soft reset required after a change |

### 5.2 Page 0xe41 — clock configuration and local time

**PTP_CLK_CFG (reg 0x10, Table 55)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 6:5 | ptp_clkin_freq_sel | RW | 0 | 00 = 125MHz, 01 = 10MHz, 10 = 25MHz |
| 4 | ptp_clkin_en | RW | 0 | 1 = GPIO0 is the PTP CLKIN |
| 3:1 | ptp_clkadj_mod | RW | 0 | clock-adjust mode, see below |
| 0 | ptp_clkadj_mod_set | RW/SC | 0 | 1 = activate the selected adjust mode |

ptp_clkadj_mod: 000 no function, 001 direct write (write local time), 010 direct read, 011 increment step, 100 decrement step, 101 rate adjustment (two's-complement A2), 110 rate read, 111 rate write.

**Time configuration registers (write local time / adjustment)**

| Register | Address | Field | Description |
|------|:---:|------|------|
| PTP_CFG_NS_LO | 0x11 | ns[15:0] | nanoseconds, low 16 bits |
| PTP_CFG_NS_HI | 0x12 | ns[29:16], bit24 sign | nanoseconds, high bits; bit24=1 for a negative rate |
| PTP_CFG_S_LO | 0x13 | s[15:0] | seconds, low 16 bits |
| PTP_CFG_S_MI | 0x14 | s[31:16] | seconds, middle 16 bits |
| PTP_CFG_S_HI | 0x15 | s[47:32] | seconds, high 16 bits |

### 5.3 Page 0xe42 — TAI application interface and triggers

**PTP_TAI_CFG (reg 0x10, Table 61)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 9:8 | trig_mod_sel | RW | 00 | 00 single rising edge, 01 single falling edge, 10 single pulse, 11 periodic pulse |
| 7 | trig_iflate | RW | 0 | allow an immediate trigger earlier than now |
| 6 | evnt_rf_det | RW | 0 | event capture 0 = rising edge, 1 = falling edge |
| 5 | evnt_overwr_en | RW | 1 | overwrite the event timestamp |
| 4:3 | tai_gpio_num | RW | 00 | GPIO number |
| 2:1 | tai_func_sel | RW | 00 | 00 disabled, 01 trigger, 10 event capture, 11 time read/write |
| 0 | tai_cfg_set | RW/SC | 0 | 1 = activate the TAI configuration |

**PTP_TRIG_CFG (reg 0x11, Table 62)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 13:12 | pulse_dc | RW | 00 | duty cycle: 00 0%, 01 25%, 10 50%, 11 75% |
| 11:10 | pulse_amt_unit | RW | 00 | 00 ns, 01 µs, 10 ms, 11 s |
| 9:0 | pulse_amt | RW | 0 | period or width, must be > 0 |

**PTP_TAI_STA (reg 0x12, Table 63)**: bits 15/14/13/12 report GPIO0 function/enable/notification/error, bits 11–8 report GPIO1.

**TAI timestamps (reg 0x13–0x16)**: TAI_TS_NS_LO/HI and TAI_TS_S_LO/HI, with the same fields as local time.

### 5.4 Page 0xe43 — TX/RX timestamp status

**PTP_TRX_TS_STA (reg 0x10, Table 68/69)**

| Bit | Name | Type | Description |
|:---:|------|:---:|------|
| 15 | txts_sync_rdy | RO | Sync TX timestamp ready |
| 14 | txts_dlyreq_rdy | RO | Delay_Request TX |
| 13 | txts_pdlyreq_rdy | RO | PDelay_Request TX |
| 12 | txts_pdlyrsp_rdy | RO | PDelay_Response TX |
| 11 | rts_sync_rdy | RO | Sync RX |
| 10 | rts_dlyreq_rdy | RO | Delay_Request RX |
| 9 | rts_pdlyreq_rdy | RO | PDelay_Request RX |
| 8 | rts_pdlyrsp_rdy | RO | PDelay_Response RX |
| 4 | trxts_overwr_en | RW | timestamp overwrite enable |
| 3:2 | trxts_msgtype_sel | RW | 00 Sync, 01 Delay_Req, 10 PDelay_Req, 11 PDelay_Rsp |
| 1 | trxts_sel | RW | 0 = Tx, 1 = Rx |
| 0 | trxts_rd | RW/SC | 1 = start a timestamp read |

### 5.5 Page 0xe44 — TX/RX timestamp data

| Register | Address | Field |
|------|:---:|------|
| PTP_TRX_TS_INFO | 0x10 | transspec (bit15:12), msgtype (11:8), ptpver (3:0) |
| PTP_TRX_TS_SH | 0x11 | source port hash (srcash) |
| PTP_TRX_TS_SID | 0x12 | sequence id (seqid) |
| PTP_TRX_TS_NS_LO/HI | 0x13/0x14 | nanoseconds [15:0]/[29:16] |
| PTP_TRX_TS_S_LO/MI/HI | 0x15/0x16/0x17 | seconds [15:0]/[31:16]/[47:32] |

Read sequence: first pick msgtype and Tx/Rx in 0xe43 and write trxts_rd=1, then read info/seqid/ns/s in 0xe44 in order to assemble the full timestamp.

---

## 6. Fibre registers (separate space, 0–15)

Only valid while the MDI is in fibre mode. Addressed independently of the UTP registers.

### 6.1 Fibre BMCR (reg0, Table 83)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | soft reset |
| 14 | Loopback | RW | 0 | loopback |
| 12 | ANE | RW | 0 | 100Base-FX has no negotiation, must be 0 |
| 11 | PWD | RW | 0 | power down |
| 9 | Restart_AN | RW/SC | 0 | restart |
| 8 | Duplex | RW | 0 | duplex |
| 6 | Speed[1] | RW | 1 | speed bit |
| 5 | Uni-directional | RW | 0 | unidirectional transmit |

### 6.2 Fibre BMSR (reg1, Table 84)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 14 | 100Base-FX(Full) | RO | 0 | 100FX full duplex |
| 13 | 100Base-FX(Half) | RO | 0 | 100FX half duplex |
| 8 | Extended Status | RO | 1 | always 1 |
| 5 | AN Complete | RO | 0 | negotiation complete |
| 4 | Remote Fault | RC/LH | 0 | remote fault |
| 3 | AN Ability | RO | 1 | negotiation capability |
| 2 | Link Status | RO | 0 | link |
| 1 | Jabber | RC/LH | 0 | jabber |
| 0 | Extended Capability | RO | 1 | always 1 |

### 6.3 1000Base-X negotiation registers

**1000Base-X ANAR (reg4, Table 85)**: bit15 Next Page; bit13:12 Remote Fault (00 link OK, 01 link failure, 10 off line, 11 AN error); bit8:7 PAUSE (00 none, 01 symmetric, 10 asymmetric, 11 both); bit6 half duplex; bit5 full duplex (default 1).

**1000Base-X ANLPAR (reg5, Table 86)**: bit15 Next Page, bit14 ACK, bit13:12 Remote Fault, bit8:7 PAUSE, bit6 half, bit5 full.

**Fibre ESR (reg 0x0f, Table 87)**: bit15 1000X FD (default 1), bit14 1000X HD (default 0).

---

## 7. SERDES/SGMII registers (0xde1/0xd08/0xdc0)

### 7.1 Page 0xde1 — SERDES interrupts

**SERDES INER (reg 0x11, Table 88)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 7 | Fibre Speed Changed | RW | 0 | speed change |
| 6 | Fibre Duplex Changed | RW | 0 | duplex change |
| 5 | Fibre/SGMII Signal Detection Changed | RW | 0 | signal-detect change |
| 4 | Fibre/SGMII Link Status Change | RW | 0 | link-status change |
| 0 | Fibre/SGMII AN Error | RW | 0 | negotiation error |

**SERDES INSR (reg 0x12, Table 89)**: bits 7/6/5/4/0 mirror those states, RO/RC.

### 7.2 Page 0xd08 — SGMII auto-negotiation

**SGMII ANARSEL (reg 0x14, Table 90)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 11 | En_Select Link Info | RW | 0 | 1 = link information taken from registers |
| 10 | RSVD | RO | 0 | reserved |
| 9:8 | Select Link Info | RW | 00 | 01 = SGMII ANAR |

**SGMII ANAR (reg 0x10, Table 91)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 3 | Link Status | RW | 0 | 1 = link up |
| 2 | Duplex | RW | 0 | 1 = full duplex |
| 1:0 | Speed | RW | 00 | 00 = 10M, 01 = 100M, 10 = 1000M |

### 7.3 Page 0xdc0 — SGMII link partner ability

**SGMII ANLPAR (reg 0x15, Table 92)**

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Link Status | RO | 0 | 1 = link up |
| 12 | Duplex | RO | 0 | 1 = full duplex |
| 11:10 | Speed | RO | 00 | 00 = 10M, 01 = 100M, 10 = 1000M |

---

## 8. MMD EEE registers (Device 3/7)

### 8.1 MMD map (Table 22)

| Device | Offset | Access | Name |
|:---:|:---:|:---:|------|
| 3 | 0x00 | RW | PC1R |
| 3 | 0x01 | RO/LH | PS1R |
| 3 | 0x14 | RO | EEECR |
| 3 | 0x16 | RC | EEEWER |
| 7 | 0x3c | RW | EEEAR |
| 7 | 0x3d | RO | EEELPAR |

### 8.2 MMD3 0x00 — PC1R (Table 77)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 10 | Clock Stop Enable | RW | 0 | 1 = stop RXC on received LPI |

### 8.3 MMD3 0x01 — PS1R (Table 78)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 11 | TX LPI Received | RO/LH | 0 | TX LPI received |
| 10 | RX LPI Received | RO/LH | 0 | RX LPI received |
| 9 | TX LPI Indication | RO | 0 | TX LPI ongoing |
| 8 | RX LPI Indication | RO | 0 | RX LPI ongoing |
| 6 | Clock Stop Capable | RO | 1 | TXC may be stopped |

### 8.4 MMD3 0x14 — EEECR (Table 79)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 2 | 1000Base-T EEE | RO | 1 | 1000T EEE |
| 1 | 100Base-TX EEE | RO | 1 | 100TX EEE |

### 8.5 MMD3 0x16 — EEEWER (Table 80)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | Wake Error Counter | RC | 0 | wake-failure counter |

### 8.6 MMD7 0x3c — EEEAR (Table 81)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 2 | 1000Base-T EEE | RW | 1 | advertise 1000T EEE |
| 1 | 100Base-TX EEE | RW | 1 | advertise 100TX EEE |

### 8.7 MMD7 0x3d — EEELPAR (Table 82)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 2 | LP 1000T EEE | RO | 0 | partner 1000T EEE |
| 1 | LP 100TX EEE | RO | 0 | partner 100TX EEE |

---

## 9. Test modes and diagnostics

### 9.1 Loopback and isolation

— reg0 bit14 Loopback; bit10 Isolate.
— Fibre mode has its own fibre BMCR loopback bit.

### 9.2 Diagnostic counters and status

— reg10 Idle Error Count.
— PHYSR (0xa43): real-time link, speed, duplex, MDI.
— SERDES INSR (0xde1): fibre-side signal, link and speed changes.
— PTP_TRX_TS_STA (0xe43): timestamp readiness per message type.

### 9.3 Full test sequence

1. Read reg2/3 to confirm the identity.
2. Write reg9 bit15:13 to pick a test mode.
3. Measure at the MDI with a scope, or read the reg10 counter.
4. Write reg0 bit15=1 to reset back to defaults.

---

## 10. Power-up sequence and reset

### 10.1 Supplies

— The system provides 3.3V/1A and the on-chip switching regulator generates 1.0V; RGMII IO is 3.3V by default and supports 2.5/1.8/1.5V.

### 10.2 Hardware reset (PHYRSTB)

— Active low, held low for at least 10ms, then at least another 50ms for the internals to settle before registers may be accessed.

### 10.3 Software reset

— reg0 bit15=1 self-clears; PTP, SyncE and clock configuration changes only take effect after a soft reset.

---

## 11. Register map quick reference

### 11.1 UTP standard (page 0)

| Address | Abbreviation | Name |
|------|------|------|
| 0x00 | BMCR | basic control |
| 0x01 | BMSR | basic status |
| 0x02/0x03 | PHYID1/2 | ID |
| 0x04 | ANAR | negotiation advertisement |
| 0x05 | ANLPAR | link partner ability |
| 0x06 | ANER | negotiation expansion |
| 0x07/0x08 | ANNPTR/ANNPRR | next page |
| 0x09 | GBCR | gigabit control |
| 0x0A | GBSR | gigabit status |
| 0x0D/0x0E | MACR/MAADR | MMD indirect |
| 0x0F | GBESR | extended status |

### 11.2 UTP paged

| Page | Address | Name |
|------|------|------|
| 0xa42 | 0x12 | INER |
| 0xa43 | 0x18/0x19/0x1a/0x1d/0x1f | PHYCR1/2, PHYSR, INSR, PAGSR |
| 0xa46 | 0x14 | PHYSCR |
| 0xd04 | 0x10/0x11/0x12 | LCR/EEELCR/FLCR |
| 0xd08 | 0x15 | MIICR |
| 0xd40 | 0x16 | INTBCR |

### 11.3 PTP (VS)

| Page | Contents |
|------|------|
| 0xe40 | PTP_CTL/INER/INSR/SYNCE_CTL |
| 0xe41 | CLK_CFG plus time configuration |
| 0xe42 | TAI_CFG/TRIG_CFG/TAI_STA plus TAI timestamps |
| 0xe43 | TRX_TS_STA |
| 0xe44 | TRX_TS INFO/SH/SID/NS/S |

### 11.4 Fibre / SERDES

| Space | Address | Name |
|------|------|------|
| Fibre | 0/1/4/5/0x0f | BMCR/BMSR/ANAR/ANLPAR/ESR |
| 0xde1 | 0x11/0x12 | SERDES INER/INSR |
| 0xd08 | 0x10/0x14 | SGMII ANAR/ANARSEL |
| 0xdc0 | 0x15 | SGMII ANLPAR |

---

## 12. Configuration examples (paste-ready)

### 12.1 Confirm the identity

```bash
mdio eth1 read 0x02
mdio eth1 read 0x03
```

### 12.2 Auto-negotiation (advertise everything)

```bash
mdio eth1 write 0x04 0x00e1
mdio eth1 write 0x09 0x0200
mdio eth1 write 0x00 0x1300
mdio eth1 read 0x01
```

### 12.3 Force 100M full duplex

```bash
mdio eth1 write 0x00 0x2100
```

### 12.4 Enable PTP (VS)

```bash
mdio eth1 write 0x1f 0x0e40
mdio eth1 write 0x10 0x0001    # PTP_Enable
mdio eth1 write 0x1f 0x0000
mdio eth1 write 0x00 0x8000    # soft reset to apply
```

### 12.5 Read a received Sync timestamp

```bash
mdio eth1 write 0x1f 0x0e43
mdio eth1 write 0x10 0x0002    # Rx + Sync
mdio eth1 write 0x10 0x0003    # trxts_rd=1
mdio eth1 write 0x1f 0x0e44
mdio eth1 read 0x13            # ns low
mdio eth1 read 0x15            # s low
mdio eth1 write 0x1f 0x0000
```

### 12.6 Soft reset

```bash
mdio eth1 write 0x00 0x8000
```
