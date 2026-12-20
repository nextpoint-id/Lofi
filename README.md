<div align="center">
  <img src="./screenshots/lofi-logo.png" width="84" height="84" alt="Lofi Logo" />
  <h1>Lofi: Dual Pane Cloud &amp; Files</h1>
  <p><strong>Fast Local &amp; Remote Explorer for macOS</strong></p>
  <p>
    <a href="https://lofi.nextpoint.id/"><img src="https://img.shields.io/badge/Website-lofi.nextpoint.id-0071E3?style=flat-square" alt="Website" /></a>
    <img src="https://img.shields.io/badge/macOS-14.0%2B%20Sonoma-1D1D1F?style=flat-square" alt="macOS 14.0+" />
    <img src="https://img.shields.io/badge/Architecture-Universal%20(arm64%20%2B%20x86__64)-0F766E?style=flat-square" alt="Universal Binary" />
    <a href="https://github.com/nextpoint-id/lofi/releases"><img src="https://img.shields.io/badge/Public%20Beta-v1.0.3%20(build%2014022)-2563EB?style=flat-square" alt="Latest Beta" /></a>
  </p>
  <p>
    <em>Official public hub for <strong>Lofi</strong> releases, changelogs, SHA-256 verification checksums, security/privacy notices, and community issue tracking.</em>
  </p>
</div>

---

## What is Lofi?

**Lofi** is a native Swift/SwiftUI dual-pane file manager for **macOS 14.0+** (~6.7 MB Universal Binary for Apple Silicon & Intel) designed for both **macOS newcomers** who miss Windows Explorer and **power users** who want dual-pane speed with native Finder ergonomics.

Instead of switching between multiple tools, Lofi brings local files, Cloud Drives, external volumes, and remote servers together in one lightweight window.

![Lofi Win 10 Classic Ribbon Skin — Home Ribbon, Live Preview & Tags](./screenshots/2.webp)

### Live Action Demos

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/moving_files.webp" alt="Live Demo: Cross-Pane Drag &amp; Drop" /><br />
      <sub><strong>Cross-Pane Drag &amp; Drop</strong> · Move or copy items directly between split panels</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/disk-scan.webp" alt="Live Demo: Multi-Core Disk Scanner" /><br />
      <sub><strong>Multi-Core Disk Scanner</strong> · Real-time animated storage scan &amp; breakdown</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>📸 Expand Full Screenshot Gallery (11 More Views: All 3 Skins, Dual-Pane, Cloud &amp; SFTP)</strong></summary>
<br />

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="./screenshots/8-1.webp" alt="Native Finder Skin" /><br />
      <sub><strong>Native Finder Skin</strong></sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./screenshots/8-2.webp" alt="Win 10 Classic Ribbon Skin" /><br />
      <sub><strong>Win 10 Classic Skin</strong></sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./screenshots/8-3.webp" alt="Win 11 Tabs Skin" /><br />
      <sub><strong>Win 11 Tabs Skin</strong></sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/1.webp" alt="Finder Skin + Multi-Tab &amp; FTP" /><br />
      <sub><strong>1. Finder Skin + Multi-Tab &amp; Cloud/FTP</strong><br />Unified Finder ergonomics with live server status indicators.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/4.webp" alt="View Ribbon + Dual-Pane 2 Tree" /><br />
      <sub><strong>2. View Ribbon &amp; Dual-Pane (2 Panes · 2 Trees)</strong><br />Two independent folder trees with Zoom, Extensions &amp; Compare toggles.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/3.webp" alt="Win 11 Skin + Photo Gallery View" /><br />
      <sub><strong>3. Win 11 Skin + Photo Gallery View</strong><br />Full-resolution preview above a horizontal filmstrip with inline rename.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/5.webp" alt="Home Dashboard: Quick Access &amp; Drives" /><br />
      <sub><strong>4. Home Dashboard: Quick Access &amp; Drives</strong><br />Category shortcuts, Macintosh HD capacity, and mounted external volumes.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/7.webp" alt="Expandable Folder Tree (Win 11 Skin)" /><br />
      <sub><strong>5. Expandable Folder Tree</strong><br />Navigate nested local folders, Cloud Drives, and mounted drives from the sidebar.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/6.webp" alt="Disk Usage Breakdown &amp; Duplicate Finder" /><br />
      <sub><strong>6. Disk Breakdown &amp; SHA-256 Duplicate Finder</strong><br />Interactive donut chart, largest folders list, and duplicate file scanner.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/remote_server.webp" width="280" alt="Add Remote Server (SFTP) + Keychain" /><br />
      <sub><strong>7. Add Remote Server (SFTP / FTPS / FTP)</strong><br />Configure remote hosts with passwords encrypted in local macOS Keychain.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/transfer-ftp.webp" alt="Live Upload to FTP Server public_html" /><br />
      <sub><strong>8. Live Server Transfer Queue</strong><br />Upload or download remote files with real-time progress and Pause/Resume.</sub>
    </td>
  </tr>
</table>

<p align="center">
  Want an interactive slide-by-slide carousel? View it on <a href="https://lofi.nextpoint.id/#gallery"><strong>lofi.nextpoint.id/#gallery</strong></a>.
</p>
</details>

---

## Core Highlights

