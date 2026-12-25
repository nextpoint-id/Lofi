# Security & Verification Policy

## Verifying Official Lofi Downloads

Official Public Beta installers are distributed exclusively through:
- **Website:** https://lofi.nextpoint.id/
- **GitHub Releases:** https://github.com/nextpoint-id/lofi/releases

Before running any downloaded `.pkg`, you can verify its cryptographic integrity and inspect the exact files it installs:

```bash
# 1. Verify SHA-256 checksum
shasum -a 256 ~/Downloads/Lofi-1.2.5-b14043.pkg
# Expected (v1.2.5 build 14043):
# 779d5d4bbac391152b67ddc502e833fa110081829cee1b5a0f42dc4f6a530b6f

# Silent auto-update ZIP (v1.2.5 build 14043):
# e760c92f63472a18377afd35877150f9f463fb2e1c5f22519fb7cd285f7a14df

# 2. Inspect installer payload (installs Lofi.app into /Applications)
pkgutil --payload-files ~/Downloads/Lofi-1.2.5-b14043.pkg
```

## Pre-App Store Code Signing Status

Public Beta builds (`v1.2.5`) are currently distributed ahead of Mac App Store review using Hardened Runtime local signing (`codesign --options runtime`), meaning macOS Gatekeeper may require one-time confirmation in **System Settings → Privacy & Security → Open Anyway**.

## Credential & Data Security

- **Local Keychain Storage:** Remote server passwords (`SFTP`, `FTPS`, `FTP`) are stored exclusively in your local **macOS Keychain**—never transmitted to Nextpoint Media servers.
- **System-Drive Safeguards:** Disk formatting tools block startup/system volumes (`/`, `/System/Volumes/*`) and require explicit confirmation before invoking macOS `diskutil`.

## Reporting a Vulnerability

If you discover a security issue in Lofi or its release distribution, please report it privately to **lofi@nextpoint.id** (or via GitHub Security Advisories) before public disclosure. We aim to acknowledge reports within 48 hours.
