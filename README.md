# My Notes

A free, Notability-style handwriting notes app for iPad and Apple Pencil.
It runs in Safari as an installable web app (PWA): no App Store, no subscription, no server.
Your notes never leave your device.

**Open the app:** https://danagel14.github.io/mynotes/

## Features

- **Handwriting:** pressure-sensitive pen, highlighter, stroke eraser, and a lasso to move, duplicate, recolor or delete ink
- **Palm rejection:** the Pencil writes and your finger scrolls. An optional finger-writing mode works with one finger to write and two to scroll.
- **Paper:** lined, grid, dotted or blank pages, plus pinch to zoom
- **PDF annotation:** import lecture slides or worksheets and write on top of them
- **Courses:** organize notebooks into color-coded folders and search them by title
- **Synced audio recording:** tap any word on the page to jump to the moment in the recording when it was written. During playback, ink that hasn't been written yet appears faded.
- **Export:** save any notebook as a PDF
- **Backup and restore:** export all notebooks, PDFs and recordings to a single file to keep or move to another device
- **Offline:** works without internet after the first visit
- **Undo and redo**, plus a Hebrew right-to-left interface

## Install on iPad

1. Open https://danagel14.github.io/mynotes/ in **Safari**.
2. Tap the **Share** button, then **Add to Home Screen**.
3. From then on, always launch it from the Home Screen icon.

> **Important:** iOS may clear the storage of a website that hasn't been used for 7 days.
> Apps added to the Home Screen are exempt, so always open the app from its icon.
> Make a backup from time to time with the backup button in the library.

## Privacy

Everything is stored locally in the browser's IndexedDB on your device.
Nothing is uploaded anywhere, and the app makes no network requests besides loading its own files.
Microphone access is used only while you are recording.

## Tech

- Plain HTML, CSS and JavaScript in a single `index.html`, with no build step
- Pointer Events with Apple Pencil pressure, drawn on `<canvas>`
- [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 for rendering PDFs
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 for PDF export
- `MediaRecorder` for audio, with each stroke timestamped against the active recording
- A service worker (`sw.js`) caches the app for offline use

```
index.html        the whole app
sw.js             offline cache
manifest.json     install metadata (name, icons, colors)
icon-*.png        app icons
vendor/           PDF.js and jsPDF
```

## Updating

Replace the files in this repository with the new versions.
The installed app picks up the update the next time it is opened online. You may need to open it twice.
Updating does not affect your saved notes.

## Known limitations

- Recording stops if you switch apps or lock the screen, so keep the app open during a lecture.
- Notes live on one device. To move them, use backup and restore.
- Text boxes and shapes are not supported yet.
