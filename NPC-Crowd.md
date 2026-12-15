# NPC crowd

A town's worth of distinct NPCs from one theme: one drawing style, every NPC a clothed adult, each with a name and its attributes in a JSON manifest.

**Node:** Pixel Art NPC Crowd (→ Asset Pack Add/Export for an atlas). Reference: [nodes.md#npc-crowd](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md#npc-crowd).

![48 market-town NPCs picked from 96](images/ex-npc-crowd.png)

## Why a grammar, not a prompt

A short prompt ("baker, adult woman, standing, front view") gave only about 50 distinct NPCs per 100: the model falls back on its default brown-clad townsperson. Re-rolling seeds does not help much, because long prompts make the seed nearly irrelevant to the design. The node instead builds each prompt from independent attribute lists (profession, outfit, prop, age, build, skin, hair, garment and colour, accessory), draws 2× as many as asked, drops unclean sprites and near-duplicates, and keeps the most different. That gave about **97 usable NPCs per 100**.

## Settings

- **`theme`:** a preset (`market town`, `harbour town`, `castle`, `desert caravan`) or one line per profession: `baker: white apron | a loaf of bread; a rolling pin`. Presets and lines mix.
- **Keep custom lines short.** Grammar prompts run 38-53 tokens and the encoder reads 64; long outfits push the view words out.
- **More of a value:** repeat it in its list (`ages` defaults to `adult, adult, middle-aged, elderly`).
- **A look-alike?** Change an attribute, not the seed.
- **`dedupe`:** auto uses SigLIP image embeddings when the model is available (~0.8 GB), otherwise a silhouette + colour test.

## Palettes and the skin-ramp caveat

With a Pixel Art Palette connected the crowd is drawn palette-locked. **Endesga 32 keeps every skin tone.** A palette reduced from an image (or any palette lacking a light peach and a light tan) can turn light skin **yellow**. Turn on `skin_ramp` for such palettes: it adds the missing colours of a pale-peach-to-deep-brown ramp. Leave it off to keep a chosen palette exact (it would add 3 colours to Endesga 32 and 7 to PICO-8). The manifest notes a palette at risk.

## Failure modes and limits

- **"olive skin"** draws green, orc-like skin on this model; the node uses "light brown skin" instead.
- `cropped` hair is sometimes drawn bald.
- Farthest-point picking favours unusual NPCs: look over the crowd before shipping it.
- The legless-bust check occasionally drops a stubby full figure (cheap at 2× oversampling).
- Front views only. Turbo was not checked by eye for crowds.
- Words for children, undress words and ethnicity words are refused; describe people by skin and hair.

In the [[Game-Jam Kit]], `npcs: 24` in a theme adds a crowd.
