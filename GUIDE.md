# Zotify (v0.22.0 Rekordbox & DJ Edition) — Complete User Guide

Welcome to the complete step-by-step guide for **Zotify (Rekordbox & DJ Edition)** — an upgraded fork of [Googolplexed0/zotify](https://github.com/Googolplexed0/zotify) v0.22.0 with **Lossless FLAC**, **Pioneer Rekordbox integration**, **local disk metadata caching**, **auto-reconnect on network drop**, and **Windows UTF-8 console support**.

---

## 1. Prerequisites & Installation

Make sure you have:
- **Python 3.10+**
- **FFmpeg** (available in your system `PATH`, required for FLAC/MP3/AAC conversion)
- **Git**

### Install / Update via `pipx` (Recommended)
```bash
# Fresh install
pipx install git+https://github.com/ZahBoy/zotify.git

# Force upgrade to latest version
pipx install -f git+https://github.com/ZahBoy/zotify.git
```

### Verify Installation
```bash
zotify --version
```
Expected output: `Zotify 0.22.0`.

---

## 2. First Launch & Authentication

### Option A: Standard Login (Tracks / Albums / Playlists by URL — No Developer App Required)
Simply pass a Spotify URL:
```bash
zotify "https://open.spotify.com/track/4cOdK2wGLETKBW3PvgPWqT"
```
1. Zotify prints an OAuth link in the terminal.
2. Open it in your browser and authorize with your Spotify account.
3. Your credentials are saved automatically in:
   - **Windows**: `C:\Users\<USERNAME>\AppData\Roaming\Zotify\credentials.json`
   - **macOS**: `/Users/<USERNAME>/Library/Application Support/Zotify/credentials.json`
   - **Linux**: `/home/<USERNAME>/.local/share/zotify/credentials.json`

### Option B: Full Search, Liked Songs & Personal Library (With Spotify Developer App)
To use **interactive search** (`-s`), **Liked Songs** (`-l`), **Your Playlists** (`-p`), **Followed Artists** (`-a`), and **Saved Albums** (`-m`), configure your Spotify Developer `API_CLIENT_ID`:
1. Go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and create an App.
2. Under **Redirect URIs**, add:
   ```
   http://127.0.0.1:4381/login
   ```
3. Copy your App's **Client ID** and set it in `config.json`:
   ```json
   "API_CLIENT_ID": "YOUR_SPOTIFY_CLIENT_ID",
   "API_CLIENT_LEGACY": "False"
   ```
   *(Set `"API_CLIENT_LEGACY": "False"` for apps created after February 2026.)*

---

## 3. Core Commands & Modes

### Download Directly by URL
Download tracks, albums, playlists, artists, podcast shows, or episodes:
```bash
zotify "https://open.spotify.com/playlist/37i9dQZF1DXcBWIGoYBM5M"
```
You can pass multiple URLs separated by spaces.

### Bulk Download from a Text File
Put one Spotify URL per line in `urls.txt` and run:
```bash
zotify -f urls.txt
```

### Interactive Modes (Requires `API_CLIENT_ID`)
- **Search interactively**:
  ```bash
  zotify -s "Daft Punk"
  ```
  Filter search results with inline tags:
  - `Awesome Tunes /t playlist` (only playlists)
  - `Taylor /t artist /s 50` (50 artists)
  - `House /t track,album /o 20` (offset by 20)
- **Download your Liked Songs**:
  ```bash
  zotify -l
  ```
- **Download your Saved/Created Playlists**:
  ```bash
  zotify -p
  ```
- **Download Followed Artists**:
  ```bash
  zotify -a
  ```
- **Download Followed Albums**:
  ```bash
  zotify -m
  ```

### Utility Flags
- **Persistent multi-query menu** (`-P` / `--persist`): Login once and run multiple downloads interactively.
- **Dry-run / Test mode** (`-T` / `--test`): Fetch metadata and check what will be downloaded without writing audio files.
- **Verify local library tags** (`-v` / `--verify-library`): Update tags on previously archived tracks.
- **Upgrade `config.json`** (`--update-config`): Populate newly added v0.22.0 config keys while preserving your settings.
- **Debug logging** (`--debug`): Prints detailed diagnostic info and creates `config_DEBUG.json` + debug `.log`.

---

## 4. Pioneer Rekordbox & DJ Workflow

Download playlists as lossless FLAC + UTF-8 `.m3u8` crates ready for 1-click import:
```bash
zotify -e True --codec flac "https://open.spotify.com/playlist/YOUR_PLAYLIST_ID"
```

1. Open **Pioneer Rekordbox** (Export or Performance mode).
2. Drag and drop the generated `.m3u8` file directly onto **Playlists** in the left panel.
3. All tracks load in original order with **Title, Artist, Album, Track#, Disc#, Genre, Year, Label, ISRC**, and **high-res cover art**.

For CDJ/XDJ compatibility details and DJ `config.json` templates, read **[REKORDBOX.md](REKORDBOX.md)**.

---

## 5. Audio Formats & Quality

- **Format (`--codec`)**: Defaults to `flac` (lossless container via FFmpeg, no `-b:a` bitrate capping). Other options: `copy`, `mp3`, `aac`, `fdk_aac`, `ogg`, `opus`, `vorbis`.
- **Quality (`-q`)**: Defaults to `auto` (`320kbps` for Premium, `160kbps` for Free). Options: `lossless` (attempts LOSSLESS with automatic fallback to `very_high`), `very_high`, `high`, `normal`, `auto`.

Example (320k MP3 for older CDJs):
```bash
zotify --codec mp3 -q very_high "SPOTIFY_URL"
```

---

## 6. Smart Caching & Network Resilience (Fork Enhancements)

- **Metadata Cache (`metadata_cache.json`)**: Stored alongside `credentials.json` (`%APPDATA%\Zotify\metadata_cache.json` on Windows). Automatically caches immutable Track, Album, Episode, and Artist Genre responses (including protobuf `gid` bytes) so re-runs skip redundant API calls, while keeping Playlists and Shows live so newly added tracks are always picked up.
- **Network Auto-Reconnect**: If Wi-Fi drops mid-queue, Zotify waits for connectivity to return (`wait_for_internet_connection`) and seamlessly reconnects the Librespot access point (`Zotify.reconnect()`).
- **Rate-Limit Protection**: If Spotify returns `"Failed fetching audio key!"` or `429 Too Many Requests`, configure in `config.json`:
  ```json
  "DOWNLOAD_RATE_LIMITER": "1.0",
  "BULK_WAIT_TIME": "20.0",
  "RETRY_ATTEMPTS": "3",
  "RETRY_DELAY": "5.0",
  "ESCALATING_DELAY": "True"
  ```

---

## 7. Quick Troubleshooting

- **"Your session has been terminated" / Login failed**: Delete `credentials.json` (and `api_credentials.json` if using a Developer App) and re-run Zotify to re-authenticate.
- **Unicode errors in Windows PowerShell/CMD**: Handled automatically by UTF-8 console reconfiguration and `UnicodeEncodeError`-safe output wrapping.
- **Older `.song_archive` with missing full paths**: Run `zotify --update-archive` once to upgrade paths cleanly.
