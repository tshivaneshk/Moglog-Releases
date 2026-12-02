# Security Policy

## Supported Releases

| Version | Platform | Supported |
| ------- | -------- | --------- |
| 3.2.x   | Android APK & iOS IPA | Yes |
| 3.1.x   | Android APK | Security fixes only |
| < 3.1.0 | Legacy Kotlin APK | No (please upgrade to `v3.2.0+`) |

## Verifying Official Downloads

Only download Moglog binaries from the official **[GitHub Releases](https://github.com/tshivaneshk/Moglog-Releases/releases)** page or our official AltStore source (`https://moglog-instructions.vercel.app/ios-install`).

You can verify the SHA-256 checksum of any downloaded release binary before installing:

- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\Moglog-v3.2.0.apk -Algorithm SHA256
  ```
- **macOS / Linux:**
  ```bash
  shasum -a 256 Moglog-v3.2.0.apk
  ```

## Reporting a Vulnerability

Please **do not** report security vulnerabilities in public GitHub Issues or Discussions.

Report vulnerabilities privately via:
1. **GitHub Security Advisories (Preferred):** Open a private advisory at [moglog-flutter/security/advisories/new](https://github.com/tshivaneshk/moglog-flutter/security/advisories/new).
2. **Direct Maintainer Contact:** Contact `@tshivaneshk` privately with reproduction steps, affected release version, and device/OS details.

We review and acknowledge all security reports promptly before public disclosure.
