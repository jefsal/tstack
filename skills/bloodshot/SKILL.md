---
name: bloodshot
description: Make films in code with Bloodshot, the film studio written in Blood, with a recipe for narrated explainer videos. Use when the user says "bloodshot", wants a video, animation, motion graphic, or 3D shot made with Bloodshot, or asks to change a Bloodshot film.
---

# Bloodshot

A film is one Blood file that draws any frame from its time. This skill covers
setup, narrated explainers, and the traps. The engine's own guide covers the
rest. Read it first: `~/repos/bloodshot/skills/bloodshot/SKILL.md`. It links a
reference for each job (graphics, sound, camera, 3D, QA).

## Setup

Films build inside a checkout. The global `bloodshot` command only views,
measures, and edits media.

```bash
git clone https://github.com/anomalyco/bloodshot ~/repos/bloodshot
cd ~/repos/bloodshot
./scripts/bloodshot setup                 # pins its own Blood in .toolchain/
./scripts/bloodshot verify copper_relay   # expect CLEAN
```

Setup leaves any Blood in `~/.blood` alone. Do not upgrade that one for
Bloodshot. On Linux, building films also needs the packages in
`docs/setup.md`. Check for them before you promise a render.

On Ubuntu 24.04, apt's clang (18) and FFmpeg (6) are too old. Use `clang-20`,
and unpack FFmpeg 8.1 and wgpu-native 29 under `~/.local/opt`. Blood does not
pass `CPATH` to clang, so point `BLOOD_CC` at a wrapper that adds the `-I`, `-L`
and `-rpath` flags. If `~/.local/share/bloodshot/env.sh` exists, this is already
done: source it before any `./scripts/bloodshot` command. A render near 1 fps
means the GPU is not in use. Check that the user can open
`/dev/dri/renderD128` (the `render` group).

Global command: `brew install anomalyco/tap/bloodshot`, or
`curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install | sh`.

## Narrated explainers

Worked example: [effect_machine.blood](examples/effect_machine.blood) and its
[script](examples/effect_machine.txt), a 4-minute film.

1. **Pick one picture.** Find one object that can carry the whole idea, and
   change it as the story moves. The example draws every function as a machine
   with labelled ports.
2. **Check the facts.** Compile and run any code you will show. Type-check it
   if the film talks about types.
3. **Write the script.** One spoken sentence or two per line, one visual change
   per line. Spell out what a voice misreads (`I.D.`, `yield star`).
4. **Record it.** Make one WAV per line (`v00.wav`, `v01.wav`, ...) with any
   text-to-speech tool. If the `morph-explainer` skill is installed, its
   `scripts/narrate.py --batch` does this offline.
5. **Time picture from sound.** Read the WAVs when the scene is built, and store
   each line's start time. Place every move as "N ms after line i", so a
   re-recorded line moves its visuals too. Add a `Seq.beat` per line.
6. **Look before you render.** `beats` renders a still at the start and middle
   of every line:

   ```bash
   ./scripts/bloodshot verify <film>
   ./scripts/bloodshot beats <film> target/<film>_beats
   ./scripts/bloodshot sheet --in target/<film>_beats --cols 4 --tile-w 640 --out target/sheet.png
   ```

   Read the sheet, then a few stills at full size. Fix and repeat until
   `verify` says `CLEAN`. Fix the scene, never the thresholds.
7. **Render, then shrink.** `./scripts/bloodshot render <film>` writes a very
   large file. Deliver a copy:

   ```bash
   ffmpeg -i target/<film>.mp4 -c:v libx264 -crf 20 -pix_fmt yuv420p -c:a copy -movflags +faststart out.mp4
   ```

8. **Check the result.** Look at frames in the middle of the big moves. Run
   `./scripts/bloodshot qa` for flashes and loudness. Say what you did not watch
   or hear.

Films go in `src/examples/flagship/<name>.blood`. `target/` is disposable, so
keep the source, script, and voice files somewhere else too, next to the video.
Do not commit a personal film to the Bloodshot repo.

## Traps

- **Folder names:** `target/<film>` is the compiled film. Do not make a folder
  with that name. Use `target/<film>_audio`.
- **Monospace runs:** `exact_advance` measured SF Mono too narrow, and coloured
  runs of code overlapped. Use its true advance, `0.6182 * size`. Other fonts
  need their own number.
- **Camera:** pan over text, but do not zoom. Zooming steps type through font
  sizes (`text_size_step`). Finish a pan before new text appears.
- **Pops:** fade anything that appears or leaves over several frames. Do not
  switch text with an `if`. Cross-fade it.
- **Text on a fading fill:** hold it at 0.84 alpha or less until the fill is
  opaque, or `verify` reports low contrast.
- **Tints:** `mix_color` blends in linear light, so a little goes far. A dark
  label plate needs about 0.035 of its colour.
- **Blood:** a function cannot be aliased with `let f = some.function`. Wrap it
  in a small `priv fn`.
- **Audio QA:** `hf_floor_steps` can fail on speech that starts from silence.
  Check that each step lines up with a voice or effect before you ignore it.
