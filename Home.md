# Pixel Art Nodes wiki

Practical notes for [Pixel Art Nodes for ComfyUI](https://github.com/thalismind/comfyui-pixel-art-nodes): which model to pick, the settings that worked for each feature, what goes wrong and how to fix it, and how the pack works inside.

The pack draws native 32×32 transparent sprites with [Solstice 62M](https://huggingface.co/ThalisAI/solstice-62m-pixel-art) (and [Nyx Image 36M](https://huggingface.co/Bhoidy/nyx-image-36m)). No VAE or KSampler is needed.

![A knight in five views, drawn by Pixel Art Turnaround](images/ex-turnaround.png)

## Where things are documented

| You want | Read |
|---|---|
| Install, supported models, encoders | the [README](https://github.com/thalismind/comfyui-pixel-art-nodes#readme) |
| Every node input, output and default | the [node reference (docs/nodes.md)](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md) |
| Ready-made workflows (drag the PNG onto the canvas) | [example_workflows](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/example_workflows/README.md), or ComfyUI's Templates browser |
| Command-line versions of the same techniques | the model's [techniques cookbook](https://huggingface.co/ThalisAI/solstice-62m-pixel-art/blob/main/docs/techniques.md) |
| Recipes, tips, failure modes, internals | this wiki |

## Start here

- [[Getting Started]]: pick a model, an encoder and a first workflow.
- [[Turbo Settings]]: one table of what changes on the Turbo models.
- [[Prompting Tips]]: the caption pattern the model follows best.

## Recipes

| Make | Page |
|---|---|
| Sprites in a fixed palette (PICO-8, Game Boy, your own) | [[Palette Lock]] |
| A sprite from a doodle, drawing or photo | [[Doodle and Image to Sprite]] |
| Idle loops (breathing, blinking, flames, potions) | [[Idle Animation]] |
| Walk cycles | [[Walk Cycle]] |
| Front, side, back and three-quarter views | [[Turnaround]] |
| A face in eight expressions | [[Expression Sheet]] |
| A town's worth of distinct NPCs | [[NPC Crowd]] |
| Weapon swaps, recolours, inventory icons | [[Equipment Swap]] |
| Green / blue / red / gold monster tiers | [[Enemy Tiers]] |
| 16-tile terrain sets | [[Tilesets]] |
| Lighter/darker, warmer/cooler, cuter/scarier, flatter | [[Sliders]] |
| Style LoRAs, also on the Turbo models | [[LoRAs]] |
| A whole game-jam asset pack from one theme | [[Game-Jam Kit]] |
| More sprites like one you like | [[Variations]] |
| 64×64 sprites (experimental, outside ComfyUI) | [[64 px Head]] |

## When something breaks

- [[Troubleshooting]]: errors, old workflows, downloads, ONNX.
- [[Known Limitations]]: what the model and the nodes cannot do yet.

## For developers

- [[Architecture]]: the model and how the nodes call it.
- [[Developer Guide]]: adding a node, metadata, tests and the end-to-end check.

[[Gallery]] collects the example outputs in one place.
