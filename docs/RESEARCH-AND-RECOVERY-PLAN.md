# JunkBox DDC — Research findings and recovery plan

Date: 2027-01-01

## 1. Correct the HDMI/ISP assumption

There is a real MStar-specific ISP-over-DDC implementation in flashrom. The DDC physical bus can carry an MStar ISP protocol that tunnels SPI operations to flash attached to an MStar SoC. flashrom documents the ISP address as usually `0x49`.

This does **not** mean any HDMI TV exposes that protocol, nor that a Windows GPU exposes arbitrary raw I²C access, nor that a scan finding `0x49` proves a readable flash device.

Most importantly, the documented `mstarddc_spi` procedure requires:
- display in standby;
- connected only to the programming computer through VGA;
- VGA output inactive;
- display must not be used as a display during the operation.

Therefore it is **not compatible with the user's current requirement** to keep the TV actively displaying the PC over HDMI throughout the operation. JunkBox must not offer this as a safe active-HDMI firmware-dump feature. No supported upstream evidence found in this research establishes a non-disruptive, live-HDMI full-firmware read for the unknown Wansa board.

References:
- Debian flashrom manual: https://manpages.debian.org/bookworm/flashrom/flashrom.8.en.html
- flashrom upstream-derived manual: https://manpages.debian.org/experimental/flashrom/flashrom.8.en.html
- Original protocol patch discussion: https://marc.info/?l=flashrom&m=139955056901106&w=2
- ChromiumOS flashrom manual copy: https://chromium.googlesource.com/chromiumos/third_party/flashrom/+/730543d69efa81c8a18c4debbb9ca9c9a9c51137/doc/classic_cli_manpage.rst

## 2. Safe operations while HDMI remains working

The initial app can collect:
- EDID from the active display path (typically I²C address 0x50 through the graphics stack);
- Windows monitor identity, manufacturer/product codes, serial if exposed, supported timings and connection topology;
- GPU/driver/connector metadata exposed by Windows;
- standard DDC/CI capability information only when using a documented read-only query and after proving the API call does not change display state;
- a timestamped case report and SHA-256 hashes of any files the user independently supplies.

This is not firmware access. EDID is display identity/capability data, not the TV's SPI flash.

Windows `dxva2.dll` exposes documented monitor configuration/DDC-CI functions, but it does not make a generic arbitrary-I²C ISP transport available on every GPU/driver. Do not claim it can send the MStar raw protocol. Windows WMI EDID data is a passive source. Any API that sends a DDC/CI command must be explicitly classified; no write-capable command belongs in the passive scan.

## 3. Wansa-specific evidence is insufficient without model and board markings

Research located Wansa firmware listings for specific models such as WLE42D8890 and WLE50F7762, and a separate WUD55L7756S listing identifying mainboard 35024305. These are unrelated model examples, not evidence for this user's unknown set:
- https://www.kazmielecom.tech/wansa-led-tv-software-free-download/
- https://electronics-tricks.blogspot.com/2021/09/haas-jvc-wansa-konka-nasco-nidda.html

A Wansa firmware request thread for WLE65D8856S received an “update not available” response, illustrating that availability is model-specific:
- https://www.kazmielecom.tech/request-a-software/

A regional Wansa repair article also stresses that brand name alone is insufficient and asks for the exact rear model label and board number:
- https://www.n33e.com/هل-تلفزيونات-ونسا-تحتاج-صيانة-خاصة/

No authoritative source found establishes a single Wansa platform or universal Wansa firmware family. Do not assign an MStar chipset without reading the actual board/SoC markings.

## 4. Repair-community findings

The MStar Firmware Unpacker & Repacker discussion describes firmware as partitioned/structured data requiring correct headers, scripts, offsets and CRCs; it warns that board differences matter and that a firmware that does not match can fail to boot:
- https://forosdeelectronica.com/threads/mstar-firmware-unpacker-repacker.182548/
- https://forosdeelectronica.com/threads/mstar-firmware-unpacker-repacker.182548/page-12
- https://forosdeelectronica.com/threads/mstar-firmware-unpacker-repacker.182548/page-13

