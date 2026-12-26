<div align="center">
  <img src="./screenshots/lofi-logo.png" width="88" height="88" alt="Lofi Logo" />
  <h1>Lofi: Dual Pane Cloud &amp; Files</h1>
  <p><strong>Fast Local &amp; Remote Explorer for macOS</strong></p>

  <p>
    <a href="https://lofi.nextpoint.id/"><img src="https://img.shields.io/badge/Website-lofi.nextpoint.id-0071E3?style=flat-square" alt="Website" /></a>
    <img src="https://img.shields.io/badge/macOS-14.0%2B%20Sonoma-1D1D1F?style=flat-square" alt="macOS 14.0+" />
    <img src="https://img.shields.io/badge/Universal-arm64%20%2B%20x86__64-0F766E?style=flat-square" alt="Universal Binary" />
    <a href="https://github.com/nextpoint-id/lofi/releases"><img src="https://img.shields.io/badge/Beta-v1.2.5%20(build%2014054)-2563EB?style=flat-square" alt="Latest Beta" /></a>
    <img src="https://img.shields.io/badge/Free-30--Day%20Full%20Pro-16A34A?style=flat-square" alt="30-Day Full Pro Free" />
  </p>

  <p>
    <a href="https://lofi.nextpoint.id/#install"><strong>Download Free Beta (.pkg)</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/nextpoint-id/lofi/releases">GitHub Releases</a>
    &nbsp;&middot;&nbsp;
    <a href="#features">Features</a>
    &nbsp;&middot;&nbsp;
    <a href="#visual-install-guide">Install Guide</a>
    &nbsp;&middot;&nbsp;
    <a href="./CHANGELOG.md">Changelog</a>
  </p>
</div>

---

**Lofi** is a native Swift/SwiftUI dual-pane file manager for **macOS 14.0+** (`~6.7 MB` Universal Binary for Apple Silicon & Intel). It brings together **local folders, Cloud Drives, external volumes, and SFTP/FTPS/FTP servers** inside one lightweight window—built for both macOS newcomers who prefer Windows Explorer ergonomics and power users who need dual-pane speed.

<p align="center">
  <img src="./screenshots/2.webp" alt="Lofi Win 10 Classic Ribbon Skin — Home Ribbon, Live Preview &amp; Tags" width="100%" />
</p>

---

## Switch Between 3 Skins Instantly

Keep every open tab, folder, and remote server session intact while switching between familiar layouts at any time.

<table>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <img src="./screenshots/8-1.webp" alt="Native Finder Skin" /><br />
      <strong>Native Finder</strong><br />
      <sub>Clean macOS sidebar, dual-pane &amp; multi-tab</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <img src="./screenshots/8-2.webp" alt="Win 10 Classic Ribbon Skin" /><br />
      <strong>Win 10 Classic</strong><br />
      <sub>Default skin with Home &amp; View Ribbon</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <img src="./screenshots/8-3.webp" alt="Win 11 Tabs Skin" /><br />
      <strong>Win 11 Tabs</strong><br />
      <sub>Modern command bar &amp; rounded tabs</sub>
    </td>
  </tr>
</table>

---

## Live Action Demos

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="./screenshots/moving_files.webp" alt="Live Demo: Cross-Pane Drag &amp; Drop" /><br />
      <sub><strong>Cross-Pane Drag &amp; Drop</strong> &middot; Move or copy items directly between split panels</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./screenshots/zip_extract.webp" alt="Live Demo: Browse, Extract &amp; Compress Archives" /><br />
      <sub><strong>Built-in Archive Explorer</strong> &middot; Browse, extract &amp; compress ZIP, 7z, RAR, TAR</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./screenshots/disk-scan.webp" alt="Live Demo: Multi-Core Disk Scanner" /><br />
      <sub><strong>Multi-Core Disk Scanner</strong> &middot; Real-time animated storage scan &amp; breakdown</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>Expand Full Screenshot Gallery (8 More Views: Dual-Pane, Gallery, Cloud &amp; SFTP)</strong></summary>
<br />

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/1.webp" alt="Finder Skin + Multi-Tab &amp; FTP" /><br />
      <sub><strong>1. Finder Skin + Multi-Tab &amp; Cloud/FTP</strong><br />Unified Finder ergonomics with live server status indicators.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/4.webp" alt="View Ribbon + Dual-Pane 2 Tree" /><br />
      <sub><strong>2. View Ribbon &amp; Dual-Pane (2 Panes &middot; 2 Trees)</strong><br />Two independent folder trees with Zoom, Extensions &amp; Compare toggles.</sub>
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
  Interactive carousel available at <a href="https://lofi.nextpoint.id/#gallery"><strong>lofi.nextpoint.id/#gallery</strong></a>.
</p>
</details>

---

<a id="features"></a>
## Core Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Dual-Pane &amp; Multi-Tab Workspace</strong><br />
      Switch between <code>1 Pane</code>, <code>2 Pane &bull; 1 Tree</code>, and <code>2 Pane &bull; 2 Tree</code>. Open tabs directly from <code>Home</code>, swap panes, and compare folders side-by-side.
    </td>
    <td width="50%" valign="top">
      <strong>Familiar Muscle-Memory Shortcuts</strong><br />
      <code>Enter</code> to open, <code>&#8984;X</code> / <code>&#8984;V</code> Cut &amp; Paste, <code>F2</code> inline rename with extension preservation, Batch Rename, and serialized Undo/Redo (<code>&#8984;Z</code>).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Cloud Drive &amp; Network Integration</strong><br />
      Direct sidebar &amp; folder-tree access for <strong>iCloud Drive</strong>, <strong>Google Drive</strong>, <strong>OneDrive</strong>, and <strong>Dropbox</strong>, plus AirDrop and Local Network discovery.
    </td>
    <td width="50%" valign="top">
      <strong>Built-In SFTP / FTPS / FTP Client</strong><br />
      Browse remote servers alongside local folders with macOS Keychain-encrypted credentials, transfer queue, and Pause/Resume support.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Disk Scanner &amp; Duplicate Finder</strong><br />
      Multi-core storage breakdown chart, largest-folder inspector, and SHA-256 content-based duplicate file cleanup.
    </td>
    <td width="50%" valign="top">
      <strong>Safe External Drive Controls &amp; Updates</strong><br />
      Rename, Format (non-system drives only), and Eject USB/SSD volumes, plus silent SHA-256 verified in-app auto-updates.
    </td>
  </tr>
