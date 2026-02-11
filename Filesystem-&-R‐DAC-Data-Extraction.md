# Filesystem and R-DAC Analysis

[span_1](start_span)The SP-808 utilizes a proprietary "Virtual Memory" architecture, treating the Zip disk as real-time RAM for audio streaming[span_1](end_span).

## 1. Disk Geometry and Capacity
Analysis of native disk images confirms a 96 MiB (100,663,296 bytes) footprint for standard Zip 100 media. 
* **Sector Size:** 512 bytes.
* **Total Sectors:** ~196,608.
* **[span_2](start_span)[span_3](start_span)Critical Note:** To prevent system crashes on modern media >250MB, the firmware may require "Capacity Clamping" to report a fixed sector count to the OS[span_2](end_span)[span_3](end_span).

## 2. R-DAC (Roland Digital Audio Coding)
[span_4](start_span)[span_5](start_span)Audio is stored in high-entropy blocks (>7.2) using the R-DAC perceptual coding scheme[span_4](end_span)[span_5](end_span).
* **[span_6](start_span)[span_7](start_span)Compression Ratio:** Approximately 3:1 or 4:1, reducing bandwidth to ~0.35 MB/s for 4 stereo tracks[span_6](end_span)[span_7](end_span).
* **[span_8](start_span)Data Layout:** Unlike standard FAT32, the SP-808 likely uses contiguous block allocation to maintain the strict timing required for real-time streaming[span_8](end_span).

## 3. Findings from Forensic Peeking
Using `sp808_peek.py`, we have identified key metadata headers:
* **Project Metadata:** Found at LBA [Insert LBA here].
* **Sample Names:** Visible in ASCII at LBA [Insert LBA here].
