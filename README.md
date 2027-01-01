# JunkBox (`junkbox-ddc`)

**Read the dead. Save the brick.**

JunkBox is a modern **WinUI 3 (.NET 8)** hardware diagnostic utility built for inspecting unresponsive TVs and monitors—starting with safe, **strictly read-only** EDID and DDC/CI analysis over HDMI.

Born out of reviving a 2015 Wansa TV stuck on HDMI-only mode for 8 years, JunkBox focuses on gathering real hardware identity data **before** anyone ever touches a flash chip.

---

## ⚠️ Safety First

- **Read-Only by Default:** JunkBox does not send raw SPI write or erase commands out of the box.
- **Protect Your Working Input:** If HDMI is your only working connection to a display, always probe and back up (`-r`) first. Never flash an unverified firmware dump.
- **No Firmware Dumps in Git:** Proprietary `.bin` and `.rom` dumps are strictly excluded via `.gitignore`.

---

## Core Modules

- **JunkBox Probe:** Native Windows EDID & DDC/CI reader using WMI (`WmiMonitorID`) and `dxva2.dll` to inspect manufacturer IDs, panel timing, and capabilities safely.
- **JunkBox Bridge:** Generates read-only Linux `i2c-dev` and `flashrom` (`mstarddc_spi` / address `0x49`) probe commands for testing whether an MStar board exposes ISP over HDMI/VGA DDC.
- **JunkBox Dump:** Offline `.bin` firmware inspector that scans for ASCII strings (`MSTAR`, `TP.`, `MSD`, `PANEL`) and computes SHA-256 checksums for verified backups.

---

## Quick Start

### Requirements (Windows App)
- Windows 10/11
- Visual Studio 2022+ with the **.NET Desktop Development** and **Windows App SDK (WinUI 3)** workloads
- .NET 8 SDK

### Build & Run
```bash
git clone [https://github.com/YOUR_USERNAME/junkbox-ddc.git](https://github.com/YOUR_USERNAME/junkbox-ddc.git)
cd junkbox-ddc
