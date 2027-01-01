---
name: safe-ddc-probing
description: Safely investigate display EDID/DDC and MStar ISP capability without disrupting a working display.
---

# Safe DDC probing

## Scope
Use for JunkBox DDC work involving HDMI, VGA, EDID, DDC/CI, I²C and possible MStar ISP.

## Mandatory distinctions
- EDID: standard display identity/capability data, normally address 0x50.
- DDC/CI: monitor-control protocol, commonly address 0x37; some commands change state.
- MStar ISP: separate protocol tunneled over DDC on certain MStar displays, commonly address 0x49. Not universal and not implied by EDID.

## Procedure
1. Record the user's current display path and whether it is their only working input.
2. Prefer passive Windows EDID/WMI/DisplayConfig reads.
3. Inspect the exact API and driver path. Do not assume dxva2 exposes arbitrary raw I²C.
4. Do not issue arbitrary address scans, writes, ISP-entry strings, reset commands or power-state changes on the active display.
5. Do not run flashrom mstarddc_spi against a TV currently being used as a display.
6. If discussing mstarddc_spi, quote the actual prerequisite: TV in standby, VGA connection only, inactive VGA output, and TV not used as a display.
7. Record exact transport, commands, return values, errors and side effects.
8. If hardware identity is unknown, stop at passive collection and ask for exact model/board evidence.

## Stop conditions
Stop immediately if an operation might blank the only working display, reset the TV, change power state, alter EDID, enter ISP mode, or write/erase non-volatile storage.
