# Firmware Patching Guide

To bypass hardware restrictions (like the IOMEGA vendor check), the SP-808 firmware must be extracted from MIDI SysEx updates, modified, and repacked.

## 1. Extraction (Rmid2bin)
The SP-808 firmware is typically distributed as a `.MID` file. We use the `Rmid2bin.bas` (or converted Python equivalent) to:
1. Strip the MIDI SysEx headers.
2. Reconstruct the binary image of the H8S/2655 code.
3. Remove the checksum bytes at the end of each record.

## 2. The "IOMEGA" Patch
The SP-808 OS queries the Zip drive via the ATAPI `IDENTIFY DEVICE` command. It expects the string `IOMEGA` in the response buffer.
* **Target:** Search for the hex string `49 4F 4D 45 47 41` in the binary.
* **Modification:** If using a custom bridge or ZuluIDE, this check can be bypassed or redirected. However, it is often easier to "fool" the OS by patching the firmware's comparison logic (changing a `BEQ` to `BNE` or `BRA`).

## 3. Checksum Validation
The H8S firmware performs a self-check on boot. 
* **Calculation:** Most Roland gear uses an 8-bit additive checksum (Sum of all bytes % 256).
* **Verification:** Use the `sp808_checksum.py` tool before flashing. If your 8-bit sum changes after a patch, the unit will likely hang at the splash screen.



## 4. Risks and Recovery
Patching firmware carries the risk of bricking the unit. Always keep a backup of the original `1.0` or `EX` firmware. If a flash fails, the SP-808 may require an external EPROM programmer to recover the H8S flash memory.
