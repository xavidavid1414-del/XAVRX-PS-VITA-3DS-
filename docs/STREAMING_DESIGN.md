# PS Vita to New Nintendo 2DS XL streaming design

## Goal

Build a New Nintendo 2DS XL homebrew receiver, distributed as an installable CIA only, that displays a live stream from a PlayStation Vita and sends the 2DS controls back to the Vita over Wi-Fi.

This is a streaming client, not a PS Vita emulator. Vita games execute on the Vita-side sender; the 3DS receives audio/video and forwards input.

## Existing project baseline

The current application is a devkitPro/libctru homebrew with a dual-screen interface, SD browser, and read-only ELF/SELF metadata inspection. Keep those working features intact while adding streaming as a separate subsystem. Do not describe ELF/SELF inspection as game execution or emulation.

## System layout

- **3DS receiver (this repository):** connection UI, session negotiation, packet reception, video decode/render, audio output, input sampling, and reconnect/error handling.
- **Vita sender (separate homebrew component):** capture the Vita display and audio, encode video/audio, transmit media packets, receive controller events, and translate them to supported Vita input mechanisms.
- **Transport:** start with a simple local-network discovery/connection handshake. Evaluate UDP for low-latency media and a reliable channel for session setup/input; document packet loss and ordering behavior.
- **Codec:** prove a codec/profile/resolution/frame-rate combination on real 3DS hardware before committing to it. Prefer hardware-assisted decoding if the target API and Kasumi-compatible implementation can be verified. Do not assume arbitrary H.264 profiles or resolutions are supported.
- **Network:** initial target is same-Wi-Fi LAN. Internet/cloud relay is a later milestone because it adds NAT traversal, latency, relay hosting, and security requirements.

## Milestones

1. **Baseline preservation:** preserve the existing parser and interface; run host parser tests. The 3DSX is not a user-facing deliverable.
2. **Receiver shell:** add a dedicated Streaming page with connection status, sender address, latency, and error states; no fake video playback.
3. **Network proof:** implement a small authenticated local handshake and heartbeat between a test sender and the 3DS.
4. **Input proof:** send button-state packets from 3DS to a test receiver and verify mappings.
5. **Video proof:** receive a short test stream and validate decode/render performance on the actual New 2DS XL.
6. **Vita sender prototype:** separately investigate Vita framebuffer/audio capture, encoding, and input injection using lawful homebrew interfaces.
7. **End-to-end LAN session:** connect the Vita sender to the 3DS receiver and measure latency, stability, and battery/thermal behavior.
8. **CIA packaging:** make CIA the sole distributable package. Build the executable internally as needed, package it with valid metadata, and verify installation/launch on a New 2DS XL. Do not publish a 3DSX artifact.
9. **Remote streaming:** consider relay/NAT traversal only after LAN streaming works.

## Engineering constraints

- The New 2DS XL has limited CPU, memory, Wi-Fi throughput, and display resolution. Start with conservative bitrate, resolution, and frame rate.
- Measure decode time, network jitter, dropped frames, audio underruns, and input round-trip latency on hardware.
- Never claim compatibility without reproducible device tests.
- Do not include copyrighted Vita firmware, keys, or commercial game files.
- Do not implement circumvention of platform security or access controls. Use legitimate homebrew interfaces and user-owned software.
- Preserve the existing ELF/SELF inspector and its safety checks; streaming work must not execute inspected files.

## Open technical questions

- Which Vita homebrew API can capture the active display and audio reliably?
- Can the Vita encode the selected video format in real time at a sustainable power/thermal level?
- Which decoder path is available to this 3DS project, and what exact codec profiles and limits does it support?
- What input injection mechanism is available on the Vita side?
- What latency and bitrate are sustainable over the user's local Wi-Fi?

These questions must be answered with source review and hardware measurements, not assumptions.
