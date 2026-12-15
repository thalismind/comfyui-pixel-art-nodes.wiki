# Architecture

How Solstice 62M works and how the nodes drive it, at the level you need to write or debug a node. The model card's [How it works](https://huggingface.co/ThalisAI/solstice-62m-pixel-art#how-it-works) has the training details.

## The model

![Solstice 62M architecture](images/architecture-d62-1211.png)

- **Pixel space, no VAE.** The model works directly on the sprite: `x` is `[B, 4, 32, 32]`, RGBA in [-1, 1]. A pixel is opaque where alpha > 0.
- **Rectified flow.** `x_t = (1 - t)·x0 + t·noise`, with t = 1 pure noise and t = 0 the sprite. Every release was trained and verified on the uniform grid from 1 to 0.
- **Hourglass transformer** (61.56M parameters, text encoder excluded):
  - a convolutional stem at 32×32 (128 channels);
  - a 16×16 encoder of 4 DiT blocks (2×2 px tokens);
  - an 8×8 core of 8 DiT blocks **run 3 times** per forward, with a learned loop embedding per pass;
  - a 16×16 decoder of 4 DiT blocks **run twice** (d62-1211);
  - 2 small DiT blocks at full 32×32 resolution for outlines and single pixels, then the head.
- **Text conditioning:** frozen T5Gemma-2b (or a Prism stand-in) gives 64 tokens × 2304 with an attention mask, read by cross-attention; the masked mean-pool joins the timestep in the adaptive norms. The prompt template is `pixel art, 32px, <caption>`, and the empty prompt encodes to all zeros (the unconditional input).
- **x0 prediction, velocity interface.** The network predicts the clean sprite; the backend returns the velocity `v = (x_t - x0) / t`, so samplers integrate `dx/dt = v`.
- **Self-conditioning.** The input has 8 channels: the noisy sprite and the previous step's clean estimate `(x - t·v).clamp(-1, 1)` (zeros at the first step).

## The model family

![Distillation: Regular → Guidance 40-step → Turbo 20 → 10 → 5 → 2](images/distillation-d62-1211.png)

| Model | Guidance | Self-conditioning input |
|---|---|---|
| Regular (teacher) | real CFG, applied only for t ≤ 0.75 | used |
| Guidance 40-step, Turbo N-step | guidance scale `w` is a model input; one forward per step | zeros (distilled that way) |

The distilled models were trained only at their own grid points, but off-grid starts (img2img at any strength) work. Methods that need a true unconditional pass (negative prompts, Autoguidance, the Reranker's self-loss) need the Regular model.

## Techniques the nodes build on

| Technique | Used by | Idea |
|---|---|---|
| x0 hooks | Palette, Structure / Symmetry Guide | edit the clean estimate `x - t·v` inside a t window; no extra model calls |
| Reference attention | Turnaround, Walk Cycle repair, Expression Sheet, Item Set Sampler | run a reference sprite (noised on its own path) as an extra batch row; in the 16×16 encoder/decoder self-attention, the other rows also attend to its keys and values |
| DiffEdit masks | Item Mask, Expression Sheet | noise the sprite to t 0.4-0.6 and compare the model's predictions under two prompts; where they differ is the item |
| RePaint inpainting | Inpaint, Outpaint, Enemy Tiers refine | after each step, put the kept pixels back on their own noise path; resample passes blend the seam |
| FlowEdit | Edit `flowedit`, Idle blink | move the sprite by the difference of the target and source prompts' velocities, no inversion |
| MultiDiffusion windows | Region Grid, Outpaint, Tileset sheet | 32×32 windows over a larger canvas, averaged with a taper |
| OKLab colour maths | Recolour, Enemy Tiers, Palette | turn hues or match colours with lightness kept |

## How a node calls the model

1. **Pixel Art Model** returns a `PIXEL_MODEL` spec (family, file path, LoRA list). Nothing is loaded yet.
2. **Pixel Art LoRA** returns a new spec with the adapter appended.
3. **Pixel Art Text Encode** returns a `PIXEL_CONDITION`: `(family, (tokens, mask, pool), (uncond tokens, mask, pool))`.
4. The sampler asks for the spec's **backend**. The first call builds it (Safetensors: the PyTorch model with LoRAs merged into a private copy; ONNX: an ONNX Runtime session) and caches it on the spec, keyed by `core_loops`, `cuda_graph` and device. ComfyUI's node cache keeps the spec, so a new seed or prompt reuses the loaded model.
5. Every backend has one method, `call(x, t, condition, guidance, sc=None) → velocity`, plus `guided`, `self_cond`, `steps` and `sampler`. `pixelart/sampling.py`'s `sample()` integrates with it (Euler or Heun, CFG on the Regular model, self-conditioning, x0 hooks, interrupts and progress previews).
6. The result goes back to ComfyUI as `IMAGE` (BHWC RGBA in 0-1) and `MASK` (1 where transparent).

Code map: [`pixelart/backend.py`](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/pixelart/backend.py) (backends, LoRA merge), [`sampling.py`](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/pixelart/sampling.py), [`solstice.py`](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/pixelart/solstice.py) (the network), [`nodes.py`](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/pixelart/nodes.py) (core nodes and registration), one `*_nodes.py` + logic module per feature (`idle`, `walk`, `turnaround`, `equip`, `tiers`, `gamejam`, ...).
