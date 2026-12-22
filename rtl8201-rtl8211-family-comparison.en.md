> [**English**](rtl8201-rtl8211-family-comparison.en.md) · [简体中文](rtl8201-rtl8211-family-comparison.md) · [繁體中文](rtl8201-rtl8211-family-comparison.zh-Hant.md)

> **English** · [简体中文](rtl8201-rtl8211-family-comparison.md) · [繁體中文](rtl8201-rtl8211-family-comparison.zh-Hant.md)

## 1. Reading a part number in one minute

A full part number such as `RTL8211FSI-VS-CG` splits into three fields:

```
RTL 8211 F S I  - VS  - CG
 │    │   │ │  │    │     └ Package green attribute: CG = Green lead-free package
 │    │   │ │  │    └ Package/function version code (VB / VL / VS)
 │    │   │ │  └ Temp grade: I = Industrial; no I = commercial
 │    │   │ └ Sub-family letter (appended to preceding F, e.g. FS, FD, FI)
 │    │   └ Generation letter: B -> C -> D -> E -> F progression
 │    └ Base model: 8201 = 10/100 Mbps, 8211 = Gigabit
 └ Realtek vendor identifier
```

— **The base model fixes the speed**: `8201` is always 100M, `8211` is always 1G.
— **The letters after the number fix generation / sub-series**: B, C, D, E, F are the iteration order; L / N / S / D / I are sub-variants on top.
— **The code after the dash fixes package and features**: `VB` / `VL` / `VS` are package or feature versions; a trailing `CG` means lead-free.
— **One die can ship under several part numbers**: the differences are mainly package, pin count, supply scheme (switching regulator vs LDO), temperature grade and whether PTP/SyncE is present; the core registers are largely compatible.

---

## 2. Suffix letters at a glance

### 2.1 Generation / sub-series letters (directly after 8201 / 8211)

| Letter | Meaning | Notes / examples |
|------|------|------|
| (none) | First generation | RTL8201, RTL8211 originals |
| B | Second generation | RTL8201BL, RTL8211B |
| C | Third generation | RTL8201CL/CP, RTL8211C/CL |
| D | Fourth generation | RTL8211DN; **inside the F family D means something else, see below** |
| E | Fifth generation | RTL8201E, RTL8211E/EG |
| F | Sixth generation (current mainstream) | RTL8201F, RTL8211F |
| L | Reduced / low pin count / low voltage variant | RTL8201BL, RTL8211CL, RTL8211E-VL; exact meaning depends on the series |
| N | Package / pin variant | RTL8211DN, RTL8201FN |
| S | Sub-series marker | Combined with F as **FS** (new-generation 1G with SGMII / fibre) |
| I | **Industrial grade** | RTL8211FI, RTL8211FSI; wider temperature range, see §2.3 |
| D (F family only) | **LDO linear supply version** | RTL8211**FD** runs from an LDO; RTL8211F without D uses the on-chip switching regulator |

> Two different Ds:
> — D as a **generation**: RTL8211**D**N (fourth-generation 1G).
> — D as a **supply scheme**: RTL8211F**D** (the F-generation LDO model; the datasheet ordering table explicitly says "LDO model").

### 2.2 Package / feature version codes (after the dash: VB / VL / VS)

| Code | Meaning | Typical part numbers |
|------|------|------|
| VB | The most common **QFN package** version (standard IO voltage) | RTL8211E-VB, RTL8211F (40QFN), RTL8201F-VB |
| VL | **Low voltage / different IO voltage** version | RTL8211E-VL (1.5/1.8V IO, where VB is 3.3/2.5V) |
| VS | **FS-only feature version**: adds PTP (with SyncE); not a plain package code | RTL8211FS-VS, RTL8211FSI-VS |
| EG | The E generation's **64-pin QFN** large package (VB is 48-pin) | RTL8211EG-VB |

### 2.3 Temperature grade and green suffix

| Marker | Meaning |
|------|------|
| **I** in the name (FI / FSI / FDI / FSI-VS) | **Industrial grade**, marked "Industrial grade" in the datasheet ordering table, typically -40°C to +85°C |
| No I | Commercial, typically 0°C to +70°C |
| Trailing **CG** | **Chip Green / Green Package**: lead-free (Pb-free), RoHS compliant; almost every current part number carries it |
| (older parts may have no CG) | Early leaded or unmarked parts |

