---
name: midjourney
description: Write, improve and troubleshoot Midjourney prompts. Use when the user asks for a Midjourney prompt, "MJ prompt", "/imagine" text, image-generation prompts for Midjourney or Niji, wants to fix a Midjourney result (wrong style, extra fingers, bad text, wrong aspect ratio), or asks about Midjourney parameters such as --ar, --v, --stylize, --chaos, --sref, --oref, --cref, --no, --seed, --niji, --style raw or video --motion.
---

# Midjourney prompt skill

Claude cannot run Midjourney. This skill produces ready-to-paste prompts and explains the choices. The user runs them on midjourney.com or in Discord (`/imagine prompt: ...`).

## Workflow

1. **Get the brief.** Subject, purpose (hero image, icon, poster, illustration, photo), aspect ratio, style, mood, and any must-avoid items. If something is missing, choose a sensible default and say which one you chose. Don't stop to ask.
2. **Write 1–3 variants.** Each is one copy-ready code block. Give each a short label, e.g. "photographic", "flat illustration", "cinematic".
3. **Explain briefly.** Add one line per variant on what it does and which parameter to adjust first.
4. **Iterate.** When the user describes a result, change one or two things at a time and keep the `--seed` so the results stay comparable.

## Prompt structure

Write it in this order, as natural phrases rather than a pile of tags:

```
[subject + action] , [setting / background] , [style or medium] , [lighting] , [color palette] , [composition / camera] , [mood] --parameters
```

Example:

```
a young teacher explaining math to two kids at a wooden desk, bright classroom in the Kyrgyz mountains visible through the window, warm editorial photograph, soft morning light, muted teal and ochre palette, medium shot at eye level, 35mm, hopeful and calm --ar 16:9 --v 7 --style raw --s 150
```

Guidelines:
- Put the most important thing first. The model gives the most weight to early words.
- Be concrete. "Two kids at a wooden desk" works better than "students learning".
- Use real visual vocabulary: medium (oil paint, risograph, 3D clay render, isometric vector), lighting (golden hour, rim light, overcast softbox), and camera (85mm portrait, wide angle, top-down flat lay, macro).
- Skip filler such as "masterpiece, 8k, ultra detailed, trending on artstation". It does little in v6/v7.
- Don't negate inside the prompt ("no people" can add people). Use `--no people` instead.
- For text in the image (v6+), put the exact words in double quotes: `a poster that says "SANARIP MUGALIM"`. Keep it to a few words.
- Don't ask for real living people's likenesses, copyrighted characters or logos, or "in the style of [living artist]". Describe the qualities of the style instead.

## Parameters (current as of Midjourney V7)

| Parameter | What it does | Typical values |
|---|---|---|
| `--ar W:H` | Aspect ratio | 1:1, 16:9 (hero/banner), 9:16 (stories), 4:5 (feed), 3:2 (photo), 21:9 |
| `--v 7` / `--v 6.1` | Model version | 7 is the default; use 6.1 for `--cref` |
| `--niji 6` | Anime/illustration model | Use instead of `--v` |
| `--style raw` | Less of MJ's default "beautified" look; follows the prompt more literally | Good for photos and specific styles |
| `--stylize` / `--s` | Strength of the MJ aesthetic | 0–1000; default 100; 50–150 for literal results, 250–750 for artistic ones |
| `--chaos` / `--c` | How much the 4 results vary | 0–100; 0 for consistent, 20–50 for exploring |
| `--weird` / `--w` | Unusual, offbeat aesthetics | 0–3000; try 100–500 |
| `--exp` | Extra detail and dynamics (V7) | 0–100; 5–25 is usually enough |
| `--no x, y` | Negative prompt | `--no text, watermark, blur` |
| `--seed N` | Reproducibility | Any integer; keep it fixed while iterating |
| `--q` | Render quality/time | 1 default; higher costs more GPU time |
| `--tile` | Seamless repeating pattern | Backgrounds, textures |
| `--sref URL\|code` | Style reference (image URL or numeric sref code) | Combine with `--sw 0–1000` (default 100) |
| `--oref URL` | Omni reference: put a specific character or object in the image (V7) | Combine with `--ow 0–1000` (default 100) |
| `--cref URL` | Character reference (V6 only, replaced by `--oref` in V7) | `--cw 0` for face only, `100` for face + clothes |
| `--p` | Apply the user's personalization profile or moodboard | `--p` or `--p CODE` |
| `--draft` | Fast, cheap V7 drafts | For exploring ideas |
| image URL at start | Image prompt (composition/content) | Combine with `--iw 0–3` |

Multi-prompts: `hot:: dog` splits concepts; `space::2 ship::1` weights them; `::-0.5` down-weights.
Permutations: `a {red, blue, green} bird` runs three prompts.

Video (animate an image on midjourney.com): `--motion low|high`, `--raw` for less creative motion, `--loop` for a seamless loop. Describe the motion in the prompt ("camera slowly pushes in, leaves drift").

Parameters change between model versions. If the user mentions a newer version or a parameter that isn't listed here, follow what they say and note that you couldn't verify it.

## Recipes

- **Website hero image:** `--ar 16:9 --style raw --s 100`, plus "negative space on the left for headline text".
- **App/edu illustration:** "flat vector illustration, simple shapes, limited palette of [colors], white background" `--ar 1:1 --s 50 --no gradient, text`.
- **Icon set with a consistent look:** generate one, then reuse its URL with `--sref URL --sw 200` and a fixed `--seed`.
- **Same character across scenes:** V7 `--oref URL --ow 100`. V6 `--cref URL --cw 100`.
- **Product photo:** "studio product photograph, seamless [color] backdrop, softbox lighting, 85mm" `--style raw --ar 4:5`.
- **Pattern/background:** `--tile --ar 1:1`.

## Troubleshooting

| Problem | Fix |
|---|---|
| Too "AI glossy" | Add `--style raw`, lower `--s` to 50–100, and name a real medium or film stock |
| Ignores part of the prompt | Move it earlier, make it concrete, lower `--s`, or split with `::` and weights |
| Results all look the same | Raise `--chaos` to 20–40 and change the seed |
| Unwanted objects or text | `--no ...`, and remove words that suggest them |
| Bad hands or anatomy | Use V7, simpler poses, hands out of frame, or Vary (Region) to fix them |
| Wrong text in the image | Shorter quoted text, V7, retry a few seeds, or add the text later in an editor |
| Wrong crop | Change `--ar`, or use Zoom Out / Pan after upscaling |

## Output format

For each variant:

**Label**
```
prompt text --params
```
One line on why it's built this way and what to adjust first.

Answer in the user's language. Write the prompt itself in English, because Midjourney understands English best. If the user writes in Kyrgyz or Russian, translate the prompt and explain it in their language.
