---
title: 垃圾佬的旧机 Linux 排障实录
date: 2026-12-20 21:50:00
description: 一台 A10-7850K + 华硕 A88XM-PLUS 的旧机装 Linux 的折腾记录：显示异常、网线有连接没网、2016 年的校园网客户端、Realtek 网卡缺驱动自己编译、异常断电把 Firefox 饿到缺包，最后改 BIOS 才稳住。
tags:
  - Linux
  - Ubuntu
  - 硬件
  - 故障排查
  - 驱动
categories:
  - 折腾
toc: true
---

## 前言

![装完系统后的桌面](/img/old-pc-linux-troubleshooting/desktop.jpg)

　　这台旧机终于基本能用了。整个过程没什么高深技术，全是硬件老、驱动缺、断电、补包这些琐碎事堆在一起，一个接一个地冒。趁着还记得清，把顺序理顺记下来，下次再碰到同样的问题不用从零查起。

## 一、配置：一台 FM2+ 时代的机器

| 部件 | 型号 | 备注 |
| :--- | :--- | :--- |
| CPU | AMD A10-7850K | 4 核 + 8 个 GPU 核心（4C+8G），FM2+ 平台 |
| 主板 | 华硕 A88XM-PLUS | |
| 内存 | 8GB DDR3 1333 | 4GB × 2 |
| 硬盘 | ADATA SP900 128GB | 系统盘 |
| 网卡 | Realtek PCIe GbE 系列 | Linux 侧需另装驱动，见第四节 |
| 系统 | Win10 IoT Enterprise LTSC 2021 | 原 Windows 侧；Linux 侧壁纸是 Ubuntu 22.04 的默认水母图，推测装的是 Ubuntu 22.04 |

　　图里 Windows 侧的显卡一栏显示「Microsoft 基本显示适配器」，也就是 APU 核显当时只挂着微软的基础驱动，没装 AMD 的正式驱动。这个细节和后面「显示有问题」是连着的。

![图吧工具箱识别出的硬件信息](/img/old-pc-linux-troubleshooting/hardware.jpg)

## 二、显示异常：换到 Linux 反而好了

　　初始症状是显示不对，第一反应是驱动问题。

- 怀疑方向：APU 核显驱动在 Windows 下没装对，显示模式、刷新率、缩放都可能出问题。
- 验证方式：装双系统，切到 Linux 里看画面。Linux 侧把刷新率调低之后显示正常，没有花屏、也没有扭曲。
- 结论：同一块屏幕、同一块 APU，换系统和刷新率就好，说明硬件本身没坏，问题出在驱动与刷新率配置的组合上。

　　这一步没有深究到具体是哪个驱动版本的 bug，能用就行。旧平台的价值就在于别在驱动上跟它耗。

## 三、有线网：灯亮，但没网

　　装完系统进下一步，插上网线。网口的物理连接是通的，但系统里就是没有网络。

- 先排除物理层：网线插紧、对端网口有灯，链路层正常。
- 再看客户端：校园网认证客户端还是 2016 年的 ldx，版本老，在 Linux 下未必能跑，先放着不折腾。
- 最后看驱动：内核自带的网卡驱动没接管这块 Realtek 芯片，网卡在系统里处于没驱动的状态。

　　三段是串联的：链路通 → 认证客户端老 → 驱动缺。第一条排除掉之后，真正卡住的是第三条。

## 四、Realtek 网卡：下开源源码自己编译

　　系统里缺这块 Realtek PCIe GbE 网卡的 Linux 驱动。这个系列的标准做法是拿 Realtek 发布的开源源码（推测对应 r8168 驱动）下载、编译、加载，三步走。

　　先确认网卡型号：

```bash
lspci -nn | grep -i ethernet
```

　　准备编译环境，需要与当前内核匹配的头文件：

```bash
sudo apt install build-essential linux-headers-$(uname -r)
```

　　把下载的驱动源码解压后编译安装并加载：

```bash
make
sudo make install
sudo modprobe r8168
```

　　加载后网卡就能被识别，链路层和 IP 层都通，后面的折腾才有落点。缺点也明显：驱动是本地编译出来的，换内核版本可能要重编，不如 apt 里的包省心。

## 五、异常断电与 Firefox 缺包

　　驱动刚跑起来，主板开始出问题：用着用着自动断电、异常关机，没有规律。

　　异常关机的副作用出在 Snap 上。Ubuntu 的 Firefox 走 Snap 包，而 snapd 的状态写在 `/var/lib/snapd/state.json`，断电时文件只写了一半，状态就坏了，Firefox 跟着缺包打不开。

　　处理方式与站内另一篇记录一致：移走损坏的状态文件，重启 snapd，再把缺的包补上。当时是重新下了几个缺的包，Firefox 才恢复的：

```bash
sudo mv /var/lib/snapd/state.json /var/lib/snapd/state.json.bak
sudo systemctl restart snapd
sudo snap install gnome-42-2204
```

　　详细排查链路见站内旧文：[Ubuntu 上 Snap 版 Firefox 打不开的排查与修复](/2026/12/01/ubuntu-snap-firefox-state-json/)。

## 六、改 BIOS：主板终于稳了

　　断电的根因不在系统里，而在主板和 CPU 的电源管理设置。按站内《Linux 折腾记录》第五节的同一思路，在 BIOS 里把 CPU 相关的深度节能项调了一下（华硕 A88XM-PLUS 的选项名和教程里的 Intel 平台不同，具体改哪项以实际菜单为准），改完之后不再自动断电，机器才算稳下来。

　　经验很朴素：异常断电先别急着怀疑系统和驱动，如果每次都在负载变化或待机时发生，优先去 BIOS 里查 CPU 节能与供电相关的选项。

## 七、USB 联网与 agent 帮忙排查

　　折腾到中途，最救命的其实是 USB 联网。网线还没打通、驱动还在编译的时候，用 USB 网络共享先上了网，能下驱动源码、能查文档、能让 agent 一起看报错。

　　说实话，这一路的问题要是全靠自己翻论坛，不知道要拖到猴年马月。agent 的作用不是直接给答案，而是把「读日志 → 猜原因 → 试一条命令 → 看结果」这个循环压短，人的精力留给判断哪一步值得试。

## 八、复盘：这轮用上的几条方法

- **先确认现象，再换部件**：显示问题先在 Windows 侧看设备管理器是不是「基本显示适配器」，再换系统验证，避免误换屏幕。
- **有线不通分三层查**：链路（网口灯）→ 驱动（`lspci`、`ethtool`）→ 上层（认证客户端、DHCP）。
- **老网卡查厂商开源驱动**：Realtek PCIe GbE 系列先在 Linux 下用 `lspci` 确认型号，再按 r8168 的源码编译路径走。
- **异常断电先查 BIOS 电源管理**：系统层怎么改都治不了根，CPU 节能选项才是源头。
- **Snap 应用集体罢工时先看 snapd**：`journalctl -xeu snapd` 的报错通常一眼定位。
- **没网就先用 USB 共享**：能上网才有搜文档、下驱动、问 agent 的可能。

　　这台机器现在能上网、能开网页、能跑终端，作为一台旧机，已经够用了。
