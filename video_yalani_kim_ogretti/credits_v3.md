# Credits — V3 "Belgesel" (v3_belgesel_yatay.mp4)

## Reference footage (provided by the owner)
- `shared/reference/reference_clip.mp4` — scene from Netflix's *3 Body Problem*, supplied by the owner. Used in clip
  slots A/B/C in sync with the locked audio, and muted as B-roll once (KORKU, the San-Ti speaker box, source 22.4–27.6 s).
  Upscaled from 720p to 1080p (Lanczos + light unsharp). The burned-in English subtitles are hidden under the 2.39:1 letterbox bar.

## Stock video — Mixkit (Mixkit Stock Video Free License, https://mixkit.co/license/#videoFree)
| Use in film | Clip | URL |
|---|---|---|
| HOOK: hand writing under the detector scan | Man with insomnia writes with cup of tea | https://mixkit.co/free-stock-video/man-with-insomnia-writes-with-cup-of-tea-16139/ |
| ODUL: the writer | Writing in a brown notebook | https://mixkit.co/free-stock-video/writing-in-a-brown-notebook-22855/ |
| ODUL: award light on / light goes out | Single stage light turning on | https://mixkit.co/free-stock-video/single-stage-light-turning-on-25474/ |
| HOOK / SANTI / FINAL star backgrounds | Stars in space background | https://mixkit.co/free-stock-video/stars-in-space-background-1610/ |
| SANTI / ESIK: galaxy | Milky way in the cosmos | https://mixkit.co/free-stock-video/milky-way-in-the-cosmos-19636/ |
| SANTI: San-Ti civilisation | Impressive space nebula | https://mixkit.co/free-stock-video/impressive-space-nebula-14185/ |
| MASAL: dark forest in fog | Cold and foggy forest landscape view | https://mixkit.co/free-stock-video/cold-and-foggy-forest-landscape-view-47655/ |
| KORKU: eye opening | Green eye pupil dilating | https://mixkit.co/free-stock-video/green-eye-pupil-dilating-48017/ |
| BIZ: our own world | Beautiful satellite shot of planet Earth | https://mixkit.co/free-stock-video/beautiful-satellite-shot-of-planet-earth-45033/ |
| BIZ: data centre | Long server rack hallway | https://mixkit.co/free-stock-video/long-server-rack-hallway-23216/ |
| FINAL: data centre | Bluish data center hallway | https://mixkit.co/free-stock-video/bluish-data-center-hallway-23282/ |
| TESTLER / IRONI: servers | Server lights flickering | https://mixkit.co/free-stock-video/server-lights-flickering-7863/ |
| IRONI: a person writing | Close up of a man writing in a notebook | https://mixkit.co/free-stock-video/close-up-of-a-man-writing-in-a-notebook-46768/ |
| IRONI: "kendi hikâyesi" | Pages of a book moving in the wind | https://mixkit.co/free-stock-video/pages-of-a-book-moving-in-the-wind-25185/ |

Files were fetched from `https://assets.mixkit.co/videos/<id>/<id>-720.mp4` (1080 where available).
All footage is graded to one desaturated look; faces are cropped/out of frame and are not presented as any real person.

## Stock video — Wikimedia Commons
- **"Vicart - loups.webm"** by Damien Vicart (https://vimeo.com/damienvicart), licence **CC BY 3.0**
  (https://creativecommons.org/licenses/by/3.0/). Source: https://commons.wikimedia.org/wiki/File:Vicart_-_loups.webm —
  used in MASAL (the wolf on the rock), cropped from 4K and graded day-for-night.

## Fonts (SIL Open Font License 1.1, from https://github.com/google/fonts)
- **EB Garamond** (variable, roman + italic) — Georg Duffner, Octavio Pardo. Statement cards, title, clip subtitles, keyword emphasis.
- **Inter Tight** (variable) — Rasmus Andersson / The Inter Project Authors. Narration captions, UI labels.
Licence texts: `assets/fonts/OFL_ebgaramond.txt`, `assets/fonts/OFL_intertight.txt`.

## Sound
- Narration and clip dialogue: `shared/base_mix.wav` (owner), used at unity gain, unprocessed.
- Ambient bed and sound design (drones, air, shimmer, sub hits, risers, heartbeat, ticks): synthesised in
  `scripts/audio_bed.py` (numpy/scipy). No downloaded music or SFX.

## Motion graphics
All graphics (detector interface, transparent-mind diagram, training-data visualisation, terminal, evidence cards,
red-hood silhouette, letterbox, progress line) are drawn procedurally in `scripts/graphics.py` / `scripts/film.py`.
No real brands, logos, publications or detector products are depicted.
