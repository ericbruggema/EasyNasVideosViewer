# Changelog

## v1.9.0: Loading speed in the player (2026-12-01)

**Loading speed in the player**
- The top-right corner of the player shows how fast the video arrives from the NAS and how many seconds are loaded ahead, for example `↓ 2.4 MB/s · 18 s`. Handy when videos load slowly: you see at once whether the network is the cause.
- By default it only shows while a video starts or waits for data. Choose **Always** or **Off** under Settings → Player → Loading speed.
- User guide: a new troubleshooting line on what to do when videos load slowly.

## v1.9.0: Loading speed in the player (2026-12-01)

- The player shows the loading speed in the top-right corner: how fast the video arrives from the NAS, and how many seconds are loaded ahead (`↓ 2.4 MB/s · 18 s`). By default only while a video starts or waits for data; choose Always or Off under Settings → Player → Loading speed.
- User guide: what to do when videos load slowly.

## v1.8.3: Public downloads, updates without a token (2026-11-29)

**Public downloads**
- This download repository is now public. The in-app update check and download no longer need a GitHub access token: the app checks once a day and installs a new version when you tap Install. A token from an earlier version is removed automatically, and the token setting is gone.
- Each release now also has the APK's SHA-256 checksum and the language files (`en.lang`, `nl.lang`) for translators.

**Docs**
- New README: what you need (Android version, NAS and connection types), install in one minute, privacy and security, the permissions and why, how to check a download (signing certificate), and where to ask questions.
- The translation guide now works without the source code: get the file from the app or a release.
- Issue templates for problems and ideas.

## v1.8.2: Info card while holding a tile (2026-11-24)

**Fixed**
- Holding a tile showed the details card only for a flash when the hold started selecting (the default "Show info and select"). The card now stays while your finger rests on the tile, and closes when you lift it.
- The "What's new" page of 1.8.1 showed only its first line; the rest of the list is back. A new check stops a text in a language file from running over two lines.

**Docs**
- All screenshots with videos in them are new: the test videos no longer have their name drawn into the picture, so each tile shows its name once, as with real videos. About and the tips page show the current version.

## v1.8.1: Lengths for older formats (2026-11-24)

**Fixed**
- Older formats (AVI, MPEG and other files Android cannot read itself) showed no length on their tile until you played them. The app now asks VLC for the length right after making the thumbnail, also for thumbnails made earlier.

**Docs**
- New gallery screenshot: the test videos no longer have their file name drawn into the picture, so each tile shows its name once, as with real videos.

## v1.8.0: Tips and what's new (2026-11-24)

**New**
- Tips and what's new: the first time you open the app it shows a welcome page, what's new and eight short tips (holding a tile, swiping in the player, shuffle, favourite folders, offline videos, profiles, the live examples in Settings, language files). After each update it shows what's new and the tips once. Tap Skip to close them at any time.
- Open them again under Settings → About and updates → Tips and what's new. Switch off showing them after updates with "Tips and what's new after an update".
- All texts of this screen are in the language files (English and Dutch).

## v1.7.0: Language files (2026-11-24)

**New**
- Language files: every text of the app now comes from plain text files (English and Dutch). Settings → Appearance → Language files: save the file, edit it in any text editor and load it again. A file for a new language (for example `de.lang`) adds that language to the list. Missing texts show in English. See docs/TRANSLATING.md.

**Fixed**
- Error messages from the NAS (wrong password, no access, NAS not reachable…) were always in English; they now follow the app language.
- Removing a NAS happened with one tap on the bin icon; the app now asks first.
- Messages on screens other than the gallery could show under Android's buttons.
- A missing space in "Profiles: …" under each NAS in Connections.

## v1.6.1: Last items no longer under the system buttons (2026-11-24)

**Fixed**
- Long lists (for example picking folders on a NAS with many folders) could end under Android's buttons, so the last item couldn't be tapped. Every scrolling page now ends with free space the height of the system buttons (three buttons or the gesture bar); when everything fits, nothing changes.

## v1.6.0: NAS and folders per profile (2026-11-23)

**NAS and folders per profile**
- Per profile, choose for each NAS whether the profile uses it, and which folders it shows: the NAS's own video folders or the profile's own choice, picked live on the NAS (hidden folders too).
- Find it in the profile (Settings → Profiles → a profile → NAS devices and folders) or at the NAS (Settings → Connections → a NAS → Profiles).
- A NAS you add while a profile is active belongs to that profile. Want another login per profile? Add the NAS again with that login.
- Folders a profile picks are scanned too, even when the NAS itself uses other folders.

