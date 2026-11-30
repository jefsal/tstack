---
name: walter-white
description: Cook up a temporary local "lab" page that shows many variants of a visual (animation, glyph set, colors, layout, copy) side by side so the user can pick one. Use when the user says "walter white", asks for a lab, or wants many versions or iterations compared on one page.
---

# Walter White

A lab is a throwaway page with many variants of one thing, side by side, so
the user can see them and pick. The lab is temporary. The pick is what ships.

## Where it lives

- Build in your scratchpad (e.g. `<scratchpad>/<name>-lab/`), never in the
  repo. Do not commit lab files.
- Serve it with one background `python3 -m http.server <port>` from that
  folder and open it in a preview tab. Give the user the `localhost` URL so
  they can open it in their own browser too.
- When the user scraps a lab, stop its server, close its tab, and delete
  the folder.

## Build it

- Reuse the real code. Load the production file and parameterize it per
  variant (swap a constant, pass options). Do not write a second renderer
  that only looks similar.
- First panel: the current version, unmodified, from the default branch
  (`git show origin/main:<path>`). It is the reference. Change only what is
  needed to mount it in its panel.
- Drive the page from one data list of variants (`{ name, ...params }`), so
  adding one is one line.
- Every card: a big red name above the variant (about 30px, `#e00000`),
  plus a small line that spells out its parameters. Short names that say
  what changed, like `$ only dither edges`.
- Same on-screen size for every variant, and the same timing for animated
  ones, so the user compares like with like. Match the site's real colors,
  font and background.
- Responsive grid with no horizontal page scroll down to 320px.
- Mind fonts. A glyph missing from the font falls back to a wider one and
  breaks alignment (Braille, block characters). Bundle or pick a font that
  has it, or drop the variant and say why.

## Iterate

- Go wide on the first pass, about 16-24 variants, including a few ideas
  the user did not ask for.
- Mark the newest batch: a red `NEW` badge in the card's top-right corner
  and a red border. Move the badge to the next batch each round. Put new
  variants next to the ones they riff on.
- Edit the lab in place and reload. Keep the same URL.

## Verify before you hand it over

Load it in a real browser. Confirm every panel renders (and animates, if it
should), the console is clean, there is no horizontal overflow, and the
newest variants look right in a screenshot. Report what you observed, not
what should happen.

## Delegating

If the user asks for a subagent, give it this whole brief: the scratchpad
folder, the files to reuse read-only, no repo edits or commits, no
subagents, verify in a browser, and stop any server it starts. You serve
the lab yourself.

## Shipping the pick

When the user picks a variant, port its exact parameters into the
production code, following the `mockingbird` skill. Prove the port: render
production and the lab panel at the same inputs and show the output is
identical (for an animation, compare frames headlessly). Then ship it the
way the user asked, for example with `full-send` or `full-stop`.
