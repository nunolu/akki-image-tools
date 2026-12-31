<p align="center"><img src="docs/images/icon-1.1.0.png" width="112" alt="Akki Image Tools logo"></p>
<h1 align="center">Akki Image Tools</h1>
<p align="center">Native Windows image tools, made by <a href="https://akki.lu">akki.lu</a>.</p>
<p align="center"><a href="https://github.com/nunolu/akki-image-tools/releases">Download for Windows</a> · <a href="https://github.com/nunolu/akki-image-tools/issues">Report an issue</a> · <a href="LICENSE">MIT licence</a></p>

Previously called Akki Image Converter. Convert and transform batches of images locally, control quality and dimensions, and keep your originals. Built with C# and WinUI 3 for **Windows 11 x64**.

## Screenshots

The following images show the Akki Image Tools workspace.

![Development version showing batch conversion and image comparison](docs/screenshots/development/01-batch-workflow.png)

| Editing | Output options |
| --- | --- |
| ![Development version showing image editing options](docs/screenshots/development/02-edit-images.png) | ![Development version showing output options](docs/screenshots/development/03-output-options.png) |

![Development version showing the compact image drop window](docs/screenshots/development/04-compact-mode.png)

<details>
<summary>Earlier screenshots from version 0.1.3</summary>

Screenshots from version 0.1.3 are shown below; the app name, icon and conversion settings have since changed. Choose Light, Dark, or follow Windows in Settings.

| Light mode | Dark mode |
| --- | --- |
| ![Akki Image Converter main window in Light mode](docs/screenshots/main-light.png) | ![Akki Image Converter main window in Dark mode](docs/screenshots/main-dark.png) |

![About Akki Image Converter, showing the app artwork, version and akki.lu website](docs/screenshots/about.png)

</details>

## Download and install