## v1.5.0: Profiles and an example that stays in view (2026-11-23)

**Profiles**
- Switch in one tap between sets of settings: the round letter at the top of the Gallery, holding the Gallery tab, or a launcher shortcut ("Open as Kids").
- Each profile has its own look, gallery, player and gesture settings, its own visible folders, which file actions are allowed (move, delete, rename, save), and an optional PIN to leave it.
- Manage them in Settings → Profiles.

**The example stays in view**
- On Appearance, Gallery, Player and Gestures the example stays at the top while you scroll; it shrinks to half size, a tap makes it big again, the arrow folds it away.
- Choices open in a panel at the bottom: every tap applies at once and you see it in the example. The part that changed lights up briefly.
- Landscape and tablets show the example and the options side by side. Options that change the example come first.

**Fixed**
- The details card of a tile could stay on screen after holding a tile selected it.

## v1.4.0: Examples in Settings (2026-11-23)

**See what a setting does before you pick it**
- Appearance, Gallery, Player and Gestures start with a live example: a miniature of the app, gallery tiles, the player buttons, or a map of where to swipe and tap. It changes as soon as you change a setting.
- Every choice now has a short explanation (for example what Light and Full preloading do, or what holding a tile does).
- Theme, accent colour, icon style, text size and tile corners show a sample next to each option, and the current theme, colour and tile shape also show in the settings list.

## v1.3.0: Themes, icon styles and many new options (2026-11-23)

**Make it yours (Settings)**
- Appearance
  - Light theme, next to dark, pure black and follow phone.
  - 9 accent colours, or the colours of your wallpaper (Android 12+).
  - Icon style for all menus and buttons: filled, outlined, rounded, sharp or two-tone.
  - Text size: small, normal, large, very large.
  - Labels under the tab icons.
- Gallery
  - File names on tiles on/off, length on tiles on/off.
  - Holding a tile: show info and select, only info, or only select. With "only info" you start selecting from ⋮ → Select videos.
  - Square or rounded tiles.
- Player
  - Play-again button on/off, details button on/off.
  - How long the controls stay visible (2–15 s).

## v1.2.0: Hidden shares, file names and details, replay, pause when covered (2026-11-23)

**Hidden shares and folders**
- In the folder picker: "Hidden share or folder by name". Type for example `video$` or `video$/Family`; the app checks it and ticks it.

**Gallery**
- Every tile shows the file name.
- Keep a finger on a tile to see its details: full name, folder, format, length, size and dates.

**Player**
- New details button (ⓘ, top right): folder, format, length, picture size, engine, size, dates, how far you watched.
- New "play again from the start" button.
- After a swipe the next video no longer opens small and then jumps to full size: the player starts with the thumbnail's shape and shows the picture once it is ready.
- Pauses when another app, a call or the notification panel covers the player, and plays on when it is back in front. Leaving the app pauses until you press play. Setting: Player → Pause when something covers the player.

## v1.1.3: NAS search: whole home network and Bonjour (2026-11-22)

**Finding your NAS** (same method as NasVideoManager for Android, where it works)
- Scans the real size of your home network. Many routers use a wider network than 254 addresses (for example a /22); then the NAS can sit in another block (192.168.2.x while the phone is on 192.168.0.x). Before, the app only scanned the phone's own block.
- Listens for Bonjour/mDNS announcements during the whole scan, the way most NAS apps find a NAS.
- Each address gets 1.2 seconds to answer, so a NAS on Wi-Fi or one waking up isn't missed.
- The progress bar now shows how far the scan is.
- On Android 17 the app asks for the new "local network" permission before scanning.

The box to type the NAS address stays on the scan screen.

## v1.1.2: Better NAS discovery and typing the address (2026-11-21)

**Finding your NAS**
- The network scan now looks at every Wi-Fi and Ethernet network the phone is on, also while a VPN or mobile data is active. Before, it only scanned the network Android called "active", which could be the wrong one.
- Each address gets more time to answer (0.7 s instead of 0.3 s, and fewer at once), so a NAS on Wi-Fi or one that is waking up isn't missed.
- New: type the NAS address (for example 192.168.1.20) right on the scan screen and tap Connect. The app checks which connection types it offers and goes on to the login.
- When nothing is found, the screen now says which network was scanned.

