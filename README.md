# Hedge Swift

A free, open-source macOS menu bar app for camera card offloading with checksum verification.

**What it does:** Plug in your SD card → copies to multiple destinations in parallel → verifies every file byte-for-byte with XXH64 checksums → tells you it's safe to format.

A filmmaker-friendly alternative to [Hedge](https://hedge.video/) ($99).

## Status

**Pre-development** — see [SPEC.md](SPEC.md) for the full specification.

## Planned Features

- Auto-detect camera cards (Nikon, Sony, Canon, GoPro, etc.)
- Copy to 2+ destinations simultaneously (read once, write many)
- XXH64 checksum verification (~10GB/s on Apple Silicon)
- macOS menu bar UI with progress tracking
- Offload history and verification reports
- Cloud backup integration (rclone/Google Drive) planned for v2

## Tech Stack

Swift · SwiftUI · AppKit · DiskArbitration · Swift Concurrency · SwiftData

## License

MIT