The same discussion notes that some systems use eMMC and that restoring protected RPMB/HDCP-related state is not equivalent to writing a generic firmware file. Treat all forum posts as case-specific repair experience, not universal instructions.

A Smart-Tech support FAQ gives examples of MStar 6M181/6M182/18VG USB update workflows, but explicitly frames procedures as motherboard-solution dependent. This is not evidence that a Wansa model uses those boards:
- https://www.smarttech-tv.com/faqs

## 5. Symptom diagnosis before firmware

The reported symptom is: remote and chassis buttons stopped responding around 2017; HDMI auto-detection still occurs and the TV displays the connected PC.

This does not uniquely identify firmware corruption. Possible fault domains include:
- IR receiver / key-control board / ribbon / connector;
- stuck key matrix or a shorted button line;
- standby MCU / key-scan controller;
- mainboard power rails or reset/clock issue;
- corrupted mainboard firmware or NVRAM;
- HDMI hot-plug/HPD detection operating independently of the user-control subsystem.

The continued HDMI display proves only that enough of the input/display pipeline works. It does not prove the main firmware is healthy, identify the SoC, or prove the remote-control processor is firmware-controlled by the same image.

JunkBox should record observations and avoid diagnosing firmware corruption solely from the symptom.

## 6. Staged product implementation

### Stage A — Safe Windows inventory
- WinUI 3 desktop shell (.NET 8).
- Passive EDID/WMI/DisplayConfig inventory.
- Stable display selection and hot-plug handling.
- Raw EDID hex view, decoded fields, checksum validation.
- Export case report with no firmware content.
- Explicit banner: “No TV commands sent; current display state preserved.”

### Stage B — Guided Wansa evidence capture
- Request exact rear sticker model and product code.
- Ask for clear photos of rear label and (only if user chooses to open it) mainboard PCB/sticker, SoC marking, panel label and flash package.
- Record board revision, panel code, SoC marking, flash marking, connector labels and LED behaviour.
- Do not require opening the TV for Stage A. Warn that internal TV power supplies can retain hazardous voltages; software workflow must never encourage probing live power circuitry.

### Stage C — Read-only DDC capability assessment
- Distinguish standard EDID and DDC/CI from raw I²C.
- Report whether the Windows graphics stack exposes only standard monitor APIs or a separately verified raw-I²C transport.
- No automatic bus scanning of arbitrary addresses. No `i2cdetect` against a live display.
- Never interpret an ACK at 0x49 as permission to access ISP.

### Stage D — Offline dump inspection
- Import user-selected dump files.
- Validate file size, known signatures, entropy, hashes, repeated-copy equality and format-specific metadata.
- Detect possible MStar/MediaTek/Realtek strings as hints only.
- No firmware generation, repacking, patching or flashing until exact format/board and recovery process are independently verified.

### Stage E — Separate hardware recovery research
- If and only if board identity proves MStar and the owner explicitly accepts losing the active HDMI session, research whether the exact board supports the documented standby/VGA ISP workflow.
- Explain that this is a different operating state and cannot meet the preserve-active-HDMI requirement.
- Prefer independent hardware backup and verified readback before any future write discussion.
- If ISP is absent or the SoC is not MStar, stop and investigate the actual platform-specific service interface (USB bootloader, UART, eMMC/NAND/SPI programmer) without guessing.

## 7. Firmware compatibility gate

Before a firmware image can even be labelled “candidate” require:
- exact TV model and regional variant;
- mainboard model and PCB revision;
- SoC family and exact part;
- LCD panel model and resolution/timing;
- tuner, memory and storage configuration;
- flash chip identification and capacity;
- image format, partition map, checksum and provenance;
- matching bootloader/configuration version;
- documented recovery path if update fails.

Any missing mandatory field means “unverified — do not flash”.

## 8. Acceptance criteria

