# Surreal Photo-Doodle (`surreal-photo-doodle`)

> Turn everyday travel, architecture, and street photos into clean 3:4 independent-magazine photo-doodle posters with companion 3-second stop-motion loops.

[中文版](README.zh-CN.md)

Upload a photo and get a vertical 3:4 surrealist collage poster — the top half keeps your photo untouched, the bottom half continues its lines, roads, rivers or light trails into a hand-drawn ink world on warm ivory paper, with 1–3 tiny ink figures pulling, winding, painting or maintaining the scene, plus one witty handwritten caption. Four style modules (classic ink doodle, tactile desktop objects, night-shift maintenance crew IP, day-to-night backstage seam) and a 3-second loop micro-animation workflow. Works with any image-generation model (GPT Image 2.6 GIF output, Seedance, Veo) — or outputs ready-to-copy prompts when no generator is available.

<p align="center">
  <img src="examples/example-river-train.jpg" width="420" alt="Module A — river barges extended into a rope-pulling doodle">
</p>
<p align="center"><em>Module A · The river barges of Bangkok's Chao Phraya, redrawn as a rope pulled by a tiny ink figure</em></p>

## Style

This skill works in **mixed-media editorial illustration (Surrealist Photo-Doodle Collage)**: understand the photo's physical structure first, then continue another world beyond the frame.

- **Strict layout**: 3:4 vertical (fits Xiaohongshu / Instagram), split 1:1 by default — original photo on top, warm ivory paper with generous negative space below.
- **Faithful to the original**: no changes to the photo's colors, light or subjects, only a clean crop when needed.
- **No templates**: no generic "torn paper edge + posing stick figure". Every doodle starts from the photo's real geometry — roads, bridge cables, water ripples, light trails — reimagined as things that can be pulled, wound, ironed, clipped or extended onto the paper.
- **One witty caption**: a short, light, observational handwritten English line. No inspirational clichés.

## Four Style Modules + Companion Motion

| Module | Style | Best for | Look |
| :--- | :--- | :--- | :--- |
| **Module A (default)** | Classic Ink-Line Doodle | Roads, bridges, rivers, architecture with strong extending lines | 1:1 split + pure black minimalist line extension + 1–3 interacting figures |
| **Module B** | Tactile Desktop Object Hybrid | Photos with a clear single focal structure | Overhead real object (paperclip / wooden ruler / needle and thread) with a real shadow + minimalist figures operating it |
| **Module C** | Night Shift Maintenance Crew | Night scenes, dusk, street shots, clouds or weather | Recurring tiny hard-hat maintenance crew IP + deadpan numbered field log |
| **Module D** | Day-to-Night Backstage Seam | Wide skylines or clear horizons | Top 40% day + middle 20% ivory backstage seam (figures pull the night curtain / plug in the lights) + bottom 40% starry night mirror |
| **Companion Motion** | 3-Second Loop Micro-Animation | Any poster above | Top photo 100% frozen + bottom ink lines in a 12fps flipbook loop |

> One photo, four styles: the Bangkok Chao Phraya photo runs through Modules A, B, C and D — one photo, four worlds.

## Showcase

| Module A | Module A | Module A |
| :---: | :---: | :---: |
| <img src="examples/example-river-train.jpg" width="300" alt="River barges pulled by an ink figure"> | <img src="examples/example-light-yarn.jpg" width="300" alt="Overpass light trails wound into yarn"> | <img src="examples/example-highway-lines.jpg" width="300" alt="Highland highway painted by ink figures"> |
| River barges → rope pull | Overpass light trails → yarn ball | Highland highway → line painting |

| Module B | Module C | Module D |
| :---: | :---: | :---: |
| <img src="examples/example-module-b-desktop-object.png" width="300" alt="Giant paperclip pushed by ink figures"> | <img src="examples/example-module-c-night-shift.png" width="300" alt="Maintenance crew smoothing the river"> | <img src="examples/example-module-d-day-night-seam.png" width="300" alt="Day-to-night backstage seam"> |
| Paperclip pushes the barge | Maintenance Log #07: smoothing the river | Pulling the night curtain, plugging in the lights |

### 3-Second Loop

<p align="center">
  <img src="examples/example-river-train.gif" width="420" alt="3-second loop: ink figures pulling the river train">
</p>
<p align="center"><em>The top photo stays completely still while the ink figures pull the rope in a 12fps flipbook rhythm</em></p>

### Environment-Adaptive Execution

- **Static poster**: when the active environment has an image-generation tool, generate directly at 3:4; otherwise output the complete ready-to-copy prompt.
- **3-second loop**:
  1. If the environment supports **GPT Image 2.6**, use it by default to render the animated GIF directly;
  2. Otherwise auto-detect another available video / GIF generation model;
  3. If the environment has no motion-generation capability at all, say so explicitly and output the tailored 3-second loop prompt for the user to run elsewhere.

## Directory Structure

```text
surreal-photo-doodle/
├── README.md
├── README.zh-CN.md
├── SKILL.md
├── LICENSE
├── references/
│   ├── style-modules.md
│   └── examples-guide.md
└── examples/
    ├── example-river-train.jpg
    ├── example-river-train.gif        # 3-second loop demo (Module A)
    ├── example-light-yarn.jpg
    ├── example-highway-lines.jpg
    ├── example-module-b-desktop-object.png
    ├── example-module-c-night-shift.png
    └── example-module-d-day-night-seam.png
```

## Installation

**Claude Code / any tool that supports Agent Skills:**

```bash
git clone https://github.com/masonmosen/surreal-photo-doodle.git
cp -r surreal-photo-doodle ~/.claude/skills/surreal-photo-doodle
```

Or copy the whole folder into your skills directory (Claude Code, Codex, and other tools following the Agent Skills spec). Then upload a photo and say "turn this photo into a surreal photo-doodle poster".

## Quick Start

Upload any photo, then send one of these:

- **Auto default (Module A)**: `Turn this photo into a surreal photo-doodle poster with surreal-photo-doodle`
- **Desktop object edition (Module B)**: `Make this a surreal photo-doodle poster in the tactile desktop object style`
- **IP series edition (Module C)**: `Make a poster in the Night Shift Maintenance Crew style, log #08`
- **Day-night fold edition (Module D)**: `Make a poster in the day-to-night backstage seam style`
- **Motion**: `Turn the poster I just made into a 3-second micro-animation`

## Keywords

Surreal Photo-Doodle / Photo-Doodle Collage / Mixed-Media Editorial Illustration / Agent Skill / Claude Code Skill / AI Poster Generation / Xiaohongshu Poster / Ink Figures / GPT Image GIF / Stop-Motion Loop
