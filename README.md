# Tethr

**Cameras, photos and storage, handled as one system.**
Tethered shooting, import, editing and photo management for iPhone and Mac.

[日本語](README.ja.md) · Site: [tethr.pages.dev](https://tethr.pages.dev) · [Roadmap](ROADMAP.md)

> This is the public overview of Tethr. The code itself lives in a private repository.
> This repository is for what Tethr is, where it stands today, where it is going, and how large it is.
> It is updated by hand from the private repository, and the numbers come from a script that counts them.

---

## The system

Three apps on one shared Swift core. The descriptions below cover the current development builds, not just what's in the downloads.

| | App | What it is for |
|---|---|---|
| iPhone | **Tethr** | Connect a supported camera by USB or Wi-Fi, see each frame as it is taken, and develop RAW photos without changing the originals. Browse a card and import photos and videos into Photos. The iPhone can record where you stood for cameras without GPS. |
| iPhone | **Tethr Keep** | See what takes up space in Photos, year by year. Copy originals to a destination you choose, then keep lighter copies or remove the originals from Photos once the destination and copies have been verified. Bring back the originals when you need them. |
| Mac | **Tethr for Mac** | Shoot, import, develop and write the iPhone's location track into RAW files. In Warehouse, see which files are where and which copies have been verified. Connect storage locations to make the Mac handle imports, backups and moves. |

The iPhone apps require iOS 17 or later; the Mac app requires macOS 26 or later. There is no Tethr account, analytics or advertising. The Warehouse catalog stays on your devices and in your own iCloud; Keep does not use it.

## Where it stands — 2026-12-03

| | |
|---|---|
| **Tethr for Mac** | The public download is still version 1.1, notarised by Apple. It covers shooting and import. Warehouse and Studio Network are in development builds, not that download. |
| **Tethr (iPhone)** | The latest confirmed TestFlight upload is from 2026-09-15; 1.0 has not been submitted. The development build adds video browsing, playback and import, and a reworked Develop screen with a camera-matched starting look, curves, colour controls and straightening. |
| **Tethr Keep** | A separate iPhone app in development, with a year-by-year home screen, selection for a whole year or individual items, and progress by step. It can copy to external storage, a paired NAS or Windows PC, or personal OneDrive. Not every destination can be used to make space. |
| **Cameras** | Nikon D300 and Canon EOS 8000D have dedicated drivers. Still shooting and USB video workflows have been tested on a real 8000D with the iPhone app. The app also supports PTP/IP over Wi-Fi on compatible cameras. Other PTP cameras can fall back to browse, preview and import where supported; tethered controls depend on the model and connection. |

## Screens

Current development builds, shown with sample data.

| | | | |
|---|---|---|---|
| ![Shooting on iPhone](screens/phone-capture.jpg) | ![Editing on iPhone](screens/phone-develop.jpg) | ![Photo map on iPhone](screens/phone-map.jpg) | ![Browsing the Photos library by year in Tethr Keep](screens/keep-home.jpg) |
| Shooting | Develop | Photo map | Tethr Keep |

![Shooting on Mac](screens/mac-capture.jpg)
![Developing on Mac](screens/mac-develop.jpg)

## By the numbers

<!-- stats:start -->
Counted from the private repository on 2026-12-03.

| | |
|---|---|
| Development since | 2026-09-12 (82 days) |
| Commits | 820 across available project branches, 685 on `main`, on 45 separate days ¹ |
| Swift | 446 files, 132,411 lines (tests included) |
| Shared core | 63,925 lines |
| Mac app | 25,402 lines |
| iPhone: Tethr | 25,857 lines |
| iPhone: Tethr Keep | 12,255 lines |
| Hardware probe app | 3,928 lines |
| Other Swift files | 1,044 lines |
| Tests | 979 run · 964 passed · 14 skipped · 1 failed (shared core 933, Mac 46) ² |

¹ Counts distinct commits reachable from the available project branches, excluding the separate status-board history and local tool checkpoints.
² Local Swift test run on 2026-12-03. The failure was in a shared-core camera request ordering test. The iPhone apps and storage agent were not part of this run.

### Commits per week

Across the same branches, grouped by commit date (ISO weeks).

```
2026-W37  █ 7
2026-W38  ████████████ 92
2026-W39  ████ 34
2026-W40  ████████████████████████████ 216
2026-W41  ████ 29
2026-W42  █ 2
2026-W43  ██████ 44
2026-W44  · 0
2026-W45  · 0
2026-W46  █ 10
2026-W47  █████████████████ 130
2026-W48  ██████████████████ 141
2026-W49  ███████████████ 115  (this week)
```
<!-- stats:end -->

## How it works

- [One set of rules per camera](how/camera-rules.md)
- [Freeing up space without losing a photo](how/keep-freeing-space.md)
- [Studio Network — the Mac becomes the network](how/studio-network.md)

More notes will be added to [`how/`](how/) as they are cleared for release.

## Why the code is private

The camera protocol work and the storage engine are the product.
This repository shows that the work exists and keeps moving, without handing the work itself out.

## Contact

[tethr.pages.dev/support](https://tethr.pages.dev/support)
