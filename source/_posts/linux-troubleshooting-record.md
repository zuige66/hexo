---
title: Linux折腾记录
date: 2026-12-02 16:07:00
updated: 2026-12-02 17:02:00
description: 五段 Linux 排障与配置实录，覆盖内存识别、输入法切换、/home 迁移机械盘、Firefox 与字体故障、AMD 平台待机死机，配流程图、对照表与可复现命令。
mermaid: true
tags:
  - Linux
  - Ubuntu
  - 硬件
  - 故障排查
  - 双系统
categories:
  - 折腾
toc: true
---

## 前言

　　这台机器装的是 Ubuntu，排查过程中同时涉及 Windows 双系统和底层 BIOS 设置。五段问题彼此独立，但思路完全一致：先用命令确认现象，再顺着报错定位原因，最后用可复现的验证收尾。

```mermaid
graph LR
    A[确认现象] --> B[定位原因]
    B --> C[执行修复]
    C --> D[验证闭环]
    D -. 失败时回到第一步 .-> A

    classDef key fill:#fff,stroke:#c0392b,stroke-width:2px,color:#c0392b;
    classDef normal fill:#f5f5f5,stroke:#4b4b4b,stroke-width:1px,color:#1a1a1a;
    class A,B,C normal;
    class D key;
```

　　下面把每段过程整理成能照着做的步骤，命令、输出和参数都按当时的终端记录保留。

## 一、橡皮擦修好一条内存

　　机器装了两条 4GB 金士顿 DDR3 1333，系统只认出一条。先看软件层看到的现象，再决定要不要拆机箱。

### 现象与应用环境

- 适用环境：Linux 发行版，DDR3 台式机内存，系统识别容量少于实际安装容量。
- 确认命令：`sudo dmidecode -t 17` 查槽位，`free -h` 查可用容量。
- 实际输出：`dmidecode -t 17` 只显示 DIMM_A2 一条 4GB Kingston DDR3 1333，其余三个槽位全部显示 `Size: No Module Installed`；`free -h` 同样只有 4GB。命令只是如实转达 BIOS 的判断，问题不在系统层。

```mermaid
graph TD
    A[free -h 只看到 4GB<br/>实际装了 8GB] --> B[sudo dmidecode -t 17<br/>软件层确认]
    B --> C[三个槽位显示 No Module Installed<br/>BIOS 自检没读到 SPD]
    C --> D[断电取出内存条<br/>橡皮擦擦金手指两面]
    D --> E[重新插回并扣紧卡扣]
    E --> F{再跑 dmidecode 和 free -h}
    F -->|识别到两条 4GB| G[修复完成<br/>建议定期清灰]
    F -->|仍然只认一条| H[单条轮换 互换槽位<br/>做交叉测试]

    classDef key fill:#fff,stroke:#c0392b,stroke-width:2px,color:#c0392b;
    classDef normal fill:#f5f5f5,stroke:#4b4b4b,stroke-width:1px,color:#1a1a1a;
    classDef warn fill:#fff,stroke:#c0392b,stroke-width:1px,color:#c0392b;
    class D,E key;
    class A,B,C,F,G normal;
    class H warn;
```

### 原因

- 内存条金手指氧化或沾染污垢，与插槽触点之间接触电阻增大，信号传输不稳定。
- BIOS 在开机自检（POST）阶段读取该内存条的 SPD 信息失败，于是把所在槽位上报为空槽。
- 橡皮擦的轻微研磨作用能去除金手指表面的氧化层和污垢，恢复金属触点导电性。这是排查内存接触不良最经典、成本最低的方法，对 DDR3 这类使用较久、金手指容易氧化的平台尤其有效。

### 操作步骤

1. 关机断电并拔掉电源线，按下内存槽两端卡扣取出内存条。
2. 用橡皮擦沿金手指两面各擦几遍，再清理残留碎屑。
3. 把内存条对准缺口压回槽位，确认两端卡扣都扣紧。
4. 通电开机，执行 `sudo dmidecode -t 17` 和 `free -h` 验证。

### 验证与失败处理

| 检查项 | 修复前 | 修复后预期 |
| :--- | :--- | :--- |
| `dmidecode -t 17` | 仅 DIMM_A2 显示 4GB，其余为空槽 | 两条 4GB 都被识别 |
| `free -h` 总容量 | 约 4GB | 约 8GB |

