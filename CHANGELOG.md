# Changelog — Lofi: Dual Pane Cloud & Files

All notable public updates to **Lofi** (*Fast Local & Remote Explorer*) are documented here.

---

## [1.0.3] — Build 14010 (2026-12-19)

- **Disk Scanner & Duplicate Finder Upgrades:** Fixed doughnut chart spacing/spinner overlap while scanning, added clickable/hoverable category slices that filter results live, preserved Disk scan results when navigating into subfolders and pressing **Back**, and upgraded **Find Duplicates** with a configurable minimum size filter (`≥ 10 KB`–`≥ 10 MB`), fast pre-hash fingerprinting, live progress counts, and clear error reporting.
- **Instant Selection & Smarter Double-Click:** Removed single-click selection lag in both file panes and folder trees across all skins, and cancelled pending slow-click rename timers on double-click so opening files/folders never triggers Rename by accident.
- **Local Network & AirDrop Across All Skins:** Added **Network** discovery (Bonjour / SMB / AFP / SFTP / ARP + `smbutil` status diagnostics with live status feedback) and placed **AirDrop** cleanly inside the **Network** group in **Win 10** and **Win 11** skins (matching Finder parity).
- **Dynamic Cloud Drive Detection & Folder Trees:** Automatically hides Cloud Drive entries that are not installed or enabled on your Mac, adds expandable subfolder trees for **iCloud Drive** and Cloud Drives in **Win 10** / **Win 11** (grouped cleanly in their own **Cloud Drive** section), and aligns cloud icon sizes.
- **Favorites & Sidebar Parity:** Added user-pinned **Favorites** (`Add to / Remove from Favorites` right-click menu) across all skins—including a dedicated collapsible **Favorites** section in **Win 11**—plus full **Tags** right-click context menus (`Remove from Sidebar`, `Delete`, `Rename`, colors), **Tools** (`Disk`, `Skills`, `Git`), and unified `13pt` sidebar/pane typography.
- **Finder Tabs & Agent Skills Viewer Polish:** Upgraded **Finder** skin tabs to attached tab styling matching Windows skins, and redesigned the **Agent Skills** detail sheet with a YAML frontmatter card, formatted Markdown preview, `Preview | Raw` toggle, and one-click `Copy`.

## [1.0.2] — Build 14002 (2026-12-17)

- **Instant File & Folder Selection:** Eliminated double-click gesture wait delays on single clicks across list and grid views so item selection highlights immediately.
- **Lag-Free Scrolling, Hover & Tooltips:** Eliminated cross-pane hover glitches, optimized folder tree scrolling (`LazyVStack`), and replaced sluggish native tooltips with a fast, non-overflowing tooltip system across all skins.
- **Titlebar Double-Click Fullscreen:** Restored standard macOS window behavior so double-clicking the top toolbar/titlebar toggles fullscreen smoothly.
- **Win 11 Remote Server Management:** Added right-click server actions (`Connect`, `Disconnect`, `Edit Server...`, `Remove Server`) and quick `+` add-server controls in the Win 11 skin to match Finder & Win Classic.
- **Clear Server Error Diagnostics & Online LED:** Added actionable error dialogs and inline login error feedback when SFTP/FTPS/FTP credentials, ports, or host connections fail, plus restored online status indicators in the sidebar.
- **Synced Finder Tag Renames:** Renaming a Finder tag in the sidebar now immediately reflects across all right-click `Tags` menus on files and folders.

## [1.0.1] — Build 14037 (2026-12-15)

- **Window Reopen After Close (`×`) Fix:** Fixed an issue reported on Beta (`#2`) where closing the main window with the red Close button (without quitting via `⌘Q`) prevented the window from reopening when clicking the Dock icon, switching via `⌘Tab`, launching from Spotlight/Applications, or pressing `⌘N`. Added an explicit `WindowGroup(id: "main")` reopen handler and ignored closed/dead `NSWindow` instances during restore.
- **Unified Support Contact:** Standardized in-app About window and documentation contact links to `lofi@nextpoint.id`.

## [1.0.1] — Build 14036 (2026-12-14)

- **Dual-Pane Folder Tree Proportions:** Adjusted default (`190 pt`) and minimum (`172 pt`) folder tree widths in `2 Pane • 2 Tree` and single-sidebar layouts across Finder, Win Classic, and Win 11 skins so folder labels, cloud drives, and server names remain cleanly readable.
- **Navigation & Ribbon Polish:** Added an **Up (`↑`)** enclosing-folder button to the **Finder** skin header bar next to Back/Forward, and streamlined the Win Classic top ribbon to keep `Home` and `View` crisp and uncluttered.
- **Gallery Inline Rename:** Moved Gallery-mode renaming directly onto the item's filename label in the thumbnail filmstrip (matching Finder muscle memory), alongside full right-click context menu actions.
- **External Drive Eject Notification:** Added a lightweight floating confirmation pill when an external drive or USB/SSD volume is safely ejected.

## [1.0.1] — Builds 14032–14035 (2026-12-14)

- **New Tab Opens `Home` Everywhere:** Creating a new tab (`+`, `⌘T`, Command Palette) now consistently opens `Home` across Finder, Win Classic, and Win 11 skins.
- **Drive & Folder Management:** Added folder/drive renaming directly from the folder tree and a dedicated **Format Drive** workflow (supporting `ExFAT`, `MS-DOS FAT32`, `APFS`, `JHFS+` for mounted non-system external drives with strict system-volume protection).
- **Startup Stability Fix:** Fixed an `NSSplitView` initialization crash (`setHoldingPriority`) introduced in build `14032`.
- **Win Classic `2 Pane • 2 Tree` & `This Mac` Layout:** Fixed ribbon button clipping and responsive `This Mac` drive cards in narrow dual panes.

## [1.0.1] — Build 14031 (2026-12-14)

- **External Volume Detection:** Improved external SSD/USB volume visibility and capacity reporting inside `This Mac` / `This PC` and across Finder & Win Classic sidebars.
- **Gallery Keyboard Navigation:** Auto-centered the bottom filmstrip selection when navigating left/right with arrow keys.
- **Win 11 Tab Contrast & Finder Active Tab Polish:** Refined active-tab visibility across all three skins.

## [1.0.1] — Build 14018 (2026-12-12)

- Initial public **Lofi** brand release (**Lofi: Dual Pane Cloud & Files** — *Fast Local & Remote Explorer*), replacing the earlier **DualDeck** working name while keeping macOS bundle compatibility (`com.dualfinder.app`), entitlements, and Keychain credentials intact.
- Added Win 11 skin (`Command Bar`, `Home`, `Disk Scanner`, `Git`, `AI Skills`), multi-tab support for Finder & Win Classic, and native cloud provider context menus for Google Drive & OneDrive.
