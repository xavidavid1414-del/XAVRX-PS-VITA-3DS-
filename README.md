# XAVRX PS Vita 3DS

Experimental research project for the New Nintendo 2DS XL. This is **not a functional PS Vita emulator**; full Vita emulation is beyond the practical capabilities of 3DS-family hardware.

## Current milestone: Vita ELF/SELF metadata inspector

- [x] devkitPro / libctru homebrew scaffold
- [x] Dual-screen interface with six navigable pages
- [x] ELF32 little-endian ARM header validation
- [x] Recognition of Vita ET_SCE_EXEC and ET_SCE_RELEXEC types
- [x] Program/section table bounds checks
- [x] PT_LOAD file-range, filesz/memsz, and alignment validation
- [x] Vita program-header and segment-count limits
- [x] Public 0x80-byte SCE SELF header inspection
- [x] AppInfo and segment metadata range validation
- [x] Host tests for ELF and SELF parsers
- [x] GitHub Actions host parser tests
- [ ] CIA packaging and installation verification (the only planned distributable format)
- [x] On-device project, ELF, SELF, SD browser, streaming receiver prototype, and limitations pages
- [x] Read-only SD browser with folder navigation and ELF/SELF inspection
- [x] Display SELF segment offsets, lengths, compression, and encryption metadata
- [x] Stable alphabetical selection of the first 24 matching entries in large folders

The ELF parser checks identification, version, 32-bit class, little-endian encoding, ARM machine type, supported Vita ELF types, header size, program/section table bounds, PT_LOAD file bounds, memory-size consistency, alignment, and documented Vita segment-count limits.

The SELF inspector validates the public SCE header, embedded-ELF range, metadata offsets, the bounded 0x20-byte AppInfo record, and up to eight segment-info records. It validates stored ranges and recognized compression/encryption metadata values. It does not decrypt or decompress content, verify signatures, load segments, or execute code.

## On-device interface

The current development build contains a dual-screen menu with six pages:

1. Project status
2. ELF inspection details
3. SELF inspection details
4. SD-card browser
5. Project limitations

Use **L/R shoulder buttons** to change pages. Press START to exit.

### SD-card browser

The browser lists directories and files ending in `.elf` or `.self` in the current folder.

- **Up/Down:** select an entry
- **A:** enter a folder or inspect an ELF/SELF file
- **B:** return to the parent folder
- **Y:** rescan the current folder

It scans the whole current directory, then displays at most 24 entries, prioritizing directories and sorting names alphabetically without case sensitivity. If more than 24 entries match, the interface reports the total and the number displayed. Folder navigation is manual; it does not recursively scan the entire SD card.

Inspection is read-only and limited to files no larger than 16 MiB. Files are passed to the existing metadata validators. Valid SELF files also display each segment's stored offset, length, compression value, and encryption value. Files are never executed, decrypted, decompressed, or modified.

## CIA distribution status

The only planned user-installable package is `XAVRX-PS-VITA-3DS.cia`. CIA packaging, signing metadata, and installation/launch verification are not complete yet, so this repository does not currently provide a verified CIA release. The existing Makefile is still a development scaffold and must not be treated as the final distribution pipeline.

## Run host parser tests

With a C compiler, run:

```sh
make test
```

## Streaming receiver prototype

The sixth on-device page is a clearly labeled PlayStation Vita streaming receiver placeholder. It currently reports that no sender is connected and that video, audio, and input transport are not initialized. It does not pretend to receive or play a stream.

The next engineering work is local sender discovery, a session handshake, controller input transport, and a measured video decode/render proof on real New Nintendo 2DS XL hardware. A separate Vita-side sender is required; this 3DS application is not a Vita emulator.

See [docs/STREAMING_DESIGN.md](docs/STREAMING_DESIGN.md) for the architecture and milestones.

## Project rules and limitations

- Never describe metadata inspection as Vita emulation.
- Do not claim game compatibility without reproducible tests.
- Do not include copyrighted Vita firmware, keys, or commercial game files.
- Benchmark each subsystem on real hardware before making performance claims.
- Keep milestones small, documented, and testable.

The project currently provides a 3DS homebrew interface and read-only ELF/SELF metadata inspection. It does **not** emulate the Vita CPU or GPU, provide Vita OS/kernel services, decrypt SELF files, or run Vita games.