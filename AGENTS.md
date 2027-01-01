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
1. Research primary documentation and real repair-community evidence; cite URLs and distinguish facts from anecdotes.
2. Inspect repository state and propose a staged plan.
3. Implement one safe vertical slice at a time.
4. Run tests/build; inspect diffs; record limitations.
5. Commit on a feature branch and open a PR. Never push directly to main unless explicitly requested.
