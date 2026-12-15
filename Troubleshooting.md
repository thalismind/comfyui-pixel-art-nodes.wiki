# Troubleshooting

## Old workflows

### "Value 0.0 smaller than min of 0.1" (shift), or settings in the wrong boxes

0.2.0 added a `shift` input to Pixel Art Sampler, Region Grid Sampler and Tileset Sampler, between `scheduler` and `cuda_graph`. ComfyUI stores widget values by position, so a workflow saved with **0.1.x** loaded its `cuda_graph` flag into `shift` and every later value one slot early: ComfyUI then rejected `shift`, and `batch_size` could land on `core_loops`.

- **0.3.0 fixes this on load:** the pack inserts the default `shift` (1.0) before such a graph is configured, and the shipped example workflows were re-saved with it.
- **On 0.2.x:** set `shift` to 1 by hand and check `cuda_graph`, `core_loops` and `batch_size` on each sampler, then save the workflow again.

### My palette looks weaker after updating

0.3.0's palette lock starts at `t_max` 0.5 with a ramp. Saved workflows keep their `t_max` but get the ramp. For the old pull set `schedule` flat and `t_max` 0.3. See [[Palette Lock]].

### "Pixel Art Lospec Palette" is missing

In 0.3.1 the Lospec node moved to its own pack, [Pixel Art Lospec Palettes](https://github.com/thalismind/comfyui-pixel-art-lospec), so the main pack makes no network requests of its own for palettes. Install that pack (ComfyUI Manager: search **Pixel Art Lospec Palettes**) and workflows saved with the node load again; palettes it cached are reused. Or paste the palette's `#rrggbb` list into Pixel Art Palette's `custom_hex`. See [[Palette Lock]].

### A LoRA does nothing, or the error says it is incompatible

A LoRA fits only the release it was trained on. Check that **Pixel Art Model** is on the same release as the LoRA (d62-1211 LoRAs on d62-1211 models), that the trigger is in the prompt, and that the model is Safetensors, not ONNX.

## Downloads

- **⬇ in the model picker** means the file will download on first use into `ComfyUI/models/pixel_art/`, with progress on the node. Since 0.3.1 downloads go through `huggingface_hub` from pinned revisions and are checked against the Hub's size and SHA-256. Files already in place are used without a network call.
- **The `.cache/huggingface` folder** beside the downloaded files is the Hub library's bookkeeping. Leave it; deleting it is harmless once every download has finished.
- **Interrupted downloads resume.** Interrupt cancels a download; the partial file stays in `.cache/huggingface/download/` as `<name>.incomplete` (not `.part`) and the next run continues from it. To start over, delete that `.incomplete` file.
- **"SHA-256 mismatch" / "Incomplete download":** the pack deletes the bad file; run again (a proxy or a full disk is the usual cause).
- **Slow or no progress bar:** byte progress and Interrupt during a transfer need `huggingface_hub` 1.1 or later; older versions download with progress at the start and end only.
- **Environment variables** work as in other Hugging Face tools: `HF_TOKEN` (a token, for rate limits or a private mirror), `HF_ENDPOINT` (a mirror), `HF_HOME` and `HF_HUB_OFFLINE=1` (no network: missing files raise an error naming the folder to fill).
- **Offline machines:** copy the `pytorch/...` or `onnx/...` file from the [model repo](https://huggingface.co/ThalisAI/solstice-62m-pixel-art) into `ComfyUI/models/pixel_art/`, keeping its relative path; for Prism, copy the repo's files into `ComfyUI/models/text_encoders/<repo name>/`.
- **T5Gemma-2b is gated.** Accept its terms on Hugging Face and log in, or pick `Solstice T5Gemma-2b fp8` or a Prism encoder (ungated) with `allow_download` on.
- **"Encoder family does not match":** Solstice needs T5Gemma-2b or Prism; Nyx needs SigLIP. Load the encoder for the same family as the model.

## ONNX

- Install **one** of `onnxruntime` (CPU) or `onnxruntime-gpu` (CUDA), version **1.18 or newer** (the exports are ONNX IR version 10).
- **bf16 ONNX needs CUDA ONNX Runtime.** On the CPU choose fp32, int8_dynamic, or bf16w (bf16 weights, fp32 compute).
- **int8_dynamic runs on the CPU** even on a CUDA machine.
- **Keep the release/variant/precision.onnx folder names** (`onnx/d62-1211/student-20-step/fp32.onnx`): the loader reads the steps and solver from them.
- **Not supported:** Nyx ONNX, LoRAs on ONNX, `core_loops` and `cuda_graph` on ONNX, Prompt Blend batches, and the reference-attention nodes (Turnaround, Walk Cycle, Expression Sheet, NPC Crowd, Item Set Sampler). Turbo ONNX files have no input for a reference picture.
- Older s80-1201 ONNX exports cover Regular and Turbo 5/10-step only.

## Errors from settings

| Message | Fix |
|---|---|
| cuda_graph needs a CUDA device | turn `cuda_graph` off on CPU machines |
| cuda_graph applies to native safetensors | turn it off for ONNX |
| core_loops applies to Solstice / ONNX graphs bake in the loop count | set `core_loops` 0 |
| Pixel Art Autoguidance needs the Regular (teacher) model | Autoguidance needs real CFG: use the Regular model |
| batch_size draws one prompt several times; use 1 with a batched condition | Prompt Blend already makes a batch |

## Results differ from the example images

- **CPU and CUDA draw different noise for the same seed**, so a workflow gives different sprites on each.
- Different GPUs and PyTorch builds can shift a few pixels. Steps that pick from many candidates (the NPC Crowd keeps 48 of 96) can then keep a different set.
- `steps` 0, `solver` checkpoint, `scheduler` pixel_art_uniform and `shift` 1 reproduce the trained settings. Comfy's `simple` scheduler matches the uniform grid only when the step count divides 1000.

## Memory

- Most of the memory is the text encoder: T5Gemma-2b in bf16 is about 4.9 GB. Use `weight_dtype` fp8 (~2.4 GB), the pre-converted fp8 encoder (loads fastest), or Prism (0.06-0.5 GB). See [[Getting Started]].
- The Sampler keeps the model loaded between runs; **Unload models** or **Free model and node cache** releases it, along with the Reranker's and NPC Crowd's SigLIP models.
- Autoguidance keeps a second model copy (about +55% time).
