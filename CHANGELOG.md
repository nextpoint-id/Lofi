# Changelog — Lofi: Dual Pane Cloud & Files

All notable public updates to **Lofi** (*Fast Local & Remote Explorer*) are documented here.

---

## [1.2.5] — Build 14037 (2026-12-24)

- **Ultra-Fast Folder Navigation & Caching:** Implemented stale-while-revalidate in-memory directory caching (`directoryCache`), eliminated redundant per-file `attributesOfItem` syscalls during directory listing, moved custom icon position & recent folder persistence off the main thread, and expanded icon/thumbnail caches for instant Back/Forward/Up navigation and 60fps scrolling.
- **Direct Archive Browser & Multi-Format Compression:** Double-click any `.zip`, `.7z`, `.rar`, `.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, or `.tar.xz` archive to browse, preview, and extract entries directly inside Lofi without launching external apps. Added a Compress submenu supporting `ZIP`, `7-Zip`, `TAR.GZ`, and conditional `RAR` (when `rar` CLI is installed).
- **Batch Rename & Tab Session Restore:** Added a multi-file **Batch Rename** tool (Find & Replace, Prefix/Suffix, Numbering, Case formatting with live preview) and automatic open-tab session persistence across launches.
- **Finder Skin Editable Path Bar:** Added a one-click Path Bar toggle in the Finder pane header (`⌥⌘P`) plus click-to-edit address input and one-click Copy Path button matching Win 10 & Win 11 skins.
- **Win 11 Address Bar & Feature Tour Polish:** Fixed Win 11 breadcrumb auto-scrolling and click-to-edit path bar, fixed Feature Tour highlight alignment in windowed mode, added self-paste/drop recursion guards, and streamlined the macOS menu bar.
- **Free Version & Anti-Reset Trial Protection:** Updated post-trial badge to **Free Version** with Pro upgrade prompt and added hardware-bound server trial sync alongside local backup.

## [1.0.3] — Build 14025 (2026-12-22)

- **Smooth Cross-Skin `Ctrl+Scroll` View Zoom:** Centralized the scroll-wheel zoom monitor per window (with deferred view-mode mutations and a persistent non-structural HUD overlay) so switching between **Finder**, **Win 10 Classic**, and **Win 11 Tabs** zooms smoothly in both directions without getting stuck, plus added **Extra Large Icons (96pt)** to the zoom sequence.
- **Faster & Safer Drive Eject:** Releases open Preview Pane selections, Quick Look panels, Get Info sheets, and folder watchers before calling `unmountAndEjectDevice`, with immediate *Ejecting...* feedback and clear English *safe to unplug* confirmation.
- **Hardened Format Drive:** Added fail-closed external drive checks, format allowlist, FAT32 name validation (max 11 characters), sheet dismissal lock while formatting, and completion toast feedback.

## [1.0.3] — Build 14022 (2026-12-19)

- **FTP Upload & Remote Folder Creation Fix:** Removed the unsupported `--ftp-pasv` flag from remote `curl` calls so FTP uploads, downloads, new folder creation, rename, and delete work cleanly again.
- **Silent In-App Auto-Update:** Updates now swap the app bundle silently in the background via a SHA-256 verified `.zip` package and relaunch automatically (**Update & Restart App**), with `.pkg` fallback only when needed.
- **Default Win 10 Skin & 30-Day Pro Trial:** New installs start on the Win 10 Classic Ribbon skin with a 30-day Pro Trial (falling back cleanly to native Finder after expiry), plus an interactive 6-step **Feature Tour** (`Help → Feature Tour`).
- **Favorites, Tree & Cloud Navigation Fixes:** Added Favorites support across skins, moved AirDrop under Network, clamped `Up` navigation at Cloud Drive roots, and aligned preview pane borders and soft tab styles across Finder and Win 10.
- **Finder-Parity Delete & Replace Fixes:** Local deletions move to Trash immediately with `⌘Z` Undo (while remote and Trash deletions ask confirmation), and choosing **Replace** on a file conflict now overwrites cleanly without adding a `" copy"` suffix.
- **Stability & Security Audit:** Fixed dual-pane `Undo`/`Redo` serialization, folder tree deletion safeguards, multi-select Batch Rename in Win 11, and Trash permission reload after app reactivation.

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