---

## 3. The RTL8201 100M family (10/100M)

### 3.1 Family overview

The 100M line has two phases:
— **Early MII/SNI phase**: RTL8201 (first generation) → BL → CL/CP, LQFP packages, MAC interface MII (or the reduced SNI interface).
— **Later MII/RMII phase**: RTL8201F/FL/FN, moving to QFN/LQFP, adding **RMII** on the MAC side, integrating WOL/EEE/auto-MDIX, with a unified PHY ID of 0x001cc816.

### 3.2 Variant table

| Part number | PHY ID | Package | MAC interface | LED | Key features / notes |
|------|--------|------|----------|-----|-----------------|
| RTL8201 (first generation, incl. RTL8201L) | early ID | 48-pin LQFP | MII / SNI | — | First-generation 100M PHY |
| RTL8201BL | early ID | 48-pin LQFP | MII / SNI | — | Pin-to-pin compatible with the original |
| RTL8201CL | early ID | LQFP | MII / SNI | — | Separate datasheet (about 39 pages) |
| RTL8201CP | **0x00008201** | LQFP | MII / SNI | — | Auto crossover; **different OUI from the newer parts**, still supported in mainline |
| RTL8201F-VB-CG | **0x001cc816** | **32-pin QFN** | MII / RMII | 2 | Smallest package; co-layout with RTL8201E-VC |
| RTL8201FL-VB-CG | **0x001cc816** | **48-pin LQFP** | MII / RMII | 2 | Co-layout with RTL8201EL |
| RTL8201FN-VB-CG | **0x001cc816** | **48-pin QFN** | MII / RMII | **3** | Most pins, 3 LEDs; co-layout with RTL8211D-VB / RTL8211E-VB / RTL8201EN |

### 3.3 What actually differs between F / FL / FN

All three are **the same die, the same PHY ID (0x001cc816) and the same Rev 1.4 datasheet**; only the package and the LEDs differ:

— **RTL8201F**: 32-pin QFN, smallest, 2 link LEDs.
— **RTL8201FL**: 48-pin LQFP (traditional gull-wing leads) with 2 LEDs; pick it when the board is laid out for LQFP.
— **RTL8201FN**: 48-pin QFN with 3 link LEDs and the fullest pin set; often co-laid out with 1G parts such as the RTL8211E (one footprint accepts either PHY).

Shared features (datasheet Features):
— IEEE 802.3u (100Base-TX) / 802.3 (10Base-T), full and half duplex.
— Dual MII and RMII interface, auto-negotiation, auto-MDIX and automatic polarity correction.
— **WOL (PMEB pin), EEE (802.3az), interrupt support and Link Down power saving**.
— 25MHz crystal/OSC, plus a 50MHz OSC clock input for the MAC.
— 1.1V core from the on-chip switching regulator, 3.3V external supply; 0.11µm CMOS.

### 3.4 Why the RTL8201CP PHY ID looks "different"

— Newer Realtek PHYs use the OUI `0x001cc`, so the 8201F reads `0x001cc816`.
— The older **RTL8201CP reports `0x00008201`** (a different ID encoding, not in standard OUI form).
— Mainline matches it with `PHY_ID_MATCH_EXACT(0x00008201)` and the name "RTL8201CP Ethernet". Seeing that ID means an older CP, not an F-series part.

---

## 4. The RTL8211 1G family (10/100/1000M)

### 4.1 Family overview and generation history

| Generation | Representative parts | PHY ID | Package / process notes |
|------|----------|--------|-----------------|
| First | RTL8211 | 0x001cc910 | Early 1G |
| Second | RTL8211B | 0x001cc912 | — |
| Third | RTL8211C / CL | 0x001cc913 | C = 64 QFN, CL = 48 LQFP; **first to integrate the on-chip switching regulator**, 0.11µm |
| Fourth | RTL8211DN | 0x001cc914 | — |
| Fifth | RTL8211E / E-VL / EG | 0x001cc915 | 48 QFN (VB) / low voltage (VL) / 64 QFN (EG), Rev 1.6 |
| Sixth | RTL8211F / FD / FI / F-VD | 0x001cc916 (F-VD is 0x001cc878) | **40 QFN, 55nm**; F = switching supply, FD = LDO, FI = industrial |
| New generation | RTL8211FS / FSI / VS | separate Rev 1.3 datasheet | 48 QFN; **adds SGMII and fibre mode**, VS carries PTP/SyncE |

