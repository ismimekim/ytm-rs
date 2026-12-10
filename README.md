<div align="center">

<br>

<img src="assets/icon/icon-macos.png" alt="ytm-rs" width="92">

<h1>ytm-rs</h1>

<p><strong>Native YouTube Music for macOS. Now with AirPods Spatial Audio.</strong></p>

<p>
  <a href="https://github.com/ismimekim/ytm-rs/releases/latest">
    <img src="https://img.shields.io/github/v/release/ismimekim/ytm-rs?style=flat-square&label=release&color=0071e3" alt="Latest Release">
  </a>
  <img src="https://img.shields.io/badge/AirPods-Spatial%20Audio-0071e3?style=flat-square&logo=apple&logoColor=white" alt="AirPods Spatial Audio">
  <img src="https://img.shields.io/badge/macOS-12%2B%20Apple%20Silicon-111111?style=flat-square&logo=apple&logoColor=white" alt="macOS 12+ Apple Silicon">
  <img src="https://img.shields.io/badge/Audio-AVFoundation-111111?style=flat-square" alt="AVFoundation">
  <img src="https://img.shields.io/badge/Built%20with-Rust-111111?style=flat-square&logo=rust&logoColor=white" alt="Built with Rust">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-GPL--3.0-111111?style=flat-square" alt="License: GPL-3.0">
  </a>
</p>

<p>
  <a href="https://github.com/ismimekim/ytm-rs/releases/latest"><strong>Download</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#spatial-audio">Spatial Audio</a>
  &nbsp;&middot;&nbsp;
  <a href="#install">Install</a>
  &nbsp;&middot;&nbsp;
  <a href="#how-it-works">Architecture</a>
  &nbsp;&middot;&nbsp;
  <a href="#build-from-source">Build</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/grapedjuice/ytm-rs">Upstream</a>
</p>

<br>

<img src="docs/readme/v2/hero.jpg" alt="ytm-rs on macOS" width="100%">

</div>

<br>

---

<br>

## Spatial Audio

A native YouTube Music client shouldn't feel foreign on macOS.

Standard cross-platform audio engines (`rodio` / `cpal`) write directly to low-level CoreAudio HAL, bypassing Apple's spatialization pipeline. This fork routes `ytm-rs`'s existing mixer output through **`AVSampleBufferAudioRenderer`**, unlocking native AirPods **Spatialize Stereo** directly in macOS Control Center.

| Capability | Status |
| :--- | :--- |
| **Control Center → Spatialize Stereo** *(Off · Fixed · Head Tracked)* | Native |
| **10-band EQ, Reverb, Crossfade & Loudness Normalization** | Preserved |
| **Synced Karaoke Lyrics & Media Keys** | Preserved |
| **Output Device Switching & AirPods Reconnect** | Seamless |
| **Automatic Fallback to `cpal`** | Built-in |

<br>

---

<br>

## Install

1. Download the latest macOS build from [**Releases**](https://github.com/ismimekim/ytm-rs/releases/latest).
2. Unzip and drag **`ytm-rs.app`** into `/Applications`.
3. Because the app is ad-hoc signed, open it once via **Right-click → Open**, or run:

```bash
xattr -dr com.apple.quarantine /Applications/ytm-rs.app
```

Then play any track with your AirPods connected and open **Control Center → Sound / AirPods** to switch between **Off**, **Fixed**, and **Head Tracked**.

<br>

---

<br>

## How It Works

```text
rodio::mixer  ─▶  Bridge (EQ · Reverb · Stereo · Limiter)
                         │
                         ▼
         AVSampleBufferAudioRenderer  +  AVSampleBufferRenderSynchronizer
         • kAudioChannelLayoutTag_Stereo
         • allowedAudioSpatializationFormats = MonoStereoAndMultichannel
                         │
                         ▼
         macOS Spatial Audio Engine  ─▶  AirPods (Fixed / Head Tracked)
```

All DSP runs identically before the output sink. Implementation lives in three self-contained places:

- [`src/audio/macos_spatial.m`](src/audio/macos_spatial.m) — ARC Objective-C renderer, flush & route-change handling
- [`src/audio/macos_spatial.rs`](src/audio/macos_spatial.rs) — safe Rust FFI wrapper (`SpatialSink`)
- [`src/audio.rs`](src/audio.rs) & [`build.rs`](build.rs) — macOS sink integration and framework linking (`AVFoundation`, `CoreMedia`)

<br>

---

<br>

## Build from Source

Requires macOS 12+ with Xcode Command Line Tools (`clang`) and [Rust](https://rustup.rs).

```bash
git clone https://github.com/ismimekim/ytm-rs.git
cd ytm-rs
cargo build --release
./macos/bundle.sh target/release/ytm-rs 0.4.1 out
```

<br>

---

<br>

<div align="center">

Built on top of [**grapedjuice/ytm-rs**](https://github.com/grapedjuice/ytm-rs) &middot; Licensed under **GPL-3.0-only**

</div>
