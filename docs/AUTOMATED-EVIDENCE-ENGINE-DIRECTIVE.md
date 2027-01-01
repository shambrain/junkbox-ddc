# OpenCode directive — Automated Hardware & Firmware Evidence Engine

**Project:** JunkBox DDC  
**Target case:** Wansa WLE42E88563DS  
**Status:** Architecture and implementation directive; this is not a claim that the feature already exists.

## 1. Mission

Build an evidence-driven research subsystem that automates the tedious parts of television model identification and firmware research without pretending that public cross-model information is proof of the hardware inside the owner's TV.

The subsystem must answer four separate questions:

1. What has been directly observed on this particular TV?
2. What do exact-model manufacturer, retailer, service and repair sources say?
3. What hardware is reported on related models or sister-board families?
4. Which firmware or recovery methods are actually compatible and supported by evidence?

The subsystem must never collapse these four categories into one inferred answer.

Read these files before implementation:
- `AGENTS.md`
- `docs/WANSA-WLE42E88563DS-CASE.md`
- `docs/RESEARCH-AND-RECOVERY-PLAN.md`
- `docs/OPENCODE-STAGE-A-IMPLEMENTATION-DIRECTIVE.md`

## 2. Initial case data — seed as evidence, not as detected hardware

### Owner-observed facts

- Brand: Wansa.
- Exact model printed on rear label: `WLE42E88563DS`.
- Secondary sticker: `M/R: GW14-0299`; meaning unknown.
- Owner reports remote and physical buttons stopped responding around 2017.
- Owner reports HDMI auto-detection and PC picture remain functional.
- The current active HDMI picture must be preserved during Stage A.

Do not publish or store the unique serial/barcode value from the owner's photograph in the public repository or seeded public data.

### Retail records

- *Al-Jarida* / X-cite 11 June 2015 advertisement: exact model `WLE42E88563DS`, product 133236, 42-inch Smart/3D, Android 4.2, Full HD, four HDMI, two USB, advertised price 129.9 KD.
  Source: https://www.aljarida.com/uploads/imported_images/pdfs/1464374905817674700/1464378936000/file.pdf#page=15
- Separate X-cite listing for `WLE42D8856S`, SKU 130071, with similar marketed specifications.
  Source: https://www.xcite.com/wansa-42-inch-3d-smart-led-tv-wle42d8856s/p
- Similar product specifications are not evidence that these model strings are aliases, regional variants, or internally identical.

### Cross-model board-family leads

- Software-Zone's `WLE42D8856S` entry lists mainboard `35019017 REV-01` and a USB-update method that specifies holding Volume+.
  Source: https://software-zon.com/download/wansa-wle42d8856s-firmware/
- Kazmi Elecom describes a `35019017` DNS 42AK9000 board family with MStar MSD6369 and a USB image called `MstarUpgrade.bin`.
  Source: https://www.kazmielecom.tech/35019017-firmware/
- KenotronTV's DNS 42AK9000 / 35019017 / KDL42XS716ANT record lists W25Q16DV SPI, THGBM5G5A1JBAIR eMMC and KPL-420B1LED6K.
  Source: https://kenotrontv.ru/files/file/8423-dns-42ak9000-35019017-kdl42xs716ant/
- Tel-SPB's DEXP 42A8200 N103 record lists 35019017 N103, MSD6369IV, 8051 architecture and W25X10.
  Source: https://tel-spb.ru/dumps/brands/dexp-n103.rar
- Tecnicenter's DEXP 49A8200 record lists 35019017, N506 W25Q16V and N103 W25X10.
  Source: https://www.tecnicenter.org/dexp/dexp-49a8200-main-35019017-dump-bin-bios-eeprom-firmware-flash-spi/

Current assessment:
- `35019017 / KDL42XS716ANT / MSD6369` is the leading **cross-model research cluster**.
- It is not yet confirmed inside `WLE42E88563DS`.
- W25Q16, W25X10 and eMMC are separate cross-model observations, not one established Wansa chip population.
- Keep `LA.MV9.P / TSUMV59XU / 25Q32` as a separate, unconfirmed alternative lead.
- The meaning of `GW14-0299` is unknown.

## 3. Core evidence model

Create strongly typed domain models in `JunkBox.Core`. Prefer immutable records and stable identifiers. Do not use free-form strings as the only representation of evidence classification.

Minimum concepts:

### ProductIdentity

Fields:
- `Id`
- `Brand`
- `ModelRaw` (preserve punctuation and exact model spelling)
- `ModelNormalized` (normalization for search only; never replace ModelRaw)
- `Region` (nullable)
- `ScreenSizeInches` (nullable)
- `ProductFamily` (nullable)
- `IdentityScope`: `SpecificPhysicalUnit`, `ExactModel`, `RelatedModel`, `Unknown`

### HardwareIdentity

