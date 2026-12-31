# VoiceInk Cloud Build

Builds the open-source [Beingpax/VoiceInk](https://github.com/Beingpax/VoiceInk) (GPL-3.0) using the official `make local` (`LOCAL_BUILD` flag, ad-hoc signing, no 7-day trial) on GitHub Actions `macos-26` (Apple Silicon ARM64).

## Usage

- Push to `main` or manually run **Build VoiceInk (Local Free Build)** via GitHub Actions (**Actions → Run workflow**).
- Optionally specify a branch or tag in the `ref` input (defaults to `main`).
- Download the `VoiceInk-local-arm64` artifact, unzip, and place `VoiceInk.app` into `/Applications/`.
