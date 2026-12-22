> [**English**](rtl8211f-register-manual.en.md) · [简体中文](rtl8211f-register-manual.md) · [繁體中文](rtl8211f-register-manual.zh-Hant.md)

> [**English**] · [简体中文](rtl8211f-register-manual.md) · [繁體中文](rtl8211f-register-manual.zh-Hant.md)

## Contents

1. [Overview and firmware](#1-overview-and-firmware)
2. [Management interface and configuration](#2-management-interface-and-configuration)
3. [Page 0 standard registers (0–15)](#3-page-0-standard-registers-015)
4. [Page 0xa42 / 0xa43 core private registers](#4-page-0xa42--0xa43-core-private-registers)
5. [Other paged registers (0xa46 / 0xd04 / 0xd08 / 0xd40)](#5-other-paged-registers-0xa46--0xd04--0xd08--0xd40)
6. [WOL register group (driver 0xd8a / 0xd8c, no public bit table)](#6-wol-register-group-driver-0xd8a--0xd8c-no-public-bit-table)
7. [MMD EEE registers (Device 3/7)](#7-mmd-eee-registers-device-37)
8. [Test modes and diagnostics](#8-test-modes-and-diagnostics)
9. [Power-up sequence and reset](#9-power-up-sequence-and-reset)
10. [Register map quick reference](#10-register-map-quick-reference)
11. [Configuration examples (paste-ready)](#11-configuration-examples-paste-ready)

---

## 1. Overview and firmware

### 1.1 What the chip is, and its variants

The RTL8211F is Realtek's gigabit PHY in 55nm, 40-pin QFN, with 10/100/1000M, RGMII, auto-negotiation, auto-MDIX, EEE, WOL and interrupts.

| Part number | Supply | Temperature | Notes |
|------|----------|------|------|
| RTL8211F-CG | on-chip switching regulator | commercial | standard |
| RTL8211FD-CG | LDO linear supply | commercial | low noise |
| RTL8211FI-CG | switching regulator | industrial | industrial |
| RTL8211FDI-CG | LDO | industrial | industrial, low noise |
| RTL8211F-VD | — | commercial | separate PHY ID, **no PHYCR2** |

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

| Part number | reg2 | reg3 | Concatenated |
|------|------|------|------|
| F/FD/FI/FDI | `0x001c` | `0xc916` | **`0x001cc916`** |
| F-VD | `0x001c` | `0xc878` | **`0x001cc878`** |

Inside reg3 (916): bit15:10 OUI_LSB=`110010`, bit9:4 Model=`010001`, bit3:0 Revision=`0110`.

— Mainline driver: `PHY_ID_MATCH_EXACT(0x001cc916)` and `PHY_ID_MATCH_EXACT(0x001cc878)`.
— F-VD: `priv->has_phycr2 = !(phy_id == 0x001cc878)` — F-VD has no PHYCR2, so the driver guards with `if (!priv->has_phycr2) return;`.

---

## 2. Management interface and configuration

### 2.1 Clause 22 management frame

| Field | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| Length | 2 | 2 | 5 | 5 | 2 | 16 |
| Read | 01 | 10 | address | address | Z0 | data |
| Write | 01 | 01 | address | address | 10 | data |

### 2.2 Single-level paging (important)

This chip switches pages through **reg31 (PAGSR) bit11:0** (effectively an 8-bit page number), with page `0xa42` as the default. For the IEEE standard registers 0–15, write 0 or 0xa42 to reg31.

The main pages in the datasheet register map:

| Page | Purpose |
|------|------|
| 0x00 / 0xa42 | standard registers 0–15; 0xa42 also holds INER (reg18) |
| 0xa43 | PHYCR1/PHYCR2/PHYSR/INSR/PAGSR |
| 0xa46 | PHYSCR |
| 0xd04 | LCR, EEELCR (LEDs) |
| 0xd08 | MIICR (also holds the driver's TXCR/RXCR, the RGMII delays) |
| 0xd40 | INTBCR |
| 0xd8a / 0xd8c | WOL event / physical address (driver use, no public bit table) |

To switch: write reg31 with the target page, then read/write registers in that page; write 0xa42 or 0 back when done.

### 2.3 Indirect MMD access

— reg13 MACR (Function bit15:14 + DEVAD bit4:0) plus reg14 MAADR (16 bits) reach the EEE registers of MMD Device 3/7.
— Function: 00 = address, 01 = data without auto-increment, 10 = data with read/write auto-increment, 11 = data with write-only auto-increment.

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

## 3. Page 0 standard registers (0–15)

### 3.1 Register 0 — BMCR (Table 22)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1 = PHY soft reset, reg0/1 return to defaults; self-clearing |
| 14 | Loopback | RW | 0 | 1 = PCS loopback (RGMII TX routed to RX), 0 = off |
| 13 | Speed[0] | RW | 0 | speed select, low bit; used with bit6 in forced mode |
| 12 | ANE | RW | 1 | 1 = auto-negotiation enabled, 0 = off |
| 11 | PWD | RW | 0 | 1 = power down (only the management interface and logic run), 0 = normal |
| 10 | Isolate | RW | 0 | 1 = isolate RGMII (MDC/MDIO still alive), 0 = normal |
| 9 | Restart_AN | RW/SC | 0 | 1 = restart negotiation, 0 = normal |
| 8 | Duplex | RW | 0 | 1 = full duplex, 0 = half duplex; only effective in forced mode |
| 7 | Collision Test | RW | 0 | 1 = collision test, 0 = normal |
| 6 | Speed[1] | RW | 1 | speed select, high bit |
| 5 | Uni-directional enable | RW | 0 | 1 = allow transmitting with no link, 0 = only transmit when the link is up |
| 4:0 | RSVD | RO | 00000 | reserved |

Forced speed (bit6/13): 11/10 reserved, 01 = 100M, 00 = 10M.

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000
```

### 3.2 Register 1 — BMSR (Table 23)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | not supported, always 0 |
| 14 | 100Base-TX(full) | RO | 1 | 1 = 100TX full duplex capable |
| 13 | 100Base-TX(half) | RO | 1 | 1 = 100TX half duplex capable |
| 12 | 10Base-T(full) | RO | 1 | 1 = 10 full duplex capable |
| 11 | 10Base-T(half) | RO | 1 | 1 = 10 half duplex capable |
| 10 | 10Base-T2(full) | RO | 0 | not supported, always 0 |
| 9 | 10Base-T2(half) | RO | 0 | not supported, always 0 |
| 8 | 1000Base-T Ext Status | RO | 1 | 1 = reg15 extended status supported, always 1 |
| 7 | Uni-directional ability | RO | 0 | unidirectional capability |
| 6 | Preamble Suppression | RO | 0 | 0 = preamble-suppressed frames not accepted by default |
| 5 | Auto-Negotiation Complete | RO | 0 | 1 = negotiation complete (reg5/6/8 valid), 0 = not complete |
| 4 | Remote Fault | RC/LH | 0 | 1 = remote fault (cleared on read/reset), 0 = none |
| 3 | Auto-Negotiation Ability | RO | 1 | 1 = auto-negotiation capable |
| 2 | Link Status | RO | 0 | 1 = link up, 0 = down; read twice to confirm the current state |
| 1 | Jabber Detect | RC/LH | 0 | 1 = jabber detected, 0 = none |
| 0 | Extended Capability | RO | 1 | 1 = extended registers available, always 1 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1 (Table 24)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI_MSB | RO | 0x001c | OUI bits 3:18, Realtek OUI = 0x001cc732 |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2 (Table 25)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI bits 19:24 |
| 9:4 | Model Number | RO | 010001 | model number |
| 3:0 | Revision Number | RO | 0110 | revision |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR (Table 26)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | NextPage | RW | 0 | 1 = an extra next page is needed, 0 = not needed |
| 14 | RSVD | RO | 0 | reserved |
| 13 | Remote Fault | RW | 0 | 1 = set Remote Fault, 0 = clear |
| 12 | RSVD | RO | 0 | reserved |
| 11 | Asymmetric PAUSE | RW | 0 | 1 = asymmetric PAUSE supported |
| 10 | PAUSE | RW | 0 | 1 = PAUSE frames supported |
| 9 | 100Base-T4 | RO | 0 | always 0 |
| 8 | 100Base-TX(Full) | RW | 1 | 1 = advertise 100TX full duplex |
| 7 | 100Base-TX(Half) | RW | 1 | 1 = advertise 100TX half duplex |
| 6 | 10Base-T(Full) | RW | 1 | 1 = advertise 10 full duplex |
| 5 | 10Base-T(Half) | RW | 1 | 1 = advertise 10 half duplex |
| 4:0 | Selector Field | RO | 00001 | 00001 = IEEE 802.3 |

```bash
mdio eth1 read 0x04
```

### 3.6 Register 5 — ANLPAR (Table 27)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | link partner Next Page |
| 14 | ACK | RO | 0 | link partner acknowledge |
| 13 | Remote Fault | RO | 0 | link partner remote fault |
| 12 | RSVD | RO | 0 | reserved |
| 11:5 | Technology Ability Field | RO | 0000000 | link partner abilities, bits 11:5 |
| 4:0 | Selector Field | RO | 00000 | link partner selector |

Note: reg5 is only valid after reg1 bit5 reports negotiation complete.

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER (Table 28)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:7 | RSVD | RO | — | reserved |
| 6 | RX NP location ability | RO | 1 | 1 = the next-page storage location is given by bit6:5 |
| 5 | RX NP location | RO | 1 | 1 = partner next page lands in reg8, 0 = in reg5 |
| 4 | Parallel Detection Fault | RC/LH | 0 | 1 = parallel detection fault, 0 = none |
| 3 | Link Partner Next Page Able | RO | 0 | 1 = link partner supports Next Page |
| 2 | Local Next Page Able | RO | 1 | this side supports Next Page (always 1) |
| 1 | Page Received | RC/LH | 0 | 1 = a new LCW was received, 0 = none |
| 0 | Link Partner AN capable | RO | 0 | 1 = link partner supports negotiation |

```bash
mdio eth1 read 0x06
```

### 3.8 Register 7 — ANNPTR (Table 29)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 1 = more pages to send, 0 = none |
| 14 | RSVD | RO | 0 | reserved |
| 13 | Message Page | RW | 1 | 1 = message page, 0 = unformatted page |
| 12 | Acknowledge 2 | RW | 0 | 1 = this side can comply, 0 = cannot |
| 11 | Toggle | RO | 0 | toggle bit |
| 10:0 | Message/Unformatted Field | RW | 0x001 | message or unformatted contents |

```bash
mdio eth1 read 0x07
```

### 3.9 Register 8 — ANNPRR (Table 30)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | link partner LCW bit15 |
| 14 | Acknowledge | RO | 0 | link partner LCW bit14 |
| 13 | Message Page | RO | 0 | link partner LCW bit13 |
| 12 | Acknowledge 2 | RO | 0 | link partner LCW bit12 |
| 11 | Toggle | RO | 0 | link partner LCW bit11 |
| 10:0 | Message/Unformatted Field | RO | 0x00 | link partner LCW bits 10:0 |

```bash
mdio eth1 read 0x08
```

### 3.10 Register 9 — GBCR (Table 31)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:13 | Test Mode | RW | 000 | test mode, see below |
| 12 | MASTER/SLAVE Manual Enable | RW | 0 | 1 = manual master/slave, 0 = automatic |
| 11 | MASTER/SLAVE Config Value | RW | 0 | 1 = manual MASTER, 0 = manual SLAVE |
| 10 | Port Type | RW | 0 | 1 = prefer multiport (MASTER), 0 = single port (SLAVE) |
| 9 | 1000Base-T Full Duplex | RW | 1 | 1 = advertise 1000T full duplex |
| 8 | RSVD | RW | 0 | reserved |
| 7:0 | RSVD | RO | 0 | reserved |

Test mode: 000 normal; 001 test 1 TX jitter; 010 test 2 TX jitter (MASTER); 011 test 3 TX jitter (SLAVE); 100 test 4 TX distortion; 101/110/111 reserved.

```bash
mdio eth1 read 0x09
```

### 3.11 Register 10 — GBSR (Table 32)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | MASTER/SLAVE Config Fault | RO/LH | 0 | 1 = master/slave configuration fault, 0 = none |
| 14 | MASTER/SLAVE Config Resolution | RO | 0 | 1 = this side resolved as MASTER, 0 = SLAVE |
| 13 | Local Receiver Status | RO | 0 | 1 = local receiver OK, 0 = not OK |
| 12 | Remote Receiver Status | RO | 0 | 1 = remote receiver OK, 0 = not OK |
| 11 | LP 1000Base-T FD Capability | RO | 0 | 1 = link partner supports 1000T full duplex |
| 10 | LP 1000Base-T HD Capability | RO | 0 | 1 = link partner supports 1000T half duplex |
| 9:8 | RSVD | RO | 00 | reserved |
| 7:0 | Idle Error Count | RO/RC | 0x00 | idle error count, stops at 0xff |

```bash
mdio eth1 read 0x0a
```

### 3.12 Register 13 — MACR (Table 33)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00 address, 01 data without auto-increment, 10 read/write auto-increment, 11 write-only auto-increment |
| 13:5 | RSVD | RO | 000000000 | reserved |
| 4:0 | DEVAD | WO | 00000 | MMD device address |

### 3.13 Register 14 — MAADR (Table 34)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | in address mode the MMD address, in data mode the data read or written |

### 3.14 Register 15 — GBESR (Table 35)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | 1000Base-X FD | RO | 0 | 1 = 1000X full duplex capable |
| 14 | 1000Base-X HD | RO | 0 | 1 = 1000X half duplex capable |
| 13 | 1000Base-T FD | RO | 1 | 1 = 1000T full duplex capable |
| 12 | 1000Base-T HD | RO | 1 | 1 = 1000T half duplex capable |
| 11:0 | RSVD | RO | 0x000 | reserved |

---

## 4. Page 0xa42 / 0xa43 core private registers

### 4.1 Page 0xa42 Register 18 — INER (Interrupt Enable, Table 36)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | — | reserved |
| 10 | Jabber Interrupt | RW | 0 | 1 = jabber interrupt enabled, 0 = masked |
| 9 | ALDPS State Change Interrupt | RW | 0 | 1 = ALDPS state-change interrupt enabled, 0 = masked |
| 8 | RSVD | RO | 0 | reserved |
| 7 | PME (Power Management Event of WOL) | RW | 0 | 1 = WOL/PME interrupt enabled, 0 = masked |
| 6 | RSVD | RO | 0 | reserved |
| 5 | PHY Register Accessible Interrupt | RW | 1 | 1 = PHY-register-accessible interrupt enabled, 0 = masked |
| 4 | Link Status Change Interrupt | RW | 0 | 1 = link-change interrupt enabled, 0 = masked |
| 3 | Auto-Negotiation Completed Interrupt | RW | 0 | 1 = negotiation-complete interrupt enabled, 0 = masked |
| 2 | Page Received Interrupt | RW | 0 | 1 = page-received interrupt enabled, 0 = masked |
| 1 | RSVD | RO | 0 | reserved |
| 0 | Auto-Negotiation Error Interrupt | RW | 0 | 1 = negotiation-error interrupt enabled, 0 = masked |

Note: the matching bits in reg29 (INSR) always reflect interrupt activity; INER only masks events on the INTB pin.

```bash
mdio eth1 write 0x1f 0x0a42
mdio eth1 read 0x12
mdio eth1 write 0x1f 0x0000
```

### 4.2 Page 0xa43 Register 24 — PHYCR1 (PHY Specific Control 1, Table 37)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 24:14 | RSVD | RO | — | reserved |
| 13 | PHYAD_0 Enable | RW | 1 | 1 = respond to address 0 (broadcast), MDC/MDIO answered |
| 12 | ALDPS XTAL-OFF Enable | RW | 0 | 1 = turn the crystal off in ALDPS (effective with bit2=1), 0 = keep it on |
| 11:10 | RSVD | RO | 00 | reserved |
| 9 | MDI Mode Manual Configuration Enable | RW | 0 | 1 = manual MDI configuration, 0 = automatic |
| 8 | MDI Mode | RW | 1 | 1 = MDI, 0 = MDIX (effective with bit9=1) |
| 7 | TX CRS Enable | RW | 0 | 1 = assert CRS while transmitting, 0 = never assert |
| 6 | PHYAD Non-zero Detect | RW | 0 | 1 = address 0 latches the first non-zero PHYAD, 0 = no latch |
| 5 | RSVD | RO | 0 | reserved |
| 4 | Preamble Check Enable | RW | 1 | 1 = check the preamble on MDC/MDIO, 0 = do not |
| 3 | Jabber Detection Enable | RW | 1 | 1 = jabber detection enabled, 0 = off |
| 2 | ALDPS Enable | RW | 0 | 1 = Link Down Power Saving enabled, 0 = off |
| 1 | ALDPS PLL-OFF Enable | RW | 0 | 1 = turn the PLL off in ALDPS (with bit2=1), 0 = keep it on |
| 0 | RSVD | RO | 0 | reserved |

To disable auto-crossover and pin MDI/MDIX: write bit9=1 with bit8=1 (MDI) or 0 (MDIX), then write reg0 bit15=1 for a PHY reset.

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x18
mdio eth1 write 0x1f 0x0000
```

### 4.3 Page 0xa43 Register 25 — PHYCR2 (PHY Specific Control 2, Table 38)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 25:14 | RSVD | RO | — | reserved |
| 13:12 | CLKOUT SSC Capability Select | RW | 00 | 00 = plain CLKOUT, 11 = CLKOUT with SSC, others reserved |
| 11 | CLKOUT Frequency Select | RW | 1 | 1 = 125MHz, 0 = 25MHz |
| 10:8 | RSVD | RO | 000 | reserved |
| 7 | CLKOUT SSC Enable | RW | 0 | 1 = spread-spectrum CLKOUT enabled, 0 = off |
| 6 | RSVD | RO | 1 | reserved |
| 5 | PHY-mode EEE Enable | RW | 1 | 1 = EEE enabled in PHY mode, 0 = off |
| 4 | RSVD | RO | 0 | reserved |
| 3 | SYSCLK SSC Enable | RW | 0 | 1 = system-clock SSC enabled, 0 = off |
| 2 | RSVD | RO | 0 | reserved |
| 1 | RXC Enable | RW | 1 | 1 = RXC clock output enabled, 0 = off |
| 0 | CLKOUT Enable | RW | 1 | 1 = CLKOUT output enabled, 0 = off |

Note: issue a PHY reset (reg0 bit15=1) after changing these bits. F-VD has no such register.

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x19
mdio eth1 write 0x1f 0x0000
```

### 4.4 Page 0xa43 Register 26 — PHYSR (PHY Specific Status, Table 39)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | RSVD | RO | 0 | reserved |
| 14 | ALDPS State | RO | 0 | 1 = in Link Down power saving (reflected after 3 seconds), 0 = not entered |
| 13 | MDI Plug | RO | 0 | 1 = cable plugged in, 0 = not plugged |
| 12 | NWay Enable | RO | 1 | 1 = auto-negotiation enabled, 0 = off |
| 11 | Master Mode | RO | 0 | 1 = master in master/slave mode, 0 = slave |
| 10:9 | RSVD | RO | 00 | reserved |
| 8 | EEE capability | RO | 0 | 1 = both sides support EEE at the current speed, 0 = no |
| 7 | Rxflow Enable | RO | 0 | 1 = RX flow control enabled, 0 = off |
| 6 | Txflow Enable | RO | 0 | 1 = TX flow control enabled, 0 = off |
| 5:4 | Speed | RO | 00 | 11 = reserved, 10 = 1000M, 01 = 100M, 00 = 10M |
| 3 | Duplex | RO | 0 | 1 = full duplex, 0 = half duplex |
| 2 | Link (Real Time) | RO | 0 | 1 = link OK in real time, 0 = not OK |
| 1 | MDI Crossover Status | RO | 1 | 1 = MDI, 0 = MDI crossover |
| 0 | Jabber (Real Time) | RO | 0 | 1 = jabber in real time, 0 = none |

Note: bit11 is only valid in gigabit mode; at 10M, bit8 indicates the device's EEE capability.

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x1a
mdio eth1 write 0x1f 0x0000
```

### 4.5 Page 0xa43 Register 29 — INSR (Interrupt Status, Table 40)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | 00000 | reserved |
| 10 | Jabber | RO/RC | 0 | 1 = jabber detected, 0 = none |
| 9 | ALDPS State Change | RO/RC | 0 | 1 = ALDPS state changed, 0 = unchanged |
| 8 | RSVD | RO | 0 | reserved |
| 7 | PME (WOL Event) | RO/RC | 0 | 1 = a WOL event occurred, 0 = none |
| 6 | RSVD | RO | 0 | reserved |
| 5 | PHY Register Accessible | RO/RC | 0 | 1 = reachable over MDC/MDIO, 0 = not |
| 4 | Link Status Change | RO/RC | 0 | 1 = link changed, 0 = unchanged |
| 3 | Auto-Negotiation Completed | RO/RC | 0 | 1 = negotiation complete, 0 = not complete |
| 2 | Page Received | RO/RC | 0 | 1 = a new LCW was received, 0 = none |
| 1 | RSVD | RO | 0 | reserved |
| 0 | Auto-Negotiation Error | RO/RC | 0 | 1 = negotiation error, 0 = none |

```bash
mdio eth1 write 0x1f 0x0a43
mdio eth1 read 0x1d
mdio eth1 write 0x1f 0x0000
```

### 4.6 Page 0xa43 Register 31 — PAGSR (Page Select, Table 41)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0000 | reserved |
| 11:0 | PageSel | RW | 0xa42 | page select (hex) |

---

## 5. Other paged registers (0xa46 / 0xd04 / 0xd08 / 0xd40)

### 5.1 Page 0xa46 Register 20 — PHYSCR (PHY Special Config, Table 42)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 20:2 | RSVD | RO | — | reserved |
| 1 | PHY Special Config Done | RW | 0 | 1 = special PHY parameter configuration done, 0 = not done |
| 0 | RSVD | RO | 0 | reserved |

```bash
mdio eth1 write 0x1f 0x0a46
mdio eth1 read 0x14
mdio eth1 write 0x1f 0x0000
```

### 5.2 Page 0xd04 Register 16 — LCR (LED Control, Table 43)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | LED_MODE | RW | 0 | 0 = LED mode A, 1 = LED mode B |
| 14 | LED2_ACT | RW | 1 | 1 = LED2 shows activity, 0 = off |
| 13 | LED2_LINK_1000 | RW | 1 | 1 = LED2 shows 1000M, 0 = off |
| 12 | RSVD | RO | 0 | reserved |
| 11 | LED2_LINK_100 | RW | 0 | 1 = LED2 shows 100M, 0 = off |
| 10 | LED2_LINK_10 | RW | 0 | 1 = LED2 shows 10M, 0 = off |
| 9 | LED1_ACT | RW | 1 | 1 = LED1 shows activity, 0 = off |
| 8 | LED1_LINK_1000 | RW | 0 | 1 = LED1 shows 1000M, 0 = off |
| 7 | RSVD | RO | 0 | reserved |
| 6 | LED1_LINK_100 | RW | 1 | 1 = LED1 shows 100M, 0 = off |
| 5 | LED1_LINK_10 | RW | 0 | 1 = LED1 shows 10M, 0 = off |
| 4 | LED0_ACT | RW | 1 | 1 = LED0 shows activity, 0 = off |
| 3 | LED0_LINK_1000 | RW | 0 | 1 = LED0 shows 1000M, 0 = off |
| 2 | RSVD | RO | 0 | reserved |
| 1 | LED0_LINK_100 | RW | 1 | 1 = LED0 shows 100M, 0 = off |
| 0 | LED0_LINK_10 | RW | 1 | 1 = LED0 shows 10M, 0 = off |

```bash
mdio eth1 write 0x1f 0x0d04
mdio eth1 read 0x10
mdio eth1 write 0x1f 0x0000
```

### 5.3 Page 0xd04 Register 17 — EEELCR (EEE LED Control, Table 44)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 17:4 | RSVD | RO | — | reserved |
| 3 | LED2 EEE Enable | RW | 1 | 1 = LED2 indicates EEE, 0 = off |
| 2 | LED1 EEE Enable | RW | 1 | 1 = LED1 indicates EEE, 0 = off |
| 1 | LED0 EEE Enable | RW | 1 | 1 = LED0 indicates EEE, 0 = off |
| 0 | RSVD | RO | 0 | reserved |

### 5.4 Page 0xd08 Register 21 — MIICR (MII Control, Table 45)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 21:7 | RSVD | RO | — | reserved |
| 6 | RGMII In-band CRS Enable | RW | 0 | 1 = in-band CRS on the RGMII RX flow, 0 = off |
| 5:0 | RSVD | RO | 000000 | reserved |

**RGMII delay (driver, same page 0xd08):**
— TXCR = reg17 (0x11), bit8 `TX_DELAY`: 1 = 2ns internal TX delay, 0 = no delay.
— RXCR = reg21 (0x15), bit3 `RX_DELAY`: 1 = internal RX delay, 0 = no delay.

```bash
mdio eth1 write 0x1f 0x0d08
mdio eth1 read 0x15
mdio eth1 write 0x1f 0x0000
```

### 5.5 Page 0xd40 Register 22 — INTBCR (INTB Pin Control, Table 46)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 22:6 | RSVD | RO | — | reserved |
| 5 | INTB/PMEB Selection | RW | 0 | 1 = pin 31 is PMEB, 0 = it is INTB |
| 4:0 | RSVD | RO | 00000 | reserved |

```bash
mdio eth1 write 0x1f 0x0d40
mdio eth1 read 0x16
mdio eth1 write 0x1f 0x0000
```

---

## 6. WOL register group (driver 0xd8a / 0xd8c, no public bit table)

The public datasheet register chapters do not list these two pages, so everything below comes from the mainline driver's `realtek_main.c` macros and `rtl8211f_set_wol()`; no bits are guessed.

### 6.1 Page 0xd8a — WOL events and reset

| Register | Bit | Name | Description |
|:---:|:---:|------|------|
| 16 (0x10) | 12 | WOL_EVENT_MAGIC | 1 = Magic Packet matching enabled, 0 = off |
| 17 (0x11) | 15 | WOL_RG_RSTB | 1 = release WOL reset, 0 = WOL held in reset |
| 17 (0x11) | 12:0 | WOL_RMSQ | maximum packet length, the driver writes `0x1fff` |

### 6.2 Page 0xd8c — physical address (Magic Packet target MAC)

| Register | Name | Contents |
|:---:|------|------|
| 16 (0x10) | PHYSICAL_ADDR_WORD0 | MAC[1]:MAC[0] |
| 17 (0x11) | PHYSICAL_ADDR_WORD1 | MAC[3]:MAC[2] |
| 18 (0x12) | PHYSICAL_ADDR_WORD2 | MAC[5]:MAC[4] |

### 6.3 Driver sequence (Magic Packet)

1. Switch to page 0xd8c and write reg16/17/18 with the three words of the local MAC.
2. Switch to page 0xd8a and write reg16 = BIT(12) to enable magic matching.
3. Write reg17 = 0x1fff (maximum packet length plus bit15 releasing the WOL reset).
4. To disable: write reg16 = 0 and clear reg17 bit15 to put WOL back into reset.

---

## 7. MMD EEE registers (Device 3/7)

### 7.1 MMD map (Table 21)

| Device | Offset | Access | Name |
|:---:|:---:|:---:|------|
| 3 | 0x00 | RW | PC1R (PCS Control 1) |
| 3 | 0x01 | RO/LH | PS1R (PCS Status 1) |
| 3 | 0x14 | RO | EEECR (EEE Capability) |
| 3 | 0x16 | RC | EEEWER (EEE Wake Error) |
| 7 | 0x3c | RW | EEEAR (EEE Advertisement) |
| 7 | 0x3d | RO | EEELPAR (EEE Link Partner Ability) |

### 7.2 MMD3 0x00 — PC1R (Table 47)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RW | 0 | reserved |
| 10 | Clock Stop Enable | RW | 0 | 1 = the PHY stops RXC on LPI, 0 = RXC may not stop |
| 9:0 | RSVD | RW | 0 | reserved |

### 7.3 MMD3 0x01 — PS1R (Table 48)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0 | reserved |
| 11 | TX LPI Received | RO/LH | 0 | 1 = the TX PCS received LPI, 0 = not received |
| 10 | RX LPI Received | RO/LH | 0 | 1 = the RX PCS received LPI, 0 = not received |
| 9 | TX LPI Indication | RO | 0 | 1 = the TX PCS is receiving LPI, 0 = no |
| 8 | RX LPI Indication | RO | 0 | 1 = the RX PCS is receiving LPI, 0 = no |
| 7 | RSVD | RO | 0 | reserved |
| 6 | Clock Stop Capable | RO | 1 | 1 = the MAC may stop TXC in LPI, 0 = may not stop |
| 5:0 | RSVD | RO | 0 | reserved |

### 7.4 MMD3 0x14 — EEECR (Table 49)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RO | 0 | reserved |
| 2 | 1000Base-T EEE | RO | 1 | 1 = 1000T EEE supported |
| 1 | 100Base-TX EEE | RO | 1 | 1 = 100TX EEE supported |
| 0 | RSVD | RO | 0 | reserved |

### 7.5 MMD3 0x16 — EEEWER (Table 50)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | EEE Wake Error Counter | RC | 0 | counts wake failures, incremented when the PHY cannot finish the normal wake sequence in time |

### 7.6 MMD7 0x3c — EEEAR (Table 51)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RW | 0 | reserved |
| 2 | 1000Base-T EEE | RW | 1 | 1 = advertise 1000T EEE |
| 1 | 100Base-TX EEE | RW | 1 | 1 = advertise 100TX EEE |
| 0 | RSVD | RW | 0 | reserved |

### 7.7 MMD7 0x3d — EEELPAR (Table 52)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | reserved |
| 1 | LP 1000Base-T EEE | RO | 0 | 1 = link partner supports 1000T EEE |
| 0 | LP 100Base-TX EEE | RO | 0 | 1 = link partner supports 100TX EEE |

---

## 8. Test modes and diagnostics

### 8.1 Loopback

— reg0 bit14 Loopback: PCS/RGMII-side loopback.
— reg0 bit10 Isolate: isolates RGMII while keeping MDC/MDIO alive.

### 8.2 Diagnostic counters

— reg10 Idle Error Count: gigabit idle errors.
— reg26 PHYSR: real-time link, speed, duplex, MDI plug and receiver status.
— reg29 INSR: latched interrupt events.

### 8.3 Full test sequence

1. Read reg2/3 to confirm the identity.
2. Write reg9 bit15:13 to pick a test mode (for example 100 = TX distortion).
3. Measure the waveform at the MDI with a scope, or send test frames and read the reg10 counter.
4. Write reg0 bit15=1 to soft-reset back to defaults when done.

### 8.4 Forced-100M with negotiation off quirk

The driver's `rtl8211_config_aneg` writes reg23=0x2138 and reg14=0x0260 for 100M with negotiation off; otherwise reg23=0x2108 and reg14=0 (a vendor quirk, with no further explanation available).

---

## 9. Power-up sequence and reset

### 9.1 Supplies and regulators

— The system provides 3.3V/1A; the 1.0V core comes from the on-chip switching regulator (8211F/I) or LDO (8211FD/I), and REG_OUT/LDO_OUT only feed DVDD10/AVDD10, never external loads.
— RGMII IO is 3.3V by default and supports 2.5/1.8/1.5V for lower EMI.

### 9.2 Hardware reset (PHYRSTB)

— Active low; a complete reset needs it held low for at least 10ms (internal regulator Tgap), then at least another 50ms for the internal circuits to settle before registers may be accessed.
— After reset all registers return to defaults.

### 9.3 Software reset

— Writing reg0 bit15=1 self-clears and returns reg0/1 to defaults; negotiation restarts automatically after power-down recovery.

---

## 10. Register map quick reference

### 10.1 Page 0 (standard)

| Address | Abbreviation | Name | Type |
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

### 10.2 Paged registers

| Page | Address | Abbreviation | Name |
|------|------|------|------|
| 0xa42 | 0x12 | INER | Interrupt Enable |
| 0xa43 | 0x18 | PHYCR1 | PHY Control 1 |
| 0xa43 | 0x19 | PHYCR2 | PHY Control 2 (absent on F-VD) |
| 0xa43 | 0x1a | PHYSR | PHY Status |
| 0xa43 | 0x1d | INSR | Interrupt Status |
| 0xa43 | 0x1f | PAGSR | Page Select |
| 0xa46 | 0x14 | PHYSCR | PHY Special Config |
| 0xd04 | 0x10 | LCR | LED Control |
| 0xd04 | 0x11 | EEELCR | EEE LED Control |
| 0xd08 | 0x11 | TXCR | TX delay (bit8) |
| 0xd08 | 0x15 | RXCR/MIICR | RX delay (bit3) / in-band CRS (bit6) |
| 0xd40 | 0x16 | INTBCR | INTB/PMEB select |
| 0xd8a | 0x10/0x11 | — | WOL events / reset (driver) |
| 0xd8c | 0x10–0x12 | — | physical address (driver) |

### 10.3 MMD

| Device | Offset | Name |
|:---:|:---:|------|
| 3 | 0x00/0x01/0x14/0x16 | PC1R/PS1R/EEECR/EEEWER |
| 7 | 0x3c/0x3d | EEEAR/EEELPAR |

---

## 11. Configuration examples (paste-ready)

### 11.1 Confirm the identity

```bash
mdio eth1 read 0x02     # 0x001c
mdio eth1 read 0x03     # 0xc916 or 0xc878 (F-VD)
```

### 11.2 Auto-negotiation (advertise everything)

```bash
mdio eth1 write 0x04 0x00e1
mdio eth1 write 0x09 0x0200    # 1000T full duplex
mdio eth1 write 0x00 0x1300    # enable AN and restart
mdio eth1 read 0x01            # bit5=1 means complete
```

### 11.3 Force 100M full duplex

```bash
mdio eth1 write 0x00 0x2100    # bit13=1, bit8=1, bit12=0
```

### 11.4 Configure RGMII TX/RX delay

```bash
mdio eth1 write 0x1f 0x0d08
mdio eth1 write 0x11 0x0100    # TXCR bit8=1 TX delay
mdio eth1 write 0x15 0x0008    # RXCR bit3=1 RX delay
mdio eth1 write 0x1f 0x0000
```

### 11.5 Enable WOL Magic Packet

```bash
mdio eth1 write 0x1f 0x0d8c
# Example MAC 00:1c:c9:16:00:01, packed as WORD = MAC[2n+1]:MAC[2n]
mdio eth1 write 0x10 0x1c00    # MAC WORD0 = MAC[1]:MAC[0]
mdio eth1 write 0x11 0x16c9    # WORD1 = MAC[3]:MAC[2]
mdio eth1 write 0x12 0x0100    # WORD2 = MAC[5]:MAC[4]
mdio eth1 write 0x1f 0x0d8a
mdio eth1 write 0x10 0x1000    # bit12 MAGIC
mdio eth1 write 0x11 0x9fff    # RMSQ plus bit15 releasing the reset
mdio eth1 write 0x1f 0x0000
```

### 11.6 Soft reset

```bash
mdio eth1 write 0x00 0x8000
```
