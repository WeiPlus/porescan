# PoreScan

![Stars](https://img.shields.io/github/stars/WeiPlus/porescan?style=flat-square)
![License](https://img.shields.io/github/license/WeiPlus/porescan?style=flat-square)
![Release](https://img.shields.io/github/v/release/WeiPlus/porescan?style=flat-square)
![GoVersion](https://img.shields.io/badge/Go-1.27.2-orange?style=flat-square)

---
Language: English | [简体中文](.\README.ZH-CN.md)

---

PoreScan is a lightweight, offline CLI tool written in Go for scanning local files to detect exposed secrets and sensitive information.
No file content or scanned data is sent to any remote server.

## Features
- Fully offline local scanning
- Customizable regex rule set
- Clear severity classification for findings
- Simple text report output
- Cross-platform single binary release

## Installation
Download the matching binary from GitHub Releases.

## Usage
```bash
porescan ./target-directory
```

## Rules

Default rules are placed in `rules/default.yaml`.
You can load your custom rule file:

```
porescan --rule ./my-rules.yaml ./target
```

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

### MIT License