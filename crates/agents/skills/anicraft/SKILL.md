---
name: anicraft
description: Use this skill whenever the user mentions AniCraft (the ArtCraft 2D animation app), or wants to draw, tween, animate or export a 2D animation with it, including its .anicraft documents, the anicraft-cli tool, its MCP server or its control port, and exports to PNG, SVG, GIF, APNG, WebP, MP4/WebM video, sprite sheets, Lottie or an HTML canvas page. Trigger even when the app is not named but the task is 2D vector animation with AniCraft installed.
---

# AniCraft

AniCraft is the 2D animation app of the ArtCraft lineup (installed by the ArtCraft Launcher in
`Program Files\ArtCraft\AniCraft`). Checked against version **0.3.0**. A document has a stage (size and frame
rate), scenes, layers with keyframes, and library symbols.

## How WorkCraft reaches it

- Headless: `anicraft-cli mcp --automation-read-root <workspace> --automation-write-root <workspace>`. The CLI
  refuses to start without both roots.
- Live (the open window): start the app with its control port (`anicraft --control 9878`), then
  `anicraft-cli mcp --bridge 9878` with the same roots. The CLI reads the run's token from `control.json` in the
  AniCraft settings folder itself; nothing else is needed.

## Tools

| Tool | What it does |
| :--- | :--- |
| `anicraft_document` | the open document: stage, scenes, the current scene's layers and keyframes, symbols, selection |
| `anicraft_commands` | the command list (`filter` narrows it by id or label, e.g. "tween", "export") |
| `anicraft_run` | runs one command: `{command, params}` |
| `anicraft_run_script` | runs `steps: [{command, params}]` in order, stops at the first error (earlier steps stay done) |
| `anicraft_render` | one frame of the current scene as a PNG (`frame` 0-based, `scale` default 0.5) |

Everything the app can do is a command. Look ids up with `anicraft_commands` before guessing.

## Useful command ids

- Files: `file.new {width?, height?, fps?}`, `file.new_sample {which?}`, `file.open {path}`,
  `file.save {path?, confirm?}`, `file.save_as {path, confirm?}`, `file.import {path, x?, y?, layer?}` (SVG, PNG,
  JPG, WAV, OGG, MP3).
- Export: `file.export_png {path, frame?, scale?, background?}`, `file.export_svg`, `file.export_gif`,
  `file.export_apng`, `file.export_webp`, `file.export_video {path (.mp4/.webm), from?, to?, ffmpeg?}`,
  `file.export_sprite_sheet`, `file.export_png_sequence {dir}`, `file.export_svg_sequence {dir}`,
  `file.export_lottie`, `file.export_html`.
- Undo a step that went wrong with `edit.undo`.

## Working rules

1. Read `anicraft_document` first; change only what was asked.
2. Commands that would lose work or replace a file need `"confirm": true` in params. Ask the person before
   replacing a file they did not name.
3. Check the result with `anicraft_render` on the frames you changed before exporting.
4. Paths must be inside the workspace roots; write exports there.
5. Video export needs ffmpeg (`ffmpeg` param, `ANICRAFT_FFMPEG`, or on the PATH); say so if it is missing.
