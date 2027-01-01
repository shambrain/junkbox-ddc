# OpenCode execution directive — JunkBox DDC Stage A

Execute this directive in the existing `shambrain/junkbox-ddc` working tree. Read `AGENTS.md`, `docs/RESEARCH-AND-RECOVERY-PLAN.md`, `docs/WANSA-WLE42E88563DS-CASE.md`, `docs/AUTOMATED-EVIDENCE-ENGINE-DIRECTIVE.md`, `docs/OMO-SLIM-AND-SUPERPOWERS.md`, and the project-local OMO agents/skill first. Preserve all existing history and user data.

## Objective

Deliver the first genuinely working Windows application slice: **JunkBox DDC Safe Display Inventory**, a polished WinUI 3 (.NET 8) desktop app that identifies the connected Wansa display through passive Windows APIs while preserving its current active HDMI picture.

Do not implement firmware reading, ISP entry, raw I²C, arbitrary bus scans, DDC/CI writes, resets, power-state changes, USB upgrade, UART commands, SPI access, or flashing in this milestone.

## Required research and environment preflight

1. Inspect git status, branches, current files, solution/project structure and existing tests before editing. Do not overwrite user changes.
2. Inspect installed Visual Studio/MSBuild, .NET SDKs, Windows App SDK and WinUI 3 workloads. Do not install or upgrade tooling without approval.
3. Research current Microsoft documentation for DisplayConfig, WMI monitor EDID, SetupAPI/monitor enumeration, and documented dxva2 monitor APIs. Record exact API limits and OS support.
4. Use Superpowers skills from the installed environment for brainstorming, planning, TDD, debugging and verification when available. Use OMO Slim agents: hardware-researcher for hardware/API research, winui-engineer for app implementation. Do not pretend unavailable skills ran.
5. Record a preflight report and stop only if a hard dependency is genuinely unavailable; otherwise implement the best supported vertical slice.

## Architecture

Use C#/.NET 8 + WinUI 3. Avoid adding Rust or Java without demonstrated need. Keep layers separate:
- `JunkBox.App`: WinUI 3 presentation, navigation and accessible visual states.
- `JunkBox.Core`: display models, EDID parser, validation, report contracts and safety policy.
- `JunkBox.Windows`: documented Windows display/EDID inventory adapters.
- `JunkBox.Tests`: unit and integration tests using deterministic fake adapters.

Use the existing project structure if already established; do not create duplicate solutions or redundant projects. Use MVVM only if it reduces complexity. Avoid unnecessary frameworks.

## UI requirements

Create a modern, cohesive WinUI 3 interface:
- Home dashboard with a prominent “Safe scan” action.
- Device card for each connected display: manufacturer, product code/name when available, serial only locally, resolution, refresh rate, connection path when available, GPU/adapter and driver metadata when available.
- EDID inspector with decoded fields, raw hex, extension count, checksum validity and explicit “unknown/unavailable” values.
- Wansa case file page for manual entry of exact rear-label model and symptom observations.
- Activity log that clearly states which APIs were queried and that no TV commands were sent.
- Export report button producing local JSON and readable HTML/Markdown, with serial redaction enabled by default.
- Advanced diagnostics collapsed by default; no frightening raw hardware jargon on the main screen.
- Accessible keyboard navigation, high-contrast compatibility, sensible scaling and empty/error/loading states.

Do not claim the connected display is Wansa solely because the user says it is. Show “candidate display — confirm by matching the TV's displayed resolution/EDID” when identity is ambiguous.

## Passive scan contract

- Read EDID only through documented passive Windows paths (e.g. WMI/registry/DisplayConfig as verified).
- Do not invoke any API that sends DDC/CI commands during Safe scan.
- Do not scan arbitrary I²C addresses or test 0x49.
- Do not use dxva2 calls unless source and tests prove they are passive; treat capabilities APIs that transmit DDC/CI as a separate opt-in research item, not Stage A.
- No changes to display mode, brightness, input, power state, HPD, EDID override or driver configuration.
- Make the passive scan implementation structurally incapable of calling write-capable transports: do not inject such interfaces into the scanner.
- Include an auditable scan event record with API name, timestamp, result and error; never log full serials unless user explicitly exports an unredacted local report.

