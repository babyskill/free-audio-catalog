# Free Audio Catalog for Video Production

An online catalog of free sound-effect and music sources for short-form video
production, built for AI agents and editors who cannot access any local
machine. Everything here is reachable over public HTTPS.

## How to use

1. Read [`catalog.json`](catalog.json). Each source carries its license,
   whether commercial use is allowed, whether attribution is required, and
   a `redistribute_files` flag.
2. **CC0 sources** (`redistribute_files: true`) may be downloaded, bundled,
   and re-hosted freely. The Kenney CC0 packs are mirrored under
   [`cc0/kenney/`](cc0/kenney/) with their original `License.txt`.
3. **Royalty-free sources** (`redistribute_files: false` — Mixkit, Pixabay,
   Sonniss, 99Sounds, ZapSplat, EditAtlas) must be downloaded by each user
   directly from the original source. Do not re-host or repackage their
   files; this catalog only links to them.
4. **Platform libraries** (TikTok Commercial Music Library, Meta Sound
   Collection, YouTube Audio Library) are licensed only inside their own
   platform. A video posted to multiple platforms must be built with
   cross-platform sources instead.

## Curated music picks

[`MUSIC.md`](MUSIC.md) lists 52 background-music picks by mood (meditation,
happy/ukulele, corporate, tension, warm) from Mixkit and Pixabay, checked
2026-12-18; Pixabay picks showed no Content ID shield at check time. The same
picks are in `catalog.json` under `music_picks` for agents.

## Generated music & jingles (ACE-Step v1)

[`generated/ace-step-v1/`](generated/ace-step-v1/) hosts 144 instrumental
tracks generated locally with ACE-Step 1.5 Turbo (MIT weights): 96
background-music loops (30 s) and 48 jingles/stingers, each with prompt,
Vietnamese + English tags, seed and a direct download URL in
[`catalog-ace-step-v1.json`](generated/ace-step-v1/catalog-ace-step-v1.json).
Commercial use of the output relies on the model publisher's statement;
see the folder README for the exact license note before a major release.

## Rules that keep a channel safe

- Never use CC BY-NC material, BBC RemArc sounds, or unlicensed meme/movie
  audio in monetized, sponsored, client, or app content.
- For every file used, record in the project's `ASSETS.md`: title, source,
  original page URL, license, download date, and attribution text if the
  license requires one.
- Pixabay: avoid tracks marked with the Content ID shield for YouTube;
  keep the download link and license certificate when available. No bulk
  scraping.
- EditAtlas sounds come with no licence grant or rights warranty from
  EditAtlas; do not rely on them as the sole source for ads or client work.

## Sources at a glance

| Source | Kind | License | Commercial | Attribution | Re-host files |
|---|---|---|---|---|---|
| Kenney | SFX, jingles | CC0 | Yes | No | Yes |
| Openverse (filter `license=cc0`) | SFX, ambience, foley, music | CC0 / CC BY per file | CC0/CC BY only | CC BY only | CC0 only |
| OpenGameArt (filter CC0) | SFX, music | Per asset | Yes | No for CC0 | CC0 only |
| Mixkit | SFX, music | Mixkit Free License | Yes | No | No |
| Pixabay | SFX, music | Pixabay Content License | Yes | No | No |
| Sonniss GameAudioGDC | SFX, ambience, cinematic | Royalty-free | Yes | No | No |
| 99Sounds | SFX, ambience, loops | Royalty-free | Yes | No | No |
| EditAtlas | SFX | No licence grant | Own videos, rights not guaranteed | No | No |
| ZapSplat (free Basic) | SFX, music | Standard License | Yes | **Yes** | No |
| TikTok / Meta / YouTube libraries | Music, SFX | Platform-scoped | In-platform only | Varies | No |

Licenses checked 2026-12-18 against each source's own license page.
Licenses change; re-check the source page before a major release.

## License of this repository

The catalog text and structure are dedicated to the public domain (CC0).
Audio files under `cc0/` keep their original CC0 dedication from their
creators (Kenney). No other audio files are hosted here.
