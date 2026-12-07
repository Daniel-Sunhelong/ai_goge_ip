---
name: personal-ip-illustrator
description: >-
  Build a consistent Personal IP character (2D hand-drawn illustration or 3D figurine/plush/clay,
  with a 16:9 hands-free 4-view turnaround sheet + transparent presenter pose) and generate
  two high-impact article visual formats: (A) pure-white seamless in-article action illustrations
  and (B) zero-typo HTML/CSS Editorial IP Knowledge & Comparison Cards. Use when the user wants
  to create a personal IP or illustrate an article/tutorial with their own recurring character.
---

# Personal IP Illustrator

Build a reusable, unmistakable Personal IP character and cast it consistently across your long-form articles (WeChat, X Articles, Xiaohongshu, Substack) in **two complementary formats**:
- **Format A — Pure-White Seamless Scene Action Illustration**: Your IP enacting real daily/work moments on a pure `#FFFFFF` background that melts seamlessly into white article pages (no heavy rectangular frame, no commercial-ad weight).
- **Format B — Editorial IP Knowledge & Comparison Card**: A magazine-grade, zero-typo HTML/CSS table or checklist card (replacing ugly rigid default Markdown boxes) featuring a transparent presenter cutout of your IP in the top-left corner.

> **Core Boundary**: Keep your Personal IP for **inline article visuals and knowledge cards**. Keep **article top covers** purely conceptual without cartoon IP avatars (use `editorial-cover` for top covers).

---

## Phase 1: Establish & Lock the Personal IP (One-Time Setup)

