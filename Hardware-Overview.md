# Hardware Overview

The Roland SP-808 sampling workstation is built around a sophisticated embedded system architecture centered on a Hitachi microcontroller with integrated peripherals and external memory interfaces.

## System Architecture

### Main Processing Unit

The SP-808 uses a **Hitachi HD6432653 (H8S/2653)** 16-bit microcontroller:

- **Package**: 128-pin QFP
- **Clock Speed**: 19.66 MHz (20 MHz maximum)
- **On-chip ROM**: 64 kbytes mask ROM
- **On-chip RAM**: 4 kbytes SRAM
- **Operating Voltage**: 5V
- **Architecture**: H8S/2600 series (enhanced H8/300H compatible)

General-register machine with sixteen 16-bit registers, also usable as sixteen 8-bit or eight 32-bit registers.

### CPU Capabilities

**Instruction Set:**
- 69 basic instructions
- 8/16/32-bit operations
- Multiply-and-accumulate (200 ns)
- Bit-manipulation
- Enhanced addressing modes

**Performance:**
- Add/subtract: 50 ns
- 16×16 multiply: 200 ns
- 32÷16 divide: 1000 ns
- 2× speed vs H8/300H

**Note:** H8 CPUs are big-endian.

## Operating Mode

Configured for **Mode 6: Advanced Mode with On-chip ROM**.

### Mode Pins

| Pin | Name | Level |
|-----|------|-------|
| 123 | MD₀ | Low |
| 124 | MD₁ | High |
| 125 | MD₂ | High |

Enables 16 Mbyte address space, external expansion, 8/16-bit bus.

## Memory Architecture

```
H'00000000  On-chip ROM (64 KB)
H'0000FFFF  
H'00010000  Reserved/External
H'0001FFFF  
H'00020000  External address space
H'00FFEC00  On-chip RAM (4 KB)
H'00FFFBFF  
H'00FFFC00  External space
H'00FFFE3F  Internal I/O
H'00FFFF28  Internal I/O
H'00FFFFFF
```

### On-chip RAM (4 KB)

Located H'FFEC00-H'FFFBFF, 16-bit bus, single-cycle access. Controlled by RAME bit in SYSCR (H'FF39).

### On-chip ROM (64 KB)

Located H'000000-H'00FFFF, contains firmware and exception vectors.

### Exception Vector Table

32-bit entries, 24-bit addresses (upper 8 bits ignored):

| Exception | Vector | Address |
|-----------|--------|---------|
| Power-on reset | 0 | H'0000-H'0003 |
| Manual reset | 1 | H'0004-H'0007 |
| Trace | 5 | H'0014-H'0017 |
| NMI | 7 | H'001C-H'001F |
| IRQ₀-IRQ₇ | 16-23 | H'0040-H'005F |

## External Memory

### Flash Memory

- **Capacity**: 1 Mbyte
- **Organization**: 512K × 16 bits
- **Model**: LH28F800SUT-70
- SP-808 reads ZIP in 512-byte blocks

## I/O and Peripherals

### Port Configuration (Mode 6)

| Port | Function |
|------|----------|
| A, B, C | I/O or Address |
| D | Data Bus |
| E | I/O or Data |
| F | Control/Clock |

### Serial Communication

**MIDI:**
- RX: Pin 61 (RXD₀)
- TX: Pin 59 (TXD₀)

**Debug Port (CN7 - unpopulated):**

| Pin | Function |
|-----|----------|
| 31 | XRST |
| 32 | RX1 |
| 33 | TX1 |
| 34-37 | GND |
| 38-40 | VCC |

### System Signals

| Pin | Name | Status |
|-----|------|--------|
| 83 | STBY | High (normal) |
| 82 | NMI | High (disabled) |

## Storage Interface

ATAPI/IDE handled by **Epson SLA919F ASIC**, not directly by MCU.

## Firmware

### Distribution

Supplied as 8 MIDI files (SP8EX#?.mid).

**Conversion:**
```
for %i in (SP8EX#?.mid) do Rmid2bin.exe infil=%i outfil=SP8EXall.bin
```

### Structure

Roland wrapper around H8S executable:

```hex
00000000  5a 12 cc 54 54 53 32 35  |Z..TTS25|
         45 53 59 53 00 13 03 e9  |ESYS....|
00000010  00 01 01 00 00 0c 00 00  |........|
         52 6f 6c 61 6e 64 45 43  |RolandEC|
```

Actual code begins at offset within file.

### Example Code

```asm
 400:  7a 07 00 ff fc 00   mov.l  #0xfffc00,er7
 406:  04 80               orc    #0x80,ccr
 408:  f8 1b               mov.b  #0x1b,r0l
 40a:  6a 88 fe bf         mov.b  r0l,@0xfebf:16
```

## Development Tools

**Open Source for Renesas** provides GCC toolchain:
- objdump: H8/H8S/2000/2600 support
- gcc: H8S cross-compiler

Standard tools fail on H8S/2600 enhanced instructions.

## Part Number

HD6432653 [QFP128]

| Code | Value |
|------|-------|
| HD | Hitachi Digital |
| 64 | Microcontroller |
| 3 | Mask ROM |
| 2653 | H8S series |
| F | QFP package |
| 20 | 20 MHz |

## Enhancements Over H8/300H

- 8 extended 16-bit registers (E0-E7)
- 16 Mbyte address space
- Signed multiply/divide
- Multiply-accumulate
- Multi-register save/restore
- Test-and-set
- 2× execution speed

## Summary

The H8S/2653 provides:
- Real-time audio processing capability
- Flexible memory architecture
- ASIC integration for ATAPI
- Professional tool support
- Late-1990s embedded system design
