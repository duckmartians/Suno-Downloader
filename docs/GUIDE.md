# Suno Downloader: detailed guide

[Back to the README](../README.md) · [duckspace.net/en/suno-downloader](https://duckspace.net/en/suno-downloader/)

---

## Sign in &amp; buy the Suno plan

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

![Suno Downloader](screenshots/en/cover.webp)

- **One link, the whole batch** - song · playlist · profile · Explore page; the app scans the page and shows you the list to pick from.
- **Pick exactly what you want** - search, select all, drag across rows; songs you already have are tagged **Downloaded**, and **Skip N downloaded** unticks them all.
- **Download now or later** - start right away, or add songs first and press **Start** when you are ready. **Pause** and **Stop** are separate buttons.
- **Formats &amp; bitrate** - MP3, AAC, Opus (Suno's own audio, not converted), FLAC, WAV - see [Formats](../README.md#formats).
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

![Main window](screenshots/en/main.webp)

Paste any of these into the box at the top left, then press **Scan** (**Cancel scan** stops it):

| Link | What you get |
|---|---|
| `https://suno.com/song/<id>` | that one song |
| `https://suno.com/playlist/<id>` | every song in the playlist |
| `https://suno.com/@<user>` | that profile's songs |
| `https://suno.com/explore` | what's on the Explore page |

### ✅ Select songs

![Select songs](screenshots/en/scan.webp)

The list opens with everything ticked. Type in the search box to narrow it, press **Select all / Deselect**, or hold the mouse and drag down to tick several rows. **Downloaded** marks songs already in your history; **Skip N downloaded** unticks them. **Download N now** starts immediately, **Add N** only puts them in the table.

### ⬇️ Download queue

![Queue](screenshots/en/queue.webp)

**Start** begins downloading; **Pause** stops pulling new songs but finishes the running ones; **Stop** cancels everything. Filter by **Waiting / Downloading / Done / Failed** or search by name. Finished rows have play, open folder and remove buttons; a failed row says why and has **Download again**. The **⋯** menu holds the download history, open folder, retry every failed song and clear finished songs.

Format, bitrate, songs at once and the output folder sit in the left column, so you can change them without opening Settings.

### ⚙️ Settings

![Settings](screenshots/en/settings.webp)

- **Language** and **theme** (light, dark or follow the system).
- **Output folder** - defaults to `Music/Suno Downloader`.
- **Format** and **bitrate** - see [Formats](../README.md#formats).
- **Save the cover next to the song** - writes the cover beside the audio file, same name.
- **Songs at once** - 1 to 5. Each one runs its own hidden browser window, so memory grows with the number; 1-2 is enough for most computers.
- **Plan**, **updates** and links to the community.

### 👤 Accounts &amp; Suno cookies

![Accounts](screenshots/en/cookies.webp)

Press **Import Suno cookies**, paste and press **Import**. Accepted: Netscape `cookies.txt`, JSON from a cookie extension such as [Cookie Exporter](https://duckspace.net/en/cookie-exporter/), or a raw header string such as `__session=abc; other=1`. The row shows the Suno account, the number of cookies and **Signed in** when a real session is present - without one, private songs will fail. Emails are partly hidden; press the eye to show them.

### 🌐 Proxy

![Proxy list](screenshots/en/proxy.webp)

Optional. On **Accounts**, open **Proxy list** and press **Add proxies**, one per line. HTTP, HTTPS and SOCKS5 are accepted, and you can name each one:

```
203.0.113.24:8080
user:pass@198.51.100.7:3128
US 1 | socks5://user:pass@192.0.2.55:1080
```

**Check all** tests them against `suno.com` (or your own page) and lets you delete the failed ones in one click. Then choose in the **Proxy** column of your Suno account: no proxy, rotate through all of them, or one fixed proxy.

### 🕘 History

![History](screenshots/en/history.webp)

Open it from the **⋯** menu above the table: everything you've downloaded - cover, artist, title, length, size, date - with a search box. It is also what the *Downloaded* tag reads from, so scanning the same playlist twice won't waste your time. **Clear history** empties the list; your music files are untouched.

### 🌍 Languages

![Right-to-left (العربية)](screenshots/07-rtl-arabic.png)

The interface comes in English, Tiếng Việt, 简体中文, Español, Русский and العربية; Arabic switches the whole layout to right-to-left.
