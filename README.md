<img width="1280" height="454" alt="image" src="https://github.com/user-attachments/assets/e4043f2f-7450-4ad3-9258-1b8fe05db6fd" />

**UnloadCE** is an open-source bootloader project based on **Das U-Boot**, designed to completely replace the proprietary Windows CE bootloader (`EBOOT`) and boot mainline Linux on legacy embedded hardware.

## Project Goals
* **Native Boot:** Completely remove Windows CE from the boot chain (`Vendor IPL -> UnloadCE -> Mainline Linux`).
* **Safe Chainloading:** Provide a lightweight WinCE trampoline utility to boot `u-boot.bin` directly into RAM for risk-free testing without flashing NAND.
* **SD Card Boot:** Enable booting Linux kernels (`zImage`) and Device Trees (`.dtb`) directly from external SD/MMC storage.

## License & Upstream
This project is forked from [Das U-Boot](https://denx.de) and is licensed under the **GNU General Public License v2.0 (GPL-2.0)**.  
The original Das U-Boot documentation is preserved in [README.uboot](README.uboot).