- **3 Instant Visual Skins (`⌘K` / Switcher):** Switch seamlessly between **Finder**, **Win Classic Ribbon**, and **Win 11 Tabs** without closing your active tabs, folders, or remote sessions.
- **Dual-Pane & Multi-Tab Workspace:** Choose `1 Pane`, `2 Pane • 1 Tree`, or `2 Pane • 2 Tree`, swap panes instantly, open new tabs directly from `Home`, and inspect folders side-by-side (`Compare`).
- **Muscle-Memory Shortcuts:** `Enter` to open files/folders, `⌘X` / `⌘V` Cut & Paste, `F2` / slow-click inline rename (with smart extension preservation), Batch Rename, Undo/Redo (`⌘Z`), and Gallery view inline rename.
- **Cloud Drive Integration:** Direct sidebar & folder-tree support for **iCloud Drive**, **Google Drive**, **OneDrive**, and **Dropbox**, including provider-specific right-click actions.
- **Built-In SFTP / FTPS / FTP Client:** Connect to remote servers side-by-side with local folders using macOS Keychain-encrypted credentials and a Pause/Resume transfer queue.
- **Power Utilities & Safe Drive Controls:** Multi-core **Disk Scanner**, **SHA-256 Duplicate Finder**, **Git** & **AI Skills** panels, plus safe **Rename / Format (non-system) / Eject** for USB flash drives and external SSDs.

---

## Latest Public Beta Build

| Attribute | Value |
| --- | --- |
| **Version** | `1.0.3` (`build 14022`) |
| **Installer Package** | `Lofi-1.0.3-b14022.pkg` (~6.7 MB) |
| **SHA-256 (`.pkg`)** | `bad5db69525afb31a309eb14222d606c77b8f7fae7f475ee0dfe1bbec4a89beb` |
| **Silent Update Package** | `Lofi-1.0.3-b14022.zip` (~6.6 MB) |
| **SHA-256 (`.zip`)** | `c0156982b1b8ba0d632ef822fbbc3dda817c96a0b56d7b4f36786401a971b5a1` |
| **Compatibility** | macOS 14.0 Sonoma or later (Apple Silicon & Intel) |
| **Website & Download** | [lofi.nextpoint.id](https://lofi.nextpoint.id/) |

### Verify Installer Integrity

After downloading `Lofi-1.0.3-b14022.pkg` to `~/Downloads`, you can verify its SHA-256 checksum and inspect its payload before installing:

```bash
shasum -a 256 ~/Downloads/Lofi-1.0.3-b14022.pkg
pkgutil --payload-files ~/Downloads/Lofi-1.0.3-b14022.pkg
```

*(Because Lofi Public Beta builds are distributed directly ahead of the Mac App Store release, macOS Gatekeeper may ask you to click **Done** and choose **Open Anyway** under **System Settings → Privacy & Security** on first launch. Future updates install silently in-app via SHA-256 verified `.zip`.)*

### Quick Terminal Install (No Gatekeeper Warning)

```bash
curl -fsSL https://lofi.nextpoint.id/app/install.sh | bash
```

<details>
<summary><strong>📸 Visual Install Guide (8 Steps for First Launch on macOS)</strong></summary>
<br />

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/1.webp" width="240" alt="Step 1: Click Done" /><br />
      <sub><strong>1. Click Done</strong><br />On the &ldquo;Not Opened&rdquo; warning, click <strong>Done</strong> (not <em>Move to Trash</em>).</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/2.webp" width="240" alt="Step 2: System Settings" /><br />
      <sub><strong>2. Open System Settings</strong><br />Click the Apple menu (&#63743;) in the top-left corner, then select <strong>System Settings&hellip;</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/3.webp" width="320" alt="Step 3: Open Anyway" /><br />
      <sub><strong>3. Privacy &amp; Security &rarr; Open Anyway</strong><br />Scroll to <em>Security</em> and click <strong>Open Anyway</strong>.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/4.webp" width="240" alt="Step 4: Confirm Open Anyway" /><br />
      <sub><strong>4. Confirm Open Anyway</strong><br />Click <strong>Open Anyway</strong> once more in the confirmation dialog.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/5.webp" width="320" alt="Step 5: Continue Installer" /><br />
      <sub><strong>5. Continue Installer</strong><br />In the <strong>Install Lofi</strong> wizard, click <strong>Continue</strong> and follow the prompts.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/6.webp" width="320" alt="Step 6: Close Installer" /><br />
      <sub><strong>6. Installation Successful</strong><br />Click <strong>Close</strong> when setup completes.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/7.webp" width="240" alt="Step 7: Allow Downloads Access" /><br />
      <sub><strong>7. Allow Downloads Access</strong><br />If macOS asks for Installer access to <strong>Downloads</strong>, click <strong>Allow</strong>.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/8.webp" width="320" alt="Step 8: Open Lofi" /><br />
      <sub><strong>8. Open Lofi</strong><br />Launch <strong>Lofi</strong> from Applications / Launchpad. Future updates install silently in-app!</sub>
    </td>
  </tr>
</table>
</details>

---

## Public Beta Program (Pro Lifetime Reward)

Lofi includes an automatic **30-day Pro Trial** with no account sign-up required.  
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
