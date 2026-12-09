# Surreal Photo-Doodle (`surreal-photo-doodle`)

> 超现实照片涂鸦拼贴海报 & 3 秒定格微动效生成技能  
> Turn everyday travel, architecture, and street photos into clean 3:4 independent-magazine photo-doodle posters with companion 3-second stop-motion loops.

**English overview:** Upload a photo and get a vertical 3:4 surrealist collage poster — the top half keeps your photo untouched, the bottom half continues its lines, roads, rivers or light trails into a hand-drawn ink world on warm ivory paper, with 1–3 tiny ink figures pulling, winding, painting or maintaining the scene, plus one witty handwritten caption. Four style modules (classic ink doodle, tactile desktop objects, night-shift maintenance crew IP, day-to-night backstage seam) and a 3-second loop micro-animation workflow. Works with any image-generation model (GPT Image 2.6 GIF output, Seedance, Veo) — or outputs ready-to-copy prompts when no generator is available.

<p align="center">
  <img src="examples/example-river-train.jpg" width="420" alt="Module A — river barges extended into a rope-pulling doodle">
</p>
<p align="center"><em>Module A · 把湄南河上的驳船队，画成一根被小人拉动的绳子</em></p>

## 风格定位

本技能面向**混合媒介编辑插画（Mixed-Media Editorial Illustration / Surrealist Photo-Doodle Collage）**创作，强调“先理解照片物理结构，再在画外延续另一个世界”：

- **严格版式**：3:4 竖版比例（适配小红书 / Instagram），默认上下 1:1 分割（上方原图摄影 + 下方温暖象牙白纸面大留白）。
- **忠实原图**：不篡改原摄影作品的色彩、光影与主体，仅做必要裁剪。
- **拒绝套路**：禁用千篇一律的“撕纸边缘 + 摆拍小人”模板，强制从道路、桥索、水波、车流光轨等真实几何结构出发做物理互动。
- **旁白收尾**：配一句自然轻快、带观察幽默感的极简手写英文短句，不写鸡汤标语。

## 四大风格系列 + 伴生动效

| 模组 | 风格名称 | 适用照片类型 | 视觉特点 |
| :--- | :--- | :--- | :--- |
| **Module A（默认）** | 经典手绘小人版 (`Classic Ink-Line Doodle`) | 公路、桥梁、河流、建筑线条等延伸感强的照片 | 1:1 上下分割 + 纯黑极简线条延伸 + 1～3 个互动小人 |
| **Module B** | 真实桌面微物跨界版 (`Tactile Desktop Object Hybrid`) | 几何焦点明确、有单点结构的照片 | 俯拍实物（回形针/木尺/缝衣针线）带真实投影 + 极简小人协同操作 |
| **Module C** | 城市夜班维护组 (`Night Shift Maintenance Crew`) | 夜景、黄昏、街拍、云层或天气氛围照 | 固定“安全帽微型维护队”IP 人设 + 编号式冷幽默英文维护日志 |
| **Module D** | 时空折叠 / 跨昼夜夹层版 (`Day-to-Night Backstage Seam`) | 视野开阔的城市天际线或清晰地平线 | 上 40% 白天 + 中 20% 象牙白幕后夹层（小人拉夜幕/插电源）+ 下 40% 夜景镜像 |
| **Companion Motion** | 3 秒定格微动效 (`3-Second Loop Micro-Animation`) | 以上所有已生成的静态海报 | 上半部分照片 100% 静止冻结 + 下半部分手绘线条 12fps 翻页微循环 |

> 一图四风：示例中的曼谷湄南河照片同时跑了 Module A、Module B、Module C、Module D 四种风格——同一张原图，四种世界。

## 效果展示