**Microsoft Store:** An Akki Image Tools update has been submitted to the [Microsoft Store](https://apps.microsoft.com/detail/9n6nd0x0kl29). Availability of the submitted update depends on Microsoft’s review and publication. The Store manages installation and updates for its edition.

Download **`Akki-Image-Tools-win-Setup.exe`** from the [Releases page](https://github.com/nunolu/akki-image-tools/releases). Older releases use `lu.akki.ImageConverter-win-Setup.exe`. The installer includes the required runtimes, adds Desktop and Start-menu shortcuts, and provides an uninstaller. No separate codec installation is needed.

The portable `Akki-Image-Tools-win-Portable.zip` is available on the same release page. Extract it completely and run `Akki.ImageConverter.exe`; installed-app updates are not available in portable mode. The installer is currently unsigned.

## Features

Version 1.4.1 is a security maintenance update with refreshed image-processing dependencies and the bundled .NET runtime. The features below were introduced in version 1.4.0; Microsoft Store availability depends on review and publication.

- Import multiple files or entire folders, optionally including subfolders.
- Drag images or folders onto the window; pin it above other windows.
- Export **WebP, JPEG, PNG, AVIF, TIFF, BMP or ICO**.
- Adjust quality or use lossless compression for supported formats.
- Resize by percentage or pixel dimensions, preserve proportions and avoid upscaling.
- Rotate images clockwise by 90, 180 or 270 degrees before resizing.
- Flip images horizontally or vertically, including in batch conversions and previews.
- Crop to square, 16:9, 4:5 or custom proportions before resizing, with a visual chooser for nine crop positions. Add padding to fit a canvas.
- Add filename prefixes, suffixes and sequence numbers to batch outputs.
- Export multiple maximum widths per image with width suffixes.
- Save and load named conversion presets, including built-in WebP, email JPEG and lossless PNG presets.
- Aim for a file size with lossy JPEG or WebP and see when the target cannot be met.
- Add a text or image watermark with adjustable position, size and opacity.
- Compare an original image with its actual encoded result before converting. A small in-memory cache of original previews preloads the next image after the comparison completes.
- Preserve transparency where supported; choose a background for JPEG/BMP.
- Inspect a selected image's basic metadata. JPEG options can retain only camera make, model and capture date while removing other metadata, or remove EXIF GPS tags only while retaining other metadata. The latter does not remove location from XMP, IPTC, maker notes or other sources. Optionally remove metadata and preserve imported folder structure. Retain the embedded ICC profile when removing metadata from JPEG, PNG, WebP, TIFF, AVIF and BMP output.
- Keep originals; automatically rename existing output filenames.
- See progress, output sizes and individual errors; cancel a batch.
- Choose **Light**, **Dark** or **Use Windows settings**.
- Read third-party licences and notices inside the app.
- Choose automatic update notifications, automatic download/install on exit, or manual checks.

**Images stay on your PC.** Conversion does not upload them. Update checks and downloads contact the configured update server according to your preferences. The app does not collect usage statistics or analytics.

See the [privacy policy](PRIVACY.md). The Microsoft Store edition uses Store-managed updates and excludes the standalone updater; see [Store build instructions](docs/store-build.md).

## Supported formats and limits

| Input | Output |
| --- | --- |
| PNG, JPG/JPEG, WebP, AVIF, TIF/TIFF, BMP, ICO, still GIF, HEIC/HEIF | WebP, JPEG, PNG, AVIF, TIFF, BMP, ICO |

The app lists only output encoders available in the bundled library. Animated images and multipage TIFFs are explicitly rejected rather than silently losing frames/pages. ICO input uses its primary image; ICO output is a single image up to 256 × 256. RAW, PDF and SVG are not supported.

Batches process one file at a time. Cancellation takes effect between native encoder operations and before committing output. Recursive import skips unreadable folders and directory junctions. Folder paths are relative to each imported root; overlapping output filenames are renamed automatically.

## Build from source

Requirements:

- Windows 11 x64.
- .NET SDK **10.0.405** or a compatible later 10.0.4xx SDK (`global.json`).
- Visual Studio 2026 with **WinUI application development**, including Windows SDK 10.0.26100.
- PowerShell 7 and internet access for the first dependency restore.

Visual Studio Community can be used if you meet Microsoft’s Community licence eligibility. The C# project restores its image-processing and UI dependencies through NuGet; you do not need to build ImageMagick yourself.

```powershell
git clone https://github.com/nunolu/akki-image-tools.git
cd akki-image-tools
.\scripts\Build.ps1 -Configuration Release -Run
```

Or open `Akki.ImageConverter.sln` in Visual Studio, select **x64**, set `Akki.ImageConverter` as the startup project, and press F5.

The build script restores dependencies, builds and runs real-image integration checks covering output formats, lossless pixels, transparency, resizing, safe filenames, source preservation, animation rejection, preview and cancellation. Its CLI home and NuGet cache stay in ignored workspace folders.

## Create a release

```powershell
$version = '<next-version>' # Replace with an unused major.minor.patch version.
.\scripts\Package.ps1 -Version $version -ReleaseNotes ".\docs\release-notes-$version.md"
.\scripts\CreateSourceBundle.ps1
```

Create the matching release-notes file first. Installer/update files are generated in `artifacts/releases`. The matching native source bundle is generated in `artifacts`. These scripts do not upload or install anything. Use a higher version for subsequent releases; keep corresponding native sources available with each binary release. See [release and update hosting](docs/releasing.md).

Update support is implemented, but automatic updates require the feed at `https://update.akki.lu/akki-image-converter/win-x64/stable/` to be deployed. Checks run on launch and every six hours while the installed app is open, subject to user preference. No always-running service is installed.

Settings are saved in `%LOCALAPPDATA%\akki.lu\ImageConverter\settings.json`.

## Licence and attribution

Original application code is **MIT licensed**, copyright © 2026 **akki.lu (nunolu)**. You may use and change it, including commercially, while retaining the copyright and licence notice. See [LICENSE](LICENSE).

Third-party components retain their own licences, including Microsoft runtime terms and LGPL/MPL-covered native components. Full texts are in [third-party/licenses](third-party/licenses), with a detailed [dependency audit and native rebuild information](docs/dependencies.md). Native corresponding sources accompany binary releases as a separate asset.

The application icon and artwork are included in the source tree.

## Contributing

Issues and pull requests are welcome. Include reproduction steps and the app version when reporting a problem. Keep source images private if they contain personal information. Before submitting code, run `scripts/Build.ps1` and check the relevant UI in Light and Dark mode. Contributions are accepted under the project’s MIT licence.
