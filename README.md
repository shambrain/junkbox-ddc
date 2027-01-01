# JunkBox DDC

**Read the dead. Save the brick.**

JunkBox DDC is a Windows-first, WinUI 3 hardware-diagnostics and recovery research application for TVs and monitors. Its first target is a 2015 Wansa television that still displays a PC over HDMI but no longer responds to its remote or chassis buttons.

The governing rule is simple: **preserve the TV's current working HDMI display path before attempting any recovery operation.**

## Safety contract

- **Phase 0 is passive:** collect Windows display identity, EDID, timing, GPU/connector metadata and logs without issuing DDC/CI writes, I²C writes, resets, power-state changes or firmware commands.
- **No automatic ISP entry:** address `0x49` is a known *usual* MStar ISP address, not proof of an ISP implementation, chipset, board, or safe access.
- **Do not run MStar ISP against the active display path.** The flashrom `mstarddc_spi` documentation explicitly requires the display to be in standby, connected only through VGA to an inactive output, and not used as a display during the operation. This conflicts with the user's requirement to keep the TV actively displaying the PC over HDMI. JunkBox must not conceal or bypass that limitation.
- **No writes, erase, reset, standby transition, EDID override, or firmware update in the initial product.** Read-only EDID/DDC/CI diagnostics are not the same thing as reading the TV's SPI flash.
- Firmware images and dumps are model-, mainboard-, SoC-, panel-, memory- and region-specific. A brand name or approximate year is insufficient.
- Firmware images and dumps are local-only by default; never commit, upload, telemetry-send, or include them in crash reports.

## Product modules

1. **Probe:** passive Windows EDID/monitor inventory and carefully classified DDC/CI capability reporting.
2. **Wansa Case File:** guided capture of rear-label model, chassis, mainboard PCB/sticker, panel code, power/standby LED behaviour, ports, remote symptoms and history.
3. **DDC Lab:** capability-gated transport discovery. Distinguish EDID `0x50`, DDC/CI `0x37`, and the separate MStar ISP protocol commonly associated with `0x49`. Never equate detection with support.
4. **Linux Bridge:** generate and validate commands for a separately approved Linux/VGA/standby experiment; default to documentation and dry-run only. Never execute flashrom automatically.
5. **Dump Inspector:** offline analysis of user-supplied files only: size, hashes, headers, strings, partitions when format is known, and compatibility evidence.
6. **Evidence Report:** export a diagnostic report with hardware identifiers, exact probe method, raw results, tool versions and safety state.

## Build

Requirements: Windows 10/11, Visual Studio 2022 or newer, .NET 8 SDK, Windows App SDK / WinUI 3 workload.

```powershell
git clone https://github.com/shambrain/junkbox-ddc.git
cd junkbox-ddc
```

Open the solution in Visual Studio when present. The repository is currently in its architecture/research bootstrap stage; do not claim that a working TV-programming implementation exists until hardware-backed tests prove it.

## Research starting points

- flashrom `mstarddc_spi` manual: https://manpages.debian.org/bookworm/flashrom/flashrom.8.en.html
- Original MStar ISP protocol addition and design notes: https://marc.info/?l=flashrom&m=139955056901106&w=2
- MStar firmware unpacker/repacker community discussion: https://forosdeelectronica.com/threads/mstar-firmware-unpacker-repacker.182548/
- Wansa firmware listings (model-specific; verify all board and panel markings): https://www.kazmielecom.tech/wansa-led-tv-software-free-download/
- Smart-Tech MStar USB-upgrade examples (not Wansa compatibility evidence): https://www.smarttech-tv.com/faqs

These are research leads, not proof that this Wansa set uses MStar or that any downloadable image is compatible.