</table>

### Lofi vs. Native macOS Finder

| Capability | Native Finder | Lofi |
| --- | :---: | :---: |
| Dual-Pane Split View (1 or 2 Folder Trees) | — | Included |
| Instant Skin Switcher (Finder / Win 10 / Win 11) | — | Included |
| True Cut &amp; Paste (`⌘X` / `⌘V`) | `⌘⌥V` Move only | Included |
| Built-in SFTP / FTPS / FTP Client | Read-only FTP | Full Read/Write |
| Folder Compare &amp; Multi-Select Batch Rename | Basic | Included |
| Disk Usage Scanner &amp; SHA-256 Duplicate Finder | — | Included |
| 6-Step Interactive Feature Tour &amp; Cloud Clamping | — | Included |

---

## Download Latest Public Beta

| Attribute | Value |
| --- | --- |
| **Version** | `1.2.5` (`build 14054`) |
| **Installer Package** | `Lofi-1.2.5-b14054.pkg` (`~6.8 MB`) |
| **SHA-256 (`.pkg`)** | `2dfbc974f1431f42d1556dd6acdaef5a7745ffe7aad451a8cabc87ba0771194b` |
| **Silent Update Package** | `Lofi-1.2.5-b14054.zip` (`~6.8 MB`) |
| **SHA-256 (`.zip`)** | `f9bf0e02cd411d24fb9f525963442b411e42582340232a0fb38e54a2863b2626` |
| **Compatibility** | macOS 14.0 Sonoma or later (Apple Silicon &amp; Intel) |
| **Official Website** | [lofi.nextpoint.id](https://lofi.nextpoint.id/) |

### Quick Terminal Install (No Gatekeeper Warning)

```bash
curl -fsSL https://lofi.nextpoint.id/app/install.sh | bash
```

### Verify `.pkg` Integrity Manually

```bash
shasum -a 256 ~/Downloads/Lofi-1.2.5-b14054.pkg
pkgutil --payload-files ~/Downloads/Lofi-1.2.5-b14054.pkg
```

> [!NOTE]
> Because Lofi Public Beta builds are distributed directly ahead of the Mac App Store release, macOS Gatekeeper may ask you to click **Done** and choose **Open Anyway** under **System Settings → Privacy & Security** on first launch. All future updates install silently inside the app via SHA-256 verified `.zip` packages.

<a id="visual-install-guide"></a>
<details>
<summary><strong>Visual Install Guide (8 Steps for First Launch on macOS)</strong></summary>
<br />

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/1.webp" width="240" alt="Step 1: Click Done" /><br />
      <sub><strong>1. Click Done</strong><br />On the &ldquo;Not Opened&rdquo; warning, click <strong>Done</strong> (not <em>Move to Trash</em>).</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./screenshots/guidance/2.webp" width="240" alt="Step 2: System Settings" /><br />
      <sub><strong>2. Open System Settings</strong><br />Click the Apple menu in the top-left corner, then select <strong>System Settings&hellip;</strong></sub>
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
      <sub><strong>8. Open Lofi</strong><br />Launch <strong>Lofi</strong> from Applications / Launchpad. Future updates install silently in-app.</sub>
    </td>
  </tr>
</table>
</details>

> [!TIP]
> **Daily Workflow Tip — Keep Lofi in Your Mac Dock:** Right-click the **Lofi** icon in your Dock and choose **Options → Keep in Dock** (and optionally **Open at Login**) so it is always ready as your everyday file manager.
>
> <img src="./screenshots/keep_in_dock.webp" width="360" alt="Right-click Lofi in Dock -> Options -> Keep in Dock" />

---

## Free 30-Day Full Pro & Licensing

> [!TIP]
> **30 Days Full Pro Free — No Sign-Up, No Credit Card Required.**
> Every install starts with **30 days of unrestricted Lofi Pro** so you can experience every workflow at your own pace. Afterward, **Lofi Free Version** remains free forever (Finder skin, Dual-Pane, 1 remote server, Disk Scanner & Git), or you can upgrade once to **Lofi Pro (1 Mac • Lifetime)** anytime to keep all Pro features unlocked.
>
> Early adopters who submit actionable bug reports or UI/UX feedback via **Help → Report a Bug / Error...** inside Lofi (or via [GitHub Issues](https://github.com/nextpoint-id/lofi/issues)) are also eligible for a **complimentary Pro Lifetime License**.

---

## Documentation & Policies

- [Changelog](./CHANGELOG.md) — full version history & build notes
- [Security & Verification](./SECURITY.md) — installer verification, permissions & vulnerability reporting
- [Privacy Policy](./PRIVACY.md) — how Lofi handles local files, credentials & telemetry
- [Issue Tracker](https://github.com/nextpoint-id/lofi/issues) — report bugs or request features

---

<p align="center">
  Built with Swift &amp; SwiftUI by <strong>Nextpoint Media</strong> &middot; <a href="https://lofi.nextpoint.id/">lofi.nextpoint.id</a> &middot; <a href="mailto:lofi@nextpoint.id">lofi@nextpoint.id</a>
</p>
