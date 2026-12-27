# Dell Latitude 7285 · macOS Tahoe 26

本分支用于排查 F12 选择 U 盘后、菜单出现前的黑屏。OpenCore 1.0.8 DEBUG 使用固件文字输出，关闭自动倒计时，不切换屏幕分辨率。已通过 ocvalidate，在 QEMU / OVMF 中能显示文字菜单。实机进入安装器和 Wi-Fi 联网均待验证。

## 硬件与适配范围

| 项目 | 目标机器与配置 |
| --- | --- |
| 固件 | Dell BIOS 1.27.0，UEFI，固件安全启动已关闭 |
| CPU | Core i7-7Y75，Kaby Lake-Y，保留 CFG Lock 兼容处理 |
| 图形 | Intel HD Graphics 615（8086:591E），不注入其他面板的 EDID |
| 硬盘 | Toshiba KBG20ZMS256G NVMe，搭配 NVMeFix |
| 输入 | PS/2 键盘，Wacom WCOM484F 接在 I2C1.TPL8，另备 USB 键鼠 |
| USB | Intel 9D2F 与 15D4 两组控制器，不加载其他机型的 USBMap。未完成所有接口的逐口映射 |
| 无线 | Intel AC 8265，实验性 ForbiddenItlwm Tahoe 驱动，能否在安装器联网待测 |
| 声音 | ALC225，Tahoe 移除了 AppleHDA，当前不提供模拟音频驱动 |
| 平台 | MacBookPro16,2，Dell 使用 Custom SMBIOS，保留 SIP 和签名磁盘镜像检查 |

## 文字菜单与无线网络

启动时会先输出调试信息，随后停在 OpenCore Boot Menu。用方向键选择 Install macOS Tahoe，按回车。若始终黑屏，尝试绕过扩展坞，并在回到 Windows 后检查 U 盘 EFI 分区根目录中的日志。请勿公开原始日志。

本分支保留 Dell 湖景壁纸资源，未加载 OpenCanopy。图形菜单见 [main 分支](https://github.com/widmonstertony/Dell-Latitude-7285-Hackintosh/tree/main/EFI)。Text-picker.plist 与本分支默认配置相同。HD615-test.plist 来自主分支，使用图形菜单，请勿在排查菜单黑屏时使用。

默认启用 Tahoe 版 ForbiddenItlwm，PCI ID 8086:24FD，路径为 PciRoot(0x0)/Pci(0x1D,0x0)/Pci(0x0,0x0)。使用 -itlawdloff 只启用普通无线网络。进入安装器后从系统 Wi-Fi 菜单选网络，无需额外连接工具。搜网、连接以及安装环境的网络可用性仍需实机验证。未包含网络名称或密码。参见[驱动参数说明](https://github.com/retropineaple/ForbiddenItlwm/blob/v0.8.0-alpha.2/docs/BOOT-FLAGS.md)。

## 使用前

1. 本仓库不含 macOS。准备好已有的 Tahoe 安装 U 盘，保留原安装分区。只在 USB 的 EFI 系统分区上操作，勿改 Windows 启动分区。
2. 公开版清空了设备标识。用 OpenCore 的 macserial 为 MacBookPro16,2 生成独立序列号和 MLB，在本地副本的 PlatformInfo → Generic 中填写 SystemSerialNumber、MLB、SystemUUID 和 6 字节 ROM。测试配置也使用这一组标识。不要将填写后的版本提交到 Git。
3. 用同版 ocvalidate 检查 EFI/OC/config.plist。把整个 EFI 目录放在 U 盘 EFI 分区根目录，检查 EFI/BOOT/BOOTx64.efi 是否存在。SHA256SUMS 对应未个性化的公开版本。
4. 接通电源，连接键盘和安装盘。开机出现 Dell 标志时按 F12，选 UEFI USB，再选 Install macOS Tahoe。菜单没有自动倒计时。首次到达语言或磁盘工具画面即可停止验证。安装前确认目标磁盘并保护原有数据。
5. 正式安装期间每次重启仍从 USB 引导。出现 macOS Installer 时优先选它，安装完成后选目标系统卷。若要回 Windows，使用 F12 选择 Windows Boot Manager。

## 排查

- 默认参数 -igfxvesa 暂停核显加速，减少首次进安装器时的黑屏变量。备选 HD615-test.plist 使用平台 ID 0x591E0001，含低 DVMT 兼容参数。确认可以进安装界面后才测试。替换前保留能启动的配置，黑屏就换回。
- 如果没有安装项，检查安装介质的 HFS+ 目录、OpenHfsPlus 和 USB 转接头。引导中途失去 U 盘时换另一侧 USB-C 口，尽量直连。不要把其他机型的端口表直接放进来。
- 如果卡在无线驱动加载处，可把 Kernel → Add 中 ForbiddenItlwm.kext 设为禁用，再试 USB 有线网卡。当前不启用蓝牙。系统音频可临时用 USB 音频设备。
- 若卡住，记录屏幕最后几行和 USB EFI 分区根目录的最新 OpenCore 日志，分享前清理设备标识。未对 BIOS 隐藏参数做任何写入。

## 组件及资料

- [OpenCorePkg 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) 提供启动器、OpenRuntime、OpenHfsPlus 和 PLUG、EC-USBX、PNLF。另用 [Dortania SSDT-XOSI](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/decompiled/SSDT-XOSI.dsl)，仅对 DSDT 重命名 _OSI。
- [Lilu 1.7.2](https://github.com/acidanthera/Lilu)、[VirtualSMC 1.3.8](https://github.com/acidanthera/VirtualSMC)、[WhateverGreen 1.7.1](https://github.com/acidanthera/WhateverGreen)、[NVMeFix 1.1.3](https://github.com/acidanthera/NVMeFix)、[RestrictEvents 1.1.6](https://github.com/acidanthera/RestrictEvents)。
- [VoodooPS2 2.3.7](https://github.com/acidanthera/VoodooPS2)、[VoodooI2C 2.9.1](https://github.com/VoodooI2C/VoodooI2C)、[ECEnabler 1.0.6](https://github.com/averycblack/ECEnabler)、[BrightnessKeys 1.0.3](https://github.com/acidanthera/BrightnessKeys)、[ForbiddenItlwm 0.8.0-alpha.2 Tahoe](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.8.0-alpha.2)。
- [Tahoe 兼容性说明](https://github.com/dortania/OpenCore-Install-Guide/blob/master/extras/tahoe.md) · [Kaby Lake 笔记本配置指南](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/kaby-lake.html) · [Apple 支持的机型](https://support.apple.com/en-us/122867)

第三方组件版权和许可归各自项目。仓库不包含安装镜像、主板原始 ACPI、个人序列号或启动日志。
