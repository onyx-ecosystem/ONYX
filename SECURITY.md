# Security Policy — ONYX

## Verifying Official Downloads
Always download ONYX exclusively from official **GitHub Releases** and verify the published **SHA-256** checksum in `SHA256SUMS.txt` before installing or executing any binary.

- **Windows:** `Get-FileHash .\ONYX-Desktop-v2.0.0-Windows-x64.exe -Algorithm SHA256`
- **Android:** `sha256sum ONYX-Mobile-v2.0.0-arm64-v8a.apk`

## Supported Versions
| Version | Supported |
| :--- | :---: |
| `v2.0.x` | Yes |
| `< 2.0.0` | No |

## Reporting a Vulnerability
If you discover a security or integrity issue in an official ONYX release, please open a private security advisory through GitHub Security Advisories on the corresponding repository. Do not disclose active security issues publicly before a patched release is available.
