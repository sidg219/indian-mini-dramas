# Indian Mini Dramas

An adapted VideoExpress workflow for short dramas up to two minutes, suitable for comedy, teaching, explainers, social situations and family storytelling. Upload reference images when you want consistent characters, or start a new cast. You can also define a recurring series so characters and their Indian-accented English voices are reused across episodes.

Every request produces one detailed Markdown packet with sequential scene-by-scene image prompts followed by the matching image-to-multishot VideoExpress prompts for manual production.

## Defaults

- Runtime: 30 seconds to 2 minutes
- Format: 9:16 by default; 16:9 when requested
- Style: realistic, 2D, 3D, claymation or another requested style
- Voices: stable Indian-accented English voices
- Output: full script, character/series locks, image prompts, paired VideoExpress prompts, sources or teaching notes, and edit checklist

## Series continuity

Use stable character IDs and series IDs. The voice registry records each recurring character's voice name/ID, accent, pitch, pace, energy and pronunciation notes. Reuse the same voice on later episodes unless the user explicitly changes it.

## Getting started

Open SYSTEM_PROMPT.md in a browser-capable assistant, then provide your topic or story, style, optional reference images, intended use, length and whether this belongs to an existing series.

## Files

| File | Purpose |
|---|---|
| SYSTEM_PROMPT.md | Full production instructions |
| SYSTEM_PROMPT_COMPACT.md | Compact assistant instructions |
| PLAYBOOK.md | Detailed workflow foundation |
| VOICE_REGISTRY.md | Persistent character and voice records |
| SERIES_REGISTRY.md | Persistent series and cast records |
| templates/episode-output.md | Required Markdown output format |

Adapted from [Realistic Mini Dramas](https://github.com/ai-playbooks/realistic-mini-dramas).
