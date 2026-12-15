# Doodle and image to sprite

Turn a doodle, a drawing or a cut-out photo into a clean 32×32 sprite (image to image).

**Chain:** Load Image → (Connected Corner Chroma Key, for white paper) → **Pixel Art Image To Sprite Grid** → **Pixel Art Edit** (`mode` sdedit), with the [Doodle LoRA](https://huggingface.co/ThalisAI/solstice-doodle-lora) on the model. Example and node details: [example README#doodle-to-sprite](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/example_workflows/README.md#doodle-to-sprite), [nodes.md#image-to-sprite-grid](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md#image-to-sprite-grid).

![A marker doodle of a mushroom on the 32×32 grid, then the sprite](images/ex-doodle-to-sprite.png)

## Settings that worked

| Input | Regular model | Turbo models |
|---|---|---|
| Rough pen or crayon doodle | Doodle LoRA 0.6, strength 0.7 | Doodle LoRA 0.6, **strength 0.85** |
| Clean flat-colour doodle | no LoRA needed, strength 0.7 | strength 0.85 |
| Uncoloured line art | strength 0.85 (0.7 stays pale) | 0.95 |
| Photo | cut the subject out first, then as a doodle | same |

- **Prompt the subject** ("red mushroom with white spots"). The prompt supplies what the drawing cannot: colours, materials, the view.
- **Lower strength keeps more of the drawing** (0.55 keeps its sketchiness); higher redraws more.
- Image To Sprite Grid's `cells` (default 28) sets how much of the 32 px the subject spans; `alpha_cut` (0.5) sets how much of a cell must be covered to be opaque.

## Failure modes

- **An opaque picture becomes a filled rectangle.** Give the node a transparent PNG, Load Image's MASK, or key the background out with Connected Corner Chroma Key (all corners, tolerance ~30 keeps white details inside the drawing).
- **Photos without a cut-out** turn into a boxed scene.
- **Doodle LoRA at 1.0 on Turbo** below strength 0.85 smears into dark blobs; strengths under 0.8 come out dark and soft. Keep the LoRA at 0.6.
- **Stamps and other framed art** want their own LoRA (the Postage Stamp LoRA) rather than the Doodle LoRA.
- The same workflow can give a different sprite on CPU and on CUDA (different noise).

The command-line `--reference-image` path (strength 0.85, reference until t 0.2) also handles line art well; it is in the model's [techniques cookbook](https://huggingface.co/ThalisAI/solstice-62m-pixel-art/blob/main/docs/techniques.md#picture-or-doodle-to-sprite).
