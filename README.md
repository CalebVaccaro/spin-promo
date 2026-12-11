# Spin Promo

Make a track promo video: your artwork spinning on black, with a clip of your track, exported as an MP4.

**Use it online: https://calebvaccaro.github.io/spin-promo/**

Everything runs in your browser from a single HTML file. Nothing is uploaded, and there's nothing to install.

![Spin Promo with artwork and a track loaded: the spinning record preview on the left, and clip, look and export controls on the right](docs/screenshot.png)

## Use it

1. Open the link above in Brave, Chrome or Safari, or open `index.html` from a copy of this repo.
2. Drop in your artwork (it's cropped to a centered square) and your track (AIFF, WAV, MP3, M4A, FLAC).
3. Click or drag on the waveform to pick where the clip starts, and set its length.
4. Click **Preview clip** to hear it, then **Export MP4**.

## Options

| Setting | What it does |
| --- | --- |
| Format | Square 1080×1080 (SoundCloud / Instagram post), vertical 1080×1920 (Stories / Reels / TikTok), wide 1920×1080 (YouTube) |
| Shape | Circle (record) or square |
| Size | How much of the frame the artwork fills |
| Speed / direction | Rotations per minute, clockwise or counter-clockwise |
| Center hole | Adds a vinyl spindle hole |
| Fade in / out | Fades picture and sound together |

## How export works

The page draws every frame itself and encodes it with WebCodecs (H.264 video, AAC audio at 48 kHz), then writes the MP4 file directly. That makes export faster than real time, and it keeps working if you switch tabs.

Browsers without WebCodecs audio encoding (such as Firefox) fall back to recording the page in real time, which needs the tab kept in front until it finishes.

AIFF files are decoded by the page itself, because Chromium-based browsers can't decode AIFF on their own.
