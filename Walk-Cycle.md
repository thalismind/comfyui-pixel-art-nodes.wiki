# Walk cycle

A 4, 6 or 8 frame walk from one sprite: side walks, front and back steps, and a hop for slimes.

**Nodes:** Pixel Art Walk Cycle → Pixel Art Save GIF. With no image connected it draws the sprite from `prompt` and `seed`. Reference: [nodes.md#walk-cycle](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md#walk-cycle).

![A small robot walking to the right](images/ex-walk-cycle.gif)

## How it works, and why

Prompting a stride does not work: pose words ("left leg forward", "mid-stride") with the same seed, leg inpainting with pose words, and img2img under pose prompts all leave the legs where the seed put them. So the node draws the motion as a pixel artist would: it **shears the legs** into contact and passing poses, raises the body 1 px on the passing frames, and only then redraws **the leg pixels alone** lightly (from t 0.35) with attention to the base sprite. Everything above the hips stays exact.

## Settings

| Want | Setting |
|---|---|
| Side walk (default) | `view` auto reads "side view" from the prompt |
| Front or back steps | a standing front/back sprite with visible feet |
| Cats, dogs, horses | `kind` auto detects quadrupeds; both leg pairs move |
| Slimes, blobs | `kind` hop |
| Livelier legs | `method` redraw (side view only; 12 leg candidates, ~12 sprite draws, frames vary more) |
| Plain pixel moves, no model | `repair` 0 |
| Bigger steps | `stride` (0 = a third of the leg height, usually 2-3 px) |

`facing` tells the node which way a side-view sprite faces so the leading leg is drawn on top. Mirror the sheet for the other direction.

## Failure modes

- **Modest motion.** The two contact poses differ mainly in which leg is on top (as in many 32 px games), and arms do not swing.
- **Robes and capes:** the shear swings the hem; a cape or weapon tip touching the ground counts as a foot.
- **"walking" in a front-view prompt** often makes the model draw a three-quarter view. Draw front and back sprites without it, or use [[Turnaround]]'s front and back views as inputs.
- **Sitting animals** or capes to the ground: only the hem, a paw or the tail tip moves.

PyTorch only (the leg redraw uses reference attention).
