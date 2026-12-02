---
title: 老电脑折腾记录
date: 2026-12-02 16:07:00
description: 一台老电脑的五段排障实录，从内存金手指氧化、Ubuntu 输入法与软件安装，到 /home 迁移机械盘、Firefox 与字体故障，再到 AMD 老平台待机死机。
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

　　一台老电脑连续遇到五类问题：开机只认半数的内存、Ubuntu 里输入法和微信 QQ 不顺手、固态盘空间不够想把家目录挪到机械盘、Firefox 闪退加网页乱码、打完游戏待机就死机。下面按发生顺序记录排查过程和最终配置，命令、报错和关键参数都按当时的终端输出保留。

## 一、橡皮擦救回一条内存

　　机器装了两条 4GB 金士顿 DDR3 1333，系统只认出一条。先用软件层面的命令确认现象：

```bash
sudo dmidecode -t 17
free -h
```

　　`dmidecode -t 17` 只显示 DIMM_A2 一条 4GB Kingston DDR3 1333，其余三个槽位全部显示 `Size: No Module Installed`，`free -h` 同样只有 4GB。命令只是如实转达 BIOS 的判断，问题不在系统层。

- **根本原因**：内存条金手指氧化或沾染污垢，与插槽触点之间接触电阻增大，信号传输不稳定。BIOS 在开机自检（POST）阶段读取该内存条的 SPD 信息失败，于是把所在槽位上报为空槽。
- **为什么橡皮擦有效**：橡皮擦的轻微研磨作用能去除金手指表面的氧化层和污垢，恢复金属触点的导电性。这是排查内存接触不良最经典、成本最低的方法之一，对 DDR3 这类使用较久、金手指容易氧化的平台尤其有效。
- **排查顺序**：先看系统层，用 `dmidecode` 和 `free -h` 确认系统实际只认到 4GB，排除系统误报；再查物理层，断电重插、擦拭金手指，解决接触不良；最后做交叉测试，单条轮换、互换槽位，区分是内存条问题还是插槽或主板问题。这次正好命中第一类高概率原因，擦拭后直接恢复。
- **验证闭环**：重新插回后确保两端卡扣都扣紧，再跑一次 `sudo dmidecode -t 17` 和 `free -h`，确认两条 4GB 都被识别、总容量约 8GB。
- **后续建议**：环境潮湿或灰尘较多时氧化可能再次发生，建议定期清灰。

## 二、Ubuntu 输入法与聊天软件

　　Ubuntu 的 GNOME 桌面沿用一套和 Windows 不同的快捷键逻辑，装软件时也和 Windows 的习惯不一样。把这次遇到的几处差异记在一起。

