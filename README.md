<div align="center">

<img src="assets/banner.png" alt="Y01 INK — manga reader for Android" width="100%">

<br><br>

[![Latest release](https://img.shields.io/github/v/release/MalekY01/Y01-INK?label=latest%20release&color=d9141e)](https://github.com/MalekY01/Y01-INK/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/MalekY01/Y01-INK/total?label=downloads&color=171717)](https://github.com/MalekY01/Y01-INK/releases)
[![Android](https://img.shields.io/badge/Android-6.0%20or%20newer-3ddc84?logo=android&logoColor=white)](#requirements)

**English** · [العربية](README.ar.md)

### [⬇ Download the latest version](https://github.com/MalekY01/Y01-INK/releases/latest)

[Download the APK file directly](https://github.com/MalekY01/Y01-INK/releases/download/v0.1/Y01-INK-v0.1.apk) · [All versions](https://github.com/MalekY01/Y01-INK/releases) · [Report a problem](https://github.com/MalekY01/Y01-INK/issues/new/choose)

</div>

---

**Y01 INK** is an enhanced version that brings Tachiyomi back to life. It is an independent app for Android, based on
Tachiyomi 0.15.3, with an Arabic and English interface for everything that was added.

> This repository holds the app, its documentation and your feedback. It does not contain the source code of the app.

## Contents

[Screenshots](#screenshots) · [Features](#features) · [Requirements](#requirements) · [Installation](#installation) ·
[Updates](#updates) · [Questions](#questions-and-answers) · [Roadmap](#roadmap) · [Privacy](#privacy) ·
[Developer](#developer) · [Legal](#legal)

## Screenshots

<div align="center">

<table>
<tr>
<td align="center"><img src="assets/screenshots/library.png" width="230" alt="Library"><br><sub>Library</sub></td>
<td align="center"><img src="assets/screenshots/reader.png" width="230" alt="Reader"><br><sub>Reader</sub></td>
<td align="center"><img src="assets/screenshots/add-website.png" width="230" alt="Add a website"><br><sub>Add a website</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/screenshots/update.png" width="230" alt="Update inside the app"><br><sub>Update inside the app</sub></td>
<td align="center"><img src="assets/screenshots/about.png" width="230" alt="About"><br><sub>About</sub></td>
<td align="center"><img src="assets/screenshots/about-ar.png" width="230" alt="Arabic and dark theme"><br><sub>Arabic and dark theme</sub></td>
</tr>
</table>

<sub>Taken in the app itself. The comics are samples made for these pictures, and version 0.2 in the fourth one is an example.</sub>

</div>

## Features

**New in Y01 INK**

- **Add a website by its address.** Paste the address of a homepage. The app looks for a layout that it knows, shows a
  preview and adds the website to your sources, without an extension.
- **Manage website sources.** Search, switch off, remove, repair, change the address, export and import.
- **Updates inside the app.** Check, download, verify and install a new version without leaving the app.
- **Arabic and English** for all of the above, with right-to-left layout.

**From Tachiyomi**

- Reader with several reading modes, themes and display settings
- Library with categories, reading history and progress
- Downloads for reading without a connection
- Extensions, tracking services, backup and restore

**Good to know**

- Not every website can be added. The app tells you when it does not know a layout, or when a website asks for a human
  check or protects its pages. It does not get around such protections.
- Websites change. A source that works today can stop working until it is adjusted.

## Requirements

| | |
| --- | --- |
| Android | 6.0 or newer |
| Processor | ARM 32 and 64 bit, x86 32 and 64 bit, all in one file |
| Tested on | Android 17 (OnePlus phone) and Android 15 (emulator) |

## Installation

1. Open the [latest release](https://github.com/MalekY01/Y01-INK/releases/latest) on your phone and download the
   `.apk` file.
2. Open the file. If Android asks, allow your browser to install apps.
3. Confirm the installation.

Android warns about every app that does not come from its store. The app needs the permission to install packages for its
extensions and its own updates.

**On some OnePlus and OPPO phones** the installer says *Sensitive permissions requested* and *Developer identity not
verified*, and its only large button is *Cancel*. To go on, tap the small grey words **continue installation** at the end of
the second text. An *Install* button below them belongs to an advertisement for another app.

**To make sure that the file is unchanged,** compare its SHA-256 checksum with the one on the release page. On Windows:

```powershell
Get-FileHash .\Y01-INK-v0.1.apk -Algorithm SHA256
```

## Updates

Open **More → About → Check for Updates**. The app shows the new version, its size and what is new, then downloads it
while you keep reading. Before Android's installer opens, the app checks the checksum, the version and the signature of
the file, and refuses a file that is not from the same developer.

Android always asks you to confirm. Your library, history, downloads and settings are kept.

Under **Check for updates automatically** you choose between every 24 hours, every 7 days and never.

## Questions and answers

<details>
<summary><b>Do I need a GitHub account?</b></summary>

No, neither for the download nor for the updates. You only need one to report a problem here.
</details>

<details>
<summary><b>I have the original Tachiyomi. Will it be replaced?</b></summary>

No. Y01 INK installs next to it as an app of its own. To take your library along, create a backup in Tachiyomi and
restore it in Y01 INK.
</details>

<details>
<summary><b>Android says that the app was not installed.</b></summary>

Check that there is enough free space and that the file was downloaded completely. Do not uninstall Y01 INK to solve the
problem without a backup, because that deletes your library.
</details>

<details>
<summary><b>A website does not work.</b></summary>

Open it in your browser first. If it works there, use <i>Repair</i> in the management of the source, and report the
problem here if that does not help.
</details>

<details>
<summary><b>Does the app contain manga?</b></summary>

No. It shows what the websites that you choose offer. The developer has no influence on their content.
</details>

## Roadmap

Ideas, without dates or promises. Tell us what matters to you in the
[issues](https://github.com/MalekY01/Y01-INK/issues/new/choose).

- Smaller downloads, with one file per processor type
- More website layouts
- Help pages of its own; some help links still lead to the former pages of Tachiyomi

All changes so far are in the [changelog](CHANGELOG.md).

## Privacy

No advertising, no analytics, no automatic crash reports, no account. Your library stays on your device. The app
connects to the websites, extensions and services that you use, and to GitHub for its updates.
[Read more](PRIVACY.md)

## Developer

**kadjouh Malek** — [GitHub](https://github.com/MalekY01) · [Facebook](https://www.facebook.com/share/1FpNjztkMh/)

## Legal

Y01 INK is an independent, modified version of [Tachiyomi](https://github.com/tachiyomiorg), which its developers
published under the Apache License 2.0. Thank you to Javier Tomás and all contributors of Tachiyomi. They have not
made, reviewed or endorsed Y01 INK.

The licences and notices of Tachiyomi and of all libraries are in [NOTICE.md](NOTICE.md) and in the app under
**More → About → Open source licenses**.

The app comes with four websites of third parties already set up. One of them is for adults only (18+). You can switch
off or remove each of them. Y01 INK hosts no content and has no connection to these websites. Respect the copyright
and the laws of your country. The app is provided as it is, without any warranty.
