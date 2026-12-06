---
name: personal-ip-illustrator
description: >-
  Turn any user photo, sketch, or mascot idea into a consistent 3D Personal IP character
  (with a 4-view turnaround sheet: front, 45-degree, side profile, back) and generate
  action-consistent inline article illustrations that bring paragraphs to life. Use when
  the user wants to design a personal 3D IP, build a turnaround reference sheet, or create
  inline article illustrations starring their own IP character.
---

# Personal IP Illustrator

Build a reusable, brand-consistent 3D Personal IP character and cast it as the recurring protagonist across your inline article illustrations.

> **Core Boundary**: Use your Personal IP for **inline article illustrations (文中插图)** to explain ideas, add warmth, and build instant brand recognition. Keep **top covers (顶图主封面)** purely conceptual without cartoon IP avatars (use `editorial-cover` for top covers).

## Workflow

### Phase 1: Establish & Lock the Personal IP (One-Time Setup)
Check [ip-character-template.md](./references/ip-character-template.md) (or the user's filled `ip-character.md`). If not yet set up:
1. **Collect source input**: Ask the user for a reference photo, 2D sketch, or short description, plus preferred 3D material finish (e.g., matte PVC designer toy, fine short plush fur + fabric, or hand-sculpted claymation) and proportions (2.5-head or 2-head).
2. **Generate 1–3 Hero Previews**: Faithfully preserve the character's 4–5 signature identity anchors (silhouette, hair, glasses/eyes, outfit, colors).
3. **Generate the 4-View Turnaround Sheet (`16:9`)**: Once the user locks their favorite look, generate a clean hands-free **4-view turnaround sheet** (Front, 3/4 45-degree, Side Profile, Back) aligned on the same ground plane on a neutral studio backdrop.
   - *Why hands-free?* Empty hands let the character hold any prop (pen, laptop, magnifying glass, coffee, approval switch) in future articles without visual conflict.
4. **Save to local skill assets**: Store the turnaround sheet in `./resources/ip-turnaround.jpg` and record the exact identity anchors in `./references/ip-character.md`.

### Phase 2: Generate Inline Article Illustrations (Ongoing)
Whenever the user provides an article or paragraph and asks for inline illustrations:
1. **Extract 1–3 visualizable moments** from the article (key contrasts, turning points, mental models, or "aha" steps).
2. **Design clean, restrained staging**:
   - Default visual style: **Clean Studio 3D Diorama** — low-saturation warm-gray or off-white minimalist studio stage, architectural plinths, softbox studio lighting, subtle rim light, soft contact shadows, zero clutter.
   - Always pass the saved `ip-turnaround.jpg` as the visual reference so face, hair, glasses, outfit, and proportions remain 100% consistent from any angle (front, 3/4, side, or back view).
   - Pose the IP actively enacting the paragraph's idea (writing with a pen, typing on a laptop, pulling a single approval lever, looking through a magnifying glass, stepping across a bridge, etc.).
   - Keep inline illustrations **wordless** or limited to 1 short anchor label so they support reading cleanly.
3. **Verify consistency before delivering**: Confirm every signature anchor survived (hair, glasses/lens colors, outfit details, proportions) and zero garbled text or watermarks appeared.
