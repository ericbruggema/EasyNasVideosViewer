# EasyNasVideosViewer – User guide

This guide walks through every part of the app, from connecting your first NAS to tidying up your video folders.
All screenshots are from a phone running the app against a test NAS.

**Contents**

1. [Install](#1-install)
2. [Connect a NAS](#2-connect-a-nas)
3. [Gallery](#3-gallery)
4. [Folders](#4-folders)
5. [Player](#5-player)
6. [Move, copy, rename and delete](#6-move-copy-rename-and-delete)
7. [New tab](#7-new-tab)
8. [Offline videos](#8-offline-videos)
9. [Tablets](#9-tablets)
10. [Settings](#10-settings)
11. [Profiles](#11-profiles)
12. [Updates and crash reports](#12-updates-and-crash-reports)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. Install

1. Open the [latest release](https://github.com/ericbruggema/EasyNasVideosViewer/releases/latest) on your phone or tablet and download `EasyNasVideosViewer-<version>.apk`.
2. Open the file. Android asks once to allow installs from your browser or file manager; allow it.
3. You need Android 8.0 or newer. Phone and tablet use the same APK.

Updates install over the old version and keep your NAS devices, thumbnails and settings.

## 2. Connect a NAS

On first start the app scans your home network: every Wi-Fi or Ethernet network the phone is on (including wider home networks up to 1,022 addresses), plus Bonjour/mDNS announcements, the way most NAS apps find a NAS. The progress bar shows how far it is; a scan takes 5 to 20 seconds. It finds NAS devices by name (Synology, QNAP and others), and checks the usual ports for SMB, the Synology API, WebDAV and SFTP.

| Scanning finds your NAS | Log in | Pick video folders |
|---|---|---|
| ![NAS found](screenshots/wizard-found.png) | ![Login](screenshots/wizard-login.png) | ![Pick folders](screenshots/pick-folders.png) |

1. Tap your NAS in the list.
2. Choose how to connect when more than one way is available. **SMB** works on every NAS and is the best default.
3. Enter your NAS user name and password, or tick **Log in as guest**. The password is stored encrypted on the device.
4. Pick the folders that hold your videos, or leave it at **Whole NAS**. Tick folders to include them; tap the arrow to open a folder.

**Hidden shares and folders.** A NAS doesn't list hidden shares (names ending in `$`, such as `video$`) or hidden folders (names starting with `.`). Tap **Hidden share or folder by name** and type the exact name, for example `video$` or `video$/Family`. The app checks that it exists and you have access, then ticks it. Ticked hidden folders stay listed at the top so you can untick them.

![Hidden folder](screenshots/hidden-folder.png)

### Add a NAS by hand

If the scan doesn't find your NAS (another subnet, a VPN, or a NAS that sleeps), type its address in the box at the bottom of the scan screen (for example `192.168.1.20`) and tap **Connect**. The app checks which connection types the NAS offers and goes on to the login. You find the address in your NAS app (Synology Assistant, Qfinder) or in your router's list of devices.

![Type the address](screenshots/type-address.png)

For full control over protocol, port and path, tap **Advanced: all connection settings**.

![Add NAS manually](screenshots/add-nas.png)

| Protocol | Default port | Notes |
|---|---|---|
| Synology API | 5000 / 5001 (HTTPS) | Fast server-side moves and thumbnails. Accounts with 2-step verification can't use it; use SMB instead. |
| SMB | 445 | Works on all NAS brands. Leave the path empty to see all shares. |
| WebDAV | 5005 / 5006 (HTTPS) | Switch on WebDAV on the NAS first. |
| SFTP | 22 | Switch on SSH/SFTP on the NAS first. |
| DLNA | – | Read-only: watch, but no move, rename or delete. |

You can add as many NAS devices as you like. Manage them later under **Settings → Connections**.

## 3. Gallery

The Gallery shows every video from all your folders as a grid of thumbnails. Thumbnails are cached, so the second visit is instant.

| Grid | Sort | Filters |
|---|---|---|
| ![Gallery](screenshots/gallery-grid.png) | ![Sort](screenshots/sort.png) | ![Filters](screenshots/filters.png) |

- **Tap** a video to play it. The rest of the grid becomes the play queue.
- **Pinch** the grid to make thumbnails bigger or smaller.
- **Search** (magnifier) finds videos by file name.
- **Sort**: name A to Z or Z to A, newest or oldest, largest or smallest.
- **Shuffle** (crossed arrows) plays everything in random order.
- **More menu**: Random video, Thumbnails with details (name, size, date), Filters, Reload and Settings.
- **Filters**: by format (modern formats or older ones like AVI and MPEG), by size, and by NAS.
- Videos without a thumbnail yet show their format (MP4, AVI…). Thumbnails fill in as they are made.
- The bottom bar hides while you scroll down, and comes back when you scroll up.

### File name and info

Each tile shows the file name (without extension) at the bottom. **Keep your finger on a tile** and a card shows the full name, folder, format, length, size and dates; it closes when you lift your finger. Holding also selects the video (see below). Under **Settings → Gallery → Holding a tile** you choose: info and select, only info, or only select. With "only info", start selecting from the **⋮ → Select videos** menu.

![Info while holding](screenshots/hold-info.png)

### Select several videos

| Long-press to select | Quick preview |
|---|---|
| ![Select](screenshots/select.png) | ![Preview](screenshots/preview.png) |

**Long-press** a video to start selecting, then tap more videos. The top bar then offers Move, Delete, Select all and more (Copy, Download, Save to phone, Share).
A long-press also plays a short muted preview inside the tile, so you can see what a video is before you open it.

## 4. Folders

| NAS devices | Browse a folder |
|---|---|
| ![Folders](screenshots/folders.png) | ![Browse](screenshots/browse.png) |

The Folders tab lists your NAS devices and their video folders.

- Tap a folder to open it as its own gallery, with subfolders shown as tiles at the top.
- The **star** makes a folder a favourite; favourites and recently used folders sit at the top of the list.
- The **tree view** button switches between a list and an expandable tree.
- The **new folder** button creates a folder on the NAS.
- The breadcrumb (Home NAS › videos) jumps back to any parent folder.
- Long-press a folder to hide it from the gallery. Find hidden folders again under **Settings → Privacy**.

## 5. Player

| Controls | Old formats play in VLC |
|---|---|
| ![Player](screenshots/player-controls.png) | ![VLC](screenshots/player-vlc.png) |

The player opens full screen. Tap once to show or hide the controls.

| Gesture | What it does |
|---|---|
| Swipe left / right | Next or previous video (can be set to up / down) |
| Tap the left or right edge | Previous or next video |
| Double-tap left / right | Jump back or forward 10 seconds (adjustable) |
| Swipe up / down on the left half | Brightness |
| Swipe up / down on the right half | Volume |
| Pinch | Zoom up to 8× (adjustable to 20×); drag to pan |

The bottom bar has sound on/off, repeat, shuffle, screen rotation lock and **play again from the start**, plus **Move** and **Delete** for the video you are watching. The **ⓘ** button at the top shows the details: folder, format, length, picture size, playback engine, file size, dates and how far you watched.

![Player details](screenshots/player-details.png)

**Loading speed.** While a video starts or waits for data, the top-right corner shows how fast it arrives from the NAS and how many seconds are already loaded ahead, for example `↓ 2.4 MB/s · 18 s`. If videos load slowly, this tells you whether the network is the cause. Choose **While loading** (default), **Always** or **Off** under **Settings → Player → Loading speed**. A video from the cache or an offline copy needs no NAS, so it shows 0 KB/s.

![Loading speed](screenshots/player-speed.png)

**Pause when covered.** When another app, a call or the notification panel covers the player, the video pauses, and it plays on when the player is back in front. Leaving the app pauses it until you press play. Switch this off under **Settings → Player → Pause when something covers the player**.
The title bar shows the position in the queue (for example 12 / 16) and which engine plays it.

**Two playback engines.** Modern files (MP4, MKV, WebM, MOV) play in the fast built-in Media3 engine. When a file uses an older format or codec (AVI, MPEG, WMV, 3GP, DivX…), the app switches to VLC by itself and remembers that choice for that file type. You don't have to do anything.

**Preloading.** While you watch, the next video is prepared in the background, so swiping to it starts at once. Choose **Light** (first seconds only) or **Full** (the whole next video) under **Settings → Preloading**.

## 6. Move, copy, rename and delete

| Move to a recent folder | Browse to a folder | Delete |
|---|---|---|
| ![Move recent](screenshots/move-recent.png) | ![Move browse](screenshots/move-browse.png) | ![Delete](screenshots/delete.png) |

You can tidy up from the player (one video) or from the gallery (selected videos).

- **Move**: the sheet shows your recently used folders as one-tap buttons. Tap **Browse…** to pick any folder, or **New folder** to create one on the spot.
- **Copy** works the same way and keeps the original.
- **Rename** changes the file name; the thumbnail stays.
- **Delete** moves the video to the NAS recycle bin (`#recycle`) when there is one, otherwise to an `.EasyNasTrash` folder in the same share. Nothing is erased for good unless you choose **Delete permanently** in Settings. Tick **Don't ask again** to skip the question until the app restarts.
- After a move or delete in the player, the next video starts automatically (or choose **Stay** in Settings).
- Large transfers run in the background with a progress notification, and a banner shows them in the app.

## 7. New tab

![New](screenshots/new-tab.png)

**Recently added** lists videos that appeared on the NAS since earlier scans, newest first. Videos from the latest scan carry a **NEW** label.
**Folders last updated** shows which folders got new files, and when.

Tap a video to play it, or the folder icon to open its folder. The refresh button scans all folders now.

## 8. Offline videos

![Offline](screenshots/offline.png)

Use **Download** in the player or for selected videos to keep a copy on the device. The Offline tab lists them and plays them without the NAS, for example on a trip.

**Save to phone** is different: it copies the video to the phone's Movies or Downloads folder, so other apps can use it.

## 9. Tablets

![Tablet](screenshots/tablet.png)

On a tablet (or a phone in landscape with enough room) the bottom bar becomes a side rail, and the Folders tab shows the folder list and the gallery side by side. The grid adds more columns as the screen gets wider.

## 10. Settings

| Groups | Player settings |
|---|---|
| ![Settings](screenshots/settings-groups.png) | ![Player settings](screenshots/settings-player.png) |

| Appearance | Gallery | Gestures |
|---|---|---|
| ![Appearance](screenshots/settings-appearance.png) | ![Gallery settings](screenshots/settings-gallery.png) | ![Gestures](screenshots/settings-gestures.png) |

**See before you choose.** Appearance, Gallery, Player and Gestures start with a small example that stays at the top while you scroll the options (it shrinks to half size, tap it to make it big again, or fold it away with the arrow). It changes as soon as you change a setting, and the part that changed lights up briefly: a miniature of the app, a few gallery tiles, the player buttons, or a map of where to swipe and tap. Choices open in a panel at the bottom, so the example stays in view: every tap applies at once, and **Done** closes the panel. Every option has a short explanation, and theme, accent colour, icon style, text size and tile corners also show a sample next to each option.

| Choosing an icon style | Choosing a text size |
|---|---|
| ![Icon styles](screenshots/choice-icons.png) | ![Text sizes](screenshots/choice-text.png) |

Light theme, outlined icons, orange accent, tab labels and rounded tiles:

![Light theme](screenshots/gallery-light.png)

Open Settings from the gear icon. Use **Find a setting** to search, and **Reset this group** to undo changes in a group.

| Group | Highlights |
|---|---|
| Connections | Add, edit or remove NAS devices and their video folders |
| Gallery | File names and length on tiles, what holding a tile does (info and select, only info, only select), square or rounded tiles, details under thumbnails, grid size, subfolders as tiles |
| Preview | Long-press preview, animated thumbnails, scrub preview, preview length |
| Player | End of video (play next, repeat, stop), resume where you left off, skip time, start with sound, fill screen, rotation, keep screen on, pause when something covers the player, show or hide the play-again and details buttons, show the loading speed, how long the controls stay visible |
| Gestures | Swipe direction, edge taps, double-tap skip, brightness and volume swipe, maximum zoom |
| Shuffle and random | Include subfolders, avoid recent repeats |
| Preloading | Off / Light / Full, preload previous, videos ahead, size limit |
| File actions | Confirm delete, recycle bin or permanent delete, what happens after a move, number of recent folders, save location |
| Cache and indexing | Thumbnail cache limit, scan at start, idle background scan, background thumbnails (optionally only while charging), clear caches |
| Privacy | App lock with fingerprint or PIN, hide saved videos from the phone gallery, blank app-switcher preview, hidden folders |
| Appearance | Theme (dark, pure black, light, follow phone), accent colour (9 colours, or taken from your wallpaper on Android 12+), icon style (filled, outlined, rounded, sharp, two-tone), text size, labels under the tab icons, animations, language (English, Dutch, or a language file you load) |
| About and updates | Version, tips and what's new, update check, crash reports |

**Tips and what's new:** the first time you open the app it shows a welcome page, what's new in this version and eight short tips. After each update it shows what's new and the tips once more. Tap **Skip** to close them at any time. Open them again under **Settings → About and updates → Tips and what's new**, or switch off showing them after updates with **Tips and what's new after an update**.

![Tips and what's new](screenshots/tips.png)

**Languages:** the app comes in English and Dutch. All texts are in language files you can change: Appearance → **Language files** → *Save* the file, edit it in any text editor, then *Load* it again. A file for a new language (for example `de.lang`) adds that language to the list. See [Translating](TRANSLATING.md).

## 11. Profiles

A profile is a set of settings with its own name, colour and letter, for example **Me**, **Tidy up**, **Couch** or **Kids**. Switching takes one tap and needs no restart.

| Switch | Your profiles | Edit a profile | Kids profile |
|---|---|---|---|
| ![Switch profile](screenshots/profile-switch.png) | ![Profiles](screenshots/profiles.png) | ![Edit profile](screenshots/profile-edit.png) | ![Kids](screenshots/profile-kids.png) |

**Make one:** Settings → **Profiles** (or ⋮ → Profiles in the Gallery) → **Add profile**. Give it a name, a colour and optionally a letter or emoji, and choose *Copy current settings* or *Start from defaults*. **Save current settings as new profile** does it in one go.

**Per profile:**
- All gallery, preview, player, gesture, shuffle, preloading, file and appearance settings.
- **NAS devices and folders:** per NAS, whether this profile uses it, and either the NAS's own video folders or the profile's own folders (picked live on the NAS, hidden ones too). Open it from the profile, or from Settings → Connections → a NAS → Profiles. A NAS you add while a profile is active belongs to that profile. For a different login per profile, add the NAS again with that login.
- **Allowed file actions:** move and copy, delete, rename, and save/download/share can each be switched off. Their buttons disappear.
- **PIN:** asked when someone switches away from this profile. Handy for a kids profile.

The connection details themselves, cache, updates, app lock and hiding from the phone gallery are shared by all profiles.

**Switch:**
- Tap the round letter at the top of the Gallery (shown once you have two profiles) and pick a profile.
- Or hold the Gallery tab.
- Or hold the app icon on your home screen and pick **Open as …**. Drag one of those to the home screen to get an icon per profile.

## 12. Updates and crash reports

| About and updates | After a crash |
|---|---|
| ![About](screenshots/about.png) | ![Crash report](screenshots/crash-report.png) |

**Updates.** Once a day the app asks GitHub whether there is a newer version (switch this off under **Settings → About and updates → Check for updates**). When there is one, a dialog shows what's new with an **Install** button: the app downloads the APK and hands it to Android's installer. The first time, Android asks you to allow installs from this app. You can also check by hand with **Check for updates now**, or open the release page with **Download manually**.

The check only reads the public [releases page](https://github.com/ericbruggema/EasyNasVideosViewer/releases); it sends nothing about you or your NAS. No GitHub account or token is needed (versions before 1.8.3 asked for one; it is removed automatically).

**Crash reports.** If the app closes unexpectedly, a report is saved on the device. At the next start the app asks whether you want to send it (by mail, chat or any app that shares text). It holds the app version, phone model and technical details, never logins or passwords. Nothing leaves the phone unless you send it. Old reports can be sent or deleted under **Settings → About and updates**.

## 13. Troubleshooting

The app explains connection problems in plain language with a suggested fix. The most common ones:

| Message | What to do |
|---|---|
| NAS not found | Check that the phone is on the same Wi-Fi as the NAS (not only mobile data), and that the NAS is awake. Type the NAS address in the box on the scan screen. |
| Nothing answers at this address | Check the address, and that SMB (or WebDAV/SSH) is switched on in the NAS settings. |
| NAS found but WebDAV / SFTP is switched off | Switch the service on in the NAS control panel, or pick SMB. |
| Wrong user name or password | Log in with the same account you use for the NAS web page. |
| No permission for this folder | Give the NAS account read (and write, to move or delete) rights on the shared folder. |
| A video shows its format (MPG, AVI…) instead of a thumbnail | The thumbnail is still being made; old formats go through VLC and take a few seconds each. If it stays, the file may be damaged. |
| Videos load slowly or stop to load | Turn on **Settings → Player → Loading speed → Always** and watch the corner. Below about 1 MB/s an HD video cannot keep up: move closer to the Wi-Fi router, use 5 GHz Wi-Fi, or check whether the NAS is busy (backups, indexing). With **Preloading** on, the next video is fetched in advance, so it starts at once. |
| A video won't play | The app retries in VLC automatically. If both fail, the file may be damaged; try it on a computer. |
