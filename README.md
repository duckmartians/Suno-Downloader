<h1 align="center">Suno Downloader</h1>

<p align="center"><b>A desktop app that downloads music from suno.com at original quality - one song, a whole playlist, a profile or the Explore page, with cover art, and every file verified before it is marked done.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>&nbsp;
  <a href="https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-arm64.dmg"><img alt="Download for macOS (Apple Silicon)" src="https://img.shields.io/badge/Download-macOS%20Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white"></a>&nbsp;
  <a href="https://github.com/duckmartians/Suno-Downloader/releases/latest/download/Suno-Downloader-mac-intel.dmg"><img alt="Download for macOS (Intel)" src="https://img.shields.io/badge/Download-macOS%20Intel-555555?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

---

## Install

### Step 1 - Pick the right build for your machine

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

### Step 2 - Install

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

### Step 3 - Sign in &amp; buy the Suno plan

**Scanning and downloading need an active Suno plan - there is no free tier.** Open the app and sign in with Google. Without a plan you can still look around and set everything up; press **Get a plan** in the title bar to see the durations and prices and pay right inside the app. The Suno plan is its own plan, separate from G-Labs Studio's plans, time-based and with no auto-renewal.

Every plan unlocks all features. One account runs on **one computer at a time** - signing in elsewhere signs the previous one out. The end date is shown in **Accounts** and **Settings**, with a **Renew** button.

The app **checks for updates itself** when it opens and every 12 hours, and downloads only when you click **Update now** (the version number in the title bar, or **Settings**). The new installer is compared with the SHA-256 checksum GitHub publishes; a corrupted or altered file is never run. On Windows the installer then runs right away; on macOS the new `.dmg` opens so you can drag the app into Applications again.

---

## First run

1. **Open the app and sign in with Google.**
2. **Import your Suno cookies** on the **Accounts** page. Public songs may download without them; private songs, and songs Suno only previews, need them.
3. **Paste a Suno link** into the box at the top left of **Download** - a song, playlist, profile or the Explore page - and press **Scan**. Large pages take around 30 seconds while the app scrolls them to load every song.
4. **Pick songs** in the list that opens (everything is ticked), then press **Download N now**, or **Add N** to put them in the table and start later.
5. When a song is done, press ▶ to listen or the folder icon to open it in Finder / Explorer.

---

## Features

![Suno Downloader](docs/screenshots/en/cover.webp)

- **One link, the whole batch** - song · playlist · profile · Explore page; the app scans the page and shows you the list to pick from.
- **Pick exactly what you want** - search, select all, drag across rows; songs you already have are tagged **Downloaded**, and **Skip N downloaded** unticks them all.
- **Download now or later** - start right away, or add songs first and press **Start** when you are ready. **Pause** and **Stop** are separate buttons.
- **Formats &amp; bitrate** - MP3, AAC, Opus (Suno's own audio, not converted), FLAC, WAV - see [Formats](#formats).
- **1-5 songs at once**, each row showing cover art, percentage, size and length.
- **Every file verified** - missing segments, repeats or a length that doesn't match mean **failed** with the reason, never a silent half-song. Dropped connections are retried automatically first.
- **The table is kept** - close the app halfway and the songs are still there next time; press **Start** to continue.
- **Built-in player** - listen to finished songs without leaving the app.
- **Cover art** saved next to the audio, same file name.
- **Cookies for private songs** - paste Netscape `cookies.txt`, browser-extension JSON or a raw `a=1; b=2` header; the app shows which Suno account it is and whether it is **signed in**. It never reads your browser's cookie store on its own.
- **Proxy list** - paste proxies in any shape, check them all, then rotate through the list or use a single one.
- **History** - everything you've downloaded, searchable; it powers the *Downloaded* tag.
- **Light and dark themes, 6 languages** - English · Tiếng Việt · 简体中文 · Español · Русский · العربية (right-to-left).

---

## Pages

### 🔗 Link &amp; scan

![Main window](docs/screenshots/en/main.webp)

Paste any of these into the box at the top left, then press **Scan** (**Cancel scan** stops it):

| Link | What you get |
|---|---|
| `https://suno.com/song/<id>` | that one song |
| `https://suno.com/playlist/<id>` | every song in the playlist |
| `https://suno.com/@<user>` | that profile's songs |
| `https://suno.com/explore` | what's on the Explore page |

### ✅ Select songs

![Select songs](docs/screenshots/en/scan.webp)

The list opens with everything ticked. Type in the search box to narrow it, press **Select all / Deselect**, or hold the mouse and drag down to tick several rows. **Downloaded** marks songs already in your history; **Skip N downloaded** unticks them. **Download N now** starts immediately, **Add N** only puts them in the table.

### ⬇️ Download queue

![Queue](docs/screenshots/en/queue.webp)

**Start** begins downloading; **Pause** stops pulling new songs but finishes the running ones; **Stop** cancels everything. Filter by **Waiting / Downloading / Done / Failed** or search by name. Finished rows have play, open folder and remove buttons; a failed row says why and has **Download again**. The **⋯** menu holds the download history, open folder, retry every failed song and clear finished songs.

Format, bitrate, songs at once and the output folder sit in the left column, so you can change them without opening Settings.

### ⚙️ Settings

![Settings](docs/screenshots/en/settings.webp)

- **Language** and **theme** (light, dark or follow the system).
- **Output folder** - defaults to `Music/Suno Downloader`.
- **Format** and **bitrate** - see [Formats](#formats).
- **Save the cover next to the song** - writes the cover beside the audio file, same name.
- **Songs at once** - 1 to 5. Each one runs its own hidden browser window, so memory grows with the number; 1-2 is enough for most computers.
- **Plan**, **updates** and links to the community.

### 👤 Accounts &amp; Suno cookies

![Accounts](docs/screenshots/en/cookies.webp)

Press **Import Suno cookies**, paste and press **Import**. Accepted: Netscape `cookies.txt`, JSON from a cookie extension such as [Cookie Exporter](https://duckspace.net/en/cookie-exporter/), or a raw header string such as `__session=abc; other=1`. The row shows the Suno account, the number of cookies and **Signed in** when a real session is present - without one, private songs will fail. Emails are partly hidden; press the eye to show them.

### 🌐 Proxy

![Proxy list](docs/screenshots/en/proxy.webp)

Optional. On **Accounts**, open **Proxy list** and press **Add proxies**, one per line. HTTP, HTTPS and SOCKS5 are accepted, and you can name each one:

```
203.0.113.24:8080
user:pass@198.51.100.7:3128
US 1 | socks5://user:pass@192.0.2.55:1080
```

**Check all** tests them against `suno.com` (or your own page) and lets you delete the failed ones in one click. Then choose in the **Proxy** column of your Suno account: no proxy, rotate through all of them, or one fixed proxy.

### 🕘 History

![History](docs/screenshots/en/history.webp)

Open it from the **⋯** menu above the table: everything you've downloaded - cover, artist, title, length, size, date - with a search box. It is also what the *Downloaded* tag reads from, so scanning the same playlist twice won't waste your time. **Clear history** empties the list; your music files are untouched.

### 🌍 Languages

![Right-to-left (العربية)](docs/screenshots/07-rtl-arabic.png)

The interface comes in English, Tiếng Việt, 简体中文, Español, Русский and العربية; Arabic switches the whole layout to right-to-left.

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
