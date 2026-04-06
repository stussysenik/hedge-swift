# Hedge Swift — Camera Card Offloader

## What

A macOS menu bar app that offloads camera cards to multiple destinations simultaneously with byte-level checksum verification. A free, open-source alternative to Hedge ($99).

Built for indie filmmakers, solo shooters, and creative technologists who want reliable, verified card offloads without paying for proprietary software.

## Why

- Hedge costs $99 and is closed-source
- `cp` and Finder don't verify checksums — silent corruption happens
- Filmmakers need multi-destination copy (working drive + backup) in one step
- No free tool exists that combines auto-detection + parallel copy + verification in a clean macOS-native UI

## Core Features (v1.0)

### 1. Auto-Detect Mounted Volumes
- Watch for new volume mounts via DiskArbitration framework
- Identify camera cards by structure (DCIM/, PRIVATE/AVCHD/, etc.)
- Show notification: "Nikon Z5 card detected — ready to offload?"

### 2. Multi-Destination Parallel Copy
- Copy from source card to 2+ destinations simultaneously
- Configurable default destinations (e.g., Working SSD, Backup Drive)
- Stream-based copy — reads source once, writes to all destinations in parallel
- Progress bar per destination with speed + ETA

### 3. Checksum Verification
- XXH64 hash (blazing fast — 10GB/s+ on Apple Silicon)
- Hash computed during copy (read-once, hash-while-streaming)
- Post-copy verification: re-read destination, compare hashes
- Per-file pass/fail report

### 4. Offload Report
- Summary: X files, Y GB, all verified / N failures
- Per-file detail: filename, size, source hash, dest hash, status
- Saved as JSON + human-readable text
- History of past offloads searchable in app

### 5. Menu Bar UI
- Lives in macOS menu bar (minimal footprint)
- Click to see: recent offloads, connected volumes, settings
- Popover for active transfer with progress
- Notification Center alerts on completion

## Architecture

```
┌─────────────────────────────────────┐
│           Menu Bar App              │
│         (SwiftUI + AppKit)          │
├──────────┬──────────┬───────────────┤
│ Volume   │ Transfer │ Verification  │
│ Monitor  │ Engine   │ Engine        │
│          │          │               │
│ DiskArb  │ Parallel │ XXH64 hash    │
│ framework│ streams  │ (Swift Crypto │
│ FSEvents │ Progress │  or xxHash C) │
│          │ tracking │               │
├──────────┴──────────┴───────────────┤
│        OffloadReport Model          │
│        (SwiftData persistence)      │
└─────────────────────────────────────┘
```

### Key Technical Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Hash algorithm | XXH64 | ~10GB/s on M-series, vs MD5 at ~500MB/s. For large video files this matters. |
| Copy strategy | Read once, fan-out to N writers | Avoids reading the source card multiple times (SD cards are slow) |
| UI framework | SwiftUI + AppKit (menu bar) | Native macOS feel, minimal resource usage |
| Persistence | SwiftData | Offload history, settings, destination presets |
| Concurrency | Swift structured concurrency | TaskGroup for parallel destinations, AsyncStream for progress |
| File I/O | Foundation FileHandle + buffered reads | 1MB buffer chunks, hash computed inline during read |

### File Structure

```
hedge-swift/
├── HedgeSwift/
│   ├── App/
│   │   ├── HedgeSwiftApp.swift          # @main, menu bar setup
│   │   └── AppDelegate.swift            # DiskArbitration registration
│   ├── Views/
│   │   ├── MenuBarView.swift            # Main popover
│   │   ├── TransferProgressView.swift   # Active transfer UI
│   │   ├── OffloadHistoryView.swift     # Past offloads list
│   │   ├── DestinationPickerView.swift  # Configure destinations
│   │   └── SettingsView.swift           # Preferences
│   ├── Models/
│   │   ├── Volume.swift                 # Mounted volume representation
│   │   ├── OffloadJob.swift             # A single offload operation
│   │   ├── OffloadReport.swift          # Verification results
│   │   └── Destination.swift            # Saved destination presets
│   ├── Engine/
│   │   ├── VolumeMonitor.swift          # DiskArbitration + camera card detection
│   │   ├── TransferEngine.swift         # Parallel multi-dest copy with progress
│   │   ├── ChecksumEngine.swift         # XXH64 hashing (inline + verification)
│   │   └── ReportGenerator.swift        # JSON + text report output
│   └── Utilities/
│       ├── XXH64.swift                  # XXH64 wrapper (Swift binding or pure Swift)
│       └── ByteCountFormatter+Ext.swift # Human-readable file sizes
├── HedgeSwiftTests/
│   ├── TransferEngineTests.swift
│   ├── ChecksumEngineTests.swift
│   └── VolumeMonitorTests.swift
├── SPEC.md
├── README.md
└── LICENSE
```

## User Flow

```
1. Plug in SD card
   ↓
2. Menu bar icon highlights — notification:
   "Nikon Z5 card detected (47 files, 28.3 GB)"
   ↓
3. Click notification or menu bar icon
   ↓
4. Popover shows: source card + destination checkboxes
   [✓] Samsung T7 — /Volumes/Working
   [✓] Backup HDD — /Volumes/Backup
   [ ] + Add destination...
   ↓
5. Click "Offload"
   ↓
6. Progress view:
   ┌────────────��────────────────────┐
   │ Offloading 47 files (28.3 GB)  │
   │                                 │
   │ Samsung T7    ████████░░ 78%    │
   │               145 MB/s — 1m 2s  │
   │                                 │
   │ Backup HDD   ██████░░░░ 62%    │
   │               98 MB/s — 1m 48s  │
   │                                 │
   │ Verifying checksums...          │
   └─────────────────────────────────┘
   ↓
7. Done notification:
   "✅ 47 files verified on 2 destinations. Safe to format card."
   ↓
8. Report saved to ~/Documents/HedgeSwift/Reports/
```

## v1.0 Scope (MVP)

- [ ] Menu bar app shell (SwiftUI + AppKit)
- [ ] Volume detection via DiskArbitration
- [ ] Camera card identification (DCIM folder detection)
- [ ] Single-source → multi-destination parallel copy
- [ ] XXH64 checksum during copy + post-copy verification
- [ ] Progress UI with per-destination speed + ETA
- [ ] Completion notification via NotificationCenter
- [ ] Offload report (JSON + text)
- [ ] Offload history (SwiftData)
- [ ] Configurable default destinations

## v2.0 Ideas (Later)

- [ ] rclone integration — cloud destination (Google Drive, B2) as a third copy
- [ ] Folder watch mode — auto-offload when card is inserted
- [ ] Presets per camera (Nikon Z5 → these destinations, GoPro → those)
- [ ] Proxy generation — auto-create editing proxies during offload
- [ ] Selective offload — pick folders/date ranges from card
- [ ] Eject + format card after verified offload
- [ ] Export report to Notion/Airtable for production tracking

## Tech Requirements

- macOS 14+ (Sonoma)
- Swift 5.9+
- Xcode 15+
- Apple Silicon optimized (XXH64 is NEON-accelerated)

## References

- [Hedge app](https://hedge.video/) — the $99 commercial tool this replaces
- [DiskArbitration framework](https://developer.apple.com/documentation/diskarbitration)
- [xxHash](https://github.com/Cyan4973/xxHash) — extremely fast hash algorithm
- [swift-xxhash](https://github.com/pykaso/swift-xxhash) — Swift wrapper
