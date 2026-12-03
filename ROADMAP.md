# Roadmap

[日本語](ROADMAP.ja.md) · [Overview](README.md)

What's in development and what comes next, app by app. There are no ship dates: each item ships when it is ready.
Status as of 2026-12-03. The tables below describe development builds, not currently available downloads.

## Tethr for iPhone — 1.0

| | | |
|---|---|---|
| Connect | USB and Wi-Fi (PTP/IP) on compatible cameras. Set the camera's clock from the iPhone on supported models. | Built · compatibility varies by camera and connection |
| Collection | The home screen brings together your cameras, photo counts by year and places you've photographed. | Redesign preview · not in a release |
| Shoot | A new tether screen puts the preview above the shutter and exposure controls. Live view and remote settings depend on the camera. Turbo takes frames straight from camera memory. | Redesign preview · not in a release |
| Look and choose | The redesigned card browser shows a dense grid, full-screen previews and multi-select for import, sharing or deletion. | Redesign preview · not in a release |
| Import | RAW, JPEG or both into Photos from a camera, card reader or SSD, with progress on the Lock Screen. | Built · continued processing on iOS 26 and later is still being tested |
| Develop | A new editing screen with a sliding adjustment ruler, a camera-matched starting look, crop and straightening, tone curve and colour-by-colour controls. Edits are saved as recipes without rewriting the original. | Redesign preview · further tools planned |
| Location | One map switches between Route for recording and viewing tracks, Places for catalogued shooting locations, and By Day for matching a day's photos to the route and placing unlocated shots. | Redesign preview · not in a release |
| Video | Browse and play clips, import into Photos and resume eligible interrupted camera transfers. Start and stop movie recording on the Canon EOS 8000D over USB. | Built · depends on the camera and connection |
| With the Mac | Sync the Warehouse catalog, see storage from the iPhone without running transfers, or join Studio Network as a second screen. | In development builds |

Tethr for iPhone adds to Photos; it does not manage the existing library or run storage backups and moves. Keep and the Mac handle those jobs.

## Tethr Keep — first release

| | | |
|---|---|---|
| See the space | A home screen with year cards, whole-year and individual selection, and progress for each step. | Built |
| Choose a destination | External storage, a paired NAS or Windows PC, or personal OneDrive with on-device encryption. Some destinations can only be used to copy. | Built · eligibility depends on the destination |
| Free up space | Verify the saved originals before replacing them with lighter copies or removing them from Photos. | Built · still being checked on devices |
| Bring back | Bring originals back to Photos; keep a separate recovery key for encrypted OneDrive copies. | Built · still being checked on devices |
| Look after the copies | Leave unsupported items untouched and verify saved originals before changes to Photos. | Built |

## Tethr for Mac — next release

| | | |
|---|---|---|
| Warehouse | See where files are stored and which copies have been verified, across connected drives and network storage. The catalog can sync with iPhone. | In development builds |
| Transfers | Connect storage locations to define imports, backups and moves; the Mac runs the transfers it can reach. | In development builds |
| Studio Network | Set up a local Wi-Fi network without a router, and relay supported cameras, controls and previews to iPhone. | In development builds |

## Tethr Probe — hardware research

- Guided multi-pass Object Capture scans a camera on a supported iPhone. The prototype reconstructs a model on the device and can preview or share it as USDZ.
- Scanning and reconstruction are still in development. Using scanned models in My cameras is a separate idea, not a feature of the current Tethr app.

## Later

- More cameras.
- More storage destinations. Google Drive is not enabled in release builds.
