# JunkBox DDC

**Read the dead. Save the brick.**

JunkBox DDC is a Windows-first, WinUI 3 hardware-diagnostics and recovery research application for TVs and monitors. Its first target is a 2015 Wansa television that still displays a PC over HDMI but no longer responds to its remote or chassis buttons.

The initial case is the owner's **Wansa WLE42E88563DS** (rear-label confirmed). Historical X-cite material separately lists the similar **WLE42D8856S**; a shared regional hardware platform is plausible but not proven.

A **35019017 / KDL42XS716ANT / MStar MSD6369** board family is now the leading cross-model research hypothesis based on Wansa WLE42D8856S, DNS 42AK9000 and DEXP 42A8200/49A8200 repair references. It is **not confirmed** in the owner's WLE42E88563DS. Candidate W25Q16 SPI, W25X10 SPI and THGBM5G5A1JBAIR eMMC references are cross-model observations, not a verified bill of materials for this unit. See [the case evidence ledger](docs/WANSA-WLE42E88563DS-CASE.md).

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
2. **Wansa Case File:** guided capture of rear-label model, chassis, mainboard PCB/sticker, panel code, power/standby LED behaviour, ports, remote symptoms and history; display every inferred board match with source provenance and confidence rather than silently promoting it to confirmed hardware.
3. **DDC Lab:** capability-gated transport discovery. Distinguish EDID `0x50`, DDC/CI `0x37`, and the separate MStar ISP protocol commonly associated with `0x49`. Never equate detection with support.
4. **Linux Bridge:** generate and validate commands for a separately approved Linux/VGA/standby experiment; default to documentation and dry-run only. Never execute flashrom automatically.
5. **Dump Inspector:** offline analysis of user-supplied files only: size, hashes, headers, strings, partitions when format is known, and compatibility evidence.
6. **Evidence Report:** export a diagnostic report with hardware identifiers, exact probe method, raw results, source URLs, evidence classifications, confidence, tool versions and safety state.
7. **Research Evidence Ledger:** maintain model-specific facts separately from cross-model board-family leads; compare model, PCB revision, SoC, panel, memory population, region and update method before any firmware candidate is considered.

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


## Current Wansa evidence status

- **Confirmed by owner's rear label:** `WLE42E88563DS`; secondary sticker text `M/R: GW14-0299` (meaning unknown).
- **Historical retail evidence:** exact WLE42E88563DS X-cite advertisement from June 2015; separate WLE42D8856S X-cite listing has similar marketed specifications.
- **Leading cross-model hypothesis:** board family `35019017` / `KDL42XS716ANT`, with MStar MSD6369-family references in DNS/DEXP repair records.
- **Not confirmed for this unit:** 35019017 PCB revision, MSD6369 exact part, panel, N506/N103 population, W25Q16/W25X10/eMMC devices, memory roles and firmware compatibility.
- **Not accepted:** the claim that `GW14-0299` is a Guowei BOM/date code; blind no-button USB auto-update; active-HDMI MStar ISP probing.

See [the full model-specific evidence audit](docs/WANSA-WLE42E88563DS-CASE.md), [the automated evidence-engine directive](docs/AUTOMATED-EVIDENCE-ENGINE-DIRECTIVE.md), and the [Stage A OpenCode implementation directive](docs/OPENCODE-STAGE-A-IMPLEMENTATION-DIRECTIVE.md). No firmware has been read or flashed.
