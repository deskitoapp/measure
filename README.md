<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Measure icon"></p>

<h1 align="center">Deskito Measure</h1>

<p align="center"><strong>Count and measure screws, nuts, washers and stacked sheets from a single photo, offline.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/measure/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/measure?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/measure">Website</a>
</p>

<p align="center"><img src="assets/windows.png" width="860" alt="Deskito Measure running on Windows 11"></p>

Deskito Measure counts small parts and estimates their size in millimetres from one photo. Spread the parts next to a scale reference (a printable A4 mat, a bank-card-sized card or an A4 sheet), take a photo and see the total, size groups such as M6 × 30, and the pieces that need a second look. Everything runs on the device.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (installer or portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | None. Network permissions are removed from the Android app. |
| **Your data** | On the device: local history with CSV and PNG export. |
| **Languages** | English and Italian, plus the guides in six languages |
| **Price** | Free for personal and educational use |

## Who it's for

- Workshops, maintenance and assembly benches
- Stores and warehouses doing quick stock counts of small parts
- Sheet-metal and panel shops counting stacked sheets
- Hobbyists sorting mixed hardware

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/measure/releases/latest/download/DeskitoMeasure-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/measure/releases/latest/download/DeskitoMeasure-windows-x64-portable.zip) — unzip anywhere and run `Deskito Measure.exe`. |
| **winget** | `winget install Deskito.Measure` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoMeasure) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/measure/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-count.png" width="190" alt="Deskito Measure on Android: count">
<img src="assets/02-layers.png" width="190" alt="Deskito Measure on Android: layers">
<img src="assets/03-history.png" width="190" alt="Deskito Measure on Android: history">
<img src="assets/04-mat.png" width="190" alt="Deskito Measure on Android: mat">
</p>

<a id="features"></a>

## Features

### One photo, a full count

- Numbered dots on every detected piece, pinch to zoom, manual add and remove with undo.
- Sizes in millimetres with stated uncertainty (± mm) and metric designations such as M6 × 30.
- Touching, doubtful or out-of-tolerance pieces are flagged for one-tap confirmation.
- Stack mode: photograph panels, sheets or plates from the side to count the layers.

### Three scale references

- Printable A4 marker mat, generated as PDF in the app, with a 100 mm check scale.
- Standard card (85.60 × 53.98 mm) or a plain A4 sheet.
- Screen ruler on a second phone or tablet, calibrated against a card.

### History and export

- Local history with CSV export and numbered PNG images.
- Calibration from a part of known size when you need more precision.

## How your data moves

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Measure<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

The Android app has no network permission: photos and results stay on the device.

## Technical details

| Item | Specification |
| :--- | :--- |
| **References** | A4 marker mat (PDF), ID-1 card 85.60 × 53.98 mm, A4 sheet, screen ruler |
| **Output** | Count, size groups, ± mm uncertainty |
| **Export** | CSV, PNG with numbered pieces |
| **Processing** | On-device image analysis (Rust engine) |

## On Windows

- Open a photo from disk and get the same count, groups and sizes.
- Live camera capture is on Android.
- Data folder: `%LOCALAPPDATA%\DeskitoMeasure`. Back it up to keep your work; it is not removed when you update or uninstall.

## Guides

- [How to count and measure screws, nuts and small parts from a single photo on your phone](docs/guides/en/count-measure-screws-nuts-small-parts-from-single.md)
- [How to measure small parts without a caliper using a card or screen ruler](docs/guides/en/measure-small-parts-without-caliper-using-card-or.md)

More languages: [docs/guides](docs/guides/README.md)

## Frequently asked questions

<details><summary><b>How do I count screws from a photo?</b></summary>

Spread them on a flat surface next to a reference (the A4 mat, a bank-card-sized card or an A4 sheet), take one photo, and the app shows the total with a numbered dot on each piece.

</details>

<details><summary><b>How accurate are the measurements?</b></summary>

Each size is shown with its uncertainty in ± mm. With the A4 mat, typical results are within a few tenths of a millimetre; you can calibrate with a part of known size.

</details>

<details><summary><b>Can it tell M6 from M8?</b></summary>

Yes. Pieces are grouped by size and labelled with metric designations such as M6 × 30.

</details>

<details><summary><b>What if pieces touch each other?</b></summary>

Touching or doubtful pieces are flagged, and you confirm them with one tap.

</details>

<details><summary><b>Can I count stacked sheets?</b></summary>

Yes. In stack mode you photograph the stack from the side and adjust the count with − / + if needed.

</details>

All 12 answers: [docs/faq.md](docs/faq.md)

## Good to know

- Built for quick sorting and workshop checks, not as a substitute for calibrated inspection instruments.

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal and educational use. Business use: see the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito Measure is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
