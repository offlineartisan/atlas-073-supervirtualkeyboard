# atlas-073-supervirtualkeyboard

**Split keyboard** · Perform microtonal chords with pressure and slide.

![Atlas 073 Split keyboard CLAP editor with Divisions, Span, Pressure and Glide controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [vsicurella/SuperVirtualKeyboard](https://github.com/vsicurella/SuperVirtualKeyboard) (Unlicense) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Microtonal piano-layout MIDI keyboard plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-073-supervirtualkeyboard/releases) page:

- **Linux (`x86_64`)**: `atlas-073-supervirtualkeyboard-linux-x86_64.clap.tar.gz` — extract `atlas-073-supervirtualkeyboard.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-073-supervirtualkeyboard-macos-arm64.clap.tar.gz` — extract `atlas-073-supervirtualkeyboard.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=73 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_073_supervirtualkeyboard.so` to `atlas-073-supervirtualkeyboard.clap`.
On macOS, package `target/release/libatlas_073_supervirtualkeyboard.dylib` into `atlas-073-supervirtualkeyboard.clap/Contents/MacOS/atlas-073-supervirtualkeyboard`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
