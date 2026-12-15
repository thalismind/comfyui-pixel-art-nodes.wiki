# Expression sheet

One character in eight facial expressions (or your own list), with hair, outfit and colours kept pixel for pixel. Built for dialogue portraits.

**Node:** Pixel Art Expression Sheet, with the [Portrait LoRA](https://huggingface.co/ThalisAI/solstice-portrait-lora) at 1.0. Reference: [nodes.md#expression-sheet](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md#expression-sheet).

![A red-haired woman's portrait in eight expressions](images/ex-expression-sheet.png)

## Recipe

- **Use a portrait bust.** Prompt in the Portrait LoRA's order: `portrait, <who>, <skin, hair>, <clothing>, <expression>, front view, facing the viewer`.
- **Name the face parts.** The default word table ("angry, frowning, furrowed brows, gritted teeth"; "sad, frowning, teary eyes") made every expression stronger than the bare word. Add your own lines: `winking: winking, one eye closed`.
- **One weak cell?** `reroll` it (`sad: 1`), or try `method` inpaint for that one (more expressive, but the face drifts).
- **Your own sprite:** connect it to `image` and give its caption with `<expression>` where its expression word was.

How it keeps everything else: the face is found with DiffEdit, each expression is drawn from the same seed with reference attention to the neutral sprite, then pasted inside the face mask and snapped to the neutral sprite's colours. Outside the face, 0 pixels change by construction.

## Failure modes

- **Full-body sprites** have a 4-6 px face: happy, sad and scared mostly look alike. A realistic set is neutral, angry, surprised and eyes closed, and only when the face is visible (not under a hood, hat brim or visor).
- **Tears** sometimes come out as a light blob on the cheek.
- **Things outside the face mask** cannot change (hair standing up for scared).
- **Sleepy** is not in the Portrait LoRA's vocabulary; the default words use "eyes closed".

Not yet tested: Turbo models, side and three-quarter busts. PyTorch only.
