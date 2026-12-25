# Security & Verification Policy

## Verifying Official Lofi Downloads

Official Public Beta installers are distributed exclusively through:
- **Website:** https://lofi.nextpoint.id/
- **GitHub Releases:** https://github.com/nextpoint-id/lofi/releases

Before running any downloaded `.pkg`, you can verify its cryptographic integrity and inspect the exact files it installs:

```bash
# 1. Verify SHA-256 checksum
shasum -a 256 ~/Downloads/Lofi-1.2.5-b14045.pkg
# Expected (v1.2.5 build 14045):
# 825ff2709b6a958ef03243c950805b0de09e59cc641bc9b7cec964fa95bbafa8

# Silent auto-update ZIP (v1.2.5 build 14045):
# 2489b982a169d9fbd258028808b1320ddee55a0d2113fdbe5c01d3d888e8e909

# 2. Inspect installer payload (installs Lofi.app into /Applications)
pkgutil --payload-files ~/Downloads/Lofi-1.2.5-b14045.pkg
```

## Pre-App Store Code Signing Status

Public Beta builds (`v1.2.5`) are currently distributed ahead of Mac App Store review using Hardened Runtime local signing (`codesign --options runtime`), meaning macOS Gatekeeper may require one-time confirmation in **System Settings → Privacy & Security → Open Anyway**.

## Credential & Data Security

- **Local Keychain Storage:** Remote server passwords (`SFTP`, `FTPS`, `FTP`) are stored exclusively in your local **macOS Keychain**—never transmitted to Nextpoint Media servers.
- **System-Drive Safeguards:** Disk formatting tools block startup/system volumes (`/`, `/System/Volumes/*`) and require explicit confirmation before invoking macOS `diskutil`.

## Reporting a Vulnerability

If you discover a security issue in Lofi or its release distribution, please report it privately to **lofi@nextpoint.id** (or via GitHub Security Advisories) before public disclosure. We aim to acknowledge reports within 48 hours.
