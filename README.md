# EasyNasVideosViewer

Downloads and documentation for EasyNasVideosViewer, a native Android app for phone and tablet that browses and plays the videos on your NAS devices over the home network. It's fast, simple, and lets you tidy up while you watch.

<p>
  <img src="docs/screenshots/gallery-grid.png" width="24%" alt="Gallery">
  <img src="docs/screenshots/player-controls.png" width="24%" alt="Player">
  <img src="docs/screenshots/move-recent.png" width="24%" alt="Move">
  <img src="docs/screenshots/folders.png" width="24%" alt="Folders">
</p>

**[Download the latest APK](https://github.com/ericbruggema/EasyNasVideosViewer/releases/latest)** · **[User guide](docs/USER_GUIDE.md)**

## Features

**Find videos fast**
- Thumbnail gallery of all your videos, cached so it opens instantly; pinch to resize the grid.
- Search, sort and filters (format, size, NAS); Folders tab with favourites, recent folders and a tree view.
- A New tab shows what was added to the NAS and which folders changed.
- File names on every tile; keep a finger on a tile to see its details (folder, length, size, dates).
- Long-press preview plays a muted clip inside the tile.

**Watch comfortably**
- Full-screen player: swipe for next or previous, double-tap to skip, brightness and volume swipes, pinch-zoom up to 20×.
- Shuffle, random, repeat and play again from the start; resume where you left off; a details button.
- Pauses when another app, a call or the notification panel covers the player.
- Two engines: Media3 for modern files, VLC fallback for AVI, MPEG, WMV, 3GP and older codecs, switched automatically.
- Preloads the next video so swiping starts at once.

**Tidy up while watching**
- Move, copy, rename, delete, download, save to phone and share, for one video or many.
- Recent folders as one-tap move targets; create folders on the spot.
- Delete goes to the NAS recycle bin (or an app trash folder) and isn't permanent.

**Connections:** SMB 2/3, the Synology File Station API, WebDAV, SFTP and DLNA (read-only). It finds NAS devices on your network automatically (address scan plus Bonjour/mDNS), or you type the address. Hidden shares (`video$`) and hidden folders can be added by name. You can use several NAS devices at once.

**Make it yours:** dark, pure black or light theme, 9 accent colours or your wallpaper's colours, five icon styles, text size, rounded or square tiles, and switches for almost every feature.

**Also:** in-app updates from GitHub releases, local crash reports you can choose to send, English and Dutch, app lock with fingerprint, a two-pane tablet layout. It needs Android 8.0 or newer.

## Screenshots

| Gallery | Sort | Filters | Select |
|---|---|---|---|
| ![](docs/screenshots/gallery-grid.png) | ![](docs/screenshots/sort.png) | ![](docs/screenshots/filters.png) | ![](docs/screenshots/select.png) |

| Player | VLC fallback | Move | Delete |
|---|---|---|---|
| ![](docs/screenshots/player-controls.png) | ![](docs/screenshots/player-vlc.png) | ![](docs/screenshots/move-browse.png) | ![](docs/screenshots/delete.png) |

| Find your NAS | Log in | New | Settings |
|---|---|---|---|
| ![](docs/screenshots/wizard-found.png) | ![](docs/screenshots/wizard-login.png) | ![](docs/screenshots/new-tab.png) | ![](docs/screenshots/settings-groups.png) |

**Tablet**

![Tablet](docs/screenshots/tablet.png)

## Install

1. On your device, download the APK from [Releases](https://github.com/ericbruggema/EasyNasVideosViewer/releases/latest).
2. Open it and allow installs from that app when Android asks.
3. Start the app. It scans your network; tap your NAS and log in. Not in the list? Type the NAS address (for example `192.168.1.20`) in the box at the bottom and tap **Connect**.

See the [user guide](docs/USER_GUIDE.md) for every screen and setting.

## Downloads

Every version is on the [Releases page](https://github.com/ericbruggema/EasyNasVideosViewer/releases). Each release has one file, `EasyNasVideosViewer-<version>.apk`, which installs on any Android phone or tablet with Android 8.0 or newer. Updates install over the previous version and keep your NAS devices, thumbnails and settings.

The app can also update itself: see [Updates and crash reports](docs/USER_GUIDE.md#11-updates-and-crash-reports) in the user guide.

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

This repository holds only the app and its documentation. The source code lives in the separate private repository `EasyNasVideosViewer-source`.
