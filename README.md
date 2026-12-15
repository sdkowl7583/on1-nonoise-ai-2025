<h1 align="center">On1 Nonoise AI 2025 - Photo Noise Reduction Software for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2563eb?style=flat" alt="Version 2026"></p>

<p align="center"><i>On1 Nonoise AI 2025 - RAW noise reduction, luminance and color denoise, detail recovery, batch processing</i></p>

<p align="center"><img src="./assets/cover.png" alt="On1 Nonoise AI 2025 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Setup and Launch</h2>

<p align="center">
  <a href="https://sdkowl7583.github.io/on1-nonoise-ai-2025/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a GPU scheduling option in Preferences > Performance that keeps preview rendering responsive while a batch queue is running.
* Fixed an issue where denoise settings were silently reset when switching between two open RAW files of different camera models.
* Improved the luminance noise model on high-ISO files from full-frame sensors, cutting render time on 45MP images by roughly 18 percent.
* Removed the legacy Denoise module from the Effects panel; the AI Denoise panel now handles both luminance and color noise in one pass.
* Updated the bundled camera profile database to add support for recently released mirrorless bodies and their compressed RAW variants.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2025.5 | 2025-11-18 | GPU scheduling during batch, faster 45MP renders, camera profile update |
| 2025.4 | 2025-09-30 | Color noise slider range widened, TIFF export fix, preview cache cleanup |
| 2025.3 | 2025-08-12 | Batch queue resume, DNG round-trip fix, startup time reduced |
| 2025.2 | 2025-06-24 | New detail recovery slider, sidecar naming fix, GPU memory handling |
| 2025.1 | 2025-05-06 | Initial 2025 release, merged AI Denoise panel, rewritten preview engine |

## Core features

* Removes luminance and color noise from RAW, DNG, TIFF, and JPEG files using a trained noise model.
* Recovers fine detail such as fabric weave, foliage, and skin texture after denoising.
* Processes files in a batch queue with per-image settings and shared preset application.
* Writes adjustments to non-destructive sidecar files so originals are never modified.
* Supports GPU acceleration on DirectX 12 capable cards with a CPU fallback.
* Offers split-view before and after comparison with adjustable zoom and pan sync.
* Exports to JPEG, TIFF, PNG, and DNG with selectable bit depth and color profile.
* Integrates as a plugin with common Windows photo editors and as a standalone application.
​
## Migration from previous versions

The 2024 line stored denoise settings in a separate preset folder and kept a legacy Denoise module alongside the AI panel. In 2025 those two controls are merged, the legacy module is gone, and presets are read from a new location under the user profile. Presets created in 2024 are converted on first launch, but any custom slider combinations that relied on the old module will load with the AI panel defaults instead.

Before upgrading, open Preferences > Presets and use Export Presets to write a backup to a folder outside the application directory. After installing 2025, run Import Presets from the same panel to bring the exported set forward, then confirm your camera profiles under Preferences > Camera Support. Keep the 2024 install until the import completes, since the export reads from the older preset store.

## FAQ

### Can I keep both the 2024 and 2025 versions on the same machine?

Yes. They install to separate program folders and read separate preset locations, so both can run side by side while you verify migrated presets.

### Does the new AI Denoise panel change how sidecar files are written?

The sidecar format is unchanged, so existing .on1 sidecars open without conversion. New saves add a version tag that older builds ignore.

### Why did my batch render time change after updating?

The 2025.5 release moved preview work onto a separate GPU queue. If you disabled GPU acceleration, batch jobs now run on CPU only and will take longer.

### Can I revert to a previous build if the preset import fails?

Yes. Uninstall 2025, reinstall the 2024 build, and restore the preset backup you exported before upgrading. Your original files were never modified.

## Notes

On1 and NoNoise are trademarks of On1 Software. Windows is a trademark of Microsoft Corporation. This page describes the Windows release of On1 Nonoise AI 2025 and is not affiliated with or endorsed by On1 Software. Feature availability can differ between builds and license tiers.

<!-- m:7e480e18e2 -->

