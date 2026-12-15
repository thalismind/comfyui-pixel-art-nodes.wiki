# Enemy tiers

The classic RPG pattern: one monster in green, blue, red, purple and gold (or normal / elite / boss), with optional aura, flames, frost, poison or shadow.

**Node:** Pixel Art Enemy Tiers. Reference: [nodes.md#enemy-tiers](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/docs/nodes.md#enemy-tiers).

![A green slime in five tiers with flames](images/ex-enemy-tiers.png)

## Why no LoRA or prompt

Putting the colour in the prompt ("blue slime") draws a different monster for the same seed. A palette scheme keeps the design but also turns eyes and gems. The node instead **rotates the main hue in OKLab and keeps lightness**, so shape, outline, eyes and the shading ramp stay pixel for pixel. Without a model it is pure image processing.

![Twelve monsters: base, blue tier, and each effect](images/research-tiers.png)

*Twelve monsters: base, the blue tier with an aura, then the aura, flames, frost, poison and shadow effects.*

## Settings

- **`tiers`:** presets (`green`, `blue`, `red`, `purple`, `gold`, `orange`, `teal`, `pink`, `silver`, `shadow`), sets (`classic`, `five`, `normal / elite / boss`, `elements`), or custom OKLab hues (`200:1.0:0.0`).
- **Effects:** drawn procedurally on the empty pixels around the body. Connect `model`, `clip` and the sprite's `prompt` and set `refine` **0.5** to have the model redraw a 4 px ring into real flames, glow, smoke and drips. With refine every effect showed on all 12 test monsters; the model alone, from noise, managed about half. 0.7 is freer and adds stray marks.
- **Crowns or horns close to the body hue** recolour with the body: lower `tolerance` to 25-30.
- **Grey monsters** (skeletons, golems, ghosts) get a light tint with `greys` auto or tint.

## Failure modes

- **Frost stays faint** (a pale rim, a few icicles).
- **Effects need empty pixels:** sprites that fill the canvas leave no room; drips need space below the feet.
- **Tiers near the monster's own colour barely change** (a purple mushroom in purple, a yellow cobra in gold), and dark monsters change little in any tier. Pick other tiers for such a set.
- **Animate after tiering, not before:** apply Enemy Tiers to the base sprite, then animate each tier. Tiering each frame re-measures the hue and makes colours flicker.
- `refine` needs a native Safetensors model and was tested on the Regular model only.
