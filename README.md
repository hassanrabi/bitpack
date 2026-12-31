# bitpack

A lossless command-line file compressor and decompressor written in C, built around Huffman coding, portable binary I/O, and a custom `BPK1` archive format.

## Overview

`bitpack` focuses on systems-level correctness rather than bloated abstractions:

- **Binary-safe I/O:** Uses `"rb"` / `"wb"` streams and fixed-width integer types (`<stdint.h>`) to avoid Windows newline translation and platform-dependent integer sizes.
- **Explicit wire format:** Serializes metadata with strict validation so corrupted, truncated, or mismatched files fail loudly instead of silently producing garbage.
- **Bit-level stream control:** Packs variable-length Huffman codes into byte buffers and stops decoding at the exact original byte count.
- **Edge-case resilience:** Designed to handle empty files, single-byte-type inputs, and strict compiler warning flags.

## Planned CLI Usage

```bash
bitpack compress <input_path> [-o <output_path>]
bitpack decompress <input_path> [-o <output_path>]