### 4.2 Full variant table

| Part number | PHY ID | Package | Supply scheme | Temperature | Special features / notes |
|------|--------|------|----------|------|-----------------|
| RTL8211 | 0x001cc910 | — | — | Commercial | First-generation 1G |
| RTL8211B | 0x001cc912 | — | — | Commercial | Second generation |
| RTL8211C | 0x001cc913 | 64-pin QFN | On-chip switching regulator | Commercial | Third generation, large package |
| RTL8211CL | 0x001cc913 | 48-pin LQFP | On-chip switching regulator | Commercial | Reduced LQFP version of C |
| RTL8211DN | 0x001cc914 | — | — | Commercial | Fourth generation |
| RTL8211E-VB-CG | 0x001cc915 | 48-pin QFN | 3.3/2.5V IO | Commercial | Fifth-generation mainstream, RGMII/GMII |
| RTL8211E-VL-CG | 0x001cc915 | 48-pin QFN | **1.5/1.8V low-voltage IO** | Commercial | Low-voltage version of VB |
| RTL8211EG-VB-CG | 0x001cc915 | **64-pin QFN** | 3.3/2.5V | Commercial | Larger package, more pins |
| RTL8211F-CG | 0x001cc916 | **40-pin QFN** | **Switching regulator** | Commercial | Sixth generation, 55nm, in mass production |
| RTL8211FD-CG | 0x001cc916 | 40-pin QFN | **LDO linear supply** | Commercial | LDO version of F, in mass production |
| RTL8211FI-CG | 0x001cc916 | 40-pin QFN | Switching regulator | **Industrial** | Industrial version of F |
| RTL8211FDI-CG | 0x001cc916 | 40-pin QFN | LDO | **Industrial** | Industrial version of FD |
| RTL8211F-VD | **0x001cc878** | — | — | Commercial | **No PHYCR2 register**, handled specially by the driver (see §4.4) |
| RTL8211FS-CG | see FS datasheet | 48-pin QFN | On-chip switching regulator | Commercial | Adds SGMII/fibre, in mass production |
| RTL8211FSI-CG | see FS datasheet | 48-pin QFN | On-chip switching regulator | **Industrial** | Industrial version of FS |
| RTL8211FS-VS-CG | see FS datasheet | 48-pin QFN | On-chip switching regulator | Commercial | **PTP (plus SyncE)** |
| RTL8211FSI-VS-CG | see FS datasheet | 48-pin QFN | On-chip switching regulator | **Industrial** | Industrial plus PTP/SyncE |

### 4.3 Inside the E generation: VB / VL / EG

All three share one PHY ID (0x001cc915) and one Rev 1.6 datasheet:

— **E-VB**: 48-pin QFN, 3.3V/2.5V IO, the most common choice.
— **E-VL**: 48-pin QFN with IO lowered to **1.5V/1.8V** for low-voltage MAC interfaces; the core difference from VB is the supply and IO level.
— **EG-VB**: **64-pin QFN**, a larger package with more pins and more room for feature expansion.

### 4.4 Why F-VD is special (the real driver logic)

Driver source (`realtek_main.c`):

```c
#define RTL_8211FVD_PHYID   0x001cc878
...
priv->has_phycr2 = !(phy_id == RTL_8211FVD_PHYID);
```

— Ordinary F-series PHYs report `0x001cc916`; **F-VD has its own ID, `0x001cc878`**.
— The driver records this in `has_phycr2`: **only F-VD lacks PHYCR2 (PHY Specific Control Register 2)**; every other F-series part has it.
— Later code checks `if (!priv->has_phycr2) return;` before touching PHYCR2, so nothing reads or writes a register that does not exist on F-VD.
— Conclusion: F-VD is a replacement/upgrade part number for F, and **the only software special case is the missing PHYCR2**; the rest of the register set is compatible.

### 4.5 Inside the F generation: choosing F / FD / FI

