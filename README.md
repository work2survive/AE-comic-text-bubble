# AE Comic Text Bubble (v2.1.0)

> **Ground-Up Parametric Comic Balloon Generator for Adobe After Effects — Combining Zero-Shift Precomposition, Center Anchor Alignment, Trim-Paths-Style Tail Targeting, In / Out Animations, and Full Preset Management.**  
> *Co-authored & architected with Google DeepMind Antigravity for `work2survive` motion graphics ecosystems.*

[![Live Web Demo](https://img.shields.io/badge/Live%20Demo-AE%20JS%20Builder-4183C4?style=for-the-badge&logo=adobeaftereffects&logoColor=white)](https://work2survive.github.io/AE_JS_builder/?jsx=AE_Comic_Text_Bubble.jsx&autobuild=true)
[![Adobe After Effects](https://img.shields.io/badge/AE-CS6%20to%202026%2B-9999FF?style=for-the-badge&logo=adobe&logoColor=white)](https://www.adobe.com/products/aftereffects.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

## Live Interactive Demo

Test **AE Comic Text Bubble** directly in your browser without opening After Effects:

**[Launch Live Web Simulator](https://work2survive.github.io/AE_JS_builder/?jsx=AE_Comic_Text_Bubble.jsx&autobuild=true)**

### Live Demo Screenshots

[![Multi-Shape Balloon Showcase in Live Demo](screenshots/demo_balloon_shapes.png)](https://work2survive.github.io/AE_JS_builder/?jsx=AE_Comic_Text_Bubble.jsx&autobuild=true)
*Multi-shape comic stage in the Live Simulator (**Electric**, **Blocky**, **Classic Rounded Speech**, and **Bubble Lines**) alongside the responsive 2-column **Balloon** tab.*

| Tail-First Burst & Draggable Null Target (`Tail` Tab) | `Rovi` Inner-Glow Stroke Fill Transition (`In / Out` Tab) |
| :---: | :---: |
| [![Explosion Shout with Null Object Tail Target](screenshots/demo_tail_null_target.png)](https://work2survive.github.io/AE_JS_builder/?jsx=AE_Comic_Text_Bubble.jsx&autobuild=true) | [![Rovi Inner-Glow Stroke Fill Animation](screenshots/demo_inout_rovi_animation.png)](https://work2survive.github.io/AE_JS_builder/?jsx=AE_Comic_Text_Bubble.jsx&autobuild=true) |
| *Tail-first **Explosion / Shout** burst with uncut spikes and a swooping **Curved Triangle** tail locked onto a draggable After Effects **Null Object**.* | *Mid-transition **Rovi** style: typewriter text + outer stroke trimming from the tail tip + concentric inner-glow stroke bands expanding inward to fill.* |

[![Thought Cloud, Wobbly Outline & Unified Seed Tab](screenshots/demo_seed_wobbly_cloud.png)](https://work2survive.github.io/AE_JS_builder/?jsx=AE_Comic_Text_Bubble.jsx&autobuild=true)
***Thought Cloud** and hand-drawn **Wobbly** balloons controlled by a single reproducible number in the **Seed** tab (`Copy`, `Paste`, and live `Re-Shuffle Seed`).*

---

## Overview & Ecosystem Architecture

**`AE Comic Text Bubble`** grabs any existing Point Text or Paragraph (Box) Text layer and builds a clean, parametric vector comic balloon around it.

Built from the ground up upon:
- **[AE-text-precomp](https://github.com/work2survive/AE-text-precomp)**: Zero-shift precomposition (`"comic balloon <HEX>"`, enabled by default) with symmetric non-clipping exterior bounds that comfortably fit tails, spikes, and thick strokes.
- **[AE-Align-AnchorPoint](https://github.com/work2survive/AE-Align-AnchorPoint)**: Automatically places both the Text Box and Balloon Anchor Points at the exact horizontal & vertical center (`[centerX, centerY]`) without shifting content on screen, linking the Balloon as a direct child of the Text Layer.

### Seamless Compatibility with Sibling Text Tools
Text layers can be freely combined with:
- **[AE-replace-color-emojis](https://github.com/work2survive/AE-replace-color-emojis)** — Preserves child vector emoji layers in front of text and compensates local offsets during anchor centering & precomposing.
- **[AE-advanced-text-wrap](https://github.com/work2survive/AE-advanced-text-wrap)** — Preserves wrapped paragraph structure and non-destructive wrap effects.
- **[AE-Text-Highlight](https://github.com/work2survive/AE-Text-Highlight)** — Keeps word highlight layers tucked between the text and the comic balloon background.

---

## Key Features & UI Organization

### 1. Top Bar: Full Preset Management
Manage reusable comic styles right at the top of the panel:
- **Store**: Save current balloon, tail, appearance, In/Out, and Seed settings under a custom name.
- **Rename**: Rename any existing preset in place.
- **Delete**: Remove unwanted presets cleanly.
- **Open**: Import single-preset or multi-preset `.json` files from disk.
- **Download**: Export/download the selected preset as a portable `.json` file.

### 2. Tab 1 — `Balloon` (Geometry, Universal Wobbly & Exterior Padding)
- **8 Parametric Balloon Geometries**:
  - **Square**: Crisp comic caption / sharp rectangular dialogue box.
  - **Rounded Corners**: Exact cubic Bézier rounded rectangle with adjustable **Corner Radius**.
  - **Electric**: Classic 6-sided angular pointed-end comic / radio balloon (`<--->`) with flat horizontal top & bottom edges, pointed left/right side chevrons (**Electric Point (%)** `10–150%`, **Electric Skew (%)** `-75%` to `+75%`), automatic text clearance guard, and optional circular fillet **Corner Radius**.
  - **Cloud Shape (Thoughts)**: Calculates tail insert points on the base balloon perimeter **first** and divides the remaining space into exact **constant-width** uncut puffs (**Cloud Puffs**), with **Puff Depth (%)** scaled strictly relative to each individual puff's width and **Puff Width Rand (%)** to randomize widths while preserving exact puff count.
  - **Explosion / Shout**: Calculates tail insert points on the base balloon perimeter **first** and divides the remaining space into exact **constant-width** uncut spikes (**Burst Spikes**), with **Spike Depth (%)** scaled strictly relative to each individual spike's width and **Spike Width Rand (%)** to randomize widths while preserving exact spike count.
  - **Wobbly**: Organic undulating / wobbly rounded-rectangle comic balloon with smooth $G^1$ continuous Bézier waves and full rounded-shoulder corner preservation (**Corner Radius**).
  - **Bubble Lines**: Measures each individual visual text line (respecting Left / Center / Right justification and paragraph wrapping) and merges thick padded line-highlight bands into a single unified contour with smooth outer corners and inner step fillets (**Corner Radius**).
  - **Blocky**: Like **Bubble Lines**, except contiguous text lines whose width difference is `<= 10%` are automatically grouped into a single flush rectangular block while lines differing by `> 10%` form clean stepped transitions (**Corner Radius**).
- **Wobbly Outline (`All Shapes — 0 = Crisp`)**:
  - Dedicated panel available across **all 8 balloon shapes** with **Wobbly Waves** (`0..36`), width-relative **Wave Depth (%)** (`0..50%`), and **Wave Width Rand (%)** (`0..100%`).
  - Set Waves or Depth to **`0`** for a crisp outline, or raise above `0` to give any shape (`Square`, `Rounded Corners`, `Electric`, `Cloud`, `Explosion`, `Wobbly`, `Bubble Lines`, or `Blocky`) a hand-drawn wobbly contour while preserving sharp vertices, cusps, spike tips, and rounded corners.
- **Exterior Padding (`Padding X`, `Padding Y`)**: Expands balloon space around the rendered text bounds while keeping both the Text Box and Balloon Anchor Points centered horizontally & vertically.

### 3. Tab 2 — `Tail` (Styles & Dual Placement Methods)
Every tail style works with **any** balloon geometry regardless of preset:
- **6 Tail Styles**:
  - **None**: Closed standalone balloon / caption box.
  - **Line**: Single comic pointer line from the perimeter to the tail target.
  - **Triangle Sharp**: Seamless sharp speech wedge spliced directly into the balloon perimeter (zero internal seam line).
  - **Curved Triangle**: Classic swooping comic horn spliced seamlessly into the balloon perimeter using paired cubic Bézier curves with a convex outer belly, concave inner arc, and deterministic **Tail Curve (%)** (`-100%` to `+100%`).
  - **Lightning Shaped**: Non-self-intersecting zig-zag radio/electronic comic bolt spliced seamlessly into the balloon perimeter.
  - **Thinking Clouds**: Chain of diminishing circular cloud puffs leading toward the thinker.
- **2 Tail Placement Methods**:
  1. **`1. Trim Paths Perimeter (%)`**:
     - Split 2-column layout with a full-column interactive **Perimeter Preview Widget** on the left (click or drag anywhere around the balloon outline) and **Position (%)**, constant perpendicular **Tail Start Width** (`0.1` to `4.0`), and **Offset (°)** (`0%` = Top, `25%` = Right, `50%` = Bottom, `75%` = Left) stacked in the right column, plus **Tail Length (px)**, **Tip Slant (°)**, and **Tail Curve (%)** below.
  2. **`2. Null Object Target (Closest Pt)`**:
     - Creates a draggable After Effects Null Object (`comp.layers.addNull()`, `"Tail Target <HEX>"`, `guideLayer = true` so it never renders in final output) in the active composition.
     - Connects the **very tip of the tail** directly to the Null Object's coordinates while placing the **tail origin** at the **closest point (shortest Euclidean distance)** on the balloon perimeter (works seamlessly in both Precomp and Non-Precomp modes, including tail-first `Cloud` and `Explosion` balloons).
     - **Perimeter `Offset (°)` Retained**: Keeps the **Offset (`-180°` to `+180°`)** slider active so you can slide the tail's base origin around the perimeter away from the shortest-distance point while keeping the tail tip locked onto the Null Object.

### 4. Tab 3 — `Appearance` (Fill, Stroke Styles & Color Pickers)
- **Line / Stroke Styles**:
  - **None**: Fill-only balloon without outline.
  - **Solid**: Classic uniform comic ink outline (**Thickness**).
  - **Variable Thickness**: Dynamic comic brush stroke tapering smoothly between **Min Thickness** and **Max Thickness** (`ADBE Vector Taper`).
  - **Dotted (Whisper)**: Rounded whisper dots/dashes with configurable **Thickness** and **Dot Spacing** (`ADBE Vector Stroke Dashes`).
- **Color Pickers**: Interactive color swatch + hex input for both **Fill Color** (with enable toggle & opacity) and **Stroke Color**.

### 5. Tab 4 — `In / Out` (Animations, Read-Time Link & Custom Expression Telemetry)
- **Timing, Independent Fade Switches & Auto Read-Time**:
  - Configure **Start Delay (s)**, **Fade In (s)**, **Fade Out (s)**, and **Read Time (s)**.
  - **Independent Left-Side Checkboxes**: Toggle the checkbox on the left of **Fade In:** or **Fade Out:** to activate or disable either transition independently (e.g., **Fade In only** or **Fade Out only**).
  - **Link Read Time to Text Length (25 chars)**: Optional checkbox + **Sec / 25 Chars** slider that dynamically scales reading hold time to the exact length of the dialogue text (`(charCount / 25) * secPer25`).
- **Expression-Ready Timing & Status Effects**:
  - Automatically populates live Effect Controls so you can hook up your own custom expressions at any time:
    - `Bubble Status`: `0` = `waiting`, `1` = `start`, `2` = `in`, `3` = `reading`, `4` = `out`, `5` = `end`
    - `Bubble In Timing` (`0–100%`), `Bubble Reading Timing` (`0–100%`), `Bubble Out Timing` (`0–100%`), `Bubble Envelope` (`0–100%`)
    - Editable timing inputs: `Bubble Start Delay (s)`, `Bubble Enable In`, `Bubble In Time (s)`, `Bubble Link Read Time`, `Bubble Sec Per 25 Chars`, `Bubble Read Time (s)`, `Bubble Enable Out`, `Bubble Out Time (s)`
- **Animation Styles**:
  1. **Clementine**: Typewriter text (via basic After Effects Opacity Text Animator) + Balloon stroke growing symmetrically outward from the **tip of the tail** (`Trim Paths`) + Balloon fill fading `0%` → `100%`.
  2. **Bloat**: Typewriter text + Balloon masking the text via Alpha Track Matte while **expanding horizontally in true path width** (preserving corner radii without `Scale` distortion) + Stroke thickness growing `0` → selected thickness + Fill at `100%`.
  3. **Sparse Dotted to Solid**: Typewriter text + Balloon stroke appearing from a very sparse dotted line and coalescing smoothly into a solid stroke + Fill gaining in opacity.
  4. **Rovi**: Typewriter text + Balloon stroke growing symmetrically from the **tip of the tail** (`Trim Paths`) + Fill rendered as a **masked inner-glow stroke** (`ADBE Mask Parade`) that follows the growing perimeter and expands inward toward the center — getting thicker and more opaque until the entire balloon interior is filled.

### 6. Tab 5 — `Seed` (Unified Deterministic Randomness)
- Unifies all randomized elements in the script (**Cloud** puff widths, **Explosion** spike widths, and **Wobbly** wave widths & depths) under a single reproducible 32-bit integer seed.
- Includes a copy-pasteable **Seed** field, cross-platform **`Copy`** and **`Paste`** buttons, **`Re-Shuffle Seed`**, and **`Auto-Update Active Balloon on Seed Change`**.

### 7. Tab 6 — `Tips` (Companion Scripts & GitHub Links)
- Direct one-click links and recommended workflow order for combining with **[AE-advanced-text-wrap](https://github.com/work2survive/AE-advanced-text-wrap)**, **[AE-Text-Highlight](https://github.com/work2survive/AE-Text-Highlight)**, and **[AE-replace-color-emojis](https://github.com/work2survive/AE-replace-color-emojis)**, plus quick links to the repository and issue tracker for updates or feature requests.

### 8. Bottom Bar — Precomp, Idempotent Build / Update & Full Reversal
- **Make Precomp (`"comic balloon <HEX>"`)**: Checked by default (`true`). Precomposes the centered Text Layer + linked Balloon child (and any attached Emoji / Highlight layers) into an isolated precomposition named `"comic balloon " + 4-digit HEX`. Uncheck at any time to keep or unpack layers directly in the main composition.
- **Original State Stored in Effects**: Pristine text content, box properties, and original Transform (`Position`, `Anchor Point`, `Scale`, `Rotation`) are stored in Effect Controls (`Comic Balloon State`, `CB Orig Position`, `CB Orig Anchor`, `CB Orig Scale`, `CB Orig Rotation`, `CB Orig Box Size`).
- **Build / Update Balloon**: Creates a new balloon or updates an existing balloon / precomp in place without visual drift.
- **Remove Balloon**: Reverses the entire operation — unpacks the precomp (if precomposed), deletes the balloon, clears animators/mattes/effects, and restores the original text box, content, and transform properties.

---

## Installation

1. Copy [`AE_Comic_Text_Bubble.jsx`](AE_Comic_Text_Bubble.jsx) into your After Effects `ScriptUI Panels` folder:
   - **Windows**: `C:\Program Files\Adobe\Adobe After Effects <Version>\Support Files\Scripts\ScriptUI Panels\`
   - **macOS**: `/Applications/Adobe After Effects <Version>/Scripts/ScriptUI Panels/`
2. Restart After Effects and open **Window > AE_Comic_Text_Bubble.jsx**, or run directly via **File > Scripts > Run Script File...**.

---

## License

MIT License — Part of the [`work2survive`](https://github.com/work2survive) After Effects procedural tools suite.
