# RTL PHY · 交換器 · USB 乙太網路 · PCIe 乙太網路 研究

## RTL8201 / RTL8211 / RTL8221 —— 獨立乙太網路 PHY 家族

[![Type: research notes](https://img.shields.io/badge/Type-研究筆記-2d7dd2.svg)]()
[![Role: PHY](https://img.shields.io/badge/Role-乙太網路%20PHY-8e6fbf.svg)]()
[![Language: 繁體中文](https://img.shields.io/badge/繁體中文-current-success.svg)](#)
[![Language: 简体中文](https://img.shields.io/badge/简体中文-translation-inactive.svg)](README.zh-Hans.md)
[![Language: English](https://img.shields.io/badge/English-translation-inactive.svg)](README.md)

> **其他語言：**
> [English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

六顆 Realtek 獨立乙太網路 PHY 的暫存器級手冊，一顆晶片一個目錄，外加它們核對時依據
的 datasheet 與 OpenWrt 主線驅動。這些 PHY 就貼在幾乎每塊路由器板子的 MAC 或交換埠
旁邊 —— RTL8201 做百兆，RTL8211E/F/FS 做千兆，RTL8221B 做 2.5G。

PHY 看起來很簡單，直到鏈路以錯誤速率起來、LED 不亮，或新板子需要特定的 RGMII 延遲。
這些手冊就是為這些場景寫的：先講標準 MII 暫存器組，再講真正控制類比側的廠商擴充
暫存器。

## 目錄內容

一份對比文件與六篇分晶片暫存器手冊均提供三種語言版本，點擊對應語言即可開啟：

| 文件（行數） | 簡體中文 | English | 繁體中文 |
|---|---|---|---|
| 家族對比（233） | [簡體中文](rtl8201-rtl8211-family-comparison.md) | [English](rtl8201-rtl8211-family-comparison.en.md) | [繁體中文](rtl8201-rtl8211-family-comparison.zh-Hant.md) |
| RTL8201CP 暫存器手冊（459） | [簡體中文](rtl8201cp/rtl8201cp-register-manual.md) | [English](rtl8201cp/rtl8201cp-register-manual.en.md) | [繁體中文](rtl8201cp/rtl8201cp-register-manual.zh-Hant.md) |
| RTL8201F 暫存器手冊（690） | [簡體中文](rtl8201f/rtl8201f-register-manual.md) | [English](rtl8201f/rtl8201f-register-manual.en.md) | [繁體中文](rtl8201f/rtl8201f-register-manual.zh-Hant.md) |
| RTL8211E 暫存器手冊（764） | [簡體中文](rtl8211e/rtl8211e-register-manual.md) | [English](rtl8211e/rtl8211e-register-manual.en.md) | [繁體中文](rtl8211e/rtl8211e-register-manual.zh-Hant.md) |
| RTL8211F 暫存器手冊（790） | [簡體中文](rtl8211f/rtl8211f-register-manual.md) | [English](rtl8211f/rtl8211f-register-manual.en.md) | [繁體中文](rtl8211f/rtl8211f-register-manual.zh-Hant.md) |
| RTL8211FS 暫存器手冊（802） | [簡體中文](rtl8211fs/rtl8211fs-register-manual.md) | [English](rtl8211fs/rtl8211fs-register-manual.en.md) | [繁體中文](rtl8211fs/rtl8211fs-register-manual.zh-Hant.md) |
| RTL8221B 暫存器手冊（2442） | [簡體中文](rtl8221b/rtl8221b-register-manual.md) | [English](rtl8221b/rtl8221b-register-manual.en.md) | [繁體中文](rtl8221b/rtl8221b-register-manual.zh-Hant.md) |

不帶後綴的 `.md` 為簡體中文、`.en.md` 為英文、`.zh-Hant.md` 為繁體中文，每篇檔案頂部均有語言互跳連結。

## 家族對照表

`rtl8201-rtl8211-family-comparison.md` 是入口，建議先讀它再看各晶片手冊：

1. **一分鐘看懂命名** —— `RTL82xx` 編號如何對應速率與世代
2. **後綴字母含義速查** —— `-CG`、`-VB`、`-GR`、`-VD`、`-FL`、`-FN`、`-FD`、`-FI`、
   `-I`、`-VS` 各自改變了什麼（封裝、溫度範圍、介面、PHY 子型號）
3. **RTL8201 百兆家族** 與 **RTL8211 千兆家族** —— 兩條產品線，逐型號
4. **E → F 的關鍵暫存器／上電遷移** —— 從 RTL8211E 換到 RTL8211F 的坑：strap 腳位、
   重置時序、搬了位置的暫存器預設值
5. **全家族 PHY ID 彙總** —— 每個 PHY 識別碼，供驅動匹配
6. **選型決策速查** —— 一張短表

## 各晶片目錄結構

每個晶片目錄形狀一致，方便直接翻到要的暫存器：

```
<chip>/
├── <chip>-register-manual.md        暫存器手冊（標準 MII + 廠商頁）
└── references/
    ├── datasheet/                   該晶片及其同代產品的廠商 datasheet
    ├── openwrt-mainline/            OpenWrt 主線的 Realtek PHY 驅動
    │   ├── realtek-v6.6-single.c    單檔案版快照（核心 6.6）
    │   └── realtek-v6.18/           拆分版（核心 6.18）：main、hwmon、Kconfig、Makefile
    ├── dal-driver/                  僅 RTL8221B：Realtek DAL NIC 驅動原始碼
    └── patches/                     僅 RTL8221B：932-rtk822x-xdr6088.patch
```

手冊先講標準 IEEE 802.3 clause 22/45 暫存器空間，再講廠商私有頁（LED 行為、
RGMII/SGMII 延遲、EEE、纜線診斷、暫停／喚醒行為，RTL8221B 還包括整套 2.5G/SerDes
設定）。

## Datasheet 覆蓋

`references/datasheet/` 故意比目錄名那顆晶片更寬，因為這些 PHY 跨代共用暫存器映射：
RTL8201/RTL8201CP/RTL8201F、RTL8211B/BL/C/E/EG/F/FD/FI/FS、RTL8211N、RTL8212、
RTL8213B、RTL8214FC、RTL8218B/D、RTL8231。

## 典型用途

修千兆 PHY 只協商到 100M 的鏈路、給新板子加 RGMII TX/RX 延遲、讓 LED 符合外殼預期、
開 EEE 或纜線診斷、把 PHY 初始化序列搬進 U-Boot，或對 PHY ID 讓現有驅動能綁定。

## 說明

內容依據公開 datasheet 與 OpenWrt 主線 Realtek PHY 驅動整理，用於技術研究。引用的
原始碼與 datasheet 頁面保留其原始著作權。

## 免責聲明

在運行中的板子上寫 PHY 暫存器可能直接把鏈路寫死，而 strap 或延遲設錯往往要到下次
開機才暴露。請保留序列埠主控台，不要拿唯一的進入通道去試。
