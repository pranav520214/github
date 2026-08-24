# Independence Day Web Audio Experience

A responsive, single-page Independence Day-themed audio player built with HTML, CSS, and vanilla JavaScript.

The experience combines a full-screen visual stage with a glass-style playlist player, local clock, playback controls, progress seeking, volume control, lightweight animation, and Hindi patriotic interface text.

## Features

- Responsive single-page layout
- Playlist with previous, next, play, and pause controls
- Seek bar, timestamps, and volume adjustment
- Live local clock using the browser's time
- Animated equaliser and status indicators
- Reduced-motion support
- Hindi patriotic interface messages
- No framework or build step required

## Important accuracy note

The displayed online-viewer value is a **local simulation**, not a real analytics or concurrent-user count. A genuine shared counter would require a backend or realtime database.

## Run locally

Clone or download the repository, then serve the folder with any static web server:

~~~bash
python -m http.server 8000
~~~

Open `http://localhost:8000` in a browser.

The page can also be deployed through a static host such as GitHub Pages or Vercel.

## Structure

~~~text
.
├── index.html
└── assets/
    ├── bg.png
    └── songs/
~~~

The application logic and styling currently live inside `index.html`.

## Technical notes

- The playlist is configured in the `tracks` array inside `index.html`.
- Audio paths are relative to the repository.
- Browser autoplay rules may require the user to press play.
- The simulated viewer counter is intentionally labelled here to avoid presenting generated values as real traffic.

## Media and copyright

Source code and media are separate rights concerns. Audio recordings, artwork, photographs, names, and other third-party assets are **not automatically licensed** merely because they appear in a public repository. Only publish or deploy assets you created, licensed, or otherwise have permission to use. Replace unlicensed media before public promotion.

## Recommended next steps

- [ ] Move CSS and JavaScript into separate files
- [ ] Add accessible focus states and keyboard shortcuts
- [ ] Replace simulated traffic with real analytics—or remove it
- [ ] Optimise images and audio delivery
- [ ] Add screenshots and a deployment link
- [ ] Rename the repository to describe the project
- [ ] Add an explicit source-code licence
