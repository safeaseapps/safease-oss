# Safease — open-source components

Source code of the open-source libraries used by the video player and the MP3 export in **Safease** (Android app by Safease Apps), offered under their licences.

This repository contains **only third-party open-source code** — not the Safease app.

| Library | Version | Licence | Used for | Download |
|---|---|---|---|---|
| FFmpeg | 6.0 | LGPL v3 | Video player engine | Releases → libmpv-v1.1.7 |
| mpv (libmpv) | commit 78d4374 | LGPL v2.1 or later | Video player engine | Releases → libmpv-v1.1.7 |
| GNU FriBidi | 1.0.12 | LGPL v2.1 or later | Subtitles (right-to-left text) | Releases → libmpv-v1.1.7 |
| libmpv-android-video-build (build scripts + patches) | v1.1.7 | MIT | Builds the engine above | Releases → libmpv-v1.1.7 |
| LAME (MP3 encoder) | 3.100 | LGPL v2 or later | MP3 export in Music Editor and Audio converter (used unmodified, as its own replaceable library `libsafease_mp3.so`) | Releases → LAME 3.100 |

Download them from **Releases**. Each release's README.txt explains how the libraries were built.

The full list of open-source components in the app, with their licences, is at https://safeaseapps.github.io/open-source.html and in the app under **Settings › Open-source licences**.

Questions: indusbyte.app@gmail.com
