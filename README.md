# fujifilm-x-t10-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T10** (`FWUP0007.DAT`, v1.49).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T10** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0007.DAT` (v1.49, 53.09 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `aa58f0ff3878b5ced79bb53a2e85dea3946be169dbc7416f0c896d4c5d7f4a8b` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x8a0400` | `0x93d604` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x32025c.bin` | `0x32025c` | 32-bit | `0xf79500` | `0x10e5590` | 1 | `decompiled/stream_01_0x32025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0007.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0007.DAT
node open-camera-firmware.mjs unpack FWUP0007.DAT unpacked/
```
