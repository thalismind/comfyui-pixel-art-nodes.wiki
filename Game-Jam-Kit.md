# Game-jam kit

One theme in, one coherent asset pack out: a hero with a turnaround and idle loop, enemies with tiers, items with inventory slots, a torch, a terrain tileset, UI 9-patches and optionally an NPC crowd, packed into `atlas.png` with a `manifest.json`.

**Nodes:** Pixel Art Game Jam Theme, Idle Set, Asset Pack Add, Asset Pack Export (plus most other nodes in the pack). Example and demo: [example README#game-jam-kit](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/example_workflows/README.md#game-jam-kit). Theme format and manifest: [nodes.md#game-jam-kit](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md#game-jam-kit).

![The haunted forest example set](images/ex-game-jam-kit.png)

## Getting a pack

1. Load the **game-jam-kit** template, or run it headless: `python scripts/game_jam_kit.py run theme.txt --out kits/my-theme --checkpoint teacher.safetensors --lora-dir <folder with tileset.safetensors>` (`--server http://127.0.0.1:8188` queues it on your ComfyUI instead).
2. Edit the theme: `theme`, `seed`, `hero`, 3-4 `enemies`, 8-12 `items`, `tiles: upper / lower`, `torch`, `ui: #rrggbb`, optionally `palette` and `npcs: N`.
3. Open the playable demo (`game-jam-kit/demo/index.html`, no build step) to see the set in a game.

![The playable demo with the desert ruins theme](images/ex-game-jam-demo.png)

## Tips

- **Use the Regular model.** The turnaround, idle and tileset recipes were tuned on it, and tilesets degrade on Turbo.
- **Palette lock** (`palette: PICO-8`, NES, Game Boy, Endesga 32) is applied by the headless script. In ComfyUI, connect a Pixel Art Palette to the samplers yourself: the theme node ignores `palette`.
- **Item style:** the items are one Item Set Sampler batch with `share_blocks` core at 0.5, which gives one drawing style across different objects. The enemies use `share_blocks` off (same seed only), so they stay different creatures.
- **Tier then animate.** The kit tiers each enemy's base sprite, then idle-animates each tier, so every loop keeps one set of colours.

![A desert ruins set: items, enemies with tiers, torches and terrain](images/research-gamejam-desert.png)

## Failure modes

- Side views can be smaller than the front: reroll a view in the Turnaround node.
- Enemies already close to a tier colour barely change in that tier; dark enemies change little in any tier. Change the tiers for such a set.
- Turnaround, idle loops and tilesets are PyTorch only (no ONNX).