| Module A 经典手绘小人 | Module A 经典手绘小人 | Module A 经典手绘小人 |
| :---: | :---: | :---: |
| <img src="examples/example-river-train.jpg" width="300" alt="River barges pulled by an ink figure"> | <img src="examples/example-light-yarn.jpg" width="300" alt="Overpass light trails wound into yarn"> | <img src="examples/example-highway-lines.jpg" width="300" alt="Highland highway painted by ink figures"> |
| 驳船队 → 拉绳小人 | 立交光轨 → 绕线球 | 高原公路 → 画线小人 |

| Module B 桌面微物 | Module C 夜班维护组 | Module D 昼夜夹层 |
| :---: | :---: | :---: |
| <img src="examples/example-module-b-desktop-object.png" width="300" alt="Giant paperclip pushed by ink figures"> | <img src="examples/example-module-c-night-shift.png" width="300" alt="Maintenance crew smoothing the river"> | <img src="examples/example-module-d-day-night-seam.png" width="300" alt="Day-to-night backstage seam"> |
| 回形针推驳船 | 维护日志 #07：抚平河流 | 白天拉夜幕，插电点灯 |

### 3 秒微动效

<p align="center">
  <img src="examples/example-river-train.gif" width="420" alt="3-second loop: ink figures pulling the river train">
</p>
<p align="center"><em>上半照片完全静止，下半墨线小人以 12fps 翻页节奏拉动绳子</em></p>

### 环境自适应执行策略

- **静态海报**：检测到当前环境支持生图工具时直接按 3:4 出图；无生图工具时输出完整可复制提示词。
- **3 秒微动效**：
  1. 若当前环境支持 **GPT Image 2.6**，默认优先调用其直接生成动图；
  2. 否则自动检测其他可用的视频 / GIF 生成模型执行；
  3. 若当前环境无任何动态生成能力，则明确告知用户并输出定制好的 3 秒循环动效提示词，供复制到外部模型生成。

## 目录结构

```text
surreal-photo-doodle/
├── README.md
├── SKILL.md
├── LICENSE
├── references/
│   ├── style-modules.md
│   └── examples-guide.md
└── examples/
    ├── example-river-train.jpg
    ├── example-river-train.gif        # 3 秒微动效示例（Module A 循环动图）
    ├── example-light-yarn.jpg
    ├── example-highway-lines.jpg
    ├── example-module-b-desktop-object.png
    ├── example-module-c-night-shift.png
    └── example-module-d-day-night-seam.png
```

## 安装

**Claude Code / 支持 Agent Skills 的工具：**

```bash
git clone https://github.com/masonmosen/surreal-photo-doodle.git
cp -r surreal-photo-doodle ~/.claude/skills/surreal-photo-doodle
```

或直接把整个文件夹复制到你的 skills 目录（Claude Code、Codex 及其他兼容 Agent Skills 规范的工具均可）。安装后上传一张照片，说一句“用 surreal-photo-doodle 做成超现实照片涂鸦海报”即可。

**Installation (English):** Clone the repo and copy the folder into your skills directory (e.g. `~/.claude/skills/surreal-photo-doodle`). Then upload a photo and ask for a surreal photo-doodle poster.

## 快速使用（示例触发词）

上传任意一张照片后，直接发送以下任意指令即可：

- **自动默认出图（Module A）**：`用 surreal-photo-doodle 把这张照片做成超现实照片涂鸦海报`
- **指定桌面微物版（Module B）**：`用桌面微物跨界版把这张图做成超现实照片涂鸦海报`
- **指定 IP 连载版（Module C）**：`用城市夜班维护组风格做一张海报，编号 #08`
- **指定昼夜折叠版（Module D）**：`用时空折叠跨昼夜夹层版做一张海报`
- **附带或单独生成动效**：`帮我把刚生成的海报做成 3 秒微动效`

## 关键词

超现实照片涂鸦 / 照片涂鸦拼贴 / Surreal Photo-Doodle / Mixed-Media Editorial Illustration / Photo-Doodle Collage / Agent Skill / Claude Code Skill / AI 海报生成 / 小红书海报 / 手绘小人 / GPT Image GIF / Stop-Motion Loop