## v1.1.1: Download repository for APKs and docs (2026-11-15)

- APK downloads and the user guide now have their own repository: EasyNasVideosViewer (this one holds no source code).
- The in-app update check now reads releases from that repository. Make the GitHub access token for **EasyNasVideosViewer** (Contents: read-only).

## v1.1.0: Thumbnails for old formats, in-app updates, crash reports and tests (2026-11-15)

**Thumbnails**
- Old formats that Android and Media3 can't read (MPEG-1 .mpg, and likely WMV, RealMedia, DivX) now get a thumbnail through VLC.
- Thumbnails are made 4 at a time instead of 3.

**Updates in the app**
- Settings → About and updates: checks GitHub for a new version once a day and installs it.
- The repository is private, so it needs a read-only GitHub access token; the user guide explains how to make one.

**Crash reports**
- If the app crashes, a report is saved on the device. At the next start you're asked whether to send it. Nothing is sent automatically.

**Fixes**
- Messages shown in Settings (such as "Cleared") now appear right away instead of after going back.

**Behind the scenes**
- 17 unit tests for sorting, filters, paths, error messages, version check and crash reports; the release script runs them before every build.

Still untested on real NAS devices: SMB, Synology API, SFTP, DLNA.


## v1.0.0: Phase 8: settings, privacy, tablet and Dutch (2026-11-15)

Phase 8 of 8: finish. This is the complete app as planned.

**You can test**
- Settings (gear icon): eleven groups, each with a short explanation per item, a search box that finds any setting by name, and "Reset this group" at the bottom.
- Connections: edit or remove a NAS, add one or rescan the network (opens the wizard).
- Cache and indexing: cache limit, clear thumbnails, clear video cache, clear index, scan at start, idle scan, background thumbnails (optionally only while charging).
- Privacy: app lock (fingerprint or PIN), hidden folders (long-press a folder to hide it; list in settings), hide saved videos from the phone gallery, blank app-switcher preview. All off by default.
- Appearance: dark, pure black or follow phone; accent colour; animations; language (phone, English, Nederlands).
- Tablet: side rail, folders on the left and gallery on the right; the pane button collapses the folders. The grid sizes itself to the pane.
- Faster network scan (all ports checked in parallel).

**Still to verify on your devices**
- SMB, Synology API, SFTP and DLNA have not yet been tested against real NAS devices; WebDAV, the players, file actions and the UI were tested in the emulator with a test server.
- MPEG-1 .mpg files play (VLC) but have no thumbnail.


## v0.7.0: Phase 7: preloading, New tab and previews (2026-11-15)

Phase 7 of 8: queue and library.

**You can test**
- Preloading: while a video plays, the next (and previous) video is prepared in the media cache. Light mode caches the first seconds; full mode caches the whole next video up to 500 MB. Works for both engines, also in shuffle and random (the next video is picked in advance).
- Shuffle (gallery button, or toggle in the player) plays every video in scope once; Random (⋮ menu) jumps anywhere and avoids recent repeats. Scope is the selected folder (with subfolders, a setting) or everything.
- Resume where you left off (setting), progress line on thumbnails.
- New tab: recently added videos with a NEW badge for files since the previous scan, and when each folder last got new files.
- Idle background scan every 15 minutes while the app is open (setting, off by default).
- Long-press a thumbnail: starts multi-select and plays a muted preview in the tile.
- Animated thumbnails and scrub preview (slide a finger sideways over a tile) as settings.
- Thumbnails for the rest of an opened folder, and for the whole library in the background (optionally only while charging).


## v0.6.0: Phase 6: more protocols and the wizard (2026-11-15)

Phase 6 of 8: more protocols and the wizard.

**You can test**
- Wizard (first start, or Add NAS): scans the home network (Bonjour/mDNS names, DLNA discovery and a quick check of ports 445, 5000/5001, 22 and 5005/5006), lists devices by name with a brand icon, then: tap your NAS → log in → pick folders. The best protocol is picked in the order Synology API, SMB, WebDAV, SFTP, DLNA; you can switch it on the login step.
- Manual entry stays under "Advanced".
- New connections: Synology File Station API (with NAS-made thumbnails, and copy/move/delete done by the NAS), WebDAV, SFTP (Raspberry Pi; copy uses `cp` on the NAS), DLNA (read-only: file actions are hidden).
- Several NAS devices show together in the gallery; filter per NAS in the ⋮ menu → Filters.

