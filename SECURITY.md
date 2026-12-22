# Security & Verification Policy

## Verifying Official Lofi Downloads

Official Public Beta installers are distributed exclusively through:
- **Website:** https://lofi.nextpoint.id/
- **GitHub Releases:** https://github.com/nextpoint-id/lofi/releases

Before running any downloaded `.pkg`, you can verify its cryptographic integrity and inspect the exact files it installs:

```bash
# 1. Verify SHA-256 checksum
shasum -a 256 ~/Downloads/Lofi-1.0.3-b14025.pkg
# Expected (v1.0.3 build 14025):
# ec5478b5706330199e08c8583b2a612f282776759f7905aebf15bb2b3e530d47

# Silent auto-update ZIP (v1.0.3 build 14025):
# 270babd2d05db4ecf3c7d76c60d7fab377e7955f23a56cf115764c2929ed29de

# 2. Inspect installer payload (installs Lofi.app into /Applications)
pkgutil --payload-files ~/Downloads/Lofi-1.0.3-b14025.pkg
```

## Pre-App Store Code Signing Status

Public Beta builds (`v1.0.3`) are currently distributed ahead of Mac App Store review using Hardened Runtime local signing (`codesign --options runtime`), meaning macOS Gatekeeper may require one-time confirmation in **System Settings → Privacy & Security → Open Anyway**.

## Credential & Data Security

- **Local Keychain Storage:** Remote server passwords (`SFTP`, `FTPS`, `FTP`) are stored exclusively in your local **macOS Keychain**—never transmitted to Nextpoint Media servers.
- **System-Drive Safeguards:** Disk formatting tools block startup/system volumes (`/`, `/System/Volumes/*`) and require explicit confirmation before invoking macOS `diskutil`.

## Reporting a Vulnerability

If you discover a security issue in Lofi or its release distribution, please report it privately to **lofi@nextpoint.id** (or via GitHub Security Advisories) before public disclosure. We aim to acknowledge reports within 48 hours.
