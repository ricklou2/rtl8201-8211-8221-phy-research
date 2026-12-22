# RTL PHY · 交换机 · USB 以太网 · PCIe 以太网 研究

## RTL8201 / RTL8211 / RTL8221 —— 独立以太网 PHY 家族

[![Type: research notes](https://img.shields.io/badge/Type-研究笔记-2d7dd2.svg)]()
[![Role: PHY](https://img.shields.io/badge/Role-以太网%20PHY-8e6fbf.svg)]()
[![Language: 简体中文](https://img.shields.io/badge/简体中文-current-success.svg)](#)
[![Language: 繁體中文](https://img.shields.io/badge/繁體中文-translation-inactive.svg)](README.zh-Hant.md)
[![Language: English](https://img.shields.io/badge/English-translation-inactive.svg)](README.md)

> **其他语言：**
> [English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

六颗 Realtek 独立以太网 PHY 的寄存器级手册，一颗芯片一个目录，外加它们核对时依据的
datasheet 与 OpenWrt 主线驱动。这些 PHY 就贴在几乎每块路由器板子的 MAC 或交换端口
旁边 —— RTL8201 做百兆，RTL8211E/F/FS 做千兆，RTL8221B 做 2.5G。

PHY 看起来很简单，直到链路以错误速率起来、LED 不亮，或者新板子需要特定的 RGMII 延时。
这些手册就是为这些场景写的：先讲标准 MII 寄存器组，再讲真正控制模拟侧的厂商扩展
寄存器。

## 目录内容

| 路径 | 芯片 | 线速 | 手册行数 |
|---|---|---|---|
| `rtl8201cp/` | RTL8201CP | 10/100M | 457 行 |
| `rtl8201f/` | RTL8201F | 10/100M | 688 行 |
| `rtl8211e/` | RTL8211E | 10/100/1000M | 762 行 |
| `rtl8211f/` | RTL8211F | 10/100/1000M | 788 行 |
| `rtl8211fs/` | RTL8211FS | 10/100/1000M | 800 行 |
| `rtl8221b/` | RTL8221B | 2.5G / 1G / 100M | 2440 行 |
| `rtl8201-rtl8211-family-comparison.md` | 上述全部 | — | 231 行 |

对比文档与 RTL8201CP、RTL8201F、RTL8211E、RTL8211F、RTL8211FS 寄存器手册各有三个语言版本：不带后缀的 `.md`（简体）、`.en.md`（英文）、`.zh-Hant.md`（繁体）。RTL8221B 手册目前仍是中文。

## 家族对照表

`rtl8201-rtl8211-family-comparison.md` 是入口，建议先读它再看各芯片手册：

1. **一分钟看懂命名** —— `RTL82xx` 编号如何对应速率与代次
2. **后缀字母含义速查** —— `-CG`、`-VB`、`-GR`、`-VD`、`-FL`、`-FN`、`-FD`、`-FI`、
   `-I`、`-VS` 各自改变了什么（封装、温度范围、接口、PHY 子型号）
3. **RTL8201 百兆家族** 与 **RTL8211 千兆家族** —— 两条产品线，逐型号
4. **E → F 的关键寄存器/上电迁移** —— 从 RTL8211E 换到 RTL8211F 的坑：strap 引脚、
   复位时序、搬了位置的寄存器默认值
5. **全家族 PHY ID 汇总** —— 每个 PHY 标识码，供驱动匹配
6. **选型决策速查** —— 一张短表

## 各芯片目录结构

每个芯片目录形状一致，方便直接翻到要的寄存器：

```
<chip>/
├── <chip>-register-manual.md        寄存器手册（标准 MII + 厂商页）
└── references/
    ├── datasheet/                   该芯片及其同代产品的厂商 datasheet
    ├── openwrt-mainline/            OpenWrt 主线的 Realtek PHY 驱动
    │   ├── realtek-v6.6-single.c    单文件版快照（内核 6.6）
    │   └── realtek-v6.18/           拆分版（内核 6.18）：main、hwmon、Kconfig、Makefile
    ├── dal-driver/                  仅 RTL8221B：Realtek DAL NIC 驱动源码
    └── patches/                     仅 RTL8221B：932-rtk822x-xdr6088.patch
```

手册先讲标准 IEEE 802.3 clause 22/45 寄存器空间，再讲厂商私有页（LED 行为、
RGMII/SGMII 延时、EEE、线缆诊断、挂起/唤醒行为，RTL8221B 还包括整套 2.5G/SerDes
配置）。

## Datasheet 覆盖

`references/datasheet/` 故意比目录名那颗芯片更宽，因为这些 PHY 跨代共用寄存器映射：
RTL8201/RTL8201CP/RTL8201F、RTL8211B/BL/C/E/EG/F/FD/FI/FS、RTL8211N、RTL8212、
RTL8213B、RTL8214FC、RTL8218B/D、RTL8231。

## 典型用途

修千兆 PHY 只协商到 100M 的链路、给新板子加 RGMII TX/RX 延时、让 LED 符合外壳预期、
开 EEE 或线缆诊断、把 PHY 初始化序列搬进 U-Boot，或对 PHY ID 让现有驱动能绑定。

## 说明

内容依据公开 datasheet 与 OpenWrt 主线 Realtek PHY 驱动整理，用于技术研究。引用的
源码与 datasheet 页面保留其原始版权。

## 免责声明

在运行中的板子上写 PHY 寄存器可能直接把链路写死，而 strap 或延时设错往往要到下次
开机才暴露。请保留串口控制台，不要拿唯一的进入通道去试。
