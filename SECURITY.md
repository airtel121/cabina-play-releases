# Security & APK Verification

Only install **Cabina Play** APKs downloaded from:
- [https://cabinaplay.com](https://cabinaplay.com)
- [https://github.com/airtel121/cabina-play-releases/releases](https://github.com/airtel121/cabina-play-releases/releases)

## Verify Your Download (SHA-256)

Compare the hash of the downloaded `cabina-play-release.apk` against [`SHA256SUMS.txt`](./SHA256SUMS.txt):

- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\cabina-play-release.apk -Algorithm SHA256
  ```
- **macOS:**
  ```bash
  shasum -a 256 cabina-play-release.apk
  ```
- **Linux / Android Termux:**
  ```bash
  sha256sum cabina-play-release.apk
  ```

Expected SHA-256 for **v1.2** (`versionCode 3`):
```text
C906E60E868C7D03C6ABB1F88B69C906C16651125F1F2950C8A03B0F41F0DD31
```

## Reporting Security Issues

If you discover a security vulnerability, tampered APK mirror, or payment/licensing issue, please report it privately to [support@cabinaplay.com](mailto:support@cabinaplay.com). Do not open public issues with sensitive details.