> 若擦拭后仍只认一条，进入交叉测试：单条轮换、互换槽位，区分是内存条问题还是插槽或主板问题。环境潮湿或灰尘较多时氧化可能复发，建议定期清灰。

## 二、输入法与快捷键

　　Ubuntu 的 GNOME 桌面沿用一套和 Windows 不同的快捷键逻辑，输入法切换没有 Windows 顺手，先从框架和切换键入手。

### 选对输入法框架

- 适用环境：Ubuntu 桌面环境，需要输入中文，习惯 Windows 的 Shift 切换方式。
- 在 `im-config` 配置界面不要选 xim，推荐 ibus（最稳妥）或 fcitx5（扩展性强）。
- 终端安装 fcitx5 及拼音引擎、中文附加组件后，回到 `im-config` 选中 fcitx5，注销或重启让配置生效。

### 两套切换逻辑对照

| 动作 | Windows 习惯 | Ubuntu 的 Fcitx5 |
| :--- | :--- | :--- |
| 切换输入法 | Shift | Ctrl + Space |
| 中英文临时切换 | Ctrl + Space | Shift |
| 扩展快捷键 | Ctrl + Shift 系列常用 | 避免与浏览器全局键冲突 |

　　Ctrl + Shift 有时会和系统或浏览器的全局快捷键冲突，例如 Firefox 的开发者工具，建议优先使用 Ctrl + Space。

### 添加拼音与验证

1. 打开「Fcitx 配置」-「输入法」- 添加「拼音」。
2. 确保第一个输入法仍是英文键盘（键盘 - English (US)），处于非激活状态。
3. 在任意输入框按 Ctrl + Space 切出拼音，输入一段常见中文词的拼音，确认候选栏正常出词。

> 打不出词通常是词库不全或拼音没敲完整，可尝试启用云拼音或更换 Rime 引擎。

### 浏览器快捷键冲突

- 在 Firefox 里按 Ctrl + Shift + C 不是复制，而是「检查元素」。
- 日常复制直接用 Ctrl + C；若想强制改键，可安装扩展 Ctrl + Shift + C Should Copy。

## 三、把 /home 迁到机械盘

　　硬件是一块 128G 固态（系统盘）加一块后加的 500G 机械盘。目标是系统跑固态、个人数据放机械，最终方案为把整个 `/home` 迁移到机械盘。

### 分区现状与目标

- 适用环境：固态容量紧张、另有一块机械盘可用的 Linux 系统，操作前确认机械盘上没有需要保留的数据。
- 查看命令：`lsblk` 和 `sudo fdisk -l /dev/sda`。
- 现状：`lsblk` 发现机械盘 `/dev/sda` 已有 GPT 分区表和一个 465.8G 的 NTFS 分区（原标签「雷电模拟器」）。

| 分区 | 挂载点 | 容量 | 用途 |
| :--- | :--- | :--- | :--- |
| 固态 `/dev/sdb4` | `/` | 48G，已用 11G | 系统和软件 |
| 机械 `/dev/sda1` | `/home` | 458G，已用 683M | 所有个人数据 |

### 迁移步骤

1. 确认旧 NTFS 分区没有需要保留的数据，用 `sudo blkid /dev/sda1` 记下 UUID。
2. 执行 `sudo mkfs.ext4 /dev/sda1` 格式化为 ext4。
3. 执行 `sudo mkdir -p /mnt/newhome` 与 `rsync -aAXv /home/ /mnt/newhome/` 复制家目录，`-aAXv` 保留权限、扩展属性和硬链接。
4. 执行 `du -sh /mnt/newhome` 核对复制体积，应与原 `/home` 的 672M 接近。
5. 执行 `sudo mv /home /home_old && sudo mkdir /home` 替换挂载点。
6. 在 `/etc/fstab` 加入 UUID 挂载行，用 `sudo mount -a` 测试。
7. 重启确认无误后清理 `/home_old`。

**写入 `/etc/fstab` 的挂载行：**

```text
UUID=c45175b5-c796-4da7-97d0-0fa12b250aab /home ext4 defaults 0 2
```

