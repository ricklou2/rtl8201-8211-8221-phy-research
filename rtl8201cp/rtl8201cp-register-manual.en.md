> [**English**](rtl8201cp-register-manual.en.md) · [简体中文](rtl8201cp-register-manual.md) · [繁體中文](rtl8201cp-register-manual.zh-Hant.md)

> [**English**] · [简体中文](rtl8201cp-register-manual.md) · [繁體中文](rtl8201cp-register-manual.zh-Hant.md)

## Contents

1. [Overview and firmware](#1-overview-and-firmware)
2. [Management interface and configuration](#2-management-interface-and-configuration)
3. [Standard Clause 22 registers (0–6)](#3-standard-clause-22-registers-06)
4. [Private / extended registers (16–19, 25)](#4-private--extended-registers-1619-25)
5. [Test modes and diagnostics](#5-test-modes-and-diagnostics)
6. [Power-up sequence and reset](#6-power-up-sequence-and-reset)
7. [Register map quick reference](#7-register-map-quick-reference)
8. [Configuration examples (paste-ready)](#8-configuration-examples-paste-ready)

---

## 1. Overview and firmware

### 1.1 What the chip is

— The RTL8201CP is Realtek's classic 100M PHY: 10Base-T plus 100Base-TX/100Base-FX in one 48-pin chip, aimed at 10/100M fast Ethernet.
— Physical-layer functions: 4B/5B coding and decoding, scrambling/de-scrambling, NRZ→NRZI→MLT-3 conversion, clock and data recovery, adaptive equalisation and automatic polarity correction.
— MAC interface: **MII (18 signals, 25MHz/2.5MHz)**, and **7-wire SNI (Serial Network Interface, 10Mbps only)**.
— Supports IEEE 802.3u clause 28 auto-negotiation (NWay), flow control (PAUSE), auto crossover, and hardware/MDIO configuration of speed, duplex and advertised abilities.
— In fibre mode it supports Far End Fault Indication (FEFI).

### 1.2 Firmware

— **No external firmware or ramcode is needed.** The RTL8201CP is a pure hardware PHY: after power-up its internal state machines run on their own — no MCU, no SPI flash, no microcode to download.
— All configuration comes from hardware straps (latched at power-up) or from MDIO register writes; it is lost when power goes away and must be re-applied (or comes back from the strap defaults).

| Item | Verdict |
|------|------|
| Host-loaded firmware | not required |
| request_firmware | none |
| Internal MCU / DSP code | no MCU, pure state-machine hardware |
| External SPI flash | none |

### 1.3 PHY ID

| Register | Field | Value |
|--------|------|----|
| 2 (PHYID1) | high 16 bits | `0x0000` |
| 3 (PHYID2) | low 16 bits | `0x8201` |
| Concatenated 32-bit | full PHY ID | **`0x00008201`** |

— Mainline driver: `PHY_ID_MATCH_EXACT(0x00008201)`, name "RTL8201CP Ethernet".
— This chip's OUI encoding differs from newer Realtek parts (0x001ccxxxx): seeing `0x00008201` identifies an older 8201CP.

---

## 2. Management interface and configuration

### 2.1 Clause 22 management frame

One MDIO frame is 64 MDC cycles, with fields in this order:

| Field | ST | OP | PHYAD | REGAD | TA | DATA |
|------|----|----|-------|-------|----|----|
| Length | 2 | 2 | 5 | 5 | 2 | 16 |
| Read | 01 | 10 | address | address | Z0 | data |
| Write | 01 | 01 | address | address | 10 | data |

— ST=01 means Clause 22; OP=10 reads, OP=01 writes.
— PHYAD comes from the strap (PHYAD[4:0], multiplexed with the LED pins); REGAD is the register address (0–31).
— The data field is always 16 bits.

### 2.2 Access types

| Abbreviation | Meaning |
|------|------|
| RO | Read Only |
| RW | Read/Write |
| RC | Read-Cleared |
| LH | Latch High (fault state is held until read) |
| SC | Self-Clearing (writing 1 triggers the action, the bit then returns to 0) |

### 2.3 No paging

— The RTL8201CP has **no page-select register** (no 0x1F PAGE_SEL): every register is addressed directly through the 5-bit REGAD field, addresses 0–31.
— Registers 16/17/18/19/25 are Realtek private/extended registers, but they live in the same address space, so no page switch is needed.

### 2.4 Access commands on a device

Preconditions: the kernel has `CONFIG_MDIO_BUS` / mdio-netlink and the userspace `mdio` tool exists. Below, `eth1` is the netdev of the MAC and PHY address 0 is used as an example — substitute the real bus and PHYAD.

```bash
# Read register (Clause 22)
mdio eth1 read 0x00          # BMCR of PHY 0
mdio eth1 read 0x01          # BMSR
mdio eth1 read 0x10          # private register 16 (NSR)

# Write register
mdio eth1 write 0x00 0x1000  # BMCR, bit12=1 enables auto-negotiation
mdio eth1 write 0x00 0x8000  # soft reset (bit15)
```

Generic ethtool view:

```bash
ethtool eth1                 # speed / duplex / negotiation
ethtool -i eth1              # driver and PHY info
ethtool --phy-statistics eth1
```

### 2.5 Standard configuration sequence

1. Read registers 2/3 and confirm PHY ID = 0x00008201.
2. Program register 4 (ANAR) with the abilities to advertise (speed/duplex/PAUSE).
3. Write register 0 bit12=1 to enable auto-negotiation, then bit9=1 to restart it (or do a soft reset).
4. Poll register 1 bit5 (Auto-Negotiation Complete) until it reads 1.
5. Read register 0 bit13 (speed) and bit8 (duplex) for the negotiated result, or read BMSR.

---

## 3. Standard Clause 22 registers (0–6)

### 3.1 Register 0 — BMCR (Basic Mode Control Register)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | Reset | RW, SC | 0 | 1 = soft reset, every register returns to its default; self-clearing. 0 = normal |
| 14 | Loopback | RW | 0 | 1 = enable loopback: transmitted nibbles TXD[3:0] are routed into the receive data path; 0 = normal |
| 13 | Spd_Set | RW | 0 | Speed select: 1 = 100Mbps, 0 = 10Mbps. Reflects the speed status once negotiation completes; read-only in 100Base-FX mode |
| 12 | Auto Negotiation Enable | RW | 1 | 1 = NWay enabled; 0 = off, with bit13 and bit8 setting speed/duplex. Read-only in 100Base-FX |
| 11 | Power Down | RW | 0 | 1 = power down (including the internal oscillator); MDC/MDIO remains accessible; 0 = normal |
| 10 | Reserved | — | — | reserved |
| 9 | Restart Auto Negotiation | RW, SC | 0 | 1 = restart NWay auto-negotiation; 0 = normal |
| 8 | Duplex Mode | RW | 0 | Duplex when negotiation is off: 1 = full, 0 = half. Reflects the duplex status after negotiation |
| 7:0 | Reserved | — | — | reserved |

```bash
mdio eth1 read 0x00
mdio eth1 write 0x00 0x8000   # soft reset
mdio eth1 write 0x00 0x1200   # enable AN and restart negotiation
```

### 3.2 Register 1 — BMSR (Basic Mode Status Register)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | 100Base-T4 | RO | 0 | 1 = T4 capable (not supported here, always 0) |
| 14 | 100Base-TX_FD | RO | 1 | 1 = 100Base-TX full duplex capable |
| 13 | 100Base-TX_HD | RO | 1 | 1 = 100Base-TX half duplex capable |
| 12 | 10Base-T_FD | RO | 1 | 1 = 10Base-T full duplex capable |
| 11 | 10Base-T_HD | RO | 1 | 1 = 10Base-T half duplex capable |
| 10:7 | Reserved | RO | — | reserved |
| 6 | MF Preamble Suppression | RO | 1 | 1 = accepts frames with preamble suppression; after reset the first transaction needs at least 32 preamble bits, one idle bit suffices afterwards |
| 5 | Auto Negotiation Complete | RO | 0 | 1 = negotiation complete, 0 = not complete |
| 4 | Remote Fault | RO, LH | 0 | 1 = remote fault detected (latched, updated on read); see §5.4 FEFI for 100Base-FX |
| 3 | Auto Negotiation Ability | RO | 1 | 1 = auto-negotiation capable |
| 2 | Link Status | RO, LL | 0 | 1 = link up, 0 = link down (latched on a link loss, updated on read) |
| 1 | Jabber Detect | RO, LH | 0 | 1 = jabber detected, 0 = not detected |
| 0 | Extended Capability | RO | 1 | 1 = extended registers available |

```bash
mdio eth1 read 0x01
```

### 3.3 Register 2 — PHYID1 (PHY Identifier Register 1)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | PHYID1 | RO | 0x0000 | high 16 bits of the PHY identifier |

```bash
mdio eth1 read 0x02
```

### 3.4 Register 3 — PHYID2 (PHY Identifier Register 2)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | PHYID2 | RO | 0x8201 | low 16 bits of the PHY identifier |

```bash
mdio eth1 read 0x03
```

### 3.5 Register 4 — ANAR (Auto-Negotiation Advertising Register)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | NP | RO | 0 | Next Page bit: 0 = send base-page abilities, 1 = send a next page |
| 14 | ACK | RO | 0 | 1 = link partner's ability word acknowledged (never set by this side) |
| 13 | RF | RW | 0 | 1 = advertise remote-fault detection capability, 0 = do not advertise |
| 12 | Reserved | — | — | reserved |
| 11 | TXFC | RW | 0 | 1 = local TX flow control (PAUSE) supported |
| 10 | RXFC | RW | 0 | 1 = local RX flow control supported |
| 9 | T4 | RO | 0 | 100Base-T4 support (always 0 here) |
| 8 | TXFD | RW | 1 | 1 = 100Base-TX full duplex supported |
| 7 | TX | RW | 1 | 1 = 100Base-TX half duplex supported |
| 6 | 10FD | RW | 1 | 1 = 10Base-T full duplex supported |
| 5 | 10 | RW | 1 | 1 = 10Base-T half duplex supported |
| 4:0 | Selector | RW | 00001 | selector field; only 00001 = CSMA/CD (IEEE 802.3) is defined |

```bash
mdio eth1 read 0x04
mdio eth1 write 0x04 0x01E1   # advertise 10/100, full and half duplex
```

### 3.6 Register 5 — ANLPAR (Auto-Negotiation Link Partner Ability Register)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | NP | RO | 0 | link partner Next Page bit |
| 14 | ACK | RO | 0 | link partner acknowledge bit |
| 13 | RF | RO | 0 | link partner remote fault |
| 12 | Reserved | RO | — | reserved |
| 11 | TXFC | RO | 0 | link partner TX flow control |
| 10 | RXFC | RO | 0 | link partner RX flow control |
| 9 | T4 | RO | 0 | link partner T4 |
| 8 | TXFD | RO | 0 | link partner 100TX full duplex |
| 7 | 100BASE-TX | RO | 0 | link partner 100TX half duplex; also set when parallel detection brings the link up |
| 6 | 10FD | RO | 0 | link partner 10 full duplex |
| 5 | 10Base-T | RO | 0 | link partner 10 half duplex; set when 10Base-T parallel detection brings the link up |
| 4:0 | Selector | RO | 00000 | link partner selector |

```bash
mdio eth1 read 0x05
```

### 3.7 Register 6 — ANER (Auto-Negotiation Expansion Register)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:5 | Reserved | — | — | reserved |
| 4 | MLF | RO | 0 | 1 = multiple link fault occurred, 0 = none |
| 3 | LP_NP_ABLE | RO | 0 | 1 = link partner supports Next Page |
| 2 | NP_ABLE | RO | 0 | whether this side can send another Next Page (internal use) |
| 1 | PAGE_RX | RO, LH | 0 | set when a new LCW page is received, cleared when register 5 is read |
| 0 | LP_NW_ABLE | RO | 0 | 1 = link partner supports NWay auto-negotiation |

```bash
mdio eth1 read 0x06
```

---

## 4. Private / extended registers (16–19, 25)

### 4.1 Register 16 — NSR (NWay Setup Register)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:12 | Reserved | — | — | reserved |
| 11 | ENNWLE | RW | 0 | 1 = LED4 pin indicates link pulses |
| 10 | Testfun | RW | 0 | 1 = auto-negotiation uses the internal timer (test use) |
| 9 | NWLPBK | RW | 0 | 1 = NWay enters loopback mode |
| 8:3 | Reserved | — | — | reserved |
| 2 | FLAGABD | RO | 0 | 1 = auto-negotiation is in the Ability Detect state |
| 1 | FLAGPDF | RO | 0 | 1 = auto-negotiation is in the Parallel Detect Fault state |
| 0 | FLAGLSC | RO | 0 | 1 = auto-negotiation is in the Link Status Check state |

```bash
mdio eth1 read 0x10
```

### 4.2 Register 17 — LBREMR (Loopback, Bypass, Receiver Error Mask Register)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15 | RPTR | RW | 0 | 1 = repeater mode |
| 14 | BP_4B5B | RW | 0 | 1 = bypass the 4B/5B and 5B/4B coders |
| 13 | BP_SCR | RW | 0 | 1 = bypass the scrambler/descrambler |
| 12 | LDPS | RW | 0 | 1 = Link Down Power Saving mode |
| 11 | AnalogOFF | RW | 0 | 1 = shut down the analogue blocks of transmitter and receiver |
| 10 | Reserved | — | 0 | reserved |
| 9 | LB | RW | 0 | 1 = enable DSP loopback |
| 8 | F_Link_10 | RW | 1 | force a good 10Mbps link for diagnostics |
| 7 | F_Link_100 | RW | 1 | force a good 100Mbps link for diagnostics |
| 6 | JBNK | RW | 1 | 1 = jabber function enabled on 10Base-T |
| 5 | CODE_err | RW | 0 | 1 = report code-error detection |
| 4 | PME_err | RW | 0 | 1 = report premature-end errors |
| 3 | LINK_err | RW | 0 | 1 = report link-error detection |
| 2 | PKT_err | RW | 0 | 1 = report packet errors caused by the 722ms timeout |
| 1 | FXMODE | RO | 0 | 1 = currently in fibre mode |
| 0 | RMIIMODE | RO | 0 | 1 = currently in RMII mode (this chip is MII/SNI, so it normally reads 0) |

```bash
mdio eth1 read 0x11
```

### 4.3 Register 18 — REC (RX_ER Counter)

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:0 | RXERCNT | RO | 0x0000 | 16-bit counter, incremented for every invalid packet received; valid while the link is up |

```bash
mdio eth1 read 0x12
```

### 4.4 Register 19 — SNR Display Register

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:4 | Reserved | — | — | used internally by Realtek test modes; do not change without Realtek's permission |
| 3:0 | SNR | RW | 0000 | 4-bit signal-to-noise ratio display value |

```bash
mdio eth1 read 0x13
```

### 4.5 Register 25 — Test Register

| Bit | Name | Type | Default | Description |
|:---:|------|:---:|:---:|------|
| 15:12 | Test | — | — | internal test, reserved |
| 11:7 | PHYAD[4:0] | RO | 00001 | read-back of the PHY address latched from the strap pins |
| 6:2 | Test | — | — | internal test, reserved |
| 1 | LINK10 | RO | 0 | 1 = 10Base-T link up, 0 = down |
| 0 | LINK100 | RO | 0 | 1 = 100Base-FX or 100Base-TX link up, 0 = down |

```bash
mdio eth1 read 0x19
```

---

## 5. Test modes and diagnostics

### 5.1 Loopback

The chip offers several levels of loopback; combining register bits moves the loopback point from the MAC side deeper towards the analogue front end:

— **BMCR loopback (reg0 bit14)**: the standard MII-side loopback, TXD[3:0] routed straight to RXD, bypassing the physical link.
— **NWay loopback (reg16 bit9 NWLPBK)**: loops the negotiation state machine.
— **DSP loopback (reg17 bit9 LB)**: DSP-side loopback, closer to the analogue front end.
— Bypass controls (reg17): BP_4B5B (bypass coding), BP_SCR (bypass scrambling), AnalogOFF (shut the analogue blocks down) let you place the loopback point at different layers.

### 5.2 Forced-link diagnostics

— reg17 bit8 F_Link_10 and bit7 F_Link_100: both default to 1, forcing a good link at that speed so the internal data path can be validated without a partner.
— reg19 SNR: read the 4-bit signal-to-noise ratio to judge link quality.
— reg18 REC: counts invalid packets, which together with loopback gives a bit-error / packet-loss test.

### 5.3 Full test sequence

Validating the internal transmit→receive path as an example:

1. Read reg2/3 to confirm the identity.
2. Write reg17 to set the bypass and loopback point (for example `BP_SCR=1` to bypass scrambling).
3. Write reg17 bit9 `LB=1` for DSP loopback, or reg0 bit14 for MII loopback.
4. Send known test frames from the MAC side.
5. Read reg18 (REC) to confirm RX_ER is not incrementing; read reg19 (SNR) for the signal-to-noise ratio.
6. When done, write reg17 back to 0, then write reg0 bit15 to soft-reset to defaults.

### 5.4 Repeater mode

— reg17 bit15 RPTR=1 enters repeater mode, for repeater/hub applications.

### 5.5 Remote fault (FEFI)

— In fibre mode, BMSR bit4 Remote Fault reflects FEFI; ANAR bit13 selects whether remote-fault capability is advertised.
— In 100Base-FX mode, an in-band Far-End-Fault signal latches BMSR bit4 to 1.

---

## 6. Power-up sequence and reset

### 6.1 Supply rails

| Rail | Pins | Voltage | Use |
|------|------|------|------|
| AVDD33 | 36 | 3.3V | analogue supply |
| DVDD33 | 14, 48 | 3.3V | digital supply |
| AGND | 29, 35 | 0V | analogue ground |
| DGND | 11, 17, 45 | 0V | digital ground |

— Both analogue and digital rails are 3.3V; AGND and DGND should be joined through a low-impedance, large-area ground plane, with a 0.1µF decoupling capacitor next to each supply pin.

### 6.2 Hardware reset (RESETB, pin 42)

— RESETB is active low. A complete reset needs it held low for at least **10ms**.
— After reset is released all registers return to their defaults and the straps are latched again.

### 6.3 Software reset

— Writing BMCR bit15=1 triggers a soft reset; the bit self-clears and all registers return to defaults during the reset.

### 6.4 Power-up strap latching

— At power-up/reset the configuration pins — PHYAD[4:0] (shared with the LED pins) among them — are latched, fixing the default PHY address and operating mode.
— reg25 bit11:7 reads back the latched PHY address.

### 6.5 Power feedback pins

— PWFBIN (pin 8) / PWFB OUT (pin 32) are the power feedback pins. PWFB OUT goes to a 22µF tantalum capacitor (loop compensation) plus a 0.1µF decoupling capacitor, then through a ferrite bead to 3.3V; PWFBIN is the feedback input of the converter.

---

## 7. Register map quick reference

| Address | Abbreviation | Name | Type |
|------|------|------|------|
| 0x00 | BMCR | Basic Mode Control | RW |
| 0x01 | BMSR | Basic Mode Status | RO |
| 0x02 | PHYID1 | PHY Identifier 1 | RO |
| 0x03 | PHYID2 | PHY Identifier 2 | RO |
| 0x04 | ANAR | Auto-Negotiation Advertising | RW |
| 0x05 | ANLPAR | Link Partner Ability | RO |
| 0x06 | ANER | Auto-Negotiation Expansion | RO |
| 0x10 | NSR | NWay Setup (private) | RW/RO |
| 0x11 | LBREMR | Loopback/Bypass/Error Mask (private) | RW/RO |
| 0x12 | REC | RX_ER Counter (private) | RO |
| 0x13 | SNR | SNR Display (private) | RW/RO |
| 0x19 | TEST | Test Register (private) | RO |

---

## 8. Configuration examples (paste-ready)

### 8.1 Confirm the chip identity

```bash
mdio eth1 read 0x02    # expect 0x0000
mdio eth1 read 0x03    # expect 0x8201 → 0x00008201 = RTL8201CP
```

### 8.2 Enable auto-negotiation and advertise everything

```bash
mdio eth1 write 0x04 0x01E1   # advertise 10/100, full and half duplex
mdio eth1 write 0x00 0x1200   # bit12=1 enable AN, bit9=1 restart negotiation
mdio eth1 read 0x01           # bit5=1 means complete
```

### 8.3 Force 100M full duplex (negotiation off)

```bash
mdio eth1 write 0x00 0x2000   # bit13=1 (100M), bit12=0 (AN off), bit8=1 (full duplex)
```

### 8.4 Enter MII loopback

```bash
mdio eth1 write 0x00 0x4000   # bit14=1 loopback
```

### 8.5 Power down and back

```bash
mdio eth1 write 0x00 0x0800   # bit11=1 power down
mdio eth1 write 0x00 0x0000   # back to normal
```

### 8.6 Read diagnostics

```bash
mdio eth1 read 0x13    # SNR (low 4 bits)
mdio eth1 read 0x12    # RX_ER invalid-packet counter
mdio eth1 read 0x19    # Test: bit0=100M link, bit1=10M link
```

### 8.7 Soft reset

```bash
mdio eth1 write 0x00 0x8000   # bit15=1, self-clearing
```
