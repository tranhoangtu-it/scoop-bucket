# scoop-bucket

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Scoop Bucket](https://img.shields.io/badge/Scoop-Windows%20Bucket-0078D4?style=flat-square&logo=windows&logoColor=white)](https://scoop.sh/)
[![Maintainer](https://img.shields.io/badge/Maintainer-tranhoangtu--it-181717?style=flat-square&logo=github)](https://github.com/tranhoangtu-it)

Personal [Scoop](https://scoop.sh/) bucket for installing and distributing Windows developer CLI utilities and releases published by [`tranhoangtu-it`](https://github.com/tranhoangtu-it).

## Architecture

```mermaid
flowchart LR
  User["Windows User / PowerShell"] -->|"scoop bucket add"| Bucket["tranhoangtu-it/scoop-bucket"]
  Bucket -->|"Manifest Lookup (bucket/*.json)"| Manifest["App Manifest & SHA256 Checksum"]
  Manifest -->|"scoop install & update"| Releases["GitHub Releases / Upstream Binaries"]
```

## Available Manifests

| App | Version | Description | Install |
|---|---:|---|---|
| [`clawleak`](https://tranhoangtu-it.github.io/clawleak/) | `1.13.0` | Secret scanner, lossless JSON/JSONL redactor & Claude `PreToolUse` guard | `scoop install clawleak` |
| [`twokey`](https://tranhoangtu-it.github.io/twokey/) | `0.7.1` | Two-person approval proxy for destructive cloud API calls | `scoop install twokey` |
| [`kvguard`](https://tranhoangtu-it.github.io/kvguard/) | `0.3.2` | 1-token prompt/KV cache bust detector & auto-healing proxy | `scoop install kvguard` |

## Quick Start

Add the bucket once in PowerShell:

```powershell
scoop bucket add tranhoangtu https://github.com/tranhoangtu-it/scoop-bucket
```

Search or install a manifest once added:

```powershell
scoop search
scoop install clawleak twokey kvguard
```

## Updating

```powershell
scoop update
scoop update clawleak twokey kvguard
```

## Repository Structure

```text
scoop-bucket/
├── bucket/
│   ├── clawleak.json
│   ├── kvguard.json
│   └── twokey.json
├── LICENSE     # MIT license
└── README.md   # Bucket setup and manifest conventions
```

## License

Licensed under the [MIT License](./LICENSE).
