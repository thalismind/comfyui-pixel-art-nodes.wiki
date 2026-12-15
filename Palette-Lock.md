# Palette lock

Draw the sprite **inside** a palette while it samples, instead of quantising a finished sprite. Shading and outlines stay coherent and flat areas come out cleaner than a plain snap.

**Nodes:** Pixel Art Palette → the `palette` input of Pixel Art Sampler, Region Grid Sampler, Outpaint or Edit. Reference: [example README#palette](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/example_workflows/README.md#palette).

## Settings that worked

| Goal | Mode | Settings |
|---|---|---|
| Lock to a palette (default) | `guide+snap` | `t_max` 0.5, `schedule` ramp, strength 1 |
| Big palettes (NES, Endesga 32) | `guide+snap` | `sprite_colors` 6: each sprite keeps its six most-used entries |
| Palettes with no near-black | `guide+snap` | `outline` 0.2 |
| Game Boy greens, two-colour sets | `guide+snap` | `match` auto (picks tone matching) |
| Just lean toward colours | `guide` | strength 0.3 from `t_max` 0.6, no snap |
| A 2-4 colour scheme (hues only) | `scheme` | strength 0.6, `t_max` 0.6 |
| Quantise afterwards | `snap` | dither 0.08 exists, but dithering rarely helps at 32 px |

![The same 16 prompts in PICO-8: plain, snap, snap with dither, lock, lock with 6 colours, and two stronger pulls](images/research-palette-pico8.png)

*PICO-8, two seeds per prompt. Columns: no palette, snap, snap + dither, **lock (default)**, lock with 6 colours, full pull from t 0.5, ramp from t 0.75. The two right-hand columns start redrawing the subject.*

![The same prompts in the Game Boy palette: plain, snap by colour, snap by tone, lock, and stronger pulls](images/research-palette-gb.png)

*Game Boy: tone matching (light-to-dark) reads far better than nearest colour.*

## Failure modes

- **Pulling earlier or harder redraws the subject.** Starting at t 0.75 or 1, or a flat full-strength pull from 0.5, recolours things: a red dragon turns brown in PICO-8. Keep `t_max` ≤ 0.5 with the ramp.
- **Tone matching spreads every sprite over the whole palette,** so an all-dark subject (a black cat) gets light tones. Use `match` colour for those.
- **Palettes cut from a reference image lose small accents.** A 16-colour cut drops corks, gold hilts and similar few-pixel colours. Raise `max_colors` or pick a curated palette.
- **Skin tones:** a palette with neither a light peach nor a light tan can turn light skin yellow. Endesga 32 keeps skin tones; for [[NPC Crowd]] use `skin_ramp`.
- **`scheme` rarely mixes hues within one sprite:** each pixel goes to its nearest hue.

## Turbo

Works on every Turbo model. On Turbo 2-step the lock acts like a snap; for a visible `guide` lean on 2-step use `t_max` 1.0 and strength 0.5. See [[Turbo Settings]].

## Upgrading from 0.2.x

0.3.0 starts the pull at `t_max` 0.5 with a ramp (it was 0.3 at full strength). Saved workflows keep their `t_max` but get the ramp, so their pull is weaker. For the old behaviour set `schedule` flat and `t_max` 0.3.

Lospec palettes: install [Pixel Art Lospec Palettes](https://github.com/thalismind/comfyui-pixel-art-lospec); its **Pixel Art Lospec Palette** node loads any palette by slug (`sweetie-16`), gives its author credit, and connects its `hex` output to Pixel Art Palette's `custom_hex`.
