<h1 align="center">Alien Skin Exposure X7 - Film Emulation and RAW Organizer for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat" alt="Release 2026"></p>

<p align="center"><i>Alien Skin Exposure X7 - film emulation presets, RAW photo organizer, analog film looks, non-destructive editor</i></p>

<p align="center"><img src="./assets/cover.png" alt="Alien Skin Exposure X7 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Setup Button</h2>

<p align="center">
  <a href="https://pandeyfeng7.github.io/alien-skin-exposure-x7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added support for Canon CR3 and Nikon Z9 HEIF files in the Library import dialog.
* Fixed a crash when batch-exporting more than 500 TIFF images to a network share.
* Improved culling preview render speed by roughly 40 percent on GPU-accelerated displays.
* Updated the film grain engine in the Effects panel and added six new 35mm and medium format presets.
* Removed the legacy 32-bit installer and dropped support for Windows 7 and 8.1 in the update checker.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 7.5.2 | 2025-03-18 | CR3 and HEIF import, faster culling previews, grain engine update |
| 7.5.1 | 2025-01-27 | Batch export crash fix, keyword panel polish, lens profile sync |
| 7.5.0 | 2024-11-12 | New film presets, GPU acceleration toggle, RAW histogram |
| 7.4.3 | 2024-09-04 | Snapshot compare fix, XMP sidecar read speed, catalog repair tool |
| 7.4.2 | 2024-07-19 | Tethering reconnect fix, map module tile loading, palette export |

## Core features

* Apply film emulation presets to RAW and JPEG files from a single non-destructive edit stack.
* Import, cull and rate large RAW photo libraries from the Library view with filters and collections.
* Organize images with keywords, color labels, flags and searchable metadata fields.
* Edit exposure, color and grain from the Effects panel without altering original files.
* Batch export to JPEG, TIFF, PSD and DNG with resizing and output sharpening presets.
* Browse folders and external drives on Windows without a mandatory catalogue import step.
* Support tethered capture from a range of DSLR and mirrorless bodies via the Tethering panel.
​
## Migration from previous versions

Exposure X6 catalogues open directly in X7 and are converted on first launch, but keywords added in X6 cannot be edited after the X7 upgrade until the catalogue rebuild finishes. The default catalogue and settings location moved from the per-user AppData folder to the shared Documents folder, and the older 32-bit plugin host is no longer installed. Custom preset folders saved outside the default path remain untouched during the upgrade.

Before installing X7, copy your X6 catalogue directory and the `Watson` settings folder from `%APPDATA%\Alien Skin` to a separate backup drive. Install X7 over X6, launch it once, then choose Import catalogue from the File menu and point it at the copied X6 folder. Presets and film collections can be re-linked through Preferences, Presets locations. Confirm your custom presets appear before deleting the backup.

## FAQ

### Does Exposure X7 still open catalogues created in Exposure X5?

Yes. X5 catalogues convert on first open, though watch folder rules have to be redefined in X7 and older 32-bit presets are skipped during conversion.

### Where are custom film presets stored after the upgrade?
​
They live in the `Documents\Alien Skin\Exposure X7\Presets` folder. Presets from X6 are copied there automatically on first launch, and any you saved to a custom location stay where you put them.

### Can X7 and X6 run side by side on the same machine?

Yes, both install into separate program folders and keep separate catalogues. Run the X6 and X7 installers in either order and point each app at its own catalogue directory.
​
### Why did my tethering session stop working after a driver update?

Camera firmware and Windows USB driver updates can change the device identifier X7 polls. Reconnect the camera, open the Tethering panel, and select the device again from the camera list.

## Notes

Alien Skin Exposure X7 is published by Exposure Software, formerly Alien Skin Software. Windows, Adobe Photoshop and related product names are trademarks of their respective owners. Feature availability can vary by build and regional release.

<!-- m:8fb7613afd -->
