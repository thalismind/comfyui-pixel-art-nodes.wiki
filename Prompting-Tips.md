# Prompting tips

Solstice was trained on captions written to one pattern, and it follows prompts in that pattern far better than loose descriptions. **Pixel Art Text Encode** adds the `pixel art, 32px, ` prefix for you: leave out "pixel art", "sprite" and "icon".

The full guide, with sheets, is in the model card's [prompting guide](https://huggingface.co/ThalisAI/solstice-62m-pixel-art#prompting-guide). The short version:

## The pattern

Lowercase, commas between parts, about 8 to 25 words:

> subject → colours and materials → parts, with counts → pose or action → view → facing or pointing

```text
red crab with two raised claws and six legs, front view
steel longsword with a leather-wrapped grip and a gold crossguard, pointing up-right
woman with brown skin and black braided hair in a green hooded cloak, holding a wooden bow, standing, side view, facing right
```

## Views and directions

![One corgi in six facings and one sword in six pointing directions](images/prompting-directions-d62-1211.png)

| To set | Words |
|---|---|
| View | front view, side view, back view, three-quarter view, top view |
| Facing (characters, animals, vehicles) | facing left, facing right, facing the viewer, facing away, facing front-left, facing front-right |
| Pointing (weapons, tools, arrows) | pointing up / down / left / right / up-left / up-right / down-left / down-right |

- Left and right are the **viewer's**: "facing left" looks toward the left edge.
- End with the view, then the direction: "side view, facing left".
- For a character looking at you: "front view, facing the viewer".
- Several nodes build on these words: [[Turnaround]] swaps them per view, [[Walk Cycle]] reads them to pick side, front or back, and [[Expression Sheet]] inserts its words before the view.

## Short prompts

About one training caption in seven was cut down to its subject, so a bare name ("knight", "red potion bottle", "a corgi") draws a typical version of it. Add colours, view and facing when they matter.

![Sixteen bare names, four seeds each](images/prompting-short-d62-1211.png)

## Colours and materials

- Put each colour right before the thing it colours: "green slime with a blue wizard hat".
- Plain colour words (red, dark green, pale pink) work better than fancy names.
- Name materials, above all for weapons and armour: steel, iron, gold, wooden, stone, leather, crystal.
- Name states when you want them: glowing, on fire, frozen, broken, open, empty.

## What to avoid

- **Negations** ("without a lid") do not work. On the Regular model you can use a negative prompt instead; the Turbo models take none.
- **Brand and character names**: describe the look, or use a character LoRA.
- **Whole scenes**: the model draws one centred subject or a small group that belongs together. For larger pictures use the Region Grid Sampler or Outpaint ([examples](https://github.com/thalismind/comfyui-pixel-art-nodes/blob/main/example_workflows/README.md#region-grid)).
- **Ethnicity words** do little: describe skin and hair.
- **Very long prompts**: the encoder reads 64 tokens. Text past that is cut, and the view words at the end go first. This matters for long custom NPC Crowd lines.

## Text and numbers

Single letters, digits and 2-3 digit numbers work in quotes: `a door with the number "12"`. Longer writing comes out as generic, unreadable text.

## Prompts for the nodes

- **Image-based nodes** (Idle Animation, Walk Cycle, Edit, Expression Sheet with your own sprite): give the prompt the sprite was drawn with, or a caption in the same pattern. The model compares the sprite with that prompt.
- **`<view>` and `<expression>` placeholders** mark where Turnaround and Expression Sheet put their words. Without them, the node replaces a view phrase already in the prompt or appends one.
- **Item Mask queries** change only the item: "..., holding a battle axe" for "..., holding a sword". See [[Equipment Swap]].
