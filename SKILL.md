---
name: surreal-photo-doodle
description: Create vertical 3:4 surrealist photo-doodle collage posters (超现实照片涂鸦拼贴) and companion 3-second micro-animations from user-uploaded photographs. Use when the user uploads a photo and asks for a surreal photo-doodle poster, mixed-media editorial collage, photo-illustration hybrid, half-photo half-sketch travel poster, or asks to turn a photo into a clean magazine-style doodle poster with motion prompts.
---

# Surreal Photo-Doodle

Transform any user-uploaded photograph into a clean, restrained 3:4 independent-magazine surrealist photo-doodle collage poster paired with an environment-aware 3-second loop micro-animation workflow.

## Directory & Reference Assets

- `README.md`: Human-readable overview, style series breakdown, and usage guide.
- `references/style-modules.md`: Full prompt templates for Style Modules A, B, C, D and the companion 3-second loop motion prompt.
- `references/examples-guide.md`: Breakdown of verified reference cases across all four style modules.
- `examples/example-river-train.jpg`: Module A benchmark (river barge queue extended into a rope-pulling doodle).
- `examples/example-light-yarn.jpg`: Module A benchmark (overpass light trails extended into a yarn-winding doodle).
- `examples/example-highway-lines.jpg`: Module A benchmark (highland highway extended into a line-painting doodle).
- `examples/example-module-b-desktop-object.png`: Module B benchmark (tactile overhead desktop object hybrid).
- `examples/example-module-c-night-shift.png`: Module C benchmark (Night Shift Maintenance Crew IP series).
- `examples/example-module-d-day-night-seam.png`: Module D benchmark (day-to-night backstage seam split).
- `examples/example-river-train.gif`: Module A motion benchmark (3-second loop demo of the river-train poster, top photo frozen, ink figures pulling in flipbook rhythm).

## When to Use

- The user uploads a photo and requests a surrealist photo-doodle collage (超现实照片涂鸦拼贴) or editorial secondary creation.
- The user wants a mixed-media collage combining realistic photography with minimal black-ink line art on warm ivory paper.
- The user asks to turn travel, architecture, street, or landscape photos into shareable social media posters with subtle stop-motion animation.

## Core Design Principles

1. **Strict Layout & Proportion**: Vertical 3:4 aspect ratio, divided strictly 1:1 into a top photographic half and a bottom warm ivory paper half with generous negative space (except Module D's 40% / 20% / 40% horizontal split).
2. **Photographic Fidelity**: Preserve the original photo's subjects, spatial relationships, colors, and natural lighting without applying artificial filters or color grading. Crop cleanly only if needed to fit the top frame.
3. **Structure-First Visual Translation**: Never default to generic "torn paper edge + waving stick figure" templates. Inspect the photo's actual physical geometry (road lines, bridge cables, water ripples, light trails, building silhouettes, shadows, clouds) and reimagine them as tangible objects that can be pulled, wound, ironed, clipped, measured, or extended onto the ivory paper.
4. **Minimalist Interaction**: Add 0 to 3 tiny black-ink hand-drawn line figures physically operating or interacting with the extended structure. Avoid static posing or decorative clutter (no random stars, leaves, or commercial badges).
5. **Witty Field-Note Caption**: Include one short, light, observational English handwritten caption (under 12 words) placed naturally according to visual flow and negative space. Avoid inspirational cliches or repetitive templates.

## Workflow

### Step 1: Analyze Visual Structure & Route Style Module

Inspect the uploaded image (and consult `references/examples-guide.md` for visual benchmarks) before generating anything:

1. **Identify Dominant Geometry**: Find the strongest linear, rhythmic, or volumetric structure (e.g., highway lines, river barges, overpass light trails, suspension cables, horizon lines, architectural edges).
2. **Determine Physical Action**: Decide how tiny black-ink figures interact with that structure (e.g., painting road lines, tugging a barge train, winding traffic trails into a yarn spool, ironing water ripples).
3. **Auto-Select or Route Style Module** (load full templates from `references/style-modules.md`):
   - **Module A - Classic Ink-Line Doodle (Default)**: Best for photos with strong extending lines, roads, rivers, or pathways. If the user uploads an image without specifying a style, execute Module A directly and offer two alternative module variations as follow-ups.
   - **Module B - Tactile Desktop Object Hybrid**: Best for strong single-point focal structures, towers, cables, or geometric horizons. Incorporates one real overhead flat-lay object (metal paperclip, wooden ruler, sewing needle and thread) casting natural shadows on the ivory paper alongside ink figures.
   - **Module C - Night Shift Maintenance Crew (IP Series)**: Best for twilight, night scenes, moody clouds, or urban streetscapes. Features tiny hard-hat maintenance workers and a deadpan numbered field log (e.g., `Maintenance Log #07: ...`).
   - **Module D - Day-to-Night Backstage Seam**: Best for wide cityscapes or clear horizons. Splits the canvas into 40% original scene (top), 20% ivory paper backstage seam (middle, where ink figures pull a night curtain or plug in city lights), and 40% starry night mirror scene (bottom).

### Step 2: Generate the Static 3:4 Poster (Environment-Aware)

Check available tools in the active environment:

- **If an image generation tool is available**: Call it immediately with `aspect_ratio: "3:4"` and the exact uploaded image reference, embedding the tailored visual structure, physical interaction, and handwritten caption.
- **If no image generation tool is available**: Output the complete, ready-to-copy English image prompt and explain that the current environment does not have an image generator loaded.

### Step 3: Generate or Output the 3-Second Micro-Animation (Environment-Aware)

After delivering the static poster, automatically handle the companion 3-second seamless loop animation ("frozen top photo + 12fps hand-drawn flipbook motion in the bottom ivory half") by checking the active environment in strict priority order:

1. **Priority 1 - GPT Image 2.6**: If `gpt image 2.6` (or an equivalent prompt-driven animated image generator) is available in the active environment, use it by default with the generated poster as input to render the 3-second loop directly.
2. **Priority 2 - Available Video/GIF Generator**: If `gpt image 2.6` is not available, check if any video or GIF generation tool/model is loaded in the current environment (such as Seedance, Veo, or video generation APIs) and call it to render the 3-second loop.
3. **Priority 3 - Prompt Fallback**: If neither an animated image model nor a video generation tool is available in the current environment, explicitly state that the current environment cannot generate dynamic video/GIF files directly, and provide the tailored, ready-to-copy motion prompt (from `references/style-modules.md`) so the user can run it in GPT Image 2.6, Seedance, or another video model.

## Gotchas

- Never use torn-paper edge templates unless the user explicitly asks for ripped paper.
- Never alter the photographic colors or lighting of the top half to match a "vintage filter".
- Always verify whether animation/video tools exist in the current toolset before claiming you can or cannot render motion.
- Keep handwritten English captions concise, natural, and specific to the physical action shown in the doodle.