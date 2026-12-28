<h1 align="center">Suno Downloader: Download Suno music at original quality</h1>

<p align="center"><b>Save Suno music at original quality - one link for a song, a whole playlist, a profile or the Explore page.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-setup.exe"><img alt="Suno Downloader: Download Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-arm64.dmg"><img alt="Suno Downloader: Download Mac Apple Silicon" src="https://img.shields.io/badge/Download-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-intel.dmg"><img alt="Suno Downloader: Download Mac Intel" src="https://img.shields.io/badge/Download-Mac%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/suno-downloader/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/suno-downloader/"><img alt="Suno Downloader - Download Suno music at original quality" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Download suno.com music at original quality: paste a song, playlist, profile or Explore link and grab the whole batch. Export MP3, AAC, Opus, FLAC, WAV with cover art.

**Full guide, screenshots and videos: [duckspace.net/en/suno-downloader](https://duckspace.net/en/suno-downloader/)**

---

## Get started

### Download

Open the latest release on **[Releases](https://github.com/duckmartians/Suno-Downloader/releases/latest)** and download the file that matches your machine:

| Your machine | Download | Notes |
|---|---|---|
| 🪟 **Windows (64-bit)** | [`Suno-Downloader-setup.exe`](https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-setup.exe) | Installer |
| 🍎 **Mac with Apple chip (M1/M2/M3/M4)** | [`Suno-Downloader-mac-arm64.dmg`](https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-arm64.dmg) | Macs from ~late 2020 onward |
| 🍎 **Mac with Intel chip** | [`Suno-Downloader-mac-intel.dmg`](https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-intel.dmg) | Older Macs (before 2020) |

**Not sure which chip your Mac has?** Click the  menu (top-left) → **About This Mac**:
- A **Chip** line reading "Apple M1 / M2 / M3…" → download the **arm64** build.
- A **Processor** line reading "Intel…" → download the **intel** build.

> The **Intel** build still runs on an Apple-chip Mac (just slower), but the **arm64** build will **not open** on an Intel Mac - so pick the right one.

Nothing else to install: FFmpeg and the background browser ship inside the app - you don't need Chrome.

### Install

<details open>
<summary><b>🪟 On Windows</b></summary>

1. Open the downloaded **`Suno-Downloader-setup.exe`**.
2. The installer is digitally signed by **DUCKMARTIANS**. If **"Windows protected your PC"** (SmartScreen) still appears for a brand-new version, check that the publisher shows DUCKMARTIANS, then click **More info** → **Run anyway**.
3. Let the installer finish, then launch **Suno Downloader** from the **Start Menu**.

</details>

<details open>
<summary><b>🍎 On macOS</b></summary>

1. Open the downloaded **`.dmg`**, then **drag Suno Downloader into the Applications folder**.
2. Go to **Applications**, **right-click** (or Control-click) **Suno Downloader** → **Open** → click **Open** again in the dialog. *(The app is only ad-hoc signed, not signed with an Apple Developer ID, so you must open it this way the **first time**; afterwards it opens normally.)*
3. If macOS says the app is **"damaged / can't be opened"**, or there's no Open button, open **Terminal** and paste:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Suno Downloader.app"
   ```
   Then open the app again.

</details>

### First steps

1. **Paste a Suno link and scan** - Sign in with Google using your account with a Suno plan, paste a suno.com link and press Scan - the app scrolls the page itself to load the full list.
2. **Pick songs &amp; format** - Tick the songs you want (ones you already have are tagged Downloaded so you skip duplicates), then set the format, bitrate and songs at once in the left column.
3. **Press Download now** - Music and cover art go to Music/Suno Downloader; every file is integrity-checked before it is marked done.

[Watch the video tutorial](https://www.youtube.com/watch?v=_SU46sa3h_k)

---

## Features

### One link, the whole batch

Accepts a single song `suno.com/song/…`, a playlist, a profile `suno.com/@name` or `suno.com/explore`. Large pages take about 30 seconds while the app scrolls to load everything; press Cancel scan to stop.

<img alt="Suno Downloader: One link, the whole batch" src="docs/screenshots/en/main.webp" width="760">

### Choose songs after scanning

The list opens with every song ticked: type to filter, or drag across rows to tick several. Songs already in your history carry a **Downloaded** tag, and one button unticks them all.

<img alt="Suno Downloader: Choose songs after scanning" src="docs/screenshots/en/scan.webp" width="760">

### A download table you control

**Start / Pause / Stop** are separate, with 1-5 songs at once. Filter by waiting, downloading, done or failed; failed songs say why. Close the app halfway and the table is still there next time.

<img alt="Suno Downloader: A download table you control" src="docs/screenshots/en/queue.webp" width="760">

### Format and output folder

MP3 320/256/192/128 (default), AAC `.m4a`, Opus, FLAC, WAV. Opus keeps exactly the audio Suno plays, with no re-encoding. Pick the folder, save the cover next to the song, and choose a light or dark theme.

<img alt="Suno Downloader: Format and output folder" src="docs/screenshots/en/settings.webp" width="760">

### Every file verified

The app re-reads the file structure and checks the total length; anything missing or broken is reported as an error instead of silently saving half a song. If the connection drops or the background browser crashes, the song is retried automatically, up to 3 times.

<img alt="Suno Downloader: Every file verified" src="docs/screenshots/en/verify.webp" width="760">

### Suno cookies for private songs

Paste a Netscape `cookies.txt`, JSON from an extension such as [Cookie Exporter](https://duckspace.net/en/cookie-exporter/), or a raw header string; the app shows which account it is and whether it is **signed in**. It never reads your browser's cookie store on its own.

<img alt="Suno Downloader: Suno cookies for private songs" src="docs/screenshots/en/cookies.webp" width="760">

### Download history

Every downloaded song with its cover, artist, size and date, plus a search box - it is also what drives the Downloaded tag. Clearing history only clears the list; your music files stay.

<img alt="Suno Downloader: Download history" src="docs/screenshots/en/history.webp" width="760">

### Proxy list

Paste HTTP, HTTPS or SOCKS5 proxies, check them all and delete the failed ones in one click. Rotate through the whole list or stick to one.

<img alt="Suno Downloader: Proxy list" src="docs/screenshots/en/proxy.webp" width="760">

---

## Plans

One plan, time-based, no auto-renewal. The Suno plan is its own plan, separate from G-Labs Studio Plus/Max. Prices are shown inside the app, and you pay there too.

| Plan | What you get |
|---|---|
| **Suno plan** | Scan songs, playlists, profiles, Explore · MP3, AAC, Opus, FLAC, WAV · Cookies, proxy list, download history · 1 computer at a time |

---

## Requirements and details

| | |
|---|---|
| **Operating system** | Windows x64 · macOS Apple Silicon · macOS Intel |
| **Extra installs** | None - FFmpeg and the background browser ship with the app, no Chrome needed |
| **Account** | Your account (Google sign-in) with an active Suno plan; private songs also need a suno.com sign-in cookie |
| **Hardware** | Each song being downloaded is a hidden browser window, so RAM grows with songs at once; 1-2 suit most computers |
| **Languages** | 6: English, Tiếng Việt, 简体中文, Español, Русский, العربية (right-to-left) |
| **Version** | [See the latest release on GitHub](https://github.com/duckmartians/Suno-Downloader/releases/latest) · the app tells you when a new version is out |
| **Installing** | On Windows the installer is digitally signed by DUCKMARTIANS (if SmartScreen still appears for a new version, click *More info → Run anyway*); on macOS right-click → *Open* the first time. |

---

## Formats

| Choice | File | Re-encoded? | Bitrate |
|---|---|---|---|
| **MP3** *(default)* | `.mp3` | yes | 320 / 256 / 192 / 128 |
| AAC | `.m4a` | yes | 256 / 192 / 128 |
| Opus | `.opus` | no - Suno's own audio, new container only | - |
| FLAC | `.flac` | yes (lossless container, lossy source) | - |
| WAV | `.wav` | yes (uncompressed) | - |

Suno only streams compressed audio. **Opus** keeps exactly that audio; everything else is a conversion - more compatible, but it can't sound better than the original.

---

## Where your data lives

| What | macOS | Windows |
|---|---|---|
| Downloads (changeable in Settings) | `~/Music/Suno Downloader` | `%USERPROFILE%\Music\Suno Downloader` |
| Settings, history, download table, cookies, proxy list | `~/Library/Application Support/Suno Downloader` | `%APPDATA%\Suno Downloader` |

Everything you set - folder, songs at once, format, bitrate, cover art, language, theme, proxy list - is saved and restored the next time you open the app.

---

## Troubleshooting

**"Only 40% of the song was downloaded" / "missing segments"** - the connection dropped mid-download. The file is rejected on purpose rather than saved half-finished. Press **Download again** on the row.

**"Suno only plays a short preview" / "no audio data"** - you are signed out of Suno or the cookies expired. Import them again on **Accounts**, then download again.

**Scan finds nothing** - check that the link is a `suno.com` address and that the page really shows songs when you open it in a browser.

**Scan and download ask for a plan** - your Suno plan expired. Check the date in **Accounts** and renew.

**You were signed out** - the account signed in on another computer. Sign in again here to use it on this one.

**The app is slow or uses a lot of memory** - every parallel download is a hidden browser window. Lower **Songs at once** to 1-2.

**Windows shows "Windows protected your PC"** - the installer is digitally signed by DUCKMARTIANS, but SmartScreen can still warn about a version that was just released. Check that the publisher is DUCKMARTIANS, then click **More info → Run anyway**.

**macOS says the app is damaged / can't be opened** - it isn't signed with an Apple Developer ID. Right-click → **Open** the first time, or run `xattr -dr com.apple.quarantine "/Applications/Suno Downloader.app"`.

**An update won't install** - download the latest build manually from [Releases](https://github.com/duckmartians/Suno-Downloader/releases/latest).

---

<sub>Suno Downloader is an independent tool, not affiliated with or endorsed by Suno, Inc. Only download content you have the right to use, and follow Suno's terms.</sub>

---

## FAQ

**Which links can it download?**<br>
Single songs (`suno.com/song/…`), playlists (`suno.com/playlist/…`), profiles (`suno.com/@name`) and the Explore page `suno.com/explore`.

**Is the quality the same as the original?**<br>
Choose **Opus** to keep exactly the audio Suno plays, with no re-encoding. MP3, AAC, FLAC and WAV are conversions - more compatible, but never better than the original.

**Is there a free trial?**<br>
No - scanning and downloading need an active Suno plan. Without one you can still open the app and set it up; the 1-month plan is a way to try it.

**A private song fails with "no audio data"?**<br>
That song needs a Suno sign-in session - import your cookies on the Accounts page, then download again.

**It says "Only got 40% of the song"?**<br>
The connection dropped mid-download; the app deliberately refuses to save an incomplete file. Press **Download again** on that row.

**How many computers can I use?**<br>
One at a time - signing in on another computer signs the old one out.

**Where do my music and data go?**<br>
Music goes to `Music/Suno Downloader` (changeable). Settings, history and cookies stay in the app-data folder on your computer. The license server is only used to check your plan - see the [Privacy Policy](https://duckspace.net/privacy.html#en).

**macOS says the app is damaged / won't open?**<br>
The app isn't signed with Apple. Right-click → *Open* the first time, or run `xattr -dr com.apple.quarantine "/Applications/Suno Downloader.app"`.

**Where do I see prices and pay?**<br>
See prices and buy inside the app. The end date is shown in Accounts and Settings, with a Renew button.

**Can I get a refund?**<br>
Yes, within the first 24 hours after payment. Details in the [Refund Policy](https://duckspace.net/refunds.html#en).

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip

---

## More tools

- [G-Labs Music Forge](https://duckspace.net/en/music-forge/)
- [G-Labs Video Downloader](https://duckspace.net/en/video-downloader/)
- [G-Labs Voice Studio](https://duckspace.net/en/voice-studio/)
- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Suno Downloader is an independent tool, not affiliated with or endorsed by Suno, Inc. "Suno" is a trademark of its owner. Only download content you have the right to use, and follow Suno's terms.</sub>
