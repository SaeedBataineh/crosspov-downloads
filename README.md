# CrossPOV downloads

The files [CrossPOV](https://crosspov.com) downloads and updates itself from.
To get the app, use **[crosspov.com](https://crosspov.com)**.

- **Releases named `v…`**: the app (`CrossPOV.exe`) and its installer.
- **The `tools` release**: the separate programs CrossPOV downloads on first
  run. Each file is named after the start of its SHA-256, and the app checks
  the whole fingerprint before using it.

## Source code of the bundled programs

| File | Licence | Source |
|---|---|---|
| `ffmpeg-….exe` | LGPL 2.1 or later | [FFmpeg](https://github.com/FFmpeg/FFmpeg), unmodified, built with [`build-ffmpeg.sh`](build-ffmpeg.sh) (it names the exact version) |
| `obs-slim-….zip`: OBS Studio's engine and plugins | GPL 2.0 or later | [OBS Studio](https://github.com/obsproject/obs-studio), unmodified; the exact version is in the notice inside the zip |
| `obs-slim-….zip`: CrossPOV Recorder | GPL 2.0 or later | [crosspov-recorder](https://github.com/SaeedBataineh/crosspov-recorder) |
| `yt-dlp-….exe` | see its project | [yt-dlp](https://github.com/yt-dlp/yt-dlp), the official build |
