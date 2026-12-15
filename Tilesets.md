# Tilesets

16-tile corner (Wang) terrain sets from two material names, with the [Tileset LoRA](https://huggingface.co/ThalisAI/solstice-tileset-lora).

**Node:** Pixel Art Tileset Sampler, with the Tileset LoRA (`tileset.safetensors` for d62-1211) on the model. Example: [example README#tileset](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/example_workflows/README.md#tileset).

![Grey cobblestones on green moss: the seamless sheet and its 16 tiles](images/ex-tileset.png)

## Use the Regular model

**Draw tilesets on the Regular model.** On Turbo 20- and 5-step the cobblestones come out mushy with weak mortar lines, in every mode. This is the one recipe where Turbo is clearly worse.

## Modes

| `mode` | What it does | Seams |
|---|---|---|
| `sheet` (default) | samples all tiles together on one wrap-around sheet; each shifted window carries the prompt of the material at its corner | edges match on the sheet; `seam_px` (default 4) makes every edge of the same type share its pixels, so tiles join in any legal map |
| `compose` | makes tile0 (all lower) and tile15 (all upper) wrap, then rebuilds the mixed tiles from their pixels; `tries` (3) retries seeds whose mixed tiles miss | seamless by construction |
| `plain` | draws each tile as the LoRA does | tiles drift from each other |

On unseen materials, plain tiles drifted from each other and showed visible shade jumps at the edges; compose had zero drift and seamless edges. **Prefer `compose` when seams matter most, `sheet` for the most natural transitions, and avoid `plain` for maps.** compose and plain take only the pixel_art solvers and pixel_art_uniform.

![The same materials in compose mode](images/ex-tileset-compose.png)

## Tile numbering

Tile `i` has the **first (upper) material** in the corners of its bits: top-left = 1, top-right = 2, bottom-right = 4, bottom-left = 8. tile0 is all lower material, tile15 all upper, tile5 and tile10 the diagonal saddles. To draw a map, store a material at every tile corner and pick tile `tl + 2·tr + 4·br + 8·bl` for each cell. Tiles 0-15 save as files 1-16. The [[Game-Jam Kit]] manifest stores each tile's corners for you.

## Material tips

- Plain materials with clear texture read best at 32 px: moss, dirt, cobblestones, sand, water, snow, rock, grass.
- Every mode gives the same tiles as the model release's `generate.py --tileset` for the same seed.