- Passive scan produces no DDC/CI write, raw I²C write, reset, standby transition or HPD change initiated by JunkBox.
- The existing HDMI picture remains present throughout every Stage A test.
- All unsupported transports are reported honestly.
- No fabricated MStar detection or firmware-read claims.
- Build and tests pass on the supported Windows/Visual Studio configuration.
- Hardware verification is reported separately from mocked tests.


## 9. Exact Wansa identity and 35019017 cross-model evidence update

Owner-observed identity:
- Rear label: **Wansa WLE42E88563DS**.
- Secondary sticker: **M/R: GW14-0299**. Meaning unknown; do not identify it as a BOM/lot/date code without factory documentation.
- Serial/barcode-like information is private and must not be copied into public documentation.

Retail evidence:
- *Al-Jarida* / X-cite listing from 11 June 2015 lists WLE42E88563DS, product 133236, 42-inch Smart/3D, Android 4.2, Full HD, four HDMI and two USB, 129.9 KD:
  https://www.aljarida.com/uploads/imported_images/pdfs/1464374905817674700/1464378936000/file.pdf#page=15
- X-cite separately lists WLE42D8856S, SKU 130071, with similar advertised class/specifications:
  https://www.xcite.com/wansa-42-inch-3d-smart-led-tv-wle42d8856s/p
- Similar retail specifications do **not** prove the two model strings are regional aliases or internally identical.

Cross-model board-family evidence:
- Software-Zone's WLE42D8856S entry reports **35019017 REV-01**, Full HD, 1 GB RAM / 4 GB ROM wording and a USB update method that holds remote Volume+:
  https://software-zon.com/download/wansa-wle42d8856s-firmware/
- Kazmi Elecom's *35019017 entry describes a DNS 42AK9000 board family with MStar MSD6369 and a USB-update image named MstarUpgrade.bin:
  https://www.kazmielecom.tech/35019017-firmware/
- KenotronTV's DNS 42AK9000 / 35019017 / KDL42XS716ANT entry lists W25Q16DV SPI, THGBM5G5A1JBAIR eMMC and KPL-420B1LED6K:
  https://kenotrontv.ru/files/file/8423-dns-42ak9000-35019017-kdl42xs716ant/
- Tel-SPB's DEXP 42A8200 N103 dump record lists board 35019017 N103, MSD6369IV, 8051 architecture and W25X10:
  https://tel-spb.ru/dumps/brands/dexp-n103.rar
- Tecnicenter's DEXP 49A8200 record lists 35019017, N506 W25Q16V and N103 W25X10:
  https://www.tecnicenter.org/dexp/dexp-49a8200-main-35019017-dump-bin-bios-eeprom-firmware-flash-spi/

Assessment:
- **35019017 / KDL42XS716ANT / MSD6369 family is the leading cross-model hypothesis.**
- Exact board, revision, SoC suffix, panel, N506/N103 population, eMMC, chip roles and firmware compatibility are **not confirmed** for WLE42E88563DS.
- Keep W25Q16, W25X10 and THGBM5G5A1JBAIR as separate source observations, not one assumed Wansa bill of materials.
- Keep LA.MV9.P / TSUMV59XU / 25Q32 as a separate alternative lead; do not mix its firmware or chip claims into the 35019017 cluster.
- Do not assign functions such as Mboot/EDID/LVDS/IR to N506 or PMU to N103 without schematic/datasheet/board-specific proof.

Recovery-claim corrections:
- No reviewed reference establishes USB Port 1 cold-boot auto-update without buttons or the claimed standby-LED blink semantics. The WLE42D8856S listing specifies holding Volume+; the user's controls are currently inoperative. Do not treat blind USB update as a supported recovery.
- An address ACK at 0x49 is not proof of MStar ISP or SPI access.
- flashrom `mstarddc_spi` requires standby, VGA-only, inactive VGA output, and the display not being used as a monitor. Never run it against the current active HDMI path.
- The proposed `cu / setenv upgrade_mode usb` command sequence is unverified and prohibited.

Full source-by-source audit: `docs/WANSA-WLE42E88563DS-CASE.md`.
Implementation requirements for a provenance-aware app: `docs/AUTOMATED-EVIDENCE-ENGINE-DIRECTIVE.md`.
