# Wansa WLE42E88563DS — model-specific case record

**Status:** identity partially established; board/platform not yet identified  
**Case date:** 2027-01-01  
**Evidence source:** owner-provided rear-label photograph and historical Kuwait retail listing

## 1. Confirmed from the owner's rear label

| Field | Observed value | Confidence |
|---|---|---|
| Brand | Wansa | Direct label |
| TV model | `WLE42E88563DS` | Direct label |
| Power consumption | 90 W | Direct label |
| Mains input | approximately 240 V, 50/60 Hz | Direct label |
| Marking on second sticker | `M/R: GW14-0299` | Direct label; meaning unknown |

The second-sticker marking must **not** be treated as a mainboard/chassis identifier. No verified meaning for `M/R` or `GW14-0299` has been established. The barcode/serial-like value from the owner's photograph is intentionally not reproduced in this public repository.

## 2. Independently corroborated retail identity

A Kuwait retail advertisement published in *Al-Jarida* on **11 June 2015** lists the exact model `WLE42E88563DS` as a Wansa 42-inch LED television. The listing identifies it as:

- 42-inch LED
- Smart TV with 3D
- Android 4.2
- Full HD 1080
- Four HDMI inputs
- Two USB ports

Source: https://www.aljarida.com/uploads/imported_images/pdfs/1464374905817674700/1464378936000/file.pdf#page=15  
Relevant newspaper lines in the indexed document: model and specifications appear in the X-cite Ramadan offers section. The issue date is 11 June 2015.

This is evidence of the model's marketed specification in 2015. It does **not** prove the exact manufacturing date of this particular unit, its Android build, its motherboard, or its SoC.

### Similar model warning

Do not substitute firmware or board information for nearby-looking Wansa names such as `WLE42D8856S`. That is a different model string. Search results and retailer pages that mention it are not evidence of compatibility with `WLE42E88563DS`.

## 3. What remains unknown

No reliable model-specific source has yet established any of the following:

- Mainboard/chassis number or PCB revision
- SoC manufacturer and exact part number
- LCD panel manufacturer/model
- SPI NOR, NAND, or eMMC type and capacity
- Firmware build/version or partition layout
- Exact service manual or verified firmware image
- Whether this model exposes any ISP/service interface

The brand, 42-inch size, Android 4.2 marketing description and `GW14-0299` marking are not enough to infer these values.

## 4. Reported fault and diagnostic interpretation

Owner-reported history:

- Remote control and physical TV buttons became non-responsive around 2017.
- HDMI hot-plug/automatic input detection still occurs.
- The TV continues to display the connected PC over HDMI.
- The owner has preserved this working HDMI display state and wants it kept intact during initial diagnostics.

This symptom combination does not establish firmware corruption. The IR receiver, key matrix/key board, cable or connector, standby/key-scan controller, mainboard power/reset/clock, and main firmware/NVRAM remain separate possible fault domains. HDMI hot-plug detection and video display can remain functional while user-control functions fail.

## 5. Safe next evidence

1. Complete Windows Stage A passive EDID/monitor inventory while the TV remains on the working HDMI input. This identifies what the PC/graphics stack can read; it is not a firmware dump.
2. Capture photographs of the external connector panel and the TV's IR receiver / physical-button area, without opening the set.
3. If internal board identification is later chosen, use a qualified, power-isolated inspection process. Record the exact PCB silkscreen/board sticker, board revision, SoC top marking, panel label and flash-package marking. The TV label itself warns of high voltage; software must not direct a user to probe live power circuitry.
4. Do not select or flash any image until board, SoC, panel and storage compatibility are independently established.

## 6. Active-HDMI firmware-read constraint

The existence of MStar ISP-over-DDC in flashrom does not establish that this TV uses MStar or exposes that ISP. Upstream flashrom documentation for `mstarddc_spi` requires the display to be in standby, connected only over VGA, with VGA output inactive, and not used as a display. That method is incompatible with preserving this TV as the active HDMI PC monitor.

JunkBox must therefore keep Stage A passive and must not attempt DDC/CI writes, arbitrary I²C probing, ISP entry, standby changes, resets, USB updates, SPI reads/writes, or flashing merely because this model has been identified.

## 7. Research log

Exact-string searches were made for:

- `WLE42E88563DS`
- `WLE42E88563DS firmware`
- `WLE42E88563DS mainboard`
- `GW14-0299`

The useful exact-model corroboration found was the 2015 Kuwait retail listing above. The exact-string searches did not yield a verified service manual, mainboard identity, firmware package, or meaning for the second-sticker code. Absence of a search result is not proof that no such material exists; the next useful identifier is the actual mainboard PCB marking, not another guess based on the retail model.
