# Credits — V2 "SİNYAL"

## Reference clip (provided by the owner, not redistributed separately)
- `shared/reference/reference_clip.mp4` — *3 Body Problem* (Netflix) scene, used in clip slots A/B/C exactly as placed in `timeline.json`. Its outro after 82.6 s is never used.

## Stock footage — Mixkit (Mixkit Stock Video Free License, https://mixkit.co/license/#videoFree — free for commercial and non-commercial use, no attribution required)
All are used only as heavily graded, desaturated, darkened background texture (cropped to 9:16, grayscale, tinted grey-green).

| Use in film | Mixkit page | File |
|---|---|---|
| SANTI opening (negative radio telescope) | https://mixkit.co/free-stock-video/rotating-radio-telescope-in-the-wood-2500/ | https://assets.mixkit.co/videos/2500/2500-1080.mp4 |
| SANTI / clip windows / KORKU A / ESIK (starfield) | https://mixkit.co/free-stock-video/stars-in-space-background-1610/ | https://assets.mixkit.co/videos/1610/1610-1080.mp4 |
| KORKU B (star trails + antenna mast) | https://mixkit.co/free-stock-video/time-lapse-of-the-stars-in-the-sky-14428/ | https://assets.mixkit.co/videos/14428/14428-720.mp4 |
| BIZ (server hallway) | https://mixkit.co/free-stock-video/long-server-rack-hallway-23216/ | https://assets.mixkit.co/videos/23216/23216-720.mp4 |
| TESTLER (server lights) | https://mixkit.co/free-stock-video/server-lights-flickering-7863/ | https://assets.mixkit.co/videos/7863/7863-720.mp4 |
| IRONI (server rack, very dim) | https://mixkit.co/free-stock-video/slow-shot-of-a-server-room-7892/ | https://assets.mixkit.co/videos/7892/7892-720.mp4 |
| HOOK question / ODUL / MASAL (dust on black) | https://mixkit.co/free-stock-video/dust-floating-on-black-background-47285/ | https://assets.mixkit.co/videos/47285/47285-720.mp4 |
| HOOK detector / FINAL (particles, very dim) | https://mixkit.co/free-stock-video/white-particles-moving-on-black-background-4407/ | https://assets.mixkit.co/videos/4407/4407-1080.mp4 |

Downloaded but not used in the final cut: Mixkit 2648, 23215, 19215 (same licence).

## Fonts — SIL Open Font License 1.1 (downloaded from https://github.com/google/fonts)
- IBM Plex Mono (Light/Regular/Medium/SemiBold/Bold) — https://github.com/google/fonts/tree/main/ofl/ibmplexmono — licence text in `fonts/OFL_ibmplexmono.txt`
- Barlow Condensed (Light…ExtraBold) — https://github.com/google/fonts/tree/main/ofl/barlowcondensed — licence text in `fonts/OFL_barlowcondensed.txt`

## Sound
- No downloaded music or SFX. The whole bed (drones, sub hits, risers, glitch bursts, data ticks, heartbeat, ending tone) is synthesized in `scripts/bed.py` with numpy/scipy.
- Narration and clip dialogue: `shared/base_mix.wav` (owner), used at unity gain, untouched.

## Graphics
- All interface graphics, silhouettes, the three-body figure-eight orbit (numerically integrated Chenciner–Montgomery solution), network, wolf/bonnet line art and stamps are drawn programmatically in `scripts/`. No logos, no real brands, no real people.
