# t14p-2023-irisXe-Hackintosh

ThinkPad T14p (2023, RPL-H, Intel Iris Xe 80EU `0xA7A0`) OpenCore EFI for macOS 26 Tahoe.

## Sanitization

Published copy is sanitized: SMBIOS serial number, MLB, SystemUUID and ROM MAC are replaced with placeholders / zero bytes. Wi-Fi hardware MAC and historical USB NIC MACs are absent. `._*` AppleDouble files excluded.

This EFI is for reference only; restore your own SMBIOS identity before booting.

## Baseline

- macOS 26.7.1 (25G241), WhateverXe 0.9.0 + WhateverXe-Graphics 0.4.6, Lilu 1.7.3
- BAR2 aperture 256 MB, `-disablegfxfirmware`
- Known issue: TGL Metal driver display-off / teardown hang (see b00t0x/WhateverXe#212)
