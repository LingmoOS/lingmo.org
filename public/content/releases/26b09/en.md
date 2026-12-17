# Lingmo OS 5.0 26b09 (Lithium)

**Release Date:** December 17, 2026

This batch is a broad update after 26b08: four new native applications, the SDK's liquid-glass and spring-motion systems, the first Stage Manager implementation in the compositor, and the build-chain fixes that let the ISO be produced again.

### New Features

- Added the native Photos app `lingmo-photos`: a SQLite image index with background directory scanning, a timeline grouped by capture date, albums and album membership, import, favourites and Recently Deleted; the viewer supports zoom, flip, fullscreen, slideshow and previous/next navigation, while edit mode offers brightness, contrast, saturation and temperature sliders plus rotate, reset and Save a Copy without overwriting the original.
- Added the Font Viewer `lingmo-font-viewer`: previews rendered in the font itself, install and remove actions, installed-state display, single-instance behaviour, desktop MIME associations and double-click opening; fonts are validated and written atomically before installation, and a different font with the same name is renamed automatically.
- Added the native Debian package installer `lingmo-package-installer`: local `.deb` drag-and-drop with confirmation, PackageKit D-Bus interactive transactions that report real progress, errors and completion, and PolicyKit graphical authentication dialogs.
- Redesigned `lingmo-music-player`: six-page sidebar navigation (Now Playing, Library, Playlists, Local Files, Settings, Fullscreen Lyrics), local music library management and file import, album art and `.lrc`/embedded lyrics, a play queue with shuffle/single/list repeat, a mini player bar, system theme following with in-app light/dark overrides.
- Rebuilt `lingmo-appstore` after the reference store: seven top-level sidebar entries (Explore, Create, Work, Games, Develop, Categories, Installed), with Explore, Categories, Section, Search Results, App Details and Installed pages; introduced the source badge system and the Official > Flatpak > Debian source priority.
- Reworked `lingmo-clock` into a sidebar-free four-tab clock (World Clock / Alarm / Stopwatch / Timer): the world clock draws a light/dark map from Natural Earth land outlines with a terminator line, places cities by latitude and longitude, and supports search-to-add and drag reordering; alarms use a card grid, and the stopwatch offers digital/analogue dials with split colouring.
- `lingmo-compositor` delivered the first Stage Manager slice: StageGroup independent of virtual desktops, per-Desk group selection, window visibility and focus coordination, per-output group ownership, a scrollable Aurora sidebar and controlled window snapshots; switching groups preserves window geometry.
- `lingmo-compositor` and `lingmo-sdk` added the `ext-background-effect-v1` protocol and the LookPack foundation, letting clients request blur of the content behind a region of their surface; Control Centre glass and corner radius follow the current LookPack.
- `lingmo-sdk` added shared sidebar controls `SidebarList` / `SidebarItem`, unifying icons, selected, hover, pressed, focus and keyboard behaviour for navigation entries, plus a generic right-click menu callback.
- `lingmo-sdk` added `ui/motion.h`: control motion is now a single interruptible spring (damping + stiffness) integrated per frame interval; controls no longer hard-code their own durations and curves.
- `lingmo-sdk` implemented control-level liquid glass: the window draws a Backdrop without glass controls each frame, and each glass control samples, blurs or refracts its own region into the shape; buttons and combo-box triggers share one material implementation.
- `lingmo-compositor` completed launcher folders: localised names generated from desktop categories shared by members (with migration from the old default "Folder"), in-folder drag reordering, dragging apps out, and automatic dissolution when a single app remains.
- Account creation moved from installation to first-boot setup: `lingmo-initial-setup` creates the account and `lingmo-installer` no longer creates users during installation.
- `lingmo-installer-config` rebuilt the installation type and branding UI: only "Regular Installation" remains and is selected by default, the right-hand panel shows a new Lingmo desktop preview, and styling matches SDK colours, corner radii, buttons, inputs, lists and progress bars.
- Added a separate `scripts/immutable/` build pipeline (Phase 1) producing immutable images with an `/install/` payload and a VM PoC; the default Live pipeline, configuration and artefact naming are unchanged.
- `lingmo-filemanager`'s "This PC" now supports double-click opening of folders and disks, a unified context menu, property views and removable-device ejection, with a system notification confirming safe removal.
- `lingmo-sdk` back/forward became a shared `NavigationButtons` control (one plate with a 1px hairline divider), reused by the file manager, file chooser and Settings window.
- Global status-bar menu items in `lingmo-sdk` now show application theme icons and shortcuts; items without a shortcut no longer reserve space for one.

### Updates

- Performed the workspace-wide version rotation (triggered by PATCH 18): all packages except `lingmo-sdk` moved MINOR +1 with PATCH reset, synchronising `debian/changelog` and version sources across repositories; `lingmo-sdk` stays at `5.5.1+lingmo5u1`.
- The desktop metapackage `lingmo-meta` now depends on `lingmo-reminders` and `lingmo-graphics`, so a full desktop install also brings the Reminders app and the CSS theme engine runtime.
- `lingmo-package-installer` uses the `lingmo-debinstaller` icon from the icon theme in its desktop entry and About dialog instead of shipping a custom icon; an OBS upload workflow was added.
- Workspace policy now requires every desktop app to integrate with the global application menu including "Help -> About <App>", first-class apps to use `SidebarList` / `SidebarItem` for sidebar navigation, and every commit to record a root `CHANGELOGS` entry; PATCH limits and the multilingual release process are specified.
- Completed cross-repository translation coverage and `lingmo-compositor` language catalogues; corrected the pointer acceleration curve licence notice.
- `lingmo-sdk` adjusted Classic-mode button background and border colours and fixed how `HeaderButton` hover animation starts.

