# Music Video Editor — No Login

A music video editor that runs entirely in the web browser. No login, no
server uploads: every file stays on the user's device.

- **Live demo:** https://okeyfate.com/music-video/
- **Demo video (English subtitles, 1:44):** https://youtu.be/DOMq0TYPtAc
- **Competition:** AWS Amplify Your Ideas — #AWSAmplifyCompetition
- **Category:** Personal expression

## What it does

1. Load MP3/WAV audio, a cover image, and video or image clips.
2. Arrange clips on the video timeline; insert clips between others and the
   right-hand clips shift automatically.
3. Lyrics are extracted automatically in the vocal's own language
   (Korean, English, Dutch, or Japanese), with the current line highlighted
   and centered during playback so it is easy to correct.
4. Add subtitles, 50 equalizer effects, and 30 screen transitions.
5. Render and download MP4 in 16:9 (1920×1080) or 9:16 (1080×1920) at the
   same pixel count and quality.

## Features

- **Privacy first:** files are never uploaded to a server. No backend, no
  database, no API key required.
- **Local rendering:** MP4 rendering directly in the browser, with audio.
- **Manual save:** up to 3 projects saved locally in IndexedDB only when the
  user presses "Save work"; nothing is stored on a server.
- **In-browser AI:** Whisper lyric extraction runs locally; the vocal
  language is detected from the audio itself, not from the interface language.
- **Three languages:** English, Nederlands, and 한국어, chosen on the main
  page. Every feature is identical in all three.
- **Undo/redo, multi-select drag-and-drop, MP3↔WAV conversion,** and
  hover explanations on every menu.

## Technology

Static HTML/CSS/JavaScript (Canvas, Web Audio API, IndexedDB). No build step:
host it as a static site and it works.

## AWS Amplify

Submitted to AWS Amplify Your Ideas. It deploys to AWS Amplify as a static
site with zero build steps (`amplify.yml` included). With no backend,
database, or API traffic, running cost stays within the Amplify free tier.

## Quick start

1. Open the live demo — no login needed.
2. Choose "English".
3. Load an MP3/WAV file and a few clips.
4. Arrange clips, correct the auto-extracted lyrics, add effects.
5. Render and download the MP4.

## License

MIT License. See the `LICENSE` file. Copyright (c) 2026 Seung Won Yang.
