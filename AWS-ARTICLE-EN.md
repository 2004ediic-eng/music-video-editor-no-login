# I built a no-login music video editor that never uploads your files

Category: Personal expression

## The problem

I make music videos every week for my YouTube channels. The tools I tried
all had the same friction: create an account, upload my song and clips to
someone else's server, wait for processing, and discover that the free tier
adds a watermark or limits the export. For a solo creator, the upload wait
alone can be longer than the edit. I wanted an editor that opens instantly,
works without an account, and keeps every file on my own computer.

## What I built

Music Video Editor — No Login is a complete music video editor that runs
entirely in the web browser. You load an MP3 or WAV song, a cover image, and
your video or image clips. Clips go onto a video timeline where you can
select many at once, drag them together, insert a clip between two others
and watch the right-hand clips shift over, delete with a popup menu or the
Delete key, and undo or redo any edit. The audio timeline and video
timeline sit together with a designated cursor, front and back range
cursors, and Alt-key zoom from a single frame to thirty minutes.

The feature I care about most is lyrics. When you load a song, the editor
extracts the lyrics automatically with Whisper running locally in the
browser. The vocal language is detected from the audio itself — Korean,
English, Dutch, or Japanese — not from the interface language, and the file
name is shown and used as a hint. During playback the current lyric line is
highlighted and kept centered in the lyrics panel, so I can see exactly
which line to correct. A reference lyric or subtitle file can auto-correct
the spelling.

For the picture, there are 50 equalizer effects with solid, rainbow, and
gradient colors, separate face, border, and glow settings, and the
equalizer can be dragged, resized, rotated, and flipped directly in the
preview, with numeric controls in its panel. Subtitles get the same
treatment. There are 30 screen transitions that can be applied to all
clips, only selected clips, or only the range between the cursors. Rendering
produces an MP4 with sound in 16:9 at 1920×1080 or 9:16 at 1080×1920 — the
same pixel count and the same quality either way, which matters because I
publish both long videos and Shorts. The editor also converts MP3 to WAV
and WAV to MP3, saves up to three projects locally only when I press the
save button, and explains every menu when the mouse rests on it. The whole
interface is available in English, Dutch, and Korean, chosen on the main
page, and every feature is identical in all three languages.

## A key insight from the build

Language detection was the hardest bug. My first approach transcribed the
song in four languages and scored which transcript read most fluently. A
Korean song forced into Dutch produced fluent-sounding Dutch nonsense that
outscored the real Korean transcript, so every interface language extracted
Dutch lyrics. The fix was to stop scoring text and instead ask the Whisper
model itself: compare its language-token probabilities on the loudest
sections of the audio. On my Korean test song, Korean scored 22.6 against
Dutch 13.6, and extraction has been correct since. The lesson: when a model
already knows the answer, read its own probabilities instead of inventing a
heuristic on top of its output.

## A tip for the community

Keep the whole app static if you can. Because this editor is plain HTML,
CSS, and JavaScript with no build step, deploying it on AWS Amplify is just
publishing files. There is no backend to secure, no database to pay for,
and no user data to protect, because nothing ever leaves the visitor's
device.

## What I learned

I learned that browser APIs are far more capable than I expected: local AI
transcription, timeline editing with range cursors, equalizer visualization,
and MP4 rendering all run client-side. I also learned to verify rendered
files like a viewer — an early export played silently in one player because
of a codec choice, and only checking the actual file caught it.

## Running cost

The app is a static site with no backend, database, or API traffic, so it
runs within the AWS Amplify free tier. Expected running cost is $0 at
hackathon scale; the only usage is static hosting bandwidth for a small
HTML, CSS, and JavaScript bundle.

## Links

- Live app: https://okeyfate.com/music-video/
- Demo video: https://youtu.be/DOMq0TYPtAc
- Repository: (public GitHub URL to be added before submission)
