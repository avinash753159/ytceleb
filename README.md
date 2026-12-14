# ytceleb — Celeb Workout production tools

**Start here for new episodes and creative recuts.** Study [Michael Phelps — The Last Stroke (Cinematic Mix)](playbook/EDITING_CRAFT.md) (19:33). Read the [production brief](FINAL_ASSEMBLY_PROMPT.md) and [playbook](playbook/README.md).

Open with a puzzle the viewer can see. Phelps won when he couldn’t see the wall and lost when he could. Build a roughly 20-minute story with ElevenLabs Brian, firsthand voices and a score that rises between lines, drops away at the turning point and returns with a different feeling. Let the evidence set the length. Deliver the finished MP4, upload kit and editable project. Older projects and scripts below are implementation references.

**Before release**, follow the [copyright review](playbook/COPYRIGHT_REVIEW.md). Check the authorized private upload, replace any affected shots or audio and verify the revised film in Studio before Unlisted delivery.

The legacy runner’s Titan voice, fallback speech and generic footage belong to older builds. The cinematic mix requires an editorial pass after assembly. Use the production brief to direct the new cut. See the [new episode prompt](GOAL.md).

## Legacy runner features

| Upgrade | Detail |
|---|---|
| **Portable** | `ROOT` is the project folder (was a hardcoded `D:\...` path). Override with `CELEB_ROOT`. |
| **Auto B-roll classification** | `AUTO_TAGS.py` sends the contact sheets to **Gemini vision** and writes `vision_tags.json` automatically — replacing the old manual `GEN_TAGS2.py` review. Shots are chosen on what's *in* the footage. Degrades to the filename heuristic if no key. |
| **ElevenLabs "Titan" voice** | `make_voiceover()` uses ElevenLabs (deep/bold/powerful Titan) when `config.json` `"tts":"elevenlabs"` and a key is present; chunks long scripts under the API limit; falls back to free edge-tts. |
| **One-command runner** | `RUN.py` drives the whole pipeline non-interactively (for automation / the `/celebvid` skill). |
| **Reuse existing audio** | `--audio <file|YouTube id>` drops in a narration and skips TTS (used for the Ryan Reynolds trial). |

## Legacy runner requirements

- Python 3.10+, `ffmpeg`/`ffprobe` on PATH
- `pip install yt-dlp edge-tts pillow requests google-genai youtube-transcript-api`
- Keys (optional, unlock upgrades):
  - `gemini_key.txt` or `GEMINI_API_KEY` — auto B-roll tagging ([get one](https://aistudio.google.com/apikey))
  - `elevenlabs_key.txt` or `ELEVENLABS_API_KEY` — Titan voice
  - `anthropic_key.txt` or `ANTHROPIC_API_KEY` — Claude-written scripts
  - Pexels key is built in (generic B-roll)

## Legacy runner examples

```bash
# New video, Claude-written script, Titan voice, generic Pexels B-roll
python RUN.py --name "Jason Statham" --gen-transcript --minutes 8 \
    --tts elevenlabs --pexels

# Reuse an existing narration (file or YouTube id) and just re-edit the B-roll
python RUN.py --name "Ryan Reynolds" --coach "Don Saladino" \
    --transcript iJyAcSuuuq8 --audio iJyAcSuuuq8 --pexels
```

Output: `final_video/<SLUG>_FINAL.mp4`.

See **[CELEBVID_CHARTER.md](CELEBVID_CHARTER.md)** for the full operating guide
(the `/celebvid` skill and the `/goal` charter both reference it).

## Pipeline

```
config.json → footage (yt-dlp + Pexels) → INDEX_NEW (scene-detect + contact
sheets) → AUTO_TAGS (Gemini) → GENERATE_FINAL_VIDEO (timeline + text + render)
```

Individual stages (`DOWNLOAD_VIDEOS.py`, `VISION_INDEX.py`, `INDEX_NEW.py`,
`GENERATE_FINAL_VIDEO.py`) still run standalone; `RUN.py` just orchestrates them.

## Previous instructions for older projects

The previous Stallone [brief](https://github.com/avinash753159/ytceleb/blob/8648b8a5618d04b3f18ea837d432fe572c6528f7/FINAL_ASSEMBLY_PROMPT.md) and [cut breakdown](https://github.com/avinash753159/ytceleb/blob/8648b8a5618d04b3f18ea837d432fe572c6528f7/playbook/EDITING_CRAFT.md) are preserved for reference.

The shorter Jordan documentary remains available as an [earlier brief](https://github.com/avinash753159/ytceleb/blob/4feec7c7776ac64f73b1a0480cbfb472d60a0091/FINAL_ASSEMBLY_PROMPT.md) and [cut breakdown](https://github.com/avinash753159/ytceleb/blob/4feec7c7776ac64f73b1a0480cbfb472d60a0091/playbook/EDITING_CRAFT.md).

These links retain the complete earlier text, including technical fixes. The current production brief governs new cuts.

- [FINAL_ASSEMBLY_PROMPT.md](https://github.com/avinash753159/ytceleb/blob/be69395647b298f89812334050192a98a4097f12/FINAL_ASSEMBLY_PROMPT.md)
- [playbook/EDITING_CRAFT.md](https://github.com/avinash753159/ytceleb/blob/be69395647b298f89812334050192a98a4097f12/playbook/EDITING_CRAFT.md)
- [playbook/README.md](https://github.com/avinash753159/ytceleb/blob/be69395647b298f89812334050192a98a4097f12/playbook/README.md)
- [README.md](https://github.com/avinash753159/ytceleb/blob/be69395647b298f89812334050192a98a4097f12/README.md)
- [GOAL.md](https://github.com/avinash753159/ytceleb/blob/be69395647b298f89812334050192a98a4097f12/GOAL.md)
