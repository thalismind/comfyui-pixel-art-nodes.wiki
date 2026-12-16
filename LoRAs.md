# LoRAs

A growing set of LoRAs is published for Solstice d62-1211, each in its own repository: styles and materials (frames and Rarity included), characters, holiday LoRAs, tools (Doodle, Portrait, Tileset) and [[Sliders]]. [Browse them on Hugging Face](https://huggingface.co/models?other=base_model:adapter:ThalisAI/solstice-62m-pixel-art); each card gives its trigger and strength range. The [README](https://github.com/thalismind/comfyui-pixel-art-nodes#loras) lists a starter set.

## Basics

- Put the `.safetensors` in `ComfyUI/models/loras/` and add **Pixel Art LoRA** right after **Pixel Art Model**.
- **Put the trigger at the start of the prompt.** Most style LoRAs do nothing without it, which makes them clean on/off switches.
- **A LoRA fits only the release it was trained on.** d62-1211 LoRAs for d62-1211 models; l62-1204 LoRAs for l62-1204. Switching a workflow's release means switching its LoRAs.
- **Stack** by chaining LoRA nodes; branch several LoRA nodes off one model to compare strengths side by side ([LoRA strength example](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/example_workflows/README.md#lora-strength)).
- **No LoRAs on ONNX** models (the graphs are baked).

![One caption and seed per column, a different LoRA per row, each at 1.0](images/loras-overview.png)

## Strength: slider or switch

LoRAs behave in one of two ways as the strength rises:

| Behaviour | Examples | Use |
|---|---|---|
| **Slider**: the effect grows smoothly | Gold, Ice (0.25-1.0), Film | pick any strength |
| **Switch**: little at 0.5, all at 1.0 | Square Frame, Outline, Tarot (about half framed at 0.25) | use ~1.0 |

- **Rarity:** the tiers mix at 0.5; use 0.75 or more.
- **White Outline:** the ring is complete from 0.75.
- **Cyberpunk** at 0.5 keeps the subject's colours with neon trim.
- **Console-era** pack: the 16-colour PC trigger speckles at 1.0; use 0.5-0.75.

## LoRAs on the Turbo models

LoRAs are trained on the Regular model and work unchanged on Turbo 20, 10 and 5-step (and on 2-step for d62-1211). **The effect is as strong as on Regular or stronger**, so lower the strength if it overshoots.

![A ghost-style LoRA on the Regular model and Turbo 20, 10 and 5-step: base and LoRA rows](images/loras-turbo-ghost.png)

*Base and LoRA rows for the Regular model, then Turbo 20, 10 and 5-step (same noise). The LoRA takes on every model; on Turbo it goes wispier.*

In tests, a monochrome LoRA at 1.0 drained more colour on Turbo than on Regular, and a ghost LoRA turned slightly more of the sprite purple. Known Turbo strengths:

| LoRA | Regular | Turbo |
|---|---|---|
| Postage Stamp | 0.75-1.0 | 0.75 (1.0 fades the perforated edge) |
| Doodle | 0.6 | 0.6 (1.0 smears) |
| Light slider | ±1.5 | ≤ +1.25 on 5-step, ≤ +1.0 on 2-step |

## Train your own

The model repository has a LoRA trainer that runs in about two minutes on a recent GPU and fits a 4 GB card: see [Train your own](https://huggingface.co/ThalisAI/solstice-62m-pixel-art#train-your-own). Lessons that carried over between our LoRAs:

- **Choose the step by how much the LoRA changes untriggered prompts, not by validation loss.** Loss kept falling on a long run while the LoRA turned everything into its style.
- **One LoRA per style** beats a combined multi-style LoRA, which mixed the styles up.
- **Caption the subject, not the style:** let the trigger carry the style.

LoRA file format (for other trainers): Safetensors with exact linear module names and `.A`/`.B` or `.lora_A.weight`/`.lora_B.weight` factors; scale = strength × alpha / rank, with a global `alpha` metadata key (default: the rank). See [[Developer Guide]].
