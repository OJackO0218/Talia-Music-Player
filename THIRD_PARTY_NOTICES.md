# Third-Party Notices and Asset Attribution

Talia Music Player's source code (`src/`, `Talia Lyrics Fetch Automated/`,
`tools/`, `tests/`, and `server/`) is licensed under the
**GNU General Public License v3.0 (`GPL-3.0-only`)**. See [LICENSE](LICENSE)
for the full license text and [https://github.com/OJackO0218/Talia-Music-Player](https://github.com/OJackO0218/Talia-Music-Player)
for complete corresponding source code.

Components and assets below carry their own copyright and license terms and are
not relicensed under GPL-3.0 beyond the scope of their original grants.

---

## 1. Original Character Artwork

* **Talia Character Artwork** (`assets/eye_parts/*`, `assets/icons/talia_avatar_icon.png`, `assets/icons/app_icon.ico`, `assets/icons/mouth_overlay_*.png`):
  * **Original Artist**: Dreamoon-Q ([@dreamoon131](https://x.com/dreamoon131) on X / Twitter)
  * **Rigging, Layer Slicing & Modifications**: JackO
  * **Terms**: Used with explicit artist permission for Talia Music Player. Character artwork is **not** dedicated to the public domain or licensed under GPL-3.0 for standalone commercial or third-party redistribution without artist permission.

---

## 2. Bundled Open-Source Fonts (`assets/fonts/`)

The bundled fonts below are licensed under the **SIL Open Font License, Version 1.1** ([assets/fonts/OFL.txt](assets/fonts/OFL.txt)):

* **Rajdhani** (`Rajdhani-Light.ttf`, `Rajdhani-Regular.ttf`, `Rajdhani-Medium.ttf`, `Rajdhani-SemiBold.ttf`, `Rajdhani-Bold.ttf`)
  * Copyright (c) 2014 Indian Type Foundry (`info@indiantypefoundry.com`)
  * Designers: Satya Rajpurohit, Jyotish Sonowal
  * License: SIL Open Font License 1.1 ([http://scripts.sil.org/OFL](http://scripts.sil.org/OFL))

* **Share Tech Mono** (`ShareTechMono-Regular.ttf`)
  * Copyright (c) 2012, Carrois Type Design, Ralph du Carrois (`post@carrois.com`, `www.carrois.com`), with Reserved Font Name `'Share'`
  * License: SIL Open Font License 1.1 ([http://scripts.sil.org/OFL](http://scripts.sil.org/OFL))

---

## 3. Third-Party Python, Qt & Binary Dependencies

| Component | Version | License | Upstream Project |
|---|---|---|---|
| PyQt6 | 6.11.0 | GPL-3.0-only | https://www.riverbankcomputing.com/software/pyqt/ |
| PyQt6-Qt6 (Qt6 runtime) | 6.11.2 | LGPL-3.0 | https://www.riverbankcomputing.com/software/pyqt/ |
| mutagen | 1.48.1 | GPL-2.0-or-later | https://mutagen.readthedocs.io |
| FFmpeg (via static-ffmpeg / gyan.dev) | 8.0.1 | GPL-3.0 (`--enable-gpl --enable-version3`) | https://ffmpeg.org |
| static-ffmpeg | 3.0 | MIT | https://pypi.org/project/static-ffmpeg/ |
| PyInstaller | 6.22.3 | GPL-2.0-or-later (bootloader exception) | https://pyinstaller.org |
| NumPy | 2.5.3 | BSD-3-Clause (and 0BSD / MIT / Zlib / CC0-1.0 components) | https://numpy.org |
| Pillow | 12.3.0 | MIT-CMU | https://python-pillow.org |
| python-sounddevice | 0.5.6 | MIT | https://python-sounddevice.readthedocs.io/ |
| SoundFile | 0.14.0 | BSD-3-Clause | https://github.com/bastibe/python-soundfile |
| SoundCard | 0.4.6 | BSD-3-Clause | https://github.com/bastibe/SoundCard |
| yt-dlp | 2026.10.26 | Unlicense | https://github.com/yt-dlp/yt-dlp |
| syncedlyrics | 1.0.1 | MIT | https://github.com/rtcq/syncedlyrics |
| websockets | >=15.0 (17.1) | BSD-3-Clause | https://github.com/python-websockets/websockets |
| pypresence | >=4.6.0 (4.6.2) | MIT | https://github.com/qwertyquerty/pypresence |
| requests | 2.34.2 | Apache-2.0 | https://requests.readthedocs.io |
| rapidfuzz | 3.14.6 | MIT | https://github.com/rapidfuzz/RapidFuzz |
| beautifulsoup4 | 4.15.0 | MIT | https://www.crummy.com/software/BeautifulSoup/ |
| ws (Node.js relay) | ^8.18.0 | MIT | https://github.com/websockets/ws |

Corresponding source code for FFmpeg and all GPL/LGPL components can be obtained from their respective upstream project sites listed above, and Talia source code is hosted at [https://github.com/OJackO0218/Talia-Music-Player](https://github.com/OJackO0218/Talia-Music-Player).

---

## 4. Trademarks & Third-Party Brand/UI Assets

* **Spotify Name & Icon** (`assets/ui_cyber/spotify_logo.png`): Used solely to identify interoperability with public Spotify playlist URLs. Spotify is a trademark of Spotify AB; Talia is not affiliated with or endorsed by Spotify AB.
* **UI Sound Effects** (`assets/sounds/`): Third-party/inspired UI sound assets retained for local runtime compatibility are not re-licensed under GPL-3.0.