> 警告：`sudo mkfs.ext4 /dev/sda1` 会清空旧 NTFS 分区的全部数据，且不可恢复。用 UUID 而不是设备名，是为了防止盘符变动导致挂载错乱。

### 验证与失败处理

```bash
sudo mount -a
df -h /home
mount | grep home
```

- 验证：三条命令确认 `/home` 指向机械盘分区后，再重启系统。
- 失败处理：`mount -a` 报错时先核对 fstab 里的 UUID 是否与 `blkid` 输出一致，改完重新测试再重启，避免进不了系统。
- 迁移后浏览器下载、桌面、文档等默认进机械盘，apt 和 snap 安装的软件仍在固态。重装系统时不要格式化 `/home` 分区，数据可以保留。

## 四、Firefox 闪退、代理与字体

　　三个故障连着出现，单独一个 Firefox 打不开就能牵出 Snap 服务、代理设置和中文字体三条线。

### 适用环境与故障链路

- 适用环境：Ubuntu GNOME 桌面，Firefox 为 Snap 包，网络环境使用代理。
- 故障链路：桌面打不开 → 终端看报错 → 查 snapd 日志 → 定位损坏文件 → 修复并验证。

```mermaid
graph TD
    A[桌面点 Firefox 图标<br/>图标转圈后消失] --> B[终端运行 firefox<br/>看到 connection refused]
    B --> C[journalctl -u snapd<br/>查服务日志]
    C --> D[定位 state.json 损坏<br/>invalid character 报错]
    D --> E[备份损坏文件<br/>重启 snapd]
    E --> F[status 显示 active<br/>Firefox 能打开]

    classDef key fill:#fff,stroke:#c0392b,stroke-width:2px,color:#c0392b;
    classDef normal fill:#f5f5f5,stroke:#4b4b4b,stroke-width:1px,color:#1a1a1a;
    class D,E key;
    class A,B,C,F normal;
```

### Firefox 闪退的定位与修复

1. 点击任务栏 Firefox 图标，转圈几秒后消失，窗口始终不出现。
2. 在终端输入 `firefox` 启动，看到 `connection refused`（无法连接 snapd 服务）和 `not connected to gnome-42-2204 interface`（缺少桌面组件接口）。
3. 执行 `journalctl -u snapd | tail -30`，找到关键报错 `cannot read state: invalid character '\x00' in string literal`。
4. 确认 Snap 的核心状态文件 `/var/lib/snapd/state.json` 损坏，通常由异常关机或强制断电导致。文件损坏让 snapd 后台服务彻底崩溃，所有基于 Snap 的应用随之罢工。
5. 重命名备份损坏文件，重启服务，系统会自动重建状态文件。

```bash
sudo mv /var/lib/snapd/state.json /var/lib/snapd/state.json.bak
sudo systemctl restart snapd
systemctl status snapd
```

- 验证：`systemctl status snapd` 显示 active (running)，Firefox 随即能打开。

### 代理与 SSL 报错

| 环境 | 现象 | 处理 |
| :--- | :--- | :--- |
| 未开代理 | 打不开百度，报「代理服务器拒绝连接」 | 检查系统代理设置 |
| 开启代理 | 百度能进但页面乱码 | 菜单「查看」-「文字编码」手动指定 Unicode (UTF-8) |
| 开启代理 | GitHub 报 `PR_END_OF_FILE_ERROR` | 关闭 DoH 或清除浏览器 SSL 缓存 |

- `apt update` 正常，证明底层网络没问题，故障出在 Firefox 自身的代理配置。
- 在 Firefox「网络设置」中选「使用系统代理」或「不使用代理」（取决于实际网络环境），代理软件开启规则或 PAC 模式，做到国内直连、国外走代理。

### 中文字体缺失

1. Firefox 高级字体设置里全是 DejaVu 等英文字体，找不到 CJK 字体，网页排版异常或乱码。
2. 原因只是 Ubuntu 未安装基础中文字体包。
3. 安装字体并刷新缓存，再重启浏览器。

```bash
sudo apt install fonts-noto-cjk
sudo fc-cache -fv
fc-list :lang=zh
```

- 验证：`fc-list :lang=zh` 列出 Noto Sans CJK SC 等字体，浏览器设置里即可选择。
- 失败处理：安装包名是 `noto`，拼错成 `nono` 会提示「无法定位软件包」。

