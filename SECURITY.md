# Security & Verification Policy

## Verifying Official Lofi Downloads

Official Public Beta installers are distributed exclusively through:
- **Website:** https://lofi.nextpoint.id/
- **GitHub Releases:** https://github.com/nextpoint-id/lofi/releases

Before running any downloaded `.pkg`, you can verify its cryptographic integrity and inspect the exact files it installs:

```bash
# 1. Verify SHA-256 checksum
shasum -a 256 ~/Downloads/Lofi-1.2.5-b14047.pkg
# Expected (v1.2.5 build 14047):
# 1233f95c2e982bebc7fd30d68f329243c54e25f08bdb8fe06b07b1bb21dccabc

# Silent auto-update ZIP (v1.2.5 build 14047):
# 29e4133a4f3b26bff66a6c50effde00e7306db205bb69ae63b970c0668ef015d

# 2. Inspect installer payload (installs Lofi.app into /Applications)
pkgutil --payload-files ~/Downloads/Lofi-1.2.5-b14047.pkg
```

## Pre-App Store Code Signing Status

Public Beta builds (`v1.2.5`) are currently distributed ahead of Mac App Store review using Hardened Runtime local signing (`codesign --options runtime`), meaning macOS Gatekeeper may require one-time confirmation in **System Settings → Privacy & Security → Open Anyway**.

## Credential & Data Security

- **Local Keychain Storage:** Remote server passwords (`SFTP`, `FTPS`, `FTP`) are stored exclusively in your local **macOS Keychain**—never transmitted to Nextpoint Media servers.
- **System-Drive Safeguards:** Disk formatting tools block startup/system volumes (`/`, `/System/Volumes/*`) and require explicit confirmation before invoking macOS `diskutil`.

## Reporting a Vulnerability

If you discover a security issue in Lofi or its release distribution, please report it privately to **lofi@nextpoint.id** (or via GitHub Security Advisories) before public disclosure. We aim to acknowledge reports within 48 hours.
