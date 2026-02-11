# Disk Layout and R-DAC Analysis

The SP-808 uses a "Streaming Filesystem." Unlike a PC, it doesn't wait to load a file; it jumps to specific sectors the moment you hit a Pad.

## 1. Observed Disk Zones
Based on entropy analysis (`rdac_map.py`), the Zip disk is structured as follows:

* **System Area (LBA 0 - 500):** Low-to-medium entropy. Contains the partition table, the `IOMEGA` identity strings, and pointers to the songs.
* **Metadata Area:** Contains `.VS2` (Effects) and `.VR1` (Sample pointers).
* **R-DAC Stream Area:** High entropy (>7.2). This is where the compressed audio frames live.

## 2. R-DAC Encoding
R-DAC is Roland's proprietary lossy compression. 
* **Frame-Based:** Audio is not a continuous stream but a series of blocks.
* **Interleaving:** In 4-track mode, the SP-808 alternates between reading blocks for Track A and Track B. 
* **Challenge:** To extract audio to `.wav`, we must identify the "Frame Header" (often a specific byte sequence like `00 00 00 01` or `RDAC`).



## 3. The Capacity Limit
Our goal is to determine if the "Zip 100 limit" is caused by a hardcoded LBA maximum in the firmware. If `rdac_map.txt` shows no data written beyond LBA 196,608 (100MB mark) on a 250MB disk, we have identified the "Clamp."
