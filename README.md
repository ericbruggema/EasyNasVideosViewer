# EasyNasVideosViewer

[![Latest release](https://img.shields.io/github/v/release/ericbruggema/EasyNasVideosViewer?label=latest)](https://github.com/ericbruggema/EasyNasVideosViewer/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ericbruggema/EasyNasVideosViewer/total)](https://github.com/ericbruggema/EasyNasVideosViewer/releases)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84)

A native Android app for phone and tablet that shows all the videos on your NAS as one fast gallery, plays them full screen, and lets you tidy up (move, rename, delete) while you watch. It works over your home network with SMB, Synology, WebDAV, SFTP or DLNA. No account, no cloud, no ads.

<p>
  <img src="docs/screenshots/gallery-grid.png" width="24%" alt="Gallery">
  <img src="docs/screenshots/player-controls.png" width="24%" alt="Player">
  <img src="docs/screenshots/move-recent.png" width="24%" alt="Move">
  <img src="docs/screenshots/folders.png" width="24%" alt="Folders">
</p>

**[⬇ Download the latest APK](https://github.com/ericbruggema/EasyNasVideosViewer/releases/latest)** · **[User guide](docs/USER_GUIDE.md)** · **[What's new](CHANGELOG.md)** · **[Report a problem](https://github.com/ericbruggema/EasyNasVideosViewer/issues)**

## Install in one minute

1. On your phone or tablet, open the [latest release](https://github.com/ericbruggema/EasyNasVideosViewer/releases/latest) and download `EasyNasVideosViewer-<version>.apk`.
2. Open the file. Android asks once to allow installs from your browser or file manager; allow it.
3. Start the app. It looks for NAS devices on your Wi-Fi: tap yours and log in with the same account you use for the NAS web page. Not in the list? Type its address (for example `192.168.1.20`) in the box at the bottom and tap **Connect**.

The [user guide](docs/USER_GUIDE.md) explains every screen and setting.

## What you need

- An Android phone or tablet with **Android 8.0 or newer**. Phone and tablet use the same APK.
- A NAS (or any computer that shares files) on the same network, with one of:

| Connection | Works with | Notes |
|---|---|---|
| SMB 2/3 | Synology, QNAP, TrueNAS, Unraid, Windows shares, most NAS devices | The usual choice; full support for moving and deleting |
| Synology File Station | Synology DSM | Uses the NAS's own thumbnails |
| WebDAV | Many NAS devices and servers | Switch WebDAV on in the NAS settings |
| SFTP | Any NAS or server with SSH | Switch SSH on in the NAS settings |
| DLNA | Media servers | Read-only: watch, but no moving or deleting |

Away from home? The app talks to your NAS directly, so it works over a VPN to your home network too.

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
- Shows the loading speed in a corner while a video starts or waits for data (or always), so you can see when the network is the bottleneck.
- Two engines: Media3 for modern files, VLC fallback for AVI, MPEG, WMV, 3GP and older codecs, switched automatically.
- Preloads the next video so swiping starts at once.

**Tidy up while watching**
- Move, copy, rename, delete, download, save to phone and share, for one video or many.
- Recent folders as one-tap move targets; create folders on the spot.
- Delete goes to the NAS recycle bin (or an app trash folder) and isn't permanent.

**Connections:** SMB 2/3, the Synology File Station API, WebDAV, SFTP and DLNA (read-only). It finds NAS devices on your network automatically (address scan plus Bonjour/mDNS), or you type the address. Hidden shares (`video$`) and hidden folders can be added by name. You can use several NAS devices at once.

**Profiles:** switch in one tap between sets of settings, each with its own look, visible folders, allowed file actions and an optional PIN (for example a kids profile). Launcher shortcuts open the app in a profile.

**Languages:** English and Dutch, from plain language files you can edit on the phone or extend with a new language ([how](docs/TRANSLATING.md)).

**Make it yours:** dark, pure black or light theme, 9 accent colours or your wallpaper's colours, five icon styles, text size, rounded or square tiles, and switches for almost every feature. Settings show a live example that stays in view while you change options, and a sample next to each choice.

**Also:** in-app updates, local crash reports you can choose to send, app lock with fingerprint, a two-pane tablet layout. It needs Android 8.0 or newer.

## Screenshots

| Gallery | Sort | Filters | Select |
|---|---|---|---|
| ![](docs/screenshots/gallery-grid.png) | ![](docs/screenshots/sort.png) | ![](docs/screenshots/filters.png) | ![](docs/screenshots/select.png) |

| Player | VLC fallback | Move | Delete |
|---|---|---|---|
| ![](docs/screenshots/player-controls.png) | ![](docs/screenshots/player-vlc.png) | ![](docs/screenshots/move-browse.png) | ![](docs/screenshots/delete.png) |

| Preview in tile | Hold for info | Player details | Gallery menu |
|---|---|---|---|
| ![](docs/screenshots/preview.png) | ![](docs/screenshots/hold-info.png) | ![](docs/screenshots/player-details.png) | ![](docs/screenshots/gallery-menu.png) |

| Folders | Browse a NAS | New | Offline |
|---|---|---|---|
| ![](docs/screenshots/folders.png) | ![](docs/screenshots/browse.png) | ![](docs/screenshots/new-tab.png) | ![](docs/screenshots/offline.png) |

| Find your NAS | Type an address | Log in | Pick folders |
|---|---|---|---|
| ![](docs/screenshots/wizard-found.png) | ![](docs/screenshots/type-address.png) | ![](docs/screenshots/wizard-login.png) | ![](docs/screenshots/pick-folders.png) |

| Add a NAS by hand | Hidden share or folder | Move to a recent folder | Crash report |
|---|---|---|---|
| ![](docs/screenshots/add-nas.png) | ![](docs/screenshots/hidden-folder.png) | ![](docs/screenshots/move-recent.png) | ![](docs/screenshots/crash-report.png) |

**Tablet**

![Tablet](docs/screenshots/tablet.png)

### Styles

Theme, accent colour, icon style, text size, tile corners and tab labels are all in **Settings → Appearance** and **Settings → Gallery**. A few combinations:

| Pure black, green, sharp icons, tab labels | | |
|---|---|---|
| ![](docs/screenshots/style-black-gallery.png) | ![](docs/screenshots/style-black-folders.png) | ![](docs/screenshots/style-black-settings.png) |

| Light, pink, outlined icons, rounded tiles | | Dark, purple, rounded icons, large text | |
|---|---|---|---|
| ![](docs/screenshots/style-light-gallery.png) | ![](docs/screenshots/style-light-settings.png) | ![](docs/screenshots/style-purple-gallery.png) | ![](docs/screenshots/style-purple-settings.png) |

| Dark, yellow, two-tone icons | | Light, blue | Dark, blue (default) |
|---|---|---|---|
| ![](docs/screenshots/style-yellow-gallery.png) | ![](docs/screenshots/style-yellow-player.png) | ![](docs/screenshots/gallery-light.png) | ![](docs/screenshots/gallery-grid.png) |

### Profiles

| Switch profile | Your profiles | Edit a profile | Kids profile |
|---|---|---|---|
| ![](docs/screenshots/profile-switch.png) | ![](docs/screenshots/profiles.png) | ![](docs/screenshots/profile-edit.png) | ![](docs/screenshots/profile-kids.png) |

### Settings

Every setting has a short explanation, and each group can be reset on its own. The example stays at the top while you change options in a panel below it:

<img src="docs/screenshots/settings-sticky.png" width="24%" alt="Example stays in view">

| All groups | Connections | Gallery | Preview |
|---|---|---|---|
| ![](docs/screenshots/settings-groups.png) | ![](docs/screenshots/settings-connections.png) | ![](docs/screenshots/settings-gallery.png) | ![](docs/screenshots/settings-preview.png) |

| Player | Gestures | Shuffle and random | Preloading |
|---|---|---|---|
| ![](docs/screenshots/settings-player.png) | ![](docs/screenshots/settings-gestures.png) | ![](docs/screenshots/settings-shuffle.png) | ![](docs/screenshots/settings-preload.png) |

| File actions | Cache and indexing | Privacy | About and updates |
|---|---|---|---|
| ![](docs/screenshots/settings-files.png) | ![](docs/screenshots/settings-cache.png) | ![](docs/screenshots/settings-privacy.png) | ![](docs/screenshots/settings-about.png) |

| Appearance | Theme | Accent colour | Icon style |
|---|---|---|---|
| ![](docs/screenshots/settings-appearance.png) | ![](docs/screenshots/choice-theme.png) | ![](docs/screenshots/choice-accent.png) | ![](docs/screenshots/choice-icons.png) |

## Privacy and security

- **Nothing leaves your network.** The app talks only to your own NAS. The one exception is the daily update check, which reads the public [releases page](https://github.com/ericbruggema/EasyNasVideosViewer/releases) on GitHub; you can switch it off.
- **No account, no tracking, no ads, no analytics.**
- **Passwords** for your NAS are stored encrypted on the device (Android Keystore) and only sent to that NAS.
- **Crash reports** stay on the device. After a crash the app asks whether you want to send the report yourself (by mail or chat); it contains the app version, phone model and technical details, never logins or passwords.
- **Delete is not permanent** unless you choose so: videos go to the NAS recycle bin, or to an `.EasyNasTrash` folder next to them.
- **Optional app lock** with fingerprint or the phone's PIN, a blank preview in the app switcher, and hidden folders.

**Permissions and why the app asks for them**

| Permission | Why |
|---|---|
| Network, Wi-Fi state, nearby Wi-Fi devices, local network | Find your NAS on the home network and talk to it |
| Biometrics | The optional app lock |
| Notifications, foreground service | Show the progress of large moves and downloads |
| Install apps | Install an update you tapped **Install** for |
| Storage (Android 8 and 9 only) | **Save to phone** on old Android versions |

## Check your download

Every APK is signed with the same key. Android refuses an update that is signed with another key, so an update from these releases can never replace the app with something else. To check a downloaded file yourself (with the Android SDK's `apksigner`):

```
apksigner verify --print-certs EasyNasVideosViewer-<version>.apk
```

The certificate must be `CN=EasyNasVideosViewer` with SHA-256 digest:

```
2B:93:04:15:19:D6:67:14:B3:88:A4:B6:C8:25:31:DF:40:B2:DE:7E:20:1E:35:8B:AF:A3:EC:3C:AF:FD:8A:C0
```

Each release also lists the SHA-256 checksum of its APK in a `.sha256` file.

## Updates

The app checks once a day for a new version and offers to install it; no GitHub account is needed. Updates install over the previous version and keep your NAS devices, thumbnails and settings. You can also download any version from the [Releases page](https://github.com/ericbruggema/EasyNasVideosViewer/releases). See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Languages

English and Dutch are built in, and the app follows your phone's language. Every text comes from a plain language file you can edit on the phone, or use to add a language of your own: see [Translating](docs/TRANSLATING.md). The language files of each version are attached to its release.

## Questions and problems

- **The app doesn't find my NAS, or a video won't play:** see [Troubleshooting](docs/USER_GUIDE.md#13-troubleshooting) in the user guide. The app explains connection problems in plain words with a suggested fix.
- **Found a bug or have an idea?** Open an [issue](https://github.com/ericbruggema/EasyNasVideosViewer/issues). Mention the app version (Settings → About and updates), your phone and your NAS. If the app crashed, it offers a crash report at the next start that you can paste in.

## About this repository

This repository holds the app's downloads (under [Releases](https://github.com/ericbruggema/EasyNasVideosViewer/releases)), the [user guide](docs/USER_GUIDE.md), the [translation guide](docs/TRANSLATING.md) and the [changelog](CHANGELOG.md). The source code is not public.
