# Getting started

Install the pack as the [README](https://github.com/thalismind/comfyui-pixel-art-nodes#install) says (ComfyUI Manager: search **Pixel Art Nodes**), restart ComfyUI, then make three choices: a model, a weight format and a text encoder.

## 1. Pick a model type

Every Solstice release has one **Regular** model and several models distilled from it. In **Pixel Art Model** the choice is family → release → weight format → model type. New nodes start on **d62-1211, Turbo 20-step**.

| Model type | Steps (default) | Relative speed | Use it for |
|---|---|---|---|
| Regular | 30 Heun, real CFG 4 | 1× (slowest) | Best quality and prompt binding; tilesets; features that need real CFG (negative prompt, Autoguidance) |
| Guidance 40-step | 40 Euler | ~2.6× | Close to Regular with one model call per step |
| **Turbo 20-step** | 20 Euler | ~5× | **The everyday choice** |
| Turbo 10-step | 10 Euler | ~10× | Fast drafts and big batches for the Reranker |
| Turbo 5-step | 5 Euler | ~20× | Previews; softer detail |
| Turbo 2-step | 2 Euler | ~50× | Bulk previews; weakest at anything that steers the sampler |

Speeds are per sprite at batch 1 against the Regular model (PyTorch, bf16). Turn on the Sampler's `cuda_graph` on CUDA for several times more at batch 1 (same pixels).

Leave `steps` 0, `solver` checkpoint, `scheduler` pixel_art_uniform and `shift` 1: those are the settings each model was trained with. Turbo models take `guidance` as an input (default 4) instead of running CFG.

**Which one, in practice:**

- Start on **Turbo 20-step**. Every recipe in this wiki works on it unless the page says otherwise; some need different strengths ([[Turbo Settings]]).
- Switch to **Regular** for [[Tilesets]] (Turbo tiles go mushy), for the Enemy Tiers `refine` pass and the [[Expression Sheet]] (tuned and tested on Regular), and when you want a negative prompt.
- Use **Turbo 2-step** only for previews: palette guidance, blinks, turnarounds and RF-Inversion edits get only one or two steps to act in.

## 2. Pick a weight format

| Format | Size per model | Notes |
|---|---|---|
| Safetensors fp32 | 236 MB | The reference |
| Safetensors bf16 | ~121 MB | Half the download; on CUDA the same sprites pixel for pixel |
| ONNX fp32 / bf16w / int8 | varies | No PyTorch model needed. bf16 ONNX needs CUDA ONNX Runtime; int8 runs on the CPU |

**ONNX limits:** ONNX graphs are baked, so they take **no LoRAs**, no `core_loops`, no Prompt Blend batches, and no reference-attention nodes (Turnaround, Walk Cycle, Expression Sheet, NPC Crowd, Item Set Sampler). Use Safetensors unless you need ONNX Runtime. See [[Troubleshooting#onnx]].

## 3. Pick a text encoder

Solstice reads prompts with T5Gemma-2b or a small distilled **Solstice Prism** encoder. Load it with **Pixel Art Text Encoder Loader** and connect it to **Pixel Art Text Encode**.

| Loader `encoder` | Download | GPU memory | Sprites vs T5Gemma fp32 |
|---|---|---|---|
| T5Gemma-2b (HF cache; gated: accept the terms and log in) | 11.2 GB | ~4.9 GB bf16, ~2.4 GB with `weight_dtype` fp8 | the reference |
| Solstice T5Gemma-2b fp8 (ungated) | 2.6 GB | 2.4 GB | very close (silhouette overlap ~97%) |
| Solstice Prism 140M | ~0.55 GB | 0.5 GB | closest Prism (sprite overlap 0.905) |
| Solstice Prism 60M | ~0.23 GB | 0.2 GB | smallest; fine on CPUs and small GPUs (0.893) |
| Prism 140M fp8 / 60M fp8 | 140 MB / 60 MB | 0.13 / 0.06 GB | close to their fp32 |

- Turn on `allow_download` the first time for Prism and the fp8 encoders.
- Prism draws the same subject and layout as T5Gemma most of the time; details and palette can differ. Concrete words (colours, materials, directions) carry over best; abstract ones (day vs night) drift more.
![Sixteen captions drawn with T5Gemma-2b in fp32, bf16 and fp8, and Prism 60M](images/encoders-fp8.png)

*The same captions and seeds through T5Gemma-2b fp32, bf16, fp8 converted at load, the fp8 file, and the Prism encoders: fp8 drifts only in small details. The pre-converted fp8 file loads fastest (converting at load is slow).*

- Whole-workflow peak memory, as measured for the examples: about **6 GB** with T5Gemma-2b bf16, **2 GB** with Prism 60M or 140M, 1 GB for Nyx.

## 4. First workflow

1. Open ComfyUI's **Templates** browser → Extensions → comfyui-pixel-art-nodes → **solstice** (or drag `solstice.png` from [example_workflows](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/example_workflows/README.md) onto the canvas).
2. Queue it. Missing weights (⬇ in the picker) download into `ComfyUI/models/pixel_art/` on the first run through `huggingface_hub`, checked against the Hub's size and SHA-256. A `.cache/huggingface` folder appears beside them: that is the Hub library's bookkeeping, and an interrupted download waits there as an `.incomplete` file and resumes on the next run. `HF_TOKEN`, `HF_ENDPOINT` and `HF_HUB_OFFLINE` work as in other Hugging Face tools; for machines without internet see [[Troubleshooting#downloads]].
3. Change the prompt (see [[Prompting Tips]]) and the seed.
4. To scale up for viewing, use nearest-neighbour scaling only. Save Image keeps the alpha channel.

![The golden crown example: one 32×32 sprite](images/ex-solstice.png)

Next: [[Turbo Settings]], then any recipe from [[Home]].
