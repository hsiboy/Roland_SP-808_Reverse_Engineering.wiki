# Hardware Architecture: The Hitachi H8S/2655

The SP-808 is built around the **Hitachi H8S/2655** (now Renesas), a high-performance 16/32-bit microcontroller. Understanding its integration is key to understanding the real-time constraints of the system.

## 1. Central Processing Unit (CPU)
* **Model:** Hitachi H8S/2655
* **Clock Speed:** ~20MHz (approximate, derived from crystal)
* **Architecture:** 16-bit registers, 24-bit address space.
* **Role:** Manages the UI, MIDI, filesystem logic, and the ATAPI command stack.

## 2. Memory Map (Known Regions)
Based on current analysis, the address space is partitioned as follows:
* **Internal Flash/ROM:** Contains the OS and the bootloader.
* **External RAM:** Used for the OS workspace and buffering R-DAC data before it hits the disk.
* **I/O Registers:** Control the IDE interface pins and the proprietary Roland ASICs.



## 3. The Custom ASICs
The SP-808 utilizes custom Roland chips for the heavy lifting:
* **DSP:** Handles the R-DAC encoding/decoding and the famous "Virtual Analog" effects.
* **Bus Controller:** Manages the high-speed data flow between the Zip drive and the DSP.

## 4. The IDE/ATAPI Interface
Crucially, the CPU does not have a dedicated IDE controller. It likely bit-bangs or uses a general-purpose bus to simulate the 40-pin IDE interface.
* **PIO Mode:** The system appears to use Programmed I/O (PIO) rather than DMA for disk transfers.
* **Wait States:** The firmware likely uses specific wait-state timing to match the slow response of 1990s Zip drives. Modern SSDs/CF cards respond much faster, which can sometimes "confuse" the H8S if the firmware isn't expecting a response that quickly.

---
*Note: For logic analyzer traces of the H8S interacting with the bus, see the [[Disk Sniffing]] page.*
