# Turnaround

One character or object in several views (front, left, right, back, three-quarter) that keep its colours and details. Training-free.

**Node:** Pixel Art Turnaround. Reference: [nodes.md#turnaround](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md#turnaround).

![A knight in silver armour with a red cape in five views](images/ex-turnaround.png)

## How it works

1. The **front** is drawn from `seed` (exactly what the Sampler draws), or comes from your own sprite connected to `front`.
2. Every other view uses the **same seed** with only the view words changed, plus **reference attention** to the front for t ≤ `window_end` (0.6): the pose forms from the prompt first, then the front's colours and details carry in.
3. With `mirror` on, the left side is the right side flipped.

Same seed alone keeps most views but drifts in colour; with the reference, the share of a view's colours found in the front rose from 0.72 to 0.81 while the views still followed the prompt.

## Settings

- **Prompt with `<view>`:** "knight in silver armour with a red cape, holding a sword, <view>".
- **`window_end`:** 0.6 (default) is the sweet spot. 0.7 and above copy the front's pose into every view; 0 turns the reference off.
- **`reroll`:** `back: 1, right: 2` redraws just those views from seed+1 and seed+2. Use it when a view comes out wrong (a "facing right" drawn as a front, a tiny side view). The reference carries colours; it cannot fix the view.
- **`mirror` off** for text or an item that must stay in one hand. Independent left and right draws often look like different characters.

## Failure modes

- **Size is not held between views**; side views can come out smaller.
- **Backs sometimes get a face** copied from the front.
- **Side views can lean toward three-quarter** for some seeds: reroll.
- Don't use Item Set Sampler for turnarounds: sharing attention at every step makes the views identical.
- **Turbo 2-step:** only one step falls inside the window, so it is about the same as same seed only. Turbo 5/10/20 work like Regular.

PyTorch only (no ONNX). The views feed straight into [[Walk Cycle]] (front/back) and the [[Game-Jam Kit]].