- **输入法框架选择**：在 `im-config` 配置界面不要选 xim，推荐 ibus（最稳妥）或 fcitx5（扩展性强）。终端安装 fcitx5 及拼音引擎、中文附加组件后，回到 `im-config` 选中 fcitx5，注销或重启让配置生效。
- **切换逻辑差异**：Windows 习惯用 Shift 切换中英文、Ctrl + Space 切换输入法；Ubuntu 的 Fcitx5 默认用 Ctrl + Space 切换输入法，Shift 是中英文临时切换（中文输入状态下按一下切到英文，再按切回）。Ctrl + Shift 有时会和系统或浏览器的全局快捷键冲突，例如 Firefox 的开发者工具，建议优先使用 Ctrl + Space。
- **添加拼音**：打开「Fcitx 配置」-「输入法」- 添加「拼音」。确保第一个输入法仍是英文键盘（键盘 - English (US)），处于非激活状态。
- **词库不全**：打不出「微信」等词，通常是词库不全或拼音没敲完整，可尝试启用云拼音或更换 Rime 引擎。
- **微信安装**：从[微信官网](https://weixin.qq.com/)的 Linux 入口下载 `.deb` 安装包。终端运行 `uname -m` 显示 `x86_64` 就下载 x86/amd64 版。安装命令为 `sudo apt install ./WeChatLinux_x86_64.deb`，终端显示「正在设置 wechat」即成功，末尾的 N: 警告可忽略。按 Super 键搜索「微信」，或终端输入 `wechat` 启动。微信里打不出中文时，尝试 `export QT_IM_MODULE=fcitx` 后再启动。
- **QQ 安装踩坑**：`sudo apt install ./linuxqq_*.deb` 会报错，因为 apt 不支持通配符 `*`，必须写完整文件名。改用完整文件名 `./QQ_3.2.35_261103_amd64_01.deb` 后又报「还剩 8 字节没有读出」，说明安装包下载不完整或已损坏。去 [QQ Linux 官网](https://im.qq.com/linuxqq/)重新下载完整安装包，再用 `sudo apt install ./完整文件名.deb` 安装即可。
- **浏览器快捷键冲突**：在 Firefox 里按 Ctrl + Shift + C 不是复制，而是「检查元素」。日常复制直接用 Ctrl + C；若想强制改键，可安装扩展 Ctrl + Shift + C Should Copy。

## 三、把 /home 迁到机械盘

　　硬件是一块 128G 固态（系统盘）加一块后加的 500G 机械盘。目标是系统跑固态、个人数据放机械，最终方案为把整个 `/home` 迁移到机械盘。

- **查看分区**：`lsblk` 发现机械盘 `/dev/sda` 已有 GPT 分区表和一个 465.8G 的 NTFS 分区（原标签「雷电模拟器」）。
- **格式化前的警告**：`sudo mkfs.ext4 /dev/sda1` 会清空旧 NTFS 分区的全部数据，且不可恢复。确认分区里没有需要保留的内容后再执行。
- **复制家目录**：`rsync -aAXv /home/ /mnt/newhome/` 把家目录 672M 完整复制到机械盘，`-aAXv` 保留权限、扩展属性和硬链接。
- **替换挂载点**：`sudo mv /home /home_old && sudo mkdir /home` 把原家目录改名，再新建一个空的 `/home`。
- **写入 fstab**：在 `/etc/fstab` 加入 `UUID=c45175b5-c796-4da7-97d0-0fa12b250aab /home ext4 defaults 0 2`。用 UUID 而不是设备名，防止盘符变动导致挂载错乱。
- **测试与清理**：`sudo mount -a` 测试通过，重启验证成功后清理 `/home_old`。

　　迁移完成后的结构：

- 固态 `/dev/sdb4` 挂载到 `/`：48G，已用 11G，放系统和软件。
- 机械 `/dev/sda1` 挂载到 `/home`：458G，已用 683M，放所有个人数据。
- 浏览器下载、桌面、文档等默认进机械盘，apt 和 snap 安装的软件仍在固态。

　　重装系统时不要格式化 `/home` 分区，数据可以保留。改完 fstab 必须先 `sudo mount -a` 测试再重启，否则可能进不了系统。

## 四、Firefox 闪退、代理与字体

　　这一段是完整的 Linux 桌面排障，三个故障连着出现，单独一个 Firefox 打不开就能牵出 Snap 服务、代理设置和中文字体三条线。

- **Firefox 闪退现象**：点击任务栏 Firefox 图标，转圈几秒后消失，窗口始终不出现。
- **终端报错**：在终端输入 `firefox` 启动，看到 `connection refused`（无法连接 snapd 服务）和 `not connected to gnome-42-2204 interface`（缺少桌面组件接口）。尝试重启 snapd 服务失败，`journalctl` 里出现关键报错 `cannot read state: invalid character '\x00' in string literal`。
- **根本原因**：Snap 的核心状态文件 `/var/lib/snapd/state.json` 损坏，通常由异常关机或强制断电导致。文件损坏让 snapd 后台服务彻底崩溃，所有基于 Snap 的应用（如 Firefox）随之罢工。
- **修复办法**：先重命名备份损坏文件 `sudo mv /var/lib/snapd/state.json /var/lib/snapd/state.json.bak`，再执行 `sudo systemctl restart snapd`。系统会自动重建状态文件，snapd 恢复 active (running)，Firefox 随即能打开。
- **代理与 SSL 报错**：未开代理时 Firefox 打不开百度，报「代理服务器拒绝连接」；开启代理后能进百度，但页面严重乱码，访问 GitHub 报 `PR_END_OF_FILE_ERROR`（安全连接失败）。`apt update` 正常，证明底层网络没问题，故障出在 Firefox 自身的代理配置。GitHub 报错是代理软件与浏览器之间的 SSL 握手被干扰，百度乱码是浏览器字符编码识别错误。
- **代理处理**：在 Firefox 的「网络设置」中选择「使用系统代理」或「不使用代理」（取决于实际网络环境），并在代理软件中开启规则或 PAC 模式，做到国内直连、国外走代理。
- **GitHub 报错处理**：关闭 Firefox 设置中的「基于 HTTPS 的 DNS (DoH)」，或清除浏览器的 SSL 缓存。
- **百度乱码处理**：在浏览器菜单栏「查看」-「文字编码」中，手动指定为 Unicode (UTF-8)。
- **中文字体缺失**：Firefox 高级字体设置里全是 DejaVu 等英文字体，找不到 CJK 字体，网页排版异常或乱码。原因只是 Ubuntu 未安装基础中文字体包。安装命令为 `sudo apt install fonts-noto-cjk`，注意包名是 `noto`，拼错成 `nono` 会提示「无法定位软件包」；随后执行 `sudo fc-cache -fv` 刷新字体缓存，用 `fc-list :lang=zh` 验证，重启浏览器后即可在设置中选择 Noto Sans CJK SC。

　　图形界面应用打不开时，先去终端敲命令启动，看它输出的具体报错代码。虚拟机和电脑关机要用系统菜单或 `sudo poweroff` 正常关机，切忌强行断电，否则极易损坏系统状态文件。使用代理时确保浏览器的 DoH 设置与代理软件运行模式不冲突，国内网站建议直连。Linux 终端对拼写极其严格，多敲一个字母或少敲一个字母都会报错，可以巧用 Tab 键自动补全。

## 五、AMD 老平台待机死机

　　问题背景是打完游戏后待机死机、鼠标键盘无反应。最初参考 B 站教程（Intel 10400F 平台）试图通过关闭 BIOS 中的 C STATES 解决，但机器是华硕老款 AMD 平台（AM3+），BIOS 界面与教程完全不同，既找不到 Intel 平台对应的 C STATES，也找不到 AMD 平台常见的 Global C-state Control 总开关。待机死机多与 CPU 或显卡在低负载时进入深度节能或休眠状态、唤醒失败有关。

- **BIOS 层设置**：在华硕 BIOS 的 Advanced\CPU Configuration 界面，把 C6 Mode 设为 Disabled（核心操作，相当于关闭深度休眠）；把 AMD PowerNow function（或 Cool 'n' Quiet）设为 Disabled，彻底关闭 CPU 自动变频；把 APM Master enable 设为 Disabled。按 F10 保存并重启。这套组合拳针对老平台待机死机。
- **Windows 层设置**：显卡在电源状态转换时失败会导致驱动重置超时，对应三处调整。在 NVIDIA 控制面板的电源管理模式中设为「最高性能优先」；在 Windows 电源选项中关闭「PCIe 链路状态电源管理」；通过注册表修改禁用显卡超时检测和恢复（TDR）的自动省电功能。
- **Ubuntu 层设置**：Windows 的注册表、电源计划和 NVIDIA 控制面板设置只对 Windows 生效，双系统里的 Ubuntu 也需要对应配置。
  - GPU 电源模式：终端运行 `sudo nvidia-settings`，在 PowerMizer 中改为 Prefer Maximum Performance。或编辑 `/etc/X11/xorg.conf`，在 `Section "Device"` 中添加 `Option "RegistryDwords" "PowerMizerEnable=0x1; PerfLevelSrc=0x2222; PowerMizerDefaultAC=0x3"`。
  - 关闭 PCIe ASPM：编辑 `/etc/default/grub`，在 `GRUB_CMDLINE_LINUX_DEFAULT` 引号内加入 `pcie_aspm=off`，然后运行 `sudo update-grub` 并重启。
  - 防止驱动休眠：在 `/etc/modprobe.d/` 新建 `nvidia.conf`，加入 `options nvidia NVreg_EnableS0ixPowerManagement=0`，然后运行 `sudo update-initramfs -u` 并重启。

　　建议的排查顺序：先回 BIOS 关闭 C6 Mode 和 AMD PowerNow function，保存重启；观察 Windows 和 Ubuntu 是否还死机，若 Windows 稳定了但 Ubuntu 依旧死机，再按上面的 Linux 方案配置 Ubuntu。修改 Linux 配置文件前先备份，问题依旧时可用 `dmesg | grep -i nvidia` 或 `dmesg | grep -i pcie` 查看日志定位原因。
