# Sliders

Slider LoRAs move one attribute with the LoRA strength. There is no trigger word: the strength is the control, and **strength 0 is the base model pixel for pixel**. Load them with **Pixel Art LoRA**, which takes strengths from -8 to 8.

| Slider | Negative end | Positive end | Range |
|---|---|---|---|
| [Light](https://huggingface.co/ThalisAI/solstice-light-slider) | darker, night or shadow | lighter, sunlit | -1.5 to +1.5 |
| [Warm](https://huggingface.co/ThalisAI/solstice-warm-slider) | cool, bluish light | warm, golden light | -1.5 to +1.5 |
| [Scary](https://huggingface.co/ThalisAI/solstice-scary-slider) | cute: round, pastel, big eyes | scary: dark, glowing eyes, fangs | -1.5 to +1.5 |
| [Flatten](https://huggingface.co/ThalisAI/solstice-flatten-slider) | more shading and contrast (the weaker side) | flat colour fills, outlines kept | **0 to +1** for flattening; -1.25 to +1.25 tested |

- **±1 is the trained end; ±0.5 is a clean halfway version.** ±1.5 is stronger and starts to change the drawing (about 10% of the silhouette).
- **Light and Warm are close to linear and symmetric**, and each moves only its attribute (Warm does not lighten; Light barely warms).
- **Scary works best on creatures.** Objects get a face at the cute end and teeth or glowing eyes at the scary end.
- **Flatten is strongest on the flat side:** +1 drops about 58 distinct colours per sprite. Negative strengths add shades and contrast and hold up to -1.25; at -1.5 shapes melt (a chair loses its legs).
- **Stack sliders** with several LoRA nodes; each is an independent strength.
- Keep the seed fixed to see one sprite move along the slider.

![Light slider from -1.5 to +1.5 on eight subjects](images/slider-light.png)

![Scary slider from -1.5 (cute) to +1.5 (scary)](images/research-scary.png)

![Flatten slider from 0 to +1.25](images/slider-flatten.png)

## Turbo

- Light: keep the positive side at **+1.0 on Turbo 2-step** and **+1.25 on 5-step** (stronger washes out and loses outlines). The negative side is fine everywhere.
- Warm: ±1.5 works on every Turbo model; ±1.0 is calmer on 2-step.
- Scary and Flatten were tuned on the Regular model.

## Why "negative strength" on an ordinary LoRA is not a slider

A normal style LoRA at a negative strength does not give the opposite style: it only cancels the base model's own reaction to the trigger. A real two-ended slider is trained with examples of both ends.
