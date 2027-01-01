# JunkBox DDC — Agent Instructions

## Mission
Build a real, evidence-driven WinUI 3 (.NET 8) diagnostic application for identifying and safely investigating a non-responsive 2015 Wansa TV. Preserve the currently working HDMI-PC display path above all other goals.

## Non-negotiable safety invariants
- The TV currently displays the PC over HDMI; treat this as the only known-good interface.
- Initial implementation is passive/read-only. Do not send DDC/CI writes, raw I²C writes, ISP-entry sequences, reset commands, power-state changes, EDID overrides, SPI writes or erases.
- Do not run flashrom `mstarddc_spi` while the TV is actively used as the PC display. Upstream documentation says standby + VGA + inactive output + not used as a display. A normal active HDMI session is not a supported safe substitute.
- Never assume Wansa uses MStar. Determine exact model, chassis, mainboard, SoC, panel and flash type from evidence.
- Never infer firmware compatibility from brand, screen size, marketing model alone, or a filename.
- No write/erase feature may be implemented without a separate safety review, verified exact-board image, two independent backups, reproducible readback verification, explicit user confirmation and a documented physical recovery path.
- Firmware dumps are private local data. Exclude *.bin, *.rom, *.dump, *.backup, *.img and generated case data from Git; never upload them.

## Engineering
- Inspect the existing repository before changing architecture. Preserve working code and history.
- Use C#/.NET 8 and WinUI 3 for the desktop application. Use native C/C++ only behind a small, documented interop boundary when Windows APIs genuinely require it. Python may be used for offline analysis/tests; Java is not a default requirement. Linux tools must be isolated behind explicit user-driven workflows.
- No fake hardware support, simulated success, invented chipset detection, or placeholder commands presented as functional.
- Every hardware capability must report supported / unsupported / unknown, transport, evidence, side effects, and whether the TV must leave its current state.
- Separate passive discovery from any operation that can change device state. Make destructive capabilities impossible to invoke from the passive UI.
- Validate device handles, return codes, buffer lengths, timeouts, cancellation and hot-unplug. Log raw HRESULT/Win32 errors without sensitive dump contents.
- Build deterministic unit tests using mocks; hardware tests must be opt-in and clearly labelled. No test may write to a connected display.
- Keep UI approachable: guided safe scan first, advanced evidence and transport detail behind expandable diagnostics.
- Document purpose, parameters, return values and side effects for every interop boundary and protocol implementation.

## Required verification
- Build in Visual Studio/MSBuild and run all tests.
- Verify the app performs no DDC/CI writes or resets during passive scan using mocked transport assertions and an auditable command trace.
- Test missing display, multiple displays, disconnected/reconnected monitor, malformed EDID, unsupported adapter, access denied, timeout and cancellation.
- Report what was tested on real hardware separately from mocks.
- Never say firmware was read unless a valid full image was returned and independently verified by length, repeated read/hash comparison and chip/board evidence.

## Workflow
1. Read `docs/AUTOMATED-EVIDENCE-ENGINE-DIRECTIVE.md` and `docs/WANSA-WLE42E88563DS-CASE.md`; research primary documentation and real repair-community evidence; cite URLs and distinguish exact-model facts from cross-model leads and anecdotes.
2. Inspect repository state and propose a staged plan.
3. Implement one safe vertical slice at a time.
4. Run tests/build; inspect diffs; record limitations.
5. Commit on a feature branch and open a PR. Never push directly to main unless explicitly requested.


## Current target case: Wansa WLE42E88563DS

- The exact model `WLE42E88563DS` is confirmed by the owner's rear-label photograph. The second sticker reads `M/R: GW14-0299`; its meaning is unknown. Do not call it a BOM, date code, chassis or board identifier.
- The related retail model `WLE42D8856S` has a published Software-Zone firmware entry naming `35019017 REV-01`. Similar retailer specifications do not establish that the two models are regional aliases or share identical firmware.
- Treat `35019017 / KDL42XS716ANT / MStar MSD6369` as the current leading cross-model research cluster, not a detected or confirmed board in this Wansa.
- DNS 42AK9000 and DEXP 42A8200/49A8200 repair references report variants with W25Q16 SPI, W25X10 SPI and/or THGBM5G5A1JBAIR eMMC. These are separate cross-model source observations. Do not merge them into a single confirmed Wansa bill of materials or invent chip functions.
- Keep the alternative `LA.MV9.P / TSUMV59XU / 25Q32` lead separate. It is not evidence for the Wansa board.
- Never identify `GW14-0299` as a BOM/lot code without a factory source.
- Do not claim the WLE42E88563DS and WLE42D8856S are equivalent without direct board or manufacturer evidence.
- The cited WLE42D8856S USB-update page specifies a Volume+ hold. A no-button USB cold-boot update/USB-port/LED-blink procedure is not established by the reviewed sources; do not implement it as a recovery option.
- A generic I²C ACK at `0x49` is not proof of MStar ISP or readable flash. Do not scan or send ISP traffic over the active HDMI path. flashrom's documented MStar ISP requirements are standby + VGA-only + inactive VGA output + not used as a display.
- The proposed `cu / setenv upgrade_mode usb` sequence is unverified and must not be sent.

## Evidence quality requirements

Every hardware or firmware assertion stored by the app must include:
1. Exact subject/model/board the source actually describes.
2. Source URL, title or archive identifier, retrieval time and a short quoted/paraphrased evidence excerpt.
3. Evidence class: owner-observed, manufacturer documentation, exact-model listing, cross-model repair listing, forum anecdote, inference or unknown.
4. Confidence and rationale; confidence is not a substitute for provenance.
5. Contradictions and model/board differences.
6. Explicit compatibility status: confirmed, candidate, unverified, rejected, or incompatible.

Never transfer a chip, panel, firmware, memory-layout or control-path property from a sister model to the user's TV without labelling it as cross-model evidence. Do not let a search-engine hit silently overwrite owner-observed data.