Check [ip-character-template.md](./references/ip-character-template.md) (or the user's filled `ip-character.md`). If not yet set up:
1. **Choose 1 Fixed Art Style (Consistency Wins)**:
   - `2D Hand-Drawn Editorial Illustration` (crisp ink outlines, warm cel-shading, lively magazine charm)
   - `2D Minimal Editorial Line Art` (ultra-lightweight ink lines + 1 subtle accent color)
   - `3D Fine Short Plush & Fabric` (tactile soft plush fur + realistic cotton hoodie + crisp accessories)
   - `3D Matte PVC Designer Toy` (clean blind-box vinyl finish)
   - `3D Hand-Sculpted Claymation` (warm matte polymer clay)
2. **Generate 1–3 Hero Previews**: Lock the character's 4–5 non-negotiable identity anchors (silhouette, hair, glasses/eyes, signature outfit & palette).
3. **Generate the 16:9 Hands-Free 4-View Turnaround Sheet**: Front / 3/4 45° / Side Profile / Back aligned on the same ground plane, hands completely empty so the IP can hold any prop in future articles. Save to `./resources/ip-turnaround.jpg`.
4. **Build a Dynamic Presenter Pose Set (4–6 Rotating Cutouts for Format B Cards)**: Never lock your IP into one stiff standing pose across every card! Generate 4–6 clean transparent-background presenter poses matching different card types:
   - `pointer` — holding a small wooden pointer/baton or gesturing toward the right title (step-by-step checklists & tutorials);
   - `compare` — holding a magnifying glass leaning curiously toward the right table (comparison & pitfall cards);
   - `aha` — raising one finger / holding an open notebook with a lightbulb-free "aha" expression (key insights & takeaways);
   - `coffee` — holding a coffee mug calmly with an OK/thumbs-up gesture (wrap-ups & casual notes).
   Save them under `./resources/poses/` (and use OS-native AI subject matting like Apple Vision so fluffy hair/fur edges stay 100% intact).

---

## Phase 2: Full-Article Auto-Planning

When the user pastes a full article or tutorial:
1. Read the full piece and propose **3–4 optimal visual insertion points**, specifying for each:
   - Exact paragraph/section where it belongs;
   - Best format: **Format A (Pure-White Action Illustration)** for stories, emotions, hands-on moments, and metaphors vs. **Format B (Editorial IP Knowledge Card)** for multi-row comparisons, tool lists, workflows, and step-by-step checklists;
   - Concrete action or table structure.
2. Let the user confirm or adjust in one step, then produce all chosen assets consistently.

---

## Format A: Pure-White Seamless Scene Action Illustrations

- **Seamless Pure-White Ground (`#FFFFFF`)**: Default to a clean pure-white background with zero border, zero full-room wall clutter, and only 1–3 essential thematic props (e.g., desk edge, pour-over coffee kettle, tripod phone, laptop, whiteboard) so the illustration floats effortlessly inside the article text.
- **6 High-Frequency Action Scene Archetypes** (never leave the IP stiffly standing):
  1. **Hands-On Daily / Work Action**: Pouring coffee while talking to a phone on a tripod, typing on a laptop, writing notes with a pen, pressing a single control button.
  2. **Before / After Contrast**: Frantic tangled chaos on the left vs. calm control on the right.
  3. **Whiteboard / Diagram Explainer**: Standing beside a clean minimal board or simplified visual diagram pointing out the key mechanism.
  4. **Pitfall / Bug Moment**: Tangled in cables, facing a red error icon, stepping onto a cracked tile (highest reader empathy).
  5. **Breakthrough / Aha Moment**: Opening a clean minimal doorway, stepping across a bridge, walking out of a maze.
  6. **Reflection / Wrap-Up**: Sipping coffee, closing a notebook, or looking calmly toward the horizon.
- **Reference Lock**: Always pass `./resources/ip-turnaround.jpg` as the visual reference. Keep inline illustrations **wordless** or limited to 1 tiny diegetic cue (e.g., an audio waveform on a phone screen).

---

## Format B: Zero-Typo Editorial IP Knowledge & Comparison Cards

Never force an image-generation model to render dense multi-row Chinese/English tables (which causes garbled text). Instead:
1. Use the bundled [card-template.html](./resources/card-template.html) (warm off-white archival paper `#F7F6F1`, deep forest-green or deep charcoal header `#243D33`, subtle alternating row shading, crisp sans-serif typography, clean bottom footer with column name & page index like `03 / 13`).
2. Place the context-matching transparent presenter pose from `./resources/poses/` (e.g., `pointer` with wooden pointer for guides, `compare` with magnifying glass for comparisons, `aha` for key takeaways, `coffee` for wrap-ups) in the top-left badge box — **never repeat the same stiff standing pose on every card**.
3. **Adaptive Contrast Palette**: Always choose a badge background color that **contrasts strongly** against the IP's face/fur color (e.g., deep brick red `#9E2A2B`, deep cobalt navy `#1F4278`, or matte charcoal `#2B2D33` for a white/light-colored IP; warm pale sage or cream for a dark-colored IP). Users can switch card color themes freely via CSS variables at any time.
4. Keep tables scannable for mobile: **2–3 columns**, concise punchy phrases, generous cell padding.
5. Render the HTML to crisp high-DPI PNG/JPG (`1242×1660` `3:4` for Xiaohongshu carousel cards, or clean `4:3` / `16:10` for WeChat inline tables).

---

## 5-Point Anti-Face-Drift QA Checklist (Mandatory Before Delivery)

1. **Hair & Silhouette**: Exact hairstyle, head-to-body ratio, and cheek/face proportions match `ip-turnaround.jpg`.
2. **Signature Accessories**: Glasses frame shape, left/right lens colors (never mirrored/swapped!), and signature items match 100%.
3. **Outfit & Palette**: Exact hoodie/shirt color, drawstrings/prints, pants, and sneakers stay consistent.
4. **Natural Pose & Hands**: Holding props (pen, mug, kettle, laptop) naturally with clean anatomy.
5. **Editorial Restraint**: Pure white seamless background for Format A; zero garbled text, zero watermarks, zero glossy commercial-ad over-rendering.
