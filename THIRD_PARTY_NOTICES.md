# Third-party notices

Kinetika (© 2026 GAMEAU, https://t.me/repos_github) bundles the following open-source components. Their licenses apply to
those components.

| Component | License | Source |
|---|---|---|
| Electron | MIT | https://github.com/electron/electron |
| three.js | MIT | https://github.com/mrdoob/three.js |
| opentype.js | MIT | https://github.com/opentypejs/opentype.js |
| harfbuzzjs (HarfBuzz) | MIT (Old MIT) | https://github.com/harfbuzz/harfbuzzjs |
| whisper.cpp (ggml-org) — speech recognition engine | MIT | https://github.com/ggml-org/whisper.cpp |
| Whisper model weights (OpenAI), ggml conversion — downloaded on first use | MIT | https://huggingface.co/ggerganov/whisper.cpp |
| Russo One (font) | SIL Open Font License 1.1 | https://fonts.google.com/specimen/Russo+One |
| Unbounded (font) | SIL Open Font License 1.1 | https://fonts.google.com/specimen/Unbounded |
| Montserrat (font) | SIL Open Font License 1.1 | https://fonts.google.com/specimen/Montserrat |
| Dela Gothic One (font) | SIL Open Font License 1.1 | https://fonts.google.com/specimen/Dela+Gothic+One |
| Oswald (font) | SIL Open Font License 1.1 | https://fonts.google.com/specimen/Oswald |
| Press Start 2P (font) | SIL Open Font License 1.1 | https://fonts.google.com/specimen/Press+Start+2P |
| Lobster (font) | SIL Open Font License 1.1 | https://fonts.google.com/specimen/Lobster |

Fonts are distributed through the `@fontsource` npm packages.

## Online services used at runtime

- **LRCLIB** (https://lrclib.net) — synced lyrics, queried with the track title,
  artist, album and duration.
- **iTunes Search API** — album artwork fallback, queried with title and artist.
- **Spotify oEmbed / embed pages** — titles, covers and track lists of public
  playlist/album links that the user adds.

Kinetika is not affiliated with, endorsed by or sponsored by Spotify AB.

Text in scripts the bundled fonts don't cover (CJK, Arabic, Hebrew, Indic, Thai, ...) is drawn with fonts that ship with Windows; they are read from C:\Windows\Fonts on the user's PC and are not redistributed.