### Improvements

- `lingmo-sdk` consolidated control-level glass into one `paintGlassSurface()`: Backdrop sampling and blur, the readability veil, the shadow outside the shape, directional rim light and the solid-colour fallback when no offscreen surface exists; buttons and combo-box triggers differ only through `GlassSurfaceState`.
- Glass material details unified: the rim is now a single closed path with a vertical gradient so the bottom edge is no longer a white line; the combo-box trigger lost its inner dark outline; the tab bar became a real well with a genuinely shadowed selected tab; text fields and search fields use a single flat fill with no outline or gradient.
- Raised plates moved to a normal-driven rim and `strokeLitRim()` was removed; glass button ripples are now a flat state layer plus a touch-point pulse, with no grey band across the button.
- `lingmo-aurora` shell motion adopted the control-layer spring values, replacing five previously scattered rhythms in the status bar, Dock, workspace, Control Centre and login screen.
- `lingmo-compositor` efficient taskbar sizing and status-area details: app icons scale with taskbar height, the launcher uses a separate circular button, tray spacing is tighter, the battery icon returns to 22:16, and the Control Centre power icon is a compact circular button; regression tests cover these.
- `lingmo-settings` Appearance and Desktop & Dock previews now fill and crop by image ratio, the accent outer ring and inner fill are both circular, and Control Style gained Classic and Liquid Glass previews.
- `lingmo-clock` aligned world-clock city, digital time and action columns, ellipsises long city names, removed the local title-bar overflow menu and integrated the global menu.
- `lingmo-photos` rearranged viewer title-bar tools and home quick entries; the icon tool strip uses SDK `RoundImageButton` and actions are provided through the global menu.

### Bug Fixes

- Fixed `lingmo-initial-setup` stalling on account creation at the finish page: the published 1.5.0 package told systemd to run `/usr/libexec/lingmo-initial-setup/finalize` but installed the helper as `lingmo-initial-setup-finalize`; the path fix is now fast-forwarded, and an explicit `udev` build dependency resolves the `unresolvable` state on Debian Testing.
- Fixed the black screen in the first-setup session: it now starts the compositor, session services and desktop through `lingmo-wayland-session`, shows the setup app fullscreen via XDG autostart, and logs out the session when finished.
- Fixed the ISO build chain: `tools/ci/download-broadcom.sh` moved from the expired `-32` to `-33` with a matching SHA-256, and the `lingmo-hacks.chroot` hook now reinstalls `lingmo-base-files` and reads `BUILD_ID` from `/usr/lib/os-release`, bypassing an `/etc/os-release` that may be replaced during package installation.
- Fixed Flatpak applications missing from menus in `lingmo-sdk`: `paths::dataDirectories()` never read `XDG_DATA_DIRS`; session extra data directories are now included so Flatpak exported entries, hicolor icons and MIME types are scanned.
- Fixed the white band below the search field in `lingmo-settings`: the sidebar top fade strength now follows how much of the list is clipped, and is zero when resting at the top.
- Fixed the magenta background of Liquid Glass buttons by supplying the missing neutral translucent background recipe, with a rendering regression test.
- Fixed launcher folder black backgrounds and icon restoration on close: the current launcher view is captured and blurred as the card background before opening, and members launch by desktop ID.
- `lingmo-appstore` fixes: the install button reflects installed state, source priority, clickable home cards, the refresh icon glyph and concentric SDK corner radii; install progress is a same-width bar directly below the button, with pause/resume and cancel, cross-page state retention and a success notification.
- `lingmo-photos` fixes: landscape/portrait edit preview aspect ratio, flips not written to exported copies, translucent workspace under the glass sidebar, the title bar intruding into window controls, and cross-thread database access.
- `lingmo-package-installer` fixes: overlapping bottom action buttons, a duplicated application menu name, dragging in packages, and inconsistent left/right card styling.
- `lingmo-installer` fixed first-boot network permissions: `networkcfg` removes the `permissions=` user restriction from copied connections so the real account created at first boot can use saved networks.
- `lingmo-compositor` fixed launcher icon restoration and app launching after closing a folder; `lingmo-filemanager` fixed pointer events on This PC directory and disk cards and the properties dialog height.
- Fixed the `lingmo-sdk` glass button ripple grey band, Classic control hover animation and cross-repository translation gaps.

### Release Scope and Download

These release notes cover the published software package changes in the 26b09 batch. The image is `lingmoOS-5.0-unstable-26b09-desktop-amd64.iso`, 3.06 GiB (3.29 GB), SHA-256 `f4185306101cc89da24328050aa3d3a35f6ec03a72157006b67243f8adf87494`.

The ISO is published through [OneDrive](https://1drv.ms/f/c/66ff153d0c4582c9/IgCnxZNhEffjS5VTUh-r8lixAcOKnjtpejcoTTHDryUIVQw?e=xj3wXR) and [Google Drive](https://drive.google.com/drive/folders/1DM5m9BISfVXHwtkzs94XK4ff1FujQaUA?usp=drive_link) folders. Select the ISO and `sha256sum.txt` in the folder, then verify with `sha256sum --check --ignore-missing sha256sum.txt`. Real-machine, multi-monitor and GPU validation for Stage Manager, LookPack and the immutable image pipeline is still in progress; other features are covered by each component's regression tests.
