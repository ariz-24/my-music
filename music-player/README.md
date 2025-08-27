# Music Player

A lightweight, standalone HTML/JS music player with a simple Windows 95 style UI. Supports playlists, seeking, volume control, and adding local files at runtime.

## Features
- Play/Pause/Stop, Previous/Next
- Seek bar and time display
- Volume control
- Playlist from `tracklist.js`
- Add local audio files via file picker (no upload)

## Project Structure
```
music-player/
├─ index.html       # UI and player logic
├─ tracklist.js     # List of songs to load into the playlist
└─ songs/           # Place your .mp3 files here
```

## Getting Started
1. Put your MP3 files into the `songs/` folder.
2. Update `tracklist.js` to list those files.
3. Open `index.html` in your browser.

If hosting on GitHub Pages, commit and push, then enable Pages for the repo (branch: `main`, folder: `/root`).

## Development
No build step required. Pure HTML/CSS/JS.

## License
MIT
