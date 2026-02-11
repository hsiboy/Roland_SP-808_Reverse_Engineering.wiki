# Disk Layout and R-DAC Analysis

The SP-808 does not use a standard FAT or NTFS filesystem. Instead, it utilizes a proprietary structure optimized for real-time "Virtual Memory" streaming. 

## 1. The R-DAC Format
**R-DAC (Roland Digital Audio Coding)** is the core of the SP-808's ability to stream 4 tracks of audio from a slow Zip drive. 
* **Bitrate:** Significantly lower than raw PCM (approx 18-20 bits internally, compressed 4:1 or similar).
* **Framing:** Data appears to be stored in fixed-size chunks. 
* **Entropy Profile:** In raw disk scans, R-DAC blocks exhibit high Shannon entropy (>7.5), making them easily distinguishable from system headers and empty disk space.



## 2. Global Disk Map (Preliminary)
Based on research, the disk is generally partitioned into three zones:

| LBA Range | Content | Description |
|-----------|---------|-------------|
| 0 - ?     | Master Header | Boot signatures, "IOMEGA" check strings, and Project pointers. |
| Mid-Disk  | Metadata Tables | Pointers to the R-DAC blocks for each Pad and Song. |
| Bulk Space| R-DAC Blocks | The actual compressed audio data. |

## 3. The "Clamping" Theory
A known issue in the SP-808 community is the "100MB vs 250MB" limit.
* **The Theory:** The SP-808 OS may use a hardcoded LBA limit based on the Zip 100 geometry. 
* **The Goal:** By using our `sp808_rdac_map.py` tool, we aim to see if the SP-808 attempts to write R-DAC data beyond the 100MB boundary on a 250MB disk. If it fails to do so, we have identified a firmware-level LBA "clamp" that needs to be patched.



## 4. Extraction Progress
Currently, we can identify the blocks, but "de-swizzling" them into playable `.wav` files requires:
1. Identifying the frame header (searching for `RDAC` or `0x00` padding patterns).
2. Understanding the interleaving (how Track 1 and Track 2 are woven together on the disk).