**Not yet verified**
- SMB, Synology, SFTP and DLNA have not been tested against real devices yet (only WebDAV was, with a test server). Please report what works on your Synology, Pi and TrueNAS.
- Synology accounts with 2-step verification cannot log in through the API; use SMB for those.


## v0.5.0: Phase 5: file actions (2026-11-15)

Phase 5 of 8: file actions.

**You can test**
- Player: Move and Delete buttons in the bottom bar; Copy, Rename, Download, Save, Share and Open folder in the ⋮ menu.
- Move opens a sheet with recent folders and favourites as one-tap chips, plus Browse and New folder. After a move the player goes to the next video (setting).
- Delete asks for confirmation with "don't ask again until the app restarts"; files go to the NAS recycle bin (#recycle) or a .EasyNasTrash folder in the share.
- Gallery: long-press to select, tap to add more; the bar offers Move, Delete, Select all, and a menu with Copy, Rename (one video), Download, Save and Share.
- Offline tab: downloaded videos play without the NAS; remove a download with the bin icon.
- Save puts a copy in Movies/EasyNasVideosViewer (or Downloads), visible to other apps.
- Moves between two NAS devices copy then delete, with a progress bar.
- Folder quick-switch button in the player: play a favourite or recent folder without leaving the player.


## v0.4.0: Phase 4: VLC engine for old formats (2026-11-15)

Phase 4 of 8: old formats.

**You can test**
- AVI, MPEG, MPG, 3GP and other formats play. Each video starts in Media3; if the format or codec fails, the app switches to the VLC engine at the same position and remembers that choice for the file type. The engine in use is shown under the file name.
- VLC reads NAS files through a small web server inside the app that listens only on the phone itself (seeking works).
- Thumbnails for AVI and other containers Android cannot read are now made with Media3's frame extractor.

**Known limit**
- MPEG-1 system streams (.mpg from older cameras) play fine in VLC but get no thumbnail yet; they show an "MPG" label.

Also included early: the WebDAV connection (phase 6 work), used to test with sample videos.


## v0.3.0: Phase 3: player with gestures and zoom (2026-11-15)

Phase 3 of 8: player.

**You can test**
- Tap a thumbnail to play it full screen (Media3, streamed straight from SMB with seeking).
- Swipe left/right (or tap the screen edges) for next and previous.
- Double-tap left or right to skip back or forward (10 s by default).
- Swipe up/down on the left half for brightness, on the right half for volume.
- Pinch to zoom into part of the picture and drag to pan; zoom resets on the next video.
- Bottom bar: seek bar, sound on/off, end-of-video mode (next, repeat, stop), shuffle, rotation lock.
- Watched position is saved; thumbnails show a progress line.

AVI, MPEG and other old formats need the VLC engine, which arrives in phase 4.


## v0.2.0: Phase 2: gallery and thumbnails (2026-11-15)

Phase 2 of 8: gallery.

**You can test**
- Gallery tab: thumbnail grid of the selected folder, or of everything found when no folder is selected.
- Thumbnails are made on the phone from the video and stay cached (a format label shows until one is ready).
- Pinch the grid with two fingers to change the number of columns.
- Switch between thumbnails only and thumbnails with details (⋮ menu).
- Subfolders as tiles at the top, breadcrumb under the title, sort pull-down, search popup, filters (format, size, NAS).
- Long-press a thumbnail to start multi-select (actions arrive in phase 5).
- Tablet: folders on the left, gallery on the right; the side-pane button collapses the folders.


## v0.1.0: Phase 1: foundation, SMB and folder index (2026-11-15)

Phase 1 of 8: foundation.

**You can test**
- Add your NAS by manual entry (SMB): Settings gear → Add NAS, or the welcome screen.
- Pick video folders (shares are listed automatically), then save. A scan starts in the background.
- Folders tab: browse with the breadcrumb, pin favourites (star), recent folders, tree view switch, hide a folder (long-press), new folder, reload.
- Optional: app lock and blank app-switcher preview already work once settings arrive (phase 8).

Gallery, player, file actions and the other protocols follow in the next phases.


