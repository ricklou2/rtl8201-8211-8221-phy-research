# RTL PHY · Switch · USB Ethernet · PCIe Ethernet Research

## RTL8201 / RTL8211 / RTL8221 — standalone Ethernet PHY families

[![Type: research notes](https://img.shields.io/badge/Type-research%20notes-2d7dd2.svg)]()
[![Role: PHY](https://img.shields.io/badge/Role-Ethernet%20PHY-8e6fbf.svg)]()
[![Language: English](https://img.shields.io/badge/English-current-success.svg)](#)
[![Language: 简体中文](https://img.shields.io/badge/简体中文-translation-inactive.svg)](README.zh-Hans.md)
[![Language: 繁體中文](https://img.shields.io/badge/繁體中文-translation-inactive.svg)](README.zh-Hant.md)

> **Read this in other languages:**
> [English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

Register-level manuals for six Realtek standalone Ethernet PHYs, one directory per
chip, plus the datasheets and the OpenWrt mainline driver they were checked
against. These are the PHYs that sit next to a MAC or a switch port on almost
every router board — RTL8201 for 100M, RTL8211E/F/FS for GbE, RTL8221B for 2.5G.

A PHY looks trivial until link comes up at the wrong speed, the LED does nothing,
or a board needs a specific RGMII delay. That is exactly what these manuals are
written for: the standard MII register set first, then the vendor extension
registers that actually control the analog side.

## What's inside

| Path | Chip | Line speed | Manual |
|---|---|---|---|
| `rtl8201cp/` | RTL8201CP | 10/100M | 457 lines |
| `rtl8201f/` | RTL8201F | 10/100M | 688 lines |
| `rtl8211e/` | RTL8211E | 10/100/1000M | 762 lines |
| `rtl8211f/` | RTL8211F | 10/100/1000M | 788 lines |
| `rtl8211fs/` | RTL8211FS | 10/100/1000M | 800 lines |
| `rtl8221b/` | RTL8221B | 2.5G / 1G / 100M | 2,440 lines |
| `rtl8201-rtl8211-family-comparison.md` | all of the above | — | 231 lines |

The comparison document and the RTL8201CP, RTL8201F, RTL8211E and RTL8211F register manuals ship in three languages each: the bare `.md` (简体中文), `.en.md` (English) and `.zh-Hant.md` (繁體中文). The other two per-chip register manuals are still Chinese only.

## The family comparison sheet

`rtl8201-rtl8211-family-comparison.md` is the entry point — read it before the
per-chip manuals:

1. **一分钟看懂命名** — how `RTL82xx` numbering maps to speed and generation
2. **后缀字母含义速查** — what `-CG`, `-VB`, `-GR`, `-VD`, `-FL`, `-FN`, `-FD`,
   `-FI`, `-I`, `-VS` change (package, temperature range, interface, PHY sub-variant)
3. **RTL8201 百兆家族** and **RTL8211 千兆家族** — the two lineages, model by model
4. **E → F 的关键寄存器/上电迁移** — the traps when moving a design from RTL8211E
   to RTL8211F: strap pins, reset timing, register defaults that moved
5. **全家族 PHY ID 汇总** — every PHY identifier, for driver matching
6. **选型决策速查** — a short selection table

## Per-chip layout

Every chip directory follows the same shape, so you can jump straight to the
register you need:

```
<chip>/
├── <chip>-register-manual.md        register manual (standard MII + vendor pages)
└── references/
    ├── datasheet/                   vendor datasheet(s) for that chip and its siblings
    ├── openwrt-mainline/            realtek PHY driver from OpenWrt mainline
    │   ├── realtek-v6.6-single.c    single-file driver snapshot (kernel 6.6)
    │   └── realtek-v6.18/           split driver (kernel 6.18): main, hwmon, Kconfig, Makefile
    ├── dal-driver/                  RTL8221B only: Realtek DAL NIC driver source
    └── patches/                     RTL8221B only: 932-rtk822x-xdr6088.patch
```

The manuals cover the standard IEEE 802.3 clause 22/45 register space, then the
vendor-specific pages (LED behaviour, RGMII/SGMII delay, EEE, cable diagnostics,
suspend/resume behaviour, and for RTL8221B the whole 2.5G/SerDes configuration).

## Datasheet coverage

The `references/datasheet/` folders are deliberately broader than the chip in the
directory name, because these PHYs share register maps across generations:
RTL8201/RTL8201CP/RTL8201F, RTL8211B/BL/C/E/EG/F/FD/FI/FS, RTL8211N, RTL8212,
RTL8213B, RTL8214FC, RTL8218B/D, RTL8231.

## Typical uses

Fix a link that only negotiates 100M on a GbE PHY, add RGMII TX/RX delay for a new
board, get the LED behaviour the enclosure expects, enable EEE or cable
diagnostics, port a PHY init sequence into U-Boot, or match a PHY ID so an
existing driver binds.

## Notes

Compiled from public datasheets and the OpenWrt mainline Realtek PHY driver for
technical study. Quoted source and datasheet pages keep their original copyright.

## Disclaimer

PHY register writes can kill the link on a running board, and a bad strap or
delay setting only shows up after the next boot. Keep a serial console, and do not
try these on a device that is your only way in.

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
