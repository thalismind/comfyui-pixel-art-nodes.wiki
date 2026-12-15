# Idle animation

A 2-4 frame idle loop from one sprite, with the sprite kept as it is: a 1 px motion drawn the way pixel artists do it, plus a model redraw only where something should move. No training involved.

**Nodes:** Pixel Art Idle Animation → Pixel Art Save GIF (or Atlas). For many sprites, Pixel Art Idle Set. Reference: [nodes.md#idle-animation](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md#idle-animation).

![A black cat idle loop](images/ex-idle-animation.gif)

## Which mode for what

| Subject | `mode` (`auto` picks it from the prompt) | What moves |
|---|---|---|
| Characters, animals, robots, slimes | `body` | upper body 1 px down, then a blink |
| Ghosts, fairies, flying things | `float` | whole sprite 1 px up, then a blink |
| Torches, candles, campfires | `flame` | only the flame pixels, redrawn each frame |
| Potions, bottles | `liquid` | the interior, redrawn "bubbling" |
| Plants, trees | `sway` | the top 60% shifts 1 px left and right |

## Tips

- **Give the prompt the sprite was drawn with.** The blink edits toward the same prompt with closed eyes.
- **Keep `palette_lock` on.** It snaps every frame to the base sprite's colours and stops flicker.
- **Robots:** try `blink_prompt` with "dim eyes"; "closed eyes" can grey out a whole visor.
- **Small candle flames** barely flicker: try `flame_strength` 0.8.
- **Your own moving part:** connect `motion_mask` (1 where pixels may change) for `flame` and `liquid`.
- `accent_prompt` adds a second pulse on frames 2-3 (a glowing staff tip).

## Failure modes

- **Whole-sprite re-noise shimmers.** That is why the node redraws only the masked part; don't widen the mask to the whole sprite.
- **Helmets without visible eyes** blink a visor pixel or nothing.
- **No silhouette changes** (squash-and-stretch, wing flaps) come from the model at these strengths.
- **Turbo blinks:** on Guidance and Turbo models the blink runs at guidance 8 and closes eyes it left open by hand (`blink_guidance` and `blink_check` auto). Ghosts sometimes gain a small open mouth: lower `blink_guidance` to 4 or set a `blink_prompt`. **Turbo 2-step** often only dims the eyes: use 5-step or more for blinking sprites. See [[Turbo Settings]].

Native Safetensors only (no ONNX).
