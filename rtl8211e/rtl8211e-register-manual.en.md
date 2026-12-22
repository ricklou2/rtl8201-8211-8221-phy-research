> [**English**](rtl8211e-register-manual.en.md) · [简体中文](rtl8211e-register-manual.md) · [繁體中文](rtl8211e-register-manual.zh-Hant.md)

> [**English**] · [简体中文](rtl8211e-register-manual.md) · [繁體中文](rtl8211e-register-manual.zh-Hant.md)

## Contents

1. [Overview and firmware](#1-overview-and-firmware)
2. [Management interface and configuration](#2-management-interface-and-configuration)
3. [Page 0 standard registers (0–15)](#3-page-0-standard-registers-015)
4. [Page 0 private registers (16–31)](#4-page-0-private-registers-1631)
5. [Extension page registers (ExtPage 44/45)](#5-extension-page-registers-extpage-4445)
6. [MMD EEE registers (Device 3/7)](#6-mmd-eee-registers-device-37)
7. [Test modes and diagnostics](#7-test-modes-and-diagnostics)
8. [Power-up sequence and reset](#8-power-up-sequence-and-reset)
9. [Register map quick reference](#9-register-map-quick-reference)
10. [Configuration examples (paste-ready)](#10-configuration-examples-paste-ready)

---

## 1. Overview and firmware

### 1.1 What the chip is, and how the three packages differ

The RTL8211E is Realtek's gigabit PHY with 10Base-T/100Base-TX/1000Base-T, RGMII/GMII, auto-negotiation, auto-MDIX, EEE, WOL and interrupts.

| Part number | Package | IO voltage | Notes |
|------|------|---------|------|
| RTL8211E-VB-CG | 48-pin QFN | 3.3/2.5V | the common one |
| RTL8211E-VL-CG | 48-pin QFN | 1.5/1.8V | low-voltage IO variant |
| RTL8211EG-VB-CG | 64-pin QFN | 3.3/2.5V | larger package, more pins |

— All three share PHY ID 0x001cc915 and one datasheet.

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

| Register | Field | Value |
|--------|------|----|
| 2 (PHYID1) | OUI_MSB | `0x001c` |
| 3 (PHYID2) | OUI_LSB + Model + Revision | `0xc915` |
| Concatenated 32-bit | full PHY ID | **`0x001cc915`** |

reg3 encoding inside: bit15:10 OUI_LSB=`110010`, bit9:4 Model=`010001`, bit3:0 Revision=`0101`, giving 0xC915.

— Mainline driver: `PHY_ID_MATCH_EXACT(0x001cc915)`, name "RTL8211E Gigabit Ethernet".

---

## 2. Management interface and configuration

### 2.1 Clause 22 management frame

| Field | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| Length | 2 | 2 | 5 | 5 | 2 | 16 |
| Read | 01 | 10 | address | address | Z0 | data |
| Write | 01 | 01 | address | address | 10 | data |

— ST=01 is Clause 22; OP=10 reads, 01 writes; the data field is 16 bits.

### 2.2 Two-level paging (important)

**Level one: PAGSEL (reg31, bit2:0, 3 bits)**

| bit2:0 | Page selected |
|:---:|--------|
| 000 | page 0 (default, standard registers) |
| 001 | page 1 |
| 010 | page 2 |
| 011 | page 3 |
| 100 | page 4 |
| 101 | page 5 |
| 110 | page 6 |
| 111 | **extension page** |

**Level two: EPAGSR (reg30, bit7:0)**, valid only while PAGSEL=111, gives the 8-bit extension page number.

Extension pages published in datasheet Table 22:

| ExtPage | Offset | Name | Purpose |
|:---:|:---:|------|------|
| 44 (0x2c) | 26 (0x1a) | LACR | LED action control |
| 44 (0x2c) | 28 (0x1c) | LCR | LED control |
| 45 (0x2d) | 24 (0x18) | ACCR | auto-crossover control |

**About ExtPage 0xa4 (RGMII delay):** the mainline driver `realtek_main.c` configures RGMII TX/RX delay through extension page 0xa4, reg28 (0x1c) — bit13 master enable, bit12 TX, bit11 RX — but the public Rev1.6 datasheet does not list that page in its ExtPage mapping, so no bit-by-bit table is given here; only the driver's actual usage is recorded.

The driver's standard sequence for reaching an extension page:

```c
oldpage = phy_select_page(phydev, 0x07);          // 1. PAGSEL=111, enter extension page
__phy_write(phydev, 0x1e, ext_page);              // 2. EPAGSR=target extension page
__phy_modify(phydev, regnum, mask, set);          // 3. modify the register in that page
phy_restore_page(phydev, oldpage, ret);           // 4. restore the original page
```

### 2.3 Indirect MMD access (C45 over C22)

— reg13 MACR (Function bit15:14 + DEVAD bit4:0) plus reg14 MAADR (16-bit address/data) reach the EEE registers of MMD Device 3/7.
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

### 3.1 Register 0 — BMCR (Basic Mode Control, Table 23)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW/SC | 0 | 1 = PHY soft reset, reg0/1 return to defaults; self-clearing |
| 14 | Loopback | RW | 0 | 1 = PCS loopback enabled, 0 = off |
| 13 | Speed[0] | RW | 0 | speed select, low bit; see the table below |
| 12 | ANE | RW | 1 | 1 = auto-negotiation enabled, 0 = off |
| 11 | PWD | RW | 0 | 1 = power down (only the management interface and logic run), 0 = normal |
| 10 | Isolate | RW | 0 | 1 = isolate RGMII/GMII (MDC/MDIO still alive), 0 = normal |
| 9 | Restart_AN | RW/SC | 0 | 1 = restart auto-negotiation, 0 = normal |
| 8 | Duplex | RW | 1 | 1 = full duplex, 0 = half duplex; only effective in forced mode |
| 7 | Collision Test | RW | 0 | 1 = collision test enabled, 0 = normal |
| 6 | Speed[1] | RW | 1 | speed select, high bit |
| 5:0 | RSVD | RO | 000000 | reserved |

Speed select in forced mode (bit6/13):

| Speed[1] | Speed[0] | Speed |
|:---:|:---:|------|
| 1 | 1 | reserved |
| 1 | 0 | reserved |
| 0 | 1 | 100Mbps |
| 0 | 0 | 10Mbps |

Default: bit12/8/6=1 → `0x1140`.

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000
```

### 3.2 Register 1 — BMSR (Basic Mode Status, Table 24)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | T4 not supported, always 0 |
| 14 | 100Base-TX(full) | RO | 1 | 1 = 100Base-TX full duplex capable |
| 13 | 100Base-TX(half) | RO | 1 | 1 = 100Base-TX half duplex capable |
| 12 | 10Base-T(full) | RO | 1 | 1 = 10Base-T full duplex capable |
| 11 | 10Base-T(half) | RO | 1 | 1 = 10Base-T half duplex capable |
| 10 | 10Base-T2(full) | RO | 0 | T2 full duplex not supported, always 0 |
| 9 | 10Base-T2(half) | RO | 0 | T2 half duplex not supported, always 0 |
| 8 | 1000Base-T Ext Status | RO | 1 | 1 = extended status register reg15 supported, always 1 |
| 7 | RSVD | RO | 0 | reserved |
| 6 | Preamble Suppression | RO | 1 | 1 = preamble-suppressed frames always accepted |
| 5 | Auto-Negotiation Complete | RO | 0 | 1 = negotiation complete (reg5/6/8 valid), 0 = not complete |
| 4 | Remote Fault | RC | 0 | 1 = remote fault (cleared on read or reset), 0 = none |
| 3 | Auto-Negotiation Ability | RO | 1 | 1 = auto-negotiation capable |
| 2 | Link Status | RO | 0 | 1 = link up, 0 = down; indicates whether the link dropped since the last read, so read twice |
| 1 | Jabber Detect | RC | 0 | 1 = jabber detected, 0 = none |
| 0 | Extended Capability | RO | 1 | 1 = extended registers available, always 1 |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1 (Table 25)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | OUI_MSB | RO | 0x001c | OUI bits 3:18, Realtek OUI = 0x001cc732 |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2 (Table 26)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:10 | OUI_LSB | RO | 110010 | OUI bits 19:24 |
| 9:4 | Model Number | RO | 010001 | vendor model number |
| 3:0 | Revision Number | RO | 0101 | revision |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR (AN Advertisement, Table 27)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | NextPage | RW | 0 | 1 = an extra next page is needed, 0 = not needed |
| 14 | RSVD | RO | 0 | reserved |
| 13 | Remote Fault | RW | 0 | 1 = set the Remote Fault bit, 0 = clear |
| 12 | RSVD | RO | 0 | reserved |
| 11 | Asymmetric PAUSE | RW | 0 | 1 = asymmetric PAUSE supported, 0 = not |
| 10 | PAUSE | RW | 1 | 1 = PAUSE frames supported, 0 = not |
| 9 | 100Base-T4 | RO | 0 | always 0 |
| 8 | 100Base-TX(Full) | RW | 1 | 1 = advertise 100TX full duplex, 0 = do not |
| 7 | 100Base-TX(Half) | RW | 1 | 1 = advertise 100TX half duplex, 0 = do not |
| 6 | 10Base-T(Full) | RW | 1 | 1 = advertise 10 full duplex, 0 = do not |
| 5 | 10Base-T(Half) | RW | 1 | 1 = advertise 10 half duplex, 0 = do not |
| 4:0 | Selector Field | RO | 00001 | 00001 = IEEE 802.3 |

Note: when 1000Base-T is advertised, the required next page is sent automatically, so reg4 bit15 must stay 0.

```bash
mdio eth1 read 0x04
mdio eth1 write 0x04 0x0DE1
```

### 3.6 Register 5 — ANLPAR (Link Partner Ability, Table 28)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RO | 0 | link partner Next Page indication |
| 14 | ACK | RO | 0 | link partner acknowledge |
| 13 | Remote Fault | RO | 0 | link partner remote fault |
| 12 | RSVD | RO | 0 | reserved |
| 11:5 | Technology Ability Field | RO | 0000000 | link partner abilities, bits 12:5 |
| 4:0 | Selector Field | RO | 00000 | link partner selector, bits 4:0 |

Note: reg5 is only valid after reg1 bit5 reports negotiation complete.

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER (AN Expansion, Table 29)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:5 | RSVD | RO | 0x0000 | reserved |
| 4 | Parallel Detection Fault | RC | 0 | 1 = parallel detection fault, 0 = none |
| 3 | Link Partner Next Pageable | RO | 0 | 1 = link partner supports Next Page |
| 2 | Local Next Pageable | RO | 1 | this side supports Next Page (always 1) |
| 1 | Page Received | RC | 0 | 1 = a new LCW was received, 0 = none |
| 0 | Link Partner AN capable | RO | 0 | 1 = link partner supports auto-negotiation |

```bash
mdio eth1 read 0x06
```

### 3.8 Register 7 — ANNPTR (Next Page TX, Table 30)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Next Page | RW | 0 | 1 = more pages to send, 0 = none |
| 14 | RSVD | RO | 0 | reserved |
| 13 | Message Page | RW | 1 | 1 = message page, 0 = unformatted page |
| 12 | Acknowledge 2 | RW | 0 | 1 = this side can comply with the message, 0 = cannot |
| 11 | Toggle | RO | 0 | toggle bit |
| 10:0 | Message/Unformatted Field | RW | 0x001 | message or unformatted page contents |

```bash
mdio eth1 read 0x07
```

### 3.9 Register 8 — ANNPRR (Next Page RX, Table 31)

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

### 3.10 Register 9 — GBCR (1000Base-T Control, Table 32)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:13 | Test Mode | RW | 000 | test mode select, see below |
| 12 | MASTER/SLAVE Manual Enable | RW | 0 | 1 = manual master/slave, 0 = automatic |
| 11 | MASTER/SLAVE Config Value | RW | 0 | 1 = configure as MASTER, 0 = configure as SLAVE |
| 10 | Port Type | RW | 0 | 1 = prefer multiport (MASTER), 0 = prefer single port (SLAVE) |
| 9 | 1000Base-T Full Duplex | RW | 1 | 1 = advertise 1000T full duplex, 0 = do not |
| 8 | RSVD | RW | 0 | reserved |
| 7:0 | RSVD | RO | 0 | reserved |

Test mode codes: 000 normal; 001 test 1 TX jitter; 010 test 2 TX jitter (MASTER); 011 test 3 TX jitter (SLAVE); 100 test 4 TX distortion; 101/110/111 reserved.

Note: bit11/10 are ignored while bit12=0.

```bash
mdio eth1 read 0x09
```

### 3.11 Register 10 — GBSR (1000Base-T Status, Table 33)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | MASTER/SLAVE Config Fault | RO/RC | 0 | 1 = master/slave configuration fault, 0 = none |
| 14 | MASTER/SLAVE Config Resolution | RO | 0 | 1 = this side resolved as MASTER, 0 = SLAVE |
| 13 | Local Receiver Status | RO | 0 | 1 = local receiver OK, 0 = not OK |
| 12 | Remote Receiver Status | RO | 0 | 1 = remote receiver OK, 0 = not OK |
| 11 | LP 1000Base-T FD Capability | RO | 0 | 1 = link partner supports 1000T full duplex |
| 10 | LP 1000Base-T HD Capability | RO | 0 | 1 = link partner supports 1000T half duplex |
| 9:8 | RSVD | RO | 00 | reserved |
| 7:0 | Idle Error Count | RO/RC | 0x00 | idle error count (MSB), stops at 0xff |

Note: reg10 is only valid after reg6 bit1=1.

```bash
mdio eth1 read 0x0a
```

### 3.12 Register 13 — MACR (MMD Access Control, Table 34)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:14 | Function | WO | 00 | 00 address, 01 data without auto-increment, 10 data with read/write auto-increment, 11 data with write-only auto-increment |
| 13:5 | RSVD | RO | 000000000 | reserved |
| 4:0 | DEVAD | WO | 00000 | MMD device address |

```bash
mdio eth1 read 0x0d
```

### 3.13 Register 14 — MAADR (MMD Access Data, Table 35)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | Address Data | RW | 0x0000 | in address mode the MMD register address, in data mode the data read or written |

```bash
mdio eth1 read 0x0e
```

### 3.14 Register 15 — GBESR (1000Base-T Ext Status, Table 36)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | 1000Base-X FD | RO | 0 | 1 = 1000X full duplex capable |
| 14 | 1000Base-X HD | RO | 0 | 1 = 1000X half duplex capable |
| 13 | 1000Base-T FD | RO | 1 | 1 = 1000T full duplex capable |
| 12 | 1000Base-T HD | RO | 1 | 1 = 1000T half duplex capable |
| 11:0 | RSVD | RO | 0x000 | reserved |

```bash
mdio eth1 read 0x0f
```

---

## 4. Page 0 private registers (16–31)

### 4.1 Register 16 — PHYCR (PHY Specific Control, Table 37)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Disable RXC | RW | 0 | 1 = turn off the RXC clock output, 0 = enabled |
| 14:12 | Select FPR Fail | RW | 000 | select signal for 'LPRFAIL' (10M link pulse receive status) |
| 11 | Assert CRS on Transmit | RW | 1 | 1 = assert CRS while transmitting (GMII), 0 = never assert |
| 10 | Force Link Good | RW | 0 | 1 = force link good, 0 = normal |
| 9:8 | RSVD | RW | 01 | reserved |
| 7 | RSVD | RW | 0 | reserved |
| 6 | Enable Crossover | RW | 1 | 1 = auto-crossover enabled, 0 = off (after a PHY reset, bit15=1) |
| 5 | MDI Mode | RW | 1 | with auto-crossover off: 0 = MDI, 1 = MDIX |
| 4 | Disable CLK125 | RW | 0 | 1 = hold CLK125 low, 0 = CLK125 toggles |
| 3:1 | RSVD | RW | 111 | reserved |
| 0 | Disable Jabber | RW | 0 | 1 = jabber off, 0 = enabled |

Two ways to disable auto-crossover: ① reg16 bit6=0 plus set bit5; ② ExtPage45 reg24 bit5=1 plus set reg16 bit5.

```bash
mdio eth1 read 0x10
mdio eth1 write 0x10 0x0040
```

### 4.2 Register 17 — PHYSR (PHY Specific Status, Table 38)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:14 | Speed | RO | 01 | 10 = 1000M, 01 = 100M, 00 = 10M |
| 13 | Duplex | RO | 0 | 1 = full duplex, 0 = half duplex |
| 12 | Page Received | RC | 0 | 1 = a new page was received, 0 = none |
| 11 | Speed and Duplex Resolved | RO | 0 | 1 = speed and duplex resolved, 0 = not resolved |
| 10 | Link (Real Time) | RO | 0 | 1 = link OK in real time, 0 = not OK |
| 9:7 | RSVD | RO | 000 | reserved |
| 6 | MDI Crossover Status | RO | 0 | 1 = MDI crossover, 0 = MDI |
| 5:2 | RSVD | RW | 0000 | reserved |
| 1 | pre_linkok | RO | 0 | 1 = local receiver OK, 0 = not OK |
| 0 | Jabber (Real Time) | RO | 0 | 1 = jabber in real time, 0 = none |

```bash
mdio eth1 read 0x11
```

### 4.3 Register 18 — INER (Interrupt Enable, Table 39)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Auto-Negotiation Error Interrupt | RW | 1 | 1 = enabled, 0 = masked |
| 14:13 | RSVD | RW | 00 | reserved |
| 12 | Page Received Interrupt | RW | 1 | 1 = enabled, 0 = masked |
| 11 | Auto-Negotiation Completed Interrupt | RW | 1 | 1 = enabled, 0 = masked |
| 10 | Link Status Change Interrupt | RW | 1 | 1 = enabled, 0 = masked |
| 9 | Symbol Error Interrupt | RW | 1 | 1 = enabled, 0 = masked |
| 8 | False Carrier Interrupt | RW | 1 | 1 = enabled, 0 = masked |
| 7:1 | RSVD | RW | 0000000 | reserved |
| 0 | Jabber Interrupt | RW | 1 | 1 = enabled, 0 = masked |

Note: the matching bits in reg19 always reflect interrupt activity; reg18 only masks events on the INTB pin.

```bash
mdio eth1 read 0x12
```

### 4.4 Register 19 — INSR (Interrupt Status, Table 40)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Auto-Negotiation Error | RC | 0 | 1 = auto-negotiation error, 0 = none |
| 14:13 | RSVD | RO | 00 | reserved |
| 12 | Page Received | RC | 0 | 1 = a new LCW was received, 0 = none |
| 11 | Auto-Negotiation Completed | RC | 0 | 1 = negotiation complete, 0 = not complete |
| 10 | Link Status Change | RC | 0 | 1 = link changed, 0 = unchanged |
| 9 | Symbol Error | RC | 0 | 1 = symbol error, 0 = none |
| 8 | False Carrier | RC | 0 | 1 = false carrier, 0 = none |
| 7:1 | RSVD | RO | 0000000 | reserved |
| 0 | Jabber | RC | 0 | 1 = jabber detected, 0 = none |

```bash
mdio eth1 read 0x13
```

### 4.5 Register 24 — RXERC (Receive Error Counter, Table 41)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | Receive Error Count | RC | 0x0000 | receive error count, cleared on read |

```bash
mdio eth1 read 0x18
```

### 4.6 Register 27 — LDPSR (Link Down Power Saving, Table 42)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:1 | RSVD | RO | 0 | reserved |
| 0 | Power Save Mode | RO | 0 | 1 = in Link Down power saving (reflected 21ms after the cable is plugged), 0 = not entered |

```bash
mdio eth1 read 0x1b
```

### 4.7 Register 30 — EPAGSR (Extension Page Select, Table 43)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:8 | RSVD | RO | 0 | reserved |
| 7:0 | ExtPageSel | RW | 0x00 | extension page select (hex), valid only while reg31 bit2:0=111 |

```bash
mdio eth1 read 0x1e
```

### 4.8 Register 31 — PAGSEL (Page Select, Table 44)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RO | 0 | reserved |
| 2:0 | PageSel | RW | 000 | 000 page 0 … 110 page 6, 111 extension page |

```bash
mdio eth1 read 0x1f
```

---

## 5. Extension page registers (ExtPage 44/45)

Preconditions: write reg31=0x0007 to enter the extension page, write reg30 with the target ExtPage, then read or write; write reg31=0 when done.

### 5.1 ExtPage 44 (0x2c) reg26 (0x1a) — LACR (LED Action Control, Table 51)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:7 | RSVD | RO | 0 | reserved |
| 6:4 | LEDActCtrl | RW | 101 | LED blink pattern: 1 = blink, 0 = steady |
| 3:0 | RSVD | RO | 0 | reserved |

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002c
mdio eth1 read 0x1a
mdio eth1 write 0x1f 0x0000
```

### 5.2 ExtPage 44 (0x2c) reg28 (0x1c) — LCR (LED Control, Table 52)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RO | 0 | reserved |
| 10:8 | LED2 Control | RO | 111 | LED2 control bits |
| 7 | RSVD | RO | 0 | reserved |
| 6:4 | LED1 Control | RO | 111 | LED1 control bits |
| 3 | RSVD | RO | 0 | reserved |
| 2:0 | LED0 Control | RO | 000 | LED0 control bits |

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002c
mdio eth1 read 0x1c
mdio eth1 write 0x1f 0x0000
```

### 5.3 ExtPage 45 (0x2d) reg24 (0x18) — ACCR (Auto-Crossover Control, Table 53)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:6 | RSVD | RO | 0 | reserved |
| 5 | Disable Crossover | RW | 0 | 1 = auto-crossover off, MDI/MDIX then set by reg16 bit5; 0 = enabled |
| 4:0 | RSVD | RO | 0 | reserved |

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002d
mdio eth1 read 0x18
mdio eth1 write 0x1f 0x0000
```

---

## 6. MMD EEE registers (Device 3/7)

### 6.1 MMD map (Table 21)

| Device | Offset | Access | Name |
|:---:|:---:|:---:|------|
| 3 | 0x00 | RW | PC1R (PCS Control 1) |
| 3 | 0x01 | RO/LH | PS1R (PCS Status 1) |
| 3 | 0x14 | RO | EEECR (EEE Capability) |
| 3 | 0x16 | RC | EEEWER (EEE Wake Error) |
| 7 | 0x3c | RW | EEEAR (EEE Advertisement) |
| 7 | 0x3d | RO | EEELPAR (EEE Link Partner Ability) |

### 6.2 MMD3 0x00 — PC1R (Table 45)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:11 | RSVD | RW | 0 | reserved |
| 10 | Clock Stop Enable | RW | 0 | 1 = the PHY stops RXC in LPI, 0 = RXC may not stop |
| 9:0 | RSVD | RW | 0 | reserved |

### 6.3 MMD3 0x01 — PS1R (Table 46)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:12 | RSVD | RO | 0 | reserved |
| 11 | TX LPI Received | RO/LH | 0 | 1 = the TX PCS has received LPI, 0 = not received |
| 10 | RX LPI Received | RO/LH | 0 | 1 = the RX PCS has received LPI, 0 = not received |
| 9 | TX LPI Indication | RO | 0 | 1 = the TX PCS is receiving LPI, 0 = no |
| 8 | RX LPI Indication | RO | 0 | 1 = the RX PCS is receiving LPI, 0 = no |
| 7 | RSVD | RO | 0 | reserved |
| 6 | Clock Stop Capable | RO | 1 | 1 = the MAC may stop TXC in LPI, 0 = TXC may not stop |
| 5:0 | RSVD | RO | 0 | reserved |

### 6.4 MMD3 0x14 — EEECR (Table 47)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RO | 0 | reserved |
| 2 | 1000BASE-T EEE | RO | 1 | 1 = 1000T EEE supported |
| 1 | 100BASE-TX EEE | RO | 1 | 1 = 100TX EEE supported |
| 0 | RSVD | RO | 0 | reserved |

### 6.5 MMD3 0x16 — EEEWER (Table 48)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | EEE Wake Error Counter | RC | 0 | counts wake failures, incremented when the PHY cannot complete the normal wake sequence in time |

### 6.6 MMD7 0x3c — EEEAR (Table 49)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:3 | RSVD | RW | 0 | reserved |
| 2 | 1000BASE-T EEE | RW | 1 | 1 = advertise 1000T EEE |
| 1 | 100BASE-TX EEE | RW | 1 | 1 = advertise 100TX EEE |
| 0 | RSVD | RW | 0 | reserved |

### 6.7 MMD7 0x3d — EEELPAR (Table 50)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:2 | RSVD | RO | 0 | reserved |
| 1 | LP 1000BASE-T EEE | RO | 0 | 1 = link partner supports 1000T EEE |
| 0 | LP 100BASE-TX EEE | RO | 0 | 1 = link partner supports 100TX EEE |

---

## 7. Test modes and diagnostics

### 7.1 Loopback

— **BMCR loopback (reg0 bit14)**: PCS-side loopback.
— **PHYCR Force Link Good (reg16 bit10)**: forces a good link so loopback can validate the internal path.
— Disabling auto-crossover (reg16 bit6 or ExtPage45 ACCR bit5) pins MDI/MDIX.

### 7.2 Diagnostic counters

— reg24 RXERC: receive error counter (cleared on read).
— reg10 Idle Error Count: idle error counter.
— reg17 PHYSR: real-time link, speed, duplex and receiver status.

### 7.3 Full test sequence

1. Read reg2/3 to confirm the identity 0x001cc915.
2. Write reg9 bit15:13 to pick a test mode (for example 100 = TX distortion).
3. Write reg16 bit10=1 as needed to force link good.
4. Measure at the MDI side with a scope, or send test frames and read the reg24/reg10 counters.
5. Write reg0 bit15=1 to soft-reset back to defaults when done.

### 7.4 Remote fault

— reg1 bit4 Remote Fault reflects a partner fault; reg4 bit13 can advertise this side's remote-fault capability.

---

## 8. Power-up sequence and reset

### 8.1 Supply rails

| Rail | Use |
|------|------|
| AVDD33 | analogue 3.3V |
| DVDD33 | digital 3.3V |
| 2.5V/1.8V/1.5V | IO supply (depends on part number) |

### 8.2 Hardware reset

— RESETB is active low; a complete reset needs it held low long enough, after which the straps are latched and registers return to defaults.

### 8.3 Software reset

— Writing reg0 bit15=1 self-clears and returns reg0/1 to defaults; after power-down recovery the chip restarts negotiation automatically.

### 8.4 Strap latching

— At power-up the external AN[1:0] and CONFIG pins set the default speed, duplex and auto-negotiation; reg31/reg30 together reach the extension pages.

---

## 9. Register map quick reference

### 9.1 Page 0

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
| 0x10 | PHYCR | PHY Specific Control | RW |
| 0x11 | PHYSR | PHY Specific Status | RO |
| 0x12 | INER | Interrupt Enable | RW |
| 0x13 | INSR | Interrupt Status | RO |
| 0x18 | RXERC | Receive Error Counter | RC |
| 0x1B | LDPSR | Link Down Power Saving | RO |
| 0x1E | EPAGSR | Extension Page Select | RW |
| 0x1F | PAGSEL | Page Select | RW |

### 9.2 Extension pages / MMD

| Space | Address | Name |
|------|------|------|
| ExtPage 0x2c | 0x1a | LACR |
| ExtPage 0x2c | 0x1c | LCR |
| ExtPage 0x2d | 0x18 | ACCR |
| MMD3 | 0x00/0x01/0x14/0x16 | PC1R/PS1R/EEECR/EEEWER |
| MMD7 | 0x3c/0x3d | EEEAR/EEELPAR |

---

## 10. Configuration examples (paste-ready)

### 10.1 Confirm the identity

```bash
mdio eth1 read 0x02     # 0x001c
mdio eth1 read 0x03     # 0xc915 → 0x001cc915
```

### 10.2 Auto-negotiation (advertise everything)

```bash
mdio eth1 write 0x04 0x0de1
mdio eth1 write 0x09 0x0200    # advertise 1000T full duplex
mdio eth1 write 0x00 0x1300    # enable AN and restart
mdio eth1 read 0x01            # bit5=1 means complete
```

### 10.3 Force 100M full duplex

```bash
mdio eth1 write 0x00 0x0100    # bit8=1, bit12=0, bit6=0/bit13=0 -> 100M
```

### 10.4 Configure RGMII delay (driver extension page 0xa4, no public bit table)

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x00a4
mdio eth1 write 0x1c 0x3000    # driver: bit13 master + bit12 TX + bit11 RX
mdio eth1 write 0x1f 0x0000
```

### 10.5 Disable auto-crossover and pin MDI

```bash
mdio eth1 write 0x1f 0x0007
mdio eth1 write 0x1e 0x002d
mdio eth1 write 0x18 0x0020    # ACCR bit5=1
mdio eth1 write 0x1f 0x0000
mdio eth1 write 0x10 0x0000    # PHYCR bit6=0, bit5=0 -> MDI
```

### 10.6 Read the error counters

```bash
mdio eth1 read 0x18     # RXERC, cleared on read
mdio eth1 read 0x1b     # LDPSR power-save status
```

### 10.7 Soft reset

```bash
mdio eth1 write 0x00 0x8000
```