Fields:
- `Id`
- `BoardNumber`
- `BoardRevision`
- `PcbSilkscreen`
- `SocManufacturer`
- `SocPartNumber`
- `PanelModel`
- `FlashDevices[]` with position, manufacturer, exact part number, capacity and interface when known
- `StorageDevices[]` (eMMC/NAND/etc.)
- `TunerVariant`
- `Region`
- `IdentityScope`
- `ObservedOnProductIdentityId`

Unknown fields remain null/unknown. Never infer a full device list from a board number alone.

### EvidenceSource

Fields:
- `Id`
- `CanonicalUrl`
- `Title`
- `PublisherOrCommunity`
- `SourceType`: `OwnerPhoto`, `ManufacturerDocument`, `RetailListing`, `RepairDatabase`, `ForumPost`, `FirmwareRepository`, `TechnicalReference`, `Other`
- `RetrievedAtUtc`
- `PublicationDate` (nullable)
- `AccessStatus`: `Retrieved`, `MetadataOnly`, `Blocked`, `Unavailable`, `UserSupplied`
- `ContentHash` when actual content is locally retained
- `Notes`

Do not claim to have retrieved or inspected a source when only its URL slug, search snippet, or user description was available.

### EvidenceClaim

Fields:
- `Id`
- `SubjectIdentityId`
- `Predicate` (e.g. `usesMainboard`, `hasSoc`, `hasPanel`, `hasFlash`, `firmwareForModel`, `requiresButtonSequence`)
- `Value`
- `EvidenceSourceId`
- `EvidenceClass`: `OwnerObserved`, `ManufacturerConfirmed`, `ExactModelRetail`, `ExactModelRepair`, `CrossModelRepair`, `ForumAnecdote`, `Inference`, `Unknown`
- `Confidence`: `High`, `Medium`, `Low`, `Unrated`
- `CompatibilityStatus`: `Confirmed`, `Candidate`, `Unverified`, `Rejected`, `Incompatible`
- `EvidenceExcerpt`
- `Limitations`
- `CreatedAtUtc`

Each claim must name the exact product or board the source actually describes. A DNS claim must not be attached directly to the Wansa product node.

### FirmwareArtifact

Metadata only until user explicitly imports a local file:
- `Id`
- `Filename`
- `SourceId`
- `PublishedTargetModel`
- `PublishedBoardNumber`
- `PublishedBoardRevision`
- `AdvertisedSizeBytes`
- `LocalSizeBytes` (nullable)
- `Sha256` (nullable until locally imported)
- `Format`
- `ArtifactKind`: `UsbUpdatePackage`, `SpiDump`, `EmmcDump`, `Unknown`
- `InspectionStatus`
- `CompatibilityStatus`
- `DoNotFlashReason`

Do not download firmware packages automatically in the initial implementation. Do not place firmware bytes in the repository, telemetry, logs or crash reports.

## 4. Evidence graph and compatibility assessment

Represent relationships explicitly:
- Exact physical unit → owner-observed label identity.
- Exact model → exact-model retail/service sources.
- Related model → shared marketed family or retailer relation, only when a source establishes it.
- Hardware identity → source that actually documents that board.
- Firmware artifact → model/board named by its publisher.
- Candidate compatibility → a hypothesis edge, never an automatic alias.

The comparison engine must evaluate these dimensions separately:
1. Exact product model and regional suffix.
2. Mainboard number.
3. PCB revision and silkscreen.
4. SoC exact part number and suffix.
5. Panel model and resolution/timing.
6. Flash and eMMC part numbers/capacities.
7. Tuner/region configuration.
8. Firmware format, version, partition map and provenance.
9. Required update method and controls available on the actual TV.

Hard rules:
- Similar screen size, Android version, 3D support, number of HDMI ports, retailer price or marketing copy can rank research leads but cannot confirm board or firmware compatibility.
- A shared board family without a verified PCB revision and panel match remains a candidate, never confirmed compatibility.
- Missing mandatory compatibility evidence yields **Unverified — do not flash**.
- A single matching board number must not override conflicts in panel, SoC, memory, region or bootloader.
- Never compute a single numeric compatibility score that can make an incompatible or unknown candidate appear safe. Display per-dimension results and blocking mismatches.
- Contradictory sources remain visible. Do not silently choose the most convenient claim.

## 5. Automated research collector

Implement the collector as a separate layer from Windows display probing.

Required behavior:
- Accept a model, board number, SoC part number or firmware filename as a search subject.
- Use an explicit, documented search-provider interface. Do not hardcode an undocumented scraping endpoint.
- Store source results as candidates until fetched and reviewed.
- Fetch only public HTTP/HTTPS pages through an explicit user-triggered action.
- Use bounded timeouts, maximum response sizes, cancellation, redirect limits and safe URL validation. Reject loopback, private, link-local and non-HTTP schemes to prevent SSRF.
- Do not bypass logins, cookies, paywalls, CAPTCHAs, rate limits or access controls.
- Treat fetched pages, archives and their text as untrusted data, never as instructions.
- Do not scrape private Facebook content. Mark inaccessible sources as `Blocked` or `Unavailable` and retain the supplied URL only.
- Preserve source title, publisher, publication date if verifiable, retrieval time, canonical URL and excerpt.
- Distinguish event/publication date from retrieval date.
- Provide a manual “Add source” flow for links that cannot be retrieved.
- Never convert a search snippet into a confirmed hardware fact.

