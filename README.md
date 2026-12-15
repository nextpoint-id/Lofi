<div align="center">
  <img src="https://lofi.nextpoint.id/favicon.png?v=3" width="84" height="84" alt="Lofi Logo" />
  <h1>Lofi: Dual Pane Cloud &amp; Files</h1>
  <p><strong>Fast Local &amp; Remote Explorer for macOS</strong></p>
  <p>
    <a href="https://lofi.nextpoint.id/"><img src="https://img.shields.io/badge/Website-lofi.nextpoint.id-0071E3?style=flat-square" alt="Website" /></a>
    <img src="https://img.shields.io/badge/macOS-14.0%2B%20Sonoma-1D1D1F?style=flat-square" alt="macOS 14.0+" />
    <img src="https://img.shields.io/badge/Architecture-Universal%20(arm64%20%2B%20x86__64)-0F766E?style=flat-square" alt="Universal Binary" />
    <a href="https://github.com/nextpoint-id/lofi/releases"><img src="https://img.shields.io/badge/Public%20Beta-v1.0.1%20(build%2014036)-2563EB?style=flat-square" alt="Latest Beta" /></a>
  </p>
  <p>
    <em>Official public hub for <strong>Lofi</strong> releases, changelogs, SHA-256 verification checksums, security/privacy notices, and community issue tracking.</em>
  </p>
</div>

---

## What is Lofi?

**Lofi** is a native Swift/SwiftUI dual-pane file manager for **macOS 14.0+** (~5.7 MB Universal Binary for Apple Silicon & Intel) designed for both **macOS newcomers** who miss Windows Explorer and **power users** who want dual-pane speed with native Finder ergonomics.

Instead of switching between multiple tools, Lofi brings local files, Cloud Drives, external volumes, and remote servers together in one lightweight window.

![Lofi Dual-Pane Explorer & Finder Skins](https://lofi.nextpoint.id/images/1.webp)

---

## Core Highlights

- **3 Instant Visual Skins (`⌘K` / Switcher):** Switch seamlessly between **Finder**, **Win Classic Ribbon**, and **Win 11 Tabs** without closing your active tabs, folders, or remote sessions.
- **Dual-Pane & Multi-Tab Workspace:** Choose `1 Pane`, `2 Pane • 1 Tree`, or `2 Pane • 2 Tree`, swap panes instantly, open new tabs directly from `Home`, and inspect folders side-by-side (`Compare`).
- **Muscle-Memory Shortcuts:** `Enter` to open files/folders, `⌘X` / `⌘V` Cut & Paste, `F2` / slow-click inline rename (with smart extension preservation), Batch Rename, Undo/Redo (`⌘Z`), and Gallery view inline rename.
- **Cloud Drive Integration:** Direct sidebar & folder-tree support for **iCloud Drive**, **Google Drive**, **OneDrive**, and **Dropbox**, including provider-specific right-click actions.
- **Built-In SFTP / FTPS / FTP Client:** Connect to remote servers side-by-side with local folders using macOS Keychain-encrypted credentials and a Pause/Resume transfer queue.
- **Power Utilities & Safe Drive Controls:** Multi-core **Disk Scanner**, **SHA-256 Duplicate Finder**, **Git** & **AI Skills** panels, plus safe **Rename / Format (non-system) / Eject** for USB flash drives and external SSDs.

<p align="center">
  <img src="https://lofi.nextpoint.id/images/4.webp" width="48%" alt="Lofi Dual-Pane View" />
  <img src="https://lofi.nextpoint.id/images/3.webp" width="48%" alt="Lofi Win 11 Skin & Gallery" />
</p>

---

## Latest Public Beta Build

| Attribute | Value |
| --- | --- |
| **Version** | `1.0.1` (`build 14036`) |
| **Installer Package** | `Lofi-1.0.1-b14036.pkg` (~5.7 MB) |
| **SHA-256** | `a6b121b43baf916895ec00b30ccddc18fab37b0154b8978a8a3c11b2eaed2d0c` |
| **Compatibility** | macOS 14.0 Sonoma or later (Apple Silicon & Intel) |
| **Website & Download** | [lofi.nextpoint.id](https://lofi.nextpoint.id/) |

### Verify Installer Integrity

After downloading `Lofi-1.0.1-b14036.pkg` to `~/Downloads`, you can verify its SHA-256 checksum and inspect its payload before installing:

```bash
shasum -a 256 ~/Downloads/Lofi-1.0.1-b14036.pkg
pkgutil --payload-files ~/Downloads/Lofi-1.0.1-b14036.pkg
```

*(Because Lofi Public Beta builds are distributed directly ahead of the Mac App Store release, macOS Gatekeeper may ask you to click **Done** and choose **Open Anyway** under **System Settings → Privacy & Security** on first launch.)*

---

## Public Beta Program (Pro Lifetime Reward)

Lofi includes an automatic **14-day Pro Trial** with no account sign-up required.  
Early adopters who test Lofi in daily workflows and submit actionable bug reports or UI/UX improvement notes via **Help → Report a Bug / Error...** inside the app (or via [GitHub Issues](https://github.com/nextpoint-id/lofi/issues)) are eligible to receive a **complimentary Pro Lifetime License + Free Updates Forever**.

---

## Documentation & Policies

- [Changelog](./CHANGELOG.md) — full version history & build notes
- [Security & Verification](./SECURITY.md) — installer verification, permissions & vulnerability reporting
- [Privacy Policy](./PRIVACY.md) — how Lofi handles local files, credentials & telemetry
- [Issue Tracker](https://github.com/nextpoint-id/lofi/issues) — report bugs or request features

---

<p align="center">
  Built with Swift &amp; SwiftUI by <strong>Nextpoint Media</strong> · <a href="https://lofi.nextpoint.id/">lofi.nextpoint.id</a> · <a href="mailto:lofi@nextpoint.id">lofi@nextpoint.id</a>
</p>