> 经验：图形界面应用打不开时，先去终端敲命令启动，看具体报错代码。虚拟机和电脑关机要用系统菜单或 `sudo poweroff` 正常关机，切忌强行断电，否则极易损坏系统状态文件。使用代理时确保浏览器的 DoH 设置与代理软件运行模式不冲突，国内网站建议直连。Linux 终端对拼写极其严格，可巧用 Tab 键自动补全。

## 五、AMD 平台待机死机

　　问题背景是打完游戏后待机死机、鼠标键盘无反应。最初参考 B 站教程（Intel 10400F 平台）试图通过关闭 BIOS 中的 C STATES 解决，但机器是华硕 AM3+ 平台，BIOS 界面与教程完全不同，既找不到 Intel 平台对应的 C STATES，也找不到 AMD 平台常见的 Global C-state Control 总开关。待机死机多与 CPU 或显卡在低负载时进入深度节能或休眠状态、唤醒失败有关。

### 排查顺序

- 适用环境：华硕 AM3+ 平台，Windows 与 Ubuntu 双系统，游戏后待机出现死机、外设无响应。
- 先改 BIOS，再观察两个系统，最后按系统分别补配置。

```mermaid
graph TD
    A[游戏后待机死机<br/>外设无响应] --> B[第一步 BIOS 层<br/>关 C6 Mode / PowerNow / APM]
    B --> C[第二步 观察 Windows 和 Ubuntu<br/>Windows 稳了 Ubuntu 还死机吗]
    C -->|否| D[BIOS 设置已解决<br/>保持现状]
    C -->|是| E[第三步 Ubuntu 层<br/>PowerMizer / pcie_aspm / S0ix]
    E --> F[查看 dmesg 日志<br/>定位剩余问题]

    classDef key fill:#fff,stroke:#c0392b,stroke-width:2px,color:#c0392b;
    classDef normal fill:#f5f5f5,stroke:#4b4b4b,stroke-width:1px,color:#1a1a1a;
    class B,E key;
    class A,C,D,F normal;
```

### BIOS 层设置

| 选项 | 目标值 | 作用 |
| :--- | :--- | :--- |
| C6 Mode | Disabled | 关闭深度休眠，核心操作 |
| AMD PowerNow function（Cool 'n' Quiet） | Disabled | 关闭 CPU 自动变频 |
| APM Master enable | Disabled | 关闭性能状态管理 |

　　在华硕 BIOS 的 Advanced\CPU Configuration 界面逐项修改，按 F10 保存并重启。

### Windows 层设置

- 显卡在电源状态转换时失败会导致驱动重置超时，对应三处调整。
- NVIDIA 控制面板的电源管理模式设为「最高性能优先」。
- Windows 电源选项中关闭「PCIe 链路状态电源管理」。
- 通过注册表修改禁用显卡超时检测和恢复（TDR）的自动省电功能。

### Ubuntu 层设置

　　Windows 的注册表、电源计划和 NVIDIA 控制面板设置只对 Windows 生效，双系统里的 Ubuntu 需要单独配置。

1. GPU 电源模式：终端运行 `sudo nvidia-settings`，在 PowerMizer 中改为 Prefer Maximum Performance；或编辑 `/etc/X11/xorg.conf`，在 `Section "Device"` 中添加下方参数。
2. 关闭 PCIe ASPM：编辑 `/etc/default/grub`，在 `GRUB_CMDLINE_LINUX_DEFAULT` 引号内加入 `pcie_aspm=off`，然后运行 `sudo update-grub` 并重启。
3. 防止驱动休眠：在 `/etc/modprobe.d/` 新建 `nvidia.conf`，加入 `options nvidia NVreg_EnableS0ixPowerManagement=0`，然后运行 `sudo update-initramfs -u` 并重启。

**xorg.conf 中添加的参数：**

```text
Option "RegistryDwords" "PowerMizerEnable=0x1; PerfLevelSrc=0x2222; PowerMizerDefaultAC=0x3"
```

### 验证与失败处理

- 验证：先观察 Windows 是否还死机，Windows 稳定后再看 Ubuntu。
- 失败处理：修改 Linux 配置文件前先备份。问题依旧时查看内核日志定位原因。

```bash
dmesg | grep -i nvidia
dmesg | grep -i pcie
```
