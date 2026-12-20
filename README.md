# Keyframe Engine

Native local GPU execution engine for [Keyframe](https://keyframe.art) (`app.keyframe.art`).

Runs local OpenFX 1.4 plugins (Metal on Apple Silicon, CUDA on NVIDIA GPUs) and local generation models on your workstation over a paired `127.0.0.1` connection.

## Download

Grab the latest signed installer from **[Releases](https://github.com/keyframe-art/keyframe-engine/releases/latest)**:

- **macOS (Apple Silicon, macOS 13+)**: `KeyframeEngine-<version>-macos-arm64.dmg`
- **Windows (x64)**: `KeyframeEngine-Setup-<version>-x64.exe` (or portable `.zip`)
- **Linux (x86_64)**: `keyframe-engine_<version>_amd64.deb` (or portable `.tar.gz`)

## Quick Start

1. Install and launch **Keyframe Engine**.
2. Copy the 6-digit pairing code from the menu bar (macOS), system tray (Windows), or `keyframe-engine pairing-code` (Linux).
3. Open **Edit** mode in [app.keyframe.art](https://app.keyframe.art), click **Connect** in the **Local Engine** bar, and paste the pairing code.

## Automatic Updates & Verification

- Release manifests (`latest.json`) and artifacts are signed with Ed25519 and verified against SHA-256 checksums (`SHA256SUMS.txt`) before installation.
- Check for updates anytime from the menu bar / tray icon, the **Local Engine** bar in Keyframe, or `keyframe-engine update check`.
