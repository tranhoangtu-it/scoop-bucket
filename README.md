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

## Quick Start

Add the bucket once in PowerShell:

```powershell
scoop bucket add tranhoangtu https://github.com/tranhoangtu-it/scoop-bucket
```

Search or install a manifest once added:

```powershell
scoop search
scoop install tranhoangtu/<app>
```

## Updating

```powershell
scoop update
scoop update tranhoangtu/<app>
```

## Repository Structure

```text
scoop-bucket/
├── LICENSE     # MIT license
└── README.md   # Bucket setup and manifest conventions
```

## License

Licensed under the [MIT License](./LICENSE).
