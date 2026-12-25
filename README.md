<p align="center">
  <img src="./1798226720513.png" alt="LimeTube icon" width="160">
</p>

# LimeTube

Simple Termux audio downloader powered by `yt-dlp`, `ffmpeg`, and `deno`.

## Setup (Termux)
1. Download `setup.sh` onto your phone (or clone this repo).
2. Run:
   ```bash
   bash setup.sh
   ```
3. Tap **Allow** when Android asks for storage permission.

## Usage
* **Command line:**
  ```bash
  yt-dlp "PASTE_LINK_HERE"
  ```
* **Share menu:** Open a track in YouTube or YouTube Music and tap **Share → Termux**.

Files are saved to `/storage/emulated/0/Music` with embedded metadata and cover art.