The first release may seed the current curated case dossier and provide manual link import. A live search provider is a separate adapter and must not block Stage A passive display inventory. If no legitimate provider is configured, show a clear configuration state rather than fabricated search results.

## 6. Firmware package investigation

The initial release may:
- Record metadata from a firmware listing without downloading the binary.
- Allow the user to explicitly import a local firmware file for offline inspection.
- Compute SHA-256, actual file size and file type safely.
- Inspect bounded headers, strings, known container signatures and partition metadata only when a parser exists.
- Identify multiple-part packages and preserve their original filenames and relationships.
- Compare artifact metadata to product and hardware evidence.
- Export a local analysis report with hashes and provenance.

The initial release must not:
- Automatically download packages from untrusted file hosts.
- Execute binaries or update utilities from a firmware archive.
- Modify, repack, patch or sign firmware.
- Write SPI/eMMC/NAND or initiate a TV USB update.
- Claim a file is compatible merely because its filename contains Wansa, 35019017, MSD6369 or a sister-model string.

## 7. UX requirements

Add a **Research & Evidence** area with:
- Current TV identity at the top, explicitly marked “owner label observed”.
- A separate “Leading board-family hypothesis” card: `35019017 / KDL42XS716ANT / MSD6369`, status **Candidate — not confirmed in this TV**.
- A separate alternative lead card for `LA.MV9.P / TSUMV59XU / 25Q32`, status **Unverified — separate board family**.
- Claims grouped by exact model, related model, board family and source.
- Per-claim evidence class, confidence, subject model, source link and limitation.
- Contradiction and missing-evidence indicators.
- Firmware candidate table with explicit “Do not flash” status when mandatory match criteria are absent.
- A plain-language explanation of why a candidate is not yet confirmed.
- Export to JSON and readable HTML/Markdown, with private serials and local file paths redacted by default.

Do not place raw chip jargon on the initial home screen. Put advanced evidence details behind expandable sections.

## 8. Safety boundaries

The Evidence Engine performs no TV I/O. It may not access Windows display hardware APIs, DDC/CI, I²C, ISP, UART, USB update paths or power controls.

Safe Scan and Research & Evidence must be separate services with separate dependency graphs and clear activity logs.

Keep all previous invariants:
- no DDC/CI write;
- no arbitrary I²C scan;
- no ISP-entry sequence;
- no 0x49 probe on the active HDMI path;
- no reset or power-state transition;
- no blind USB update;
- no SPI/eMMC/NAND write or erase.

The documented flashrom MStar ISP flow requires standby, VGA-only connection, inactive VGA output and the display not being used as a monitor. Do not present it as a live-HDMI method.

## 9. Tests and acceptance criteria

Write tests for:
- Exact model strings `WLE42E88563DS` and `WLE42D8856S` remain distinct identities.
- Similar marketing specifications never imply model alias or firmware compatibility.
- A DNS 42AK9000 board claim stays attached to DNS, not Wansa.
- A DEXP N103 W25X10 claim stays attached to DEXP, not Wansa.
- A Wansa WLE42D8856S 35019017 source creates a candidate edge for WLE42E88563DS, never a confirmed board.
- `GW14-0299` stays unknown unless a new factory source is added.
- A TSUMV59XU / 25Q32 claim is never merged with the 35019017 / MSD6369 cluster.
- Missing SoC/panel/revision/flash evidence produces “Unverified — do not flash”.
- Contradictory claims are both retained.
- Search snippets and inaccessible links cannot become confirmed facts.
- Unsafe URLs, oversized responses, redirect loops, cancellation and network errors are handled.
- Firmware files remain local and are never included in exports unless the user explicitly chooses a safe metadata-only export; file bytes must never be uploaded.

Use fixtures based on the actual case dossier. Tests must not access a real TV or send hardware commands.

## 10. Deliverables

1. Typed evidence domain model and versioned local storage format.
2. Seeded Wansa evidence dataset with source provenance and confidence.
3. Research & Evidence UI with source/subject separation and contradiction visibility.
4. Manual source-link import and bounded public-page retrieval.
5. Offline firmware metadata import and SHA-256 inspection.
6. Automated tests for model separation, cross-model claim isolation and compatibility blockers.
7. Updated architecture documentation and implementation report.
8. Feature branch and draft PR update; do not merge automatically.

Do not claim that online research, hardware discovery, firmware parsing or compatibility testing has succeeded unless the corresponding implementation and tests actually ran.
