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

Expected SHA-256 for **v1.0**:
```text
0C63A95610D6B7314F846651053301014BE12FD485E4669D4CA3C8E39DC520B7
```

## Reporting Security Issues

If you discover a security vulnerability, tampered APK mirror, or payment/licensing issue, please report it privately to [support@cabinaplay.com](mailto:support@cabinaplay.com). Do not open public issues with sensitive details.