— **Supply scheme**: F (and FI) use the **on-chip switching regulator** — efficient, but with switching noise; **FD (and FDI) switch to an LDO**, which is quieter and gives a cleaner rail, better for EMI- or analogue-sensitive designs.
— **Temperature grade**: FI / FDI with the I suffix are **industrial (-40 to 85°C)**; F / FD without I are commercial.
— All four combinations exist: F (switching + commercial), FD (LDO + commercial), FI (switching + industrial), FDI (LDO + industrial); all 40-pin QFN with the same PHY ID.

### 4.6 What FS adds over F

— The package goes back from 40-pin QFN to **48-pin QFN**.
— **A SGMII serial MAC interface** (F only has RGMII/GMII), plus **SerDes / fibre mode**, so it can bridge copper↔fibre or SGMII↔RGMII.
— **The VS version adds PTP (IEEE 1588 hardware timestamping) and SyncE**; plain FS does not have them. The datasheet's PTP chapter is explicitly marked "(RTL8211FS(I)-VS Only)".
— It keeps the F-generation features: WOL, EEE, interrupts, on-chip switching regulator, RGMII.
— Part-number matrix: FS / FSI (industrial or not) × VS or not (PTP or not) — four part numbers.

---

## 5. Register and power-up differences when moving E → F

F is not just a process shrink: some register locations and power-on defaults changed (confirmed against datasheets and PCNs):

| Item | RTL8211E | RTL8211F |
|------|----------|----------|
| Status register PHYSR1 | direct address 0x11 in-page | moved to **page 0xA43, address 0x1A** |
| Interrupt status INSR | address 0x13 | moved to **page 0xA43, address 0x1D** |
| Interrupt enable INER power-on default | almost everything enabled | **only "PHY Register Accessible" enabled**, the rest must be turned on manually |
| On-chip regulator | can be disabled by configuration | **cannot be disabled**, and the power-up sequence requirements change |
| Process | older | 55nm, package shrunk to 40 QFN |

— What this means: register init code written for E may silently fail on F; addresses must be re-derived under the new paging (page select 0x1F / 0x1E).
— Common F-series pages: `0xA43` (PHYCR/PHYSR/INSR), `0xD04` (LED), `0xD08` (RGMII TX/RX), `0xD8A` (WOL), `0xD8C` (PHY address).

---

## 6. PHY IDs across the whole family (for driver matching)

| PHY ID | Parts | Driver match |
|--------|----------|--------------|
| 0x00008201 | RTL8201CP (older 100M) | EXACT |
| 0x001cc816 | RTL8201F/FL/FN (100M) | EXACT |
| 0x001cc910 | RTL8211 (first-generation 1G) | EXACT |
| 0x001cc912 | RTL8211B | EXACT |
| 0x001cc913 | RTL8211C / CL | EXACT |
| 0x001cc914 | RTL8211DN | EXACT |
| 0x001cc915 | RTL8211E / E-VL / EG | EXACT |
| 0x001cc916 | RTL8211F / FD / FI | EXACT |
| 0x001cc878 | RTL8211F-VD (no PHYCR2) | EXACT |
| — | RTL8211FS / FSI / VS | see the separate datasheet (Rev 1.3) |

> Reading the PHY ID at runtime (Clause 22): read register 2 (PHYID1, high 16 bits) and register 3 (PHYID2, low 16 bits), then concatenate into a 32-bit ID.
> On a device, use the `mdio` tool (mdio-netlink) or `ethtool`; the exact commands are given one by one in the register control manuals.

---

## 7. Quick selection guide

— **100M only, very tight board space**: RTL8201F (32 QFN).
— 100M but **traditional LQFP for easy soldering**: RTL8201FL (48 LQFP).
— 100M with **more LEDs / co-layout with 1G parts**: RTL8201FN (48 QFN, 3 LEDs).
— 1G, ordinary RGMII, cost sensitive: **RTL8211F (40 QFN, switching supply)**.
— 1G and **worried about switching-supply noise / EMI**: RTL8211**FD** (LDO).
— 1G in a **wide-temperature industrial environment**: **FI / FDI**.
— 1G with **low-voltage 1.5/1.8V IO**: RTL8211E-**VL**.
— 1G needing **SGMII / fibre / copper-to-fibre bridging**: **RTL8211FS**.
— 1G needing **IEEE 1588 PTP hardware timestamping / SyncE**: RTL8211FS-**VS** (FSI-VS for industrial).
— Parts seen on older boards — 8201CP, 8211B/C/DN and so on — match by PHY ID as listed.