## EDID implementation

- Parse base EDID blocks with strict length and checksum validation.
- Parse standard timing descriptors and established timings conservatively.
- Handle extension blocks without crashing; parse known CTA data only where implemented and mark unsupported structures.
- Preserve raw bytes and distinguish malformed, truncated, unsupported and absent EDID.
- Unit-test manufacturer bit decoding, product code, serial, manufacture week/year, version, display dimensions, gamma, chromaticity, timings, extension count and checksum.
- Never fabricate manufacturer/product labels for unknown codes.

## Resilience

Handle multiple monitors, no monitor, hot-unplug during scan, monitor reconnect, access denied, missing WMI data, malformed registry values, invalid EDID lengths, unsupported GPU, localization differences, timeouts and cancellation. No unhandled exception may crash the UI.

## Testing and verification

- Write tests first for EDID parsing and scanner safety.
- Fake adapter must prove the scanner makes zero write calls; ideally no write-capable interface exists in its dependency graph.
- Add malformed-input/fuzz-style tests with bounded input sizes.
- Add tests for multiple monitors and partial metadata.
- Build with MSBuild using installed SDK; run all tests and static analysis available locally.
- Run the app and capture screenshots if the environment permits. Do not claim UI or hardware validation otherwise.
- Hardware test is passive only and optional; verify the TV picture remains active before and after.
- Inspect final diff for accidental firmware binaries, secrets, generated files, TODO-only placeholders and unsafe APIs.

## Deliverables

1. Working WinUI 3 solution and source code.
2. Automated test suite.
3. `docs/IMPLEMENTATION-REPORT.md` with environment, architecture, APIs, tests, build output, limitations and actual hardware status.
4. Updated README quick start.
5. Commit on a feature branch and open/update a draft PR. Do not merge.
6. Explicitly state: “Stage A does not read the TV's firmware.” Firmware-read capability remains unproven and out of scope.

## Definition of done

The app builds and opens; Safe scan returns real Windows display/EDID information on supported hardware; EDID decoding is tested; report export works; hot-plug and error paths are handled; tests pass; and passive scanning demonstrably sends no TV commands or writes. If any criterion cannot be met, report the exact blocker and do not simulate success.


## Current Wansa evidence integration

The app must ship with the current case ledger, sourced from `docs/WANSA-WLE42E88563DS-CASE.md`, but it must not present cross-model hypotheses as detected hardware.

The case UI must visibly distinguish:
- **Owner observed:** WLE42E88563DS rear-label model; M/R: GW14-0299 raw text with unknown meaning.
- **Exact-model retail evidence:** WLE42E88563DS 2015 X-cite/Al-Jarida listing.
- **Related-model retail evidence:** WLE42D8856S and its separately listed 35019017 REV-01 firmware lead.
- **Cross-model repair evidence:** 35019017/KDL42XS716ANT/MSD6369 and the separate W25Q16, W25X10, eMMC and panel references from DNS/DEXP entries.
- **Unverified:** regional variant equivalence, exact Wansa motherboard/revision, SoC suffix, actual panel, chip population and memory roles.
- **Rejected for this active-HDMI case:** no-button USB update assumption and MStar ISP/0x49 traffic over the active HDMI connection.

Implement a local evidence ledger using the domain model in `docs/AUTOMATED-EVIDENCE-ENGINE-DIRECTIVE.md`. The UI must let users inspect source and subject model, and it must never label a candidate board/firmware as detected or compatible merely because the retail models have similar specifications.

Stage A must remain usable without internet access. Do not turn initial Safe Scan into a web scraper or delay the passive EDID implementation for network research. Network research/import is a separately bounded module and must not perform hardware I/O.
