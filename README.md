Hackintosh-ThinkPad-T14p-2023-21J70009CD
=========

#### 配置信息

| 项目                    	| 参数                             	|
| ----------------------- 	| -------------------------------- 	|
| 电脑型号                	| Lenovo ThinkPad T14p Gen 1 2023（21J70009CD）       	|
| CPU                     	| 13th Gen Intel Core i5-13500H（12核16线程；当前通过 MacBookPro16,2 SMBIOS 识别为 4核8线程） 	|
| 内存                    	| 32GB LPDDR5 5200MHz（板载）	|
| 显卡                    	| Intel Iris Xe Graphics（Device ID 0xA7A0，WhateverXe 0.9.0 + WhateverXe Graphics 0.4.6）    	|
| 显示屏                  	| 14.0" 2240×1400（2.2K）IPS；当前缩放显示 1680×1050	|
| 存储                    	| Samsung MZVL21T0HDLU-00BLL 1TB NVMe（MACOS）	|
| 无线网卡/蓝牙       		| Intel Wi-Fi 6E AX211 160MHz（ForbiddenItlwm 0.7.0 / itlwm 2.4.1_forbidden）；蓝牙 IntelBluetoothFirmware 2.5.3 + BlueToolFixup 2.7.2 + IntelBTPatcher	|
| 声卡                    	| Conexant SN6140（AppleALC 1.9.9 SN6140-Test + SimpleHDA 1.0.1，layout-id=15，alcid=15 alcverbs=1）                 	|
| 接口                    	| USB-A、USB-C/Thunderbolt、HDMI、3.5mm 耳麦二合一、电源接口	|
| 显示输出                	| 内屏 + HDMI + USB-typeC，三屏输出正常；	|

适用于联想 ThinkPad T14p Gen 1 2023（21J70009CD）的 OpenCore EFI 1.0.8，经过测试可以用于

- macOS 26.7.1 (25G241) Tahoe（EFI 稳定盘 → MACOS 卷）
- EFI：OpenCore 1.0.8 RELEASE + WhateverXe 0.9.0 RELEASE，稳定参数，无 `-v/-wexdbg/-liludbg/-shdadbg`
- 启用 RestrictEvents 1.1.6 + `revpatch=sbvmm`，SecureBootModel=Disabled，可在系统设置检测 OTA 更新


#### 已驱动

- 开机（OpenCore 1.0.8；EFI 关闭 AppleDebug/ApplePanic，Target=0）
- CPU 变频/传感器（VirtualSMC 1.3.8 + SMCProcessor 1.3.8 + YogaSMC 1.5.3；CpuTopologyRebuild 尚未启用）
- 原生键盘 / 小红点 / 指点杆按键（VoodooPS2Controller + VoodooPS2Keyboard + VoodooPS2Mouse；`ps2kbdonly=1 ps2rst=0 ps2aux=1`）
- 触控板 / 指点杆（VoodooI2C 2.9.1 + VoodooI2CHID + VoodooGPIO 1.1 + VoodooInput 1.1.7 + SSDT-XOSI）
- 电池管理（SMCBatteryManager 1.3.8 + YogaSMC 1.5.3，AC/电池状态正常）
- 显示亮度、快捷键（SSDT-PNLF + BrightnessKeys 1.0.3 + WhateverXe；亮度滑块及 Fn+F5/F6 有效）
- 音量快捷键（Fn+F1 静音、Fn+F2 音量-、Fn+F3 音量+ 有效）
- 显卡/多屏（WhateverXe 0.9.0 + AppleIntelTGLCompat 0.8.1 + AppleIntelTGLGraphics/Framebuffer 16.0.0；Iris Xe 0xA7A0，Metal 2，三屏输出）
- Intel Wi-Fi（ForbiddenItlwm 0.7.0，Intel AX211；macOS 26.7.1 正常）
- 蓝牙（BlueToolFixup 2.7.2 + IntelBluetoothFirmware 2.5.3 + IntelBTPatcher；控制器已匹配，实际连接待验证）
- 声音输出（AppleALC 1.9.9 SN6140-Test + SimpleHDA 1.0.1，layout-id=15；内置扬声器/耳机输出正常）
- OTA 更新通道（RestrictEvents 1.1.6 + `revpatch=sbvmm` + SecureBootModel=Disabled；EFI/EFII 均可见 26.7.5 更新）


#### 待确认

- 内置麦克风：Intel SST DMIC，无 macOS 驱动，当前不可用
- 3.5mm 耳麦麦克风（pin 0x19 改为 Mic 方案未验证）
- 蓝牙实际连接、音频传输稳定性
- CPU E 核解锁（CpuTopologyRebuild 未启用，当前 4核8线程）
- 睡眠/休眠（仅 S0 Deep Idle，无 S3）
- 指纹识别、摄像头、读卡器等外设
- SMCProcessor/YogaSMC 传感器长期读数验证
- Tahoe 26.7.5 及后续版本升级验证（计划中）


#### 已知问题

- 内置麦克风不可用：T14p 2023 使用 Intel SST 数字麦克风（DMIC），不是 SN6140 模拟输入；AppleALC pin 0x18 实验仅录到底噪/串扰，已撤销。
- macOS 26.7.2：ForbiddenItlwm 曾出现搜索不到热点 SSID 的问题，因此 MACOS 保持 26.7.1 稳定；26.7.5 兼容性待验证。
- WhateverXe 0.9.0 DEBUG + 三屏/显示休眠/GPU Reset 场景曾出现 WindowServer watchdog / GPU Restart；EFI 已切换 0.9.0 RELEASE，持续观察。
- 当前 SMBIOS MacBookPro16,2 为 T2 机型，但黑苹果无真实 T2 bridge，日志可能出现 `Failed to get bridge device`；OTA 可见性已通过 RestrictEvents `revpatch=sbvmm` 解决。
- 无 S3 睡眠，仅支持 S0 Deep Idle；休眠方案暂时搁置。
- 休眠问题，长时间锁屏可能导致 GPU Reset 死机，详见：https://github.com/b00t0x/WhateverXe/issues/212


#### 参考资料

- WhateverXe：https://github.com/b00t0x/WhateverXe
- WhateverXe Graphics：https://github.com/b00t0x/WhateverXe-Graphics
- OpenCorePkg：https://github.com/acidanthera/OpenCorePkg
- Dortania macOS Tahoe 指南：https://dortania.github.io/OpenCore-Install-Guide/extras/tahoe.html

#### 脱敏说明

本仓库发布的 `EFI` 为脱敏后的参考副本，与自用 EFI 的差异仅限以下四项（`EFI/OC/config.plist` → `PlatformInfo/Generic`）：

| 字段 | 脱敏后的值 |
|---|---|
| `SystemSerialNumber` | `SANITIZED_SN` |
| `MLB` | `SANITIZED_MLB` |
| `SystemUUID` | `00000000-0000-0000-0000-000000000000` |
| `ROM` | `00:00:00:00:00:00` |

此外，Wi-Fi 硬件 MAC 及历史 USB 网卡 MAC 未包含在仓库中，`._*` AppleDouble 文件、历史 `config.plist.bak-*` 备份、`configcopy.plist` 与 `EFI/Microsoft` 均未上传；`boot-args` 等其余配置保持原样。

**请勿直接使用本仓库的序列号/MLB/UUID/ROM 引导**：这些值仅为占位符，使用前请生成或填入你自己的 SMBIOS 三码。
