# R-DAC Decoding & Filesystem Logic

Based on the work by Randy Gordon (`randygordon/rdac`), we now have a clearer understanding of how the SP-808 handles audio data at the bit level.

## 1. The R-DAC Algorithm
R-DAC is a frame-based compression scheme. Unlike standard PCM, it uses:
* **Bit-Packing:** Audio samples are packed into 424-byte frames (for 44.1kHz).
* **Difference Encoding:** It stores the changes between samples rather than absolute values, which is why "Entropy" is so high.

## 2. The "Custom FAT" Scramble
The SP-808 doesn't use a standard File Allocation Table. It uses a "Scrambled FAT" where:
* File entries are stored in a non-linear way across the first few sectors.
* The "Song" files (`.VR1`, `.VS2`) act as the master index for the raw audio blocks.

## 3. Byte-Swapping (The Big/Little Endian Trap)
A critical discovery in the `rdac` source code is that Roland often swaps bytes within a 16-bit word when writing to the ATAPI bus. This explains why standard hex editors show "garbage" even when we find a known string.
