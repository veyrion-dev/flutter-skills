# Soft UI (Neumorphism) — tools & visual inspiration research

Checked 2026-12-31 for this Soft UI Flutter design skill.
Sources: https://neumorphism.io/ (interactive tool; rendered page + its public JS bundle inspected for exact formulas) and https://dribbble.com/tags/soft-ui (tag listing), supplemented by web search for pattern/accessibility synthesis. All summaries in own words; no designs downloaded or copied.

---

## 1. Neumorphism.io — the interactive generator

URL: https://neumorphism.io/ — "Neumorphism CSS shadow generator". You pick a base color, tune sliders, choose a shape and a light-source corner, and it emits copyable CSS (`border-radius`, `background`, dual `box-shadow`). The chosen color is also written into the URL hash (e.g. `/#e0e0e0`), so a palette is shareable as a link. A Reset button returns the base color to the default.

### 1.1 Controls, ranges, defaults (read from the tool itself)

| Control | Default | Range / step | Side effects in the tool |
|---|---|---|---|
| Pick a color (color input + hex text field) | `#e0e0e0` | any `#RRGGBB` | Drives background, both shadow colors, gradient colors, and auto text color |
| Size | 300px (smaller on small viewports: 250/200/150) | 10 – 410px (max shrinks with viewport) | Changing size auto-sets Distance = round(0.1 × size), Blur = round(0.2 × size), and Radius max = size ÷ 2 |
| Radius | 50px | 0 – size÷2 | At max it emits `border-radius: 50%` (a circle) instead of px |
| Distance | 20px | 5 – 50px | Changing distance auto-sets Blur = 2 × distance |
| Intensity | 0.15 | 0.01 – 0.60, step 0.01 | How far shadow colors move from the base color (formula below) |
| Blur | 60px | 0 – 100px | Shadow blur radius for both shadows |
| Shape | Flat | Flat / Pressed / Concave / Convex | See §1.3 |
| Light source | Top-left corner | 4 corners of the preview | Flips shadow offset signs + gradient angle (see §1.4) |

Default output (exactly what the tool shows on load):

```css
border-radius: 50px;
background: #e0e0e0;
box-shadow:  20px 20px 60px #bebebe,
            -20px -20px 60px #ffffff;
```

### 1.2 The shadow-color formula (exact, from the tool's code)

Both shadow colors are derived from the base color channel-by-channel with a **multiplicative** shade function. For each RGB channel `c` and factor `n`:

```
c' = clamp( round( c + c × n ), 0, 255 )
dark shadow  = shade(base, −intensity)
light shadow = shade(base, +intensity)
```

Worked default: base `#e0e0e0` (224), intensity 0.15 → dark = 224 × 0.85 = 190.4 → 190 = `#bebebe`; light = 224 × 1.15 = 257.6 → clamped to 255 = `#ffffff`. That matches the emitted CSS, which confirms the formula.

Properties that matter for a design system:

- **Saturation/clamping:** near-white bases clamp the light shadow to pure white (highlight stops getting brighter, so depth reads weaker on the light side); near-black bases clamp the dark shadow to black. Pure white and pure black bases therefore cannot produce the effect — the base must sit in a mid-light (or mid-dark) band with headroom on both sides. This is the single most important palette constraint in Soft UI.
- **Hue preservation:** multiplying all channels by the same factor roughly preserves hue, so a tinted base (cool blue-gray, warm sand) yields tinted shadows automatically. No hand-picking shadow colors per surface.
- **Intensity is the depth knob:** 0.15 is a clearly visible default; the tool allows up to 0.60 (very harsh, cartoonish) and down to 0.01 (nearly invisible). For real app UI, a narrower working band (roughly 0.08–0.20 light theme) keeps it soft; treat values outside as special effects. *(Working-band advice is my synthesis, not stated by the tool.)*
- **Auto text color:** the tool picks near-navy `#001f3f` on light bases or near-white `#F6F5F7` on dark bases using a YIQ luminance estimate `(299R + 587G + 114B) / 1000 ≥ 128`. A reminder that text color must be chosen for contrast independently — the soft surface never carries text legibility by itself.

### 1.3 The four shapes

- **Flat** (default): solid base-color background + two outer shadows (dark toward bottom-right for top-left light, light toward top-left). The classic raised/extruded element.
- **Pressed**: same two shadows but both become `inset`. The element looks dented into the surface. This is the pressed/active/input-well state.
- **Concave**: outer shadows as Flat, but the background becomes a `linear-gradient` from a slightly lightened base (`shade(base, +0.07)`) to a slightly darkened base (`shade(base, −0.10)`), angled by light source. Reads as a dished/curved-in surface.
- **Convex**: outer shadows as Flat, gradient reversed (darkened `−0.10` → lightened `+0.07`). Reads as a domed/bulging surface — good for knobs, dials, prominent circular buttons.

Note the gradient factors are fixed in the tool (+0.07 / −0.10), independent of the Intensity slider.

### 1.4 Light source

Four corner positions; default top-left. It only flips signs and gradient angle — magnitudes stay equal on both axes (offsets are always ±distance, ±distance, i.e. a 45° diagonal):

| Light corner | Dark-shadow offset | Gradient angle |
|---|---|---|
| Top-left (default) | (+d, +d) | 145deg |
| Top-right | (−d, +d) | 225deg |
| Bottom-right | (−d, −d) | 315deg |
| Bottom-left | (+d, −d) | 45deg |

Design rule this encodes: **one light source for the whole screen/app.** Mixing directions between components instantly breaks the molded-from-one-sheet illusion.

### 1.5 Built-in proportions worth stealing

- Blur defaults to **3× distance** in the initial state (20 → 60), but the Distance slider's auto-rule sets blur = **2× distance**, and Size sets distance = 10% of element size, blur = 20% of size. So the tool's own model is roughly: `distance ≈ size/10…size/15`, `blur ≈ 2–3 × distance`. For a 300px showcase blob that's dramatic; scaled to real components (a 56px button, a 160px card) it gives distance ≈ 4–6 / 11–16 and blur ≈ 8–18 / 22–48 — the card numbers are still large for dense mobile lists, so in an app these ratios should be treated as an upper bound and tuned down for small/repeated elements. *(Scaling advice is synthesis.)*
- Radius default 50 on size 300 ≈ **1/6 of size**; generous rounding is intrinsic to the style, up to full circles for icon buttons/knobs.

### 1.6 CSS → Flutter translation

| CSS from the tool | Flutter equivalent | Notes |
|---|---|---|
| `background: #e0e0e0` on element **and** page | `BoxDecoration(color: base)` where base == scaffold/surface color | The element must match its parent surface color exactly, or the illusion collapses into an ordinary card with weird shadows |
| `box-shadow: 20px 20px 60px #bebebe, -20px -20px 60px #ffffff` | `BoxDecoration.boxShadow: [BoxShadow(color: dark, offset: Offset(d, d), blurRadius: b), BoxShadow(color: light, offset: Offset(-d, -d), blurRadius: b)]` | Order doesn't matter visually for outer shadows. CSS px ≈ Flutter logical px at 1:1 design scale, but see blur note |
| CSS blur radius | `BoxShadow.blurRadius` | Not a perfect 1:1: Flutter's blur is a Gaussian sigma-based radius and typically looks softer/spreadier at the same number. Start around **half to two-thirds** of the CSS value and verify visually on device; never trust the number blindly. *(Approximation — must be eyeballed.)* |
| `box-shadow: inset …` (Pressed) | **Not supported** by `BoxShadow` (outer only) | Needs `flutter_inset_box_shadow` (separate research thread), a `CustomPaint` inner-shadow painter, or a gradient + border trick. Budget for this: pressed/selected/input states are where Soft UI lives |
| `background: linear-gradient(145deg, c1, c2)` (Concave/Convex) | `BoxDecoration(gradient: LinearGradient(begin: …, end: …, colors: [c1, c2]))` | Map the angle to begin/end alignments for the chosen light corner (top-left light ≈ begin topLeft → end bottomRight, etc.). Keep gradient colors derived from base via the same shade formula |
| `border-radius: 50px` / `50%` | `BorderRadius.circular(r)` / `BoxShape.circle` | 50% only makes sense on square elements |
| Size slider | — (not exported) | Size only drives the tool's auto-proportions; in Flutter the widget's real size comes from layout. Use the ratios in §1.5, not the px values |
| Intensity / shade formula | Compute in Dart from the theme base color (snippet below) | One base color token → whole shadow system, light and dark themes included |

Original Dart implementation of the tool's shade formula (my code, for the skill):

```dart
Color softShade(Color base, double factor) {
  int channel(double v) =>
      (v * 255 * (1 + factor)).round().clamp(0, 255);
  return Color.fromARGB(
    255,
    channel(base.r),
    channel(base.g),
    channel(base.b),
  );
}

// dark shadow:  softShade(base, -intensity)
// light shadow: softShade(base,  intensity)
// concave gradient: [softShade(base, 0.07), softShade(base, -0.10)]
// convex  gradient: [softShade(base, -0.10), softShade(base, 0.07)]
```

(Uses the newer `Color.r/g/b` double accessors; on older Flutter use `base.red/green/blue` ints with `c + c * factor`. Verify against the project's SDK — version-check rule from the flutter_programming skill.)

Performance note for Flutter: two large-blur `BoxShadow`s per element are GPU-expensive, especially in scrolling lists. Keep blur modest on repeated items, prefer fewer/larger soft surfaces over softening every row, and profile on a real device before calling a list smooth.

---

## 2. Dribbble — soft-ui tag: what the shots cluster around

URL: https://dribbble.com/tags/soft-ui

**Honest method note:** the tag page was readable as text (24 shots on the first page, crawl dated 2025-05-17), giving titles/authors/likes/views, but the shot images themselves were not visually inspected in this pass. So the category inventory below is grounded in the actual listing; the pattern synthesis in §2.2–2.4 comes from web-search sources about neumorphic design practice (URLs in §3), not from claiming to have seen specific shots. Nothing was downloaded or copied.

### 2.1 Category inventory from the listing (24 shots)

Recurring app/concept categories, by title:

- **Music/audio players** and media controls (e.g. "Music Player - Soft UI")
- **Banking / payment / finance** concepts (banking concept, payment app)
- **Health/fitness**: wellness app, running app (×2), dark/light sport app
- **Utilities with dials/gauges**: compass, clock, calculator, weather
- **Dashboards** (Soft UI dashboard concept)
- **Buttons/element kits** as standalone studies (soft UI button, neumorphic buttons, element sets, UI kits ×3)
- **Platform/OS explorations**: iOS lock screen + control center in soft UI, a Dropbox redesign concept
- **Booking** (court booking app), waitlist/landing page, abstract illustration technique

Most-viewed on the page were the Dropbox concept (~78k views), a single Soft UI button study (~71k), and the running app (~34k) — i.e. recognizable-product redesigns and tactile control elements draw the attention, which matches where the style is strongest: **controls you "press"** (players, toggles, dials, keypads) rather than dense information screens.

### 2.2 Recurring component patterns (search synthesis)

- **Raised cards/panels** same color as background, defined only by the dual shadow; no borders, no fills.
- **Circular icon buttons** (play/pause, +/−, power) — full-radius, convex or flat, flipping to inset when active.
- **Inset wells** for text inputs, search fields, sliders' tracks, progress tracks, and selected tab/segment states.
- **Toggles and segmented controls** where the thumb/track contrast comes from raised-vs-inset, not color.
- **Sliders, knobs, dials, gauges** (compass/clock/weather/thermostat style) — concave/convex gradients sell the physical knob.
- **Bottom navigation / tab bars** as one extruded bar with the selected item inset or accent-tinted.
- **Keypads** (calculator/PIN) — grid of soft square/circle keys, pressed state inset. A natural fit: uniform keys, generous spacing.
- **Charts/progress rings** drawn in accent color on the soft surface; the data ink carries the color, the chrome stays monochromatic.

### 2.3 Palette, accent, typography, spacing (search synthesis)

- **Base palettes are low-saturation mid-light neutrals**, often cool blue-gray (the frequently cited `#e0e5ec` family with dark shadow `#a3b1c6`, light shadow `#ffffff`) or neutral/warm grays (`#e0e0e0`, `#ecf0f3`, warm sand variants). One base hue tints everything, shadows included.
- **Accent is used sparingly and functionally**: one saturated accent (indigo/violet-blue is the most common in examples, e.g. `#5b5fc7`-family) reserved for the primary action, active/selected state, progress/data, and focus indication. Because the surfaces are monochromatic, a single accent reads very loudly — that's the point; two or three competing accents destroy the calm. Semantic colors (success/warning/error) still needed, kept muted.
- **Typography is rounded geometric sans** in most examples (Nunito is the repeatedly cited pairing), headings heavy (700–800), body regular with generous line-height (~1.5–1.6), modest type scale (ratio ≈1.2). For Arabic/English apps the equivalent move is a rounded-friendly Arabic face paired at matched weights, with primary text dark and high-contrast (see §2.5) — never light-gray text on the soft base.
- **Spacing is generous by necessity**: soft shadows need room to fall without overlapping neighbors (common token scales: 8/12/16/24/32/48/64; ≥24 between major soft elements). Cramped soft UI turns to mud — density is the enemy, so list-heavy screens need either fewer soft elements or much subtler depth.
- **Radius is large**: roughly 12–16 small, 20–24 cards, 32 hero surfaces, full circles for icon buttons/knobs. Sharp corners essentially don't exist in the style.

### 2.4 Dark variants

- Dark soft UI exists in the listing (dark/light sport app) and in practice uses a **mid-dark desaturated base** (charcoal/slate, not pure black — pure black clamps the dark shadow per §1.2) with the light shadow as a slightly lifted version of the base and the dark shadow near-black.
- Intensity usually needs to be **higher** than light theme for the same perceived depth, and the light-side shadow does most of the work.
- Accent saturation should be slightly reduced on dark to avoid vibration; text flips to near-white with the same contrast discipline.
- Expect dark soft UI to look moodier and less "plastic"; it suits media/fitness/night contexts (as in the sport-app shot) more than productivity tools.

### 2.5 The accessibility problem (must be encoded in the skill, not discovered later)

Consistent across sources: pure neumorphism's element boundaries are **sub-3:1 contrast** against the background, failing WCAG non-text contrast for interactive components, and muted gray text on the base commonly fails AA (≈2.2:1 in cited examples). Buttons can be indistinguishable from static cards, especially in bright light or for low-vision users. Mitigations that keep the aesthetic:

- Text/icons always high-contrast (dark navy/near-black on light base; ≥4.5:1 body text) — the softness lives in surfaces, never in information.
- Primary actions get accent fill or accent text/icon, not just a raised shape.
- Selected/pressed state must not rely on inset shadow alone: add accent color, icon change, or label weight change.
- Visible focus indication (accent ring) for keyboard/switch access; minimum 48dp touch targets regardless of how soft the visual is.
- Optional hairline border (very low-opacity dark on light theme) on critical interactive elements to define the boundary — a deliberate, slight break from purity that buys usability. The "modern clear Soft UI" direction (clear accent, dark high-contrast primary text, colored icons/selected states) already points this way.
- Don't use pure soft UI for dense, scan-heavy, or safety-critical flows; it's strongest for control surfaces, players, dashboards with few big elements, and brand moments.

### 2.6 Where it fits by app type (synthesis)

Strong fits: media/player controls, timers/clocks, calculators/keypads, smart-home/router controls (toggles, dials), fitness/wellness dashboards, expense app summary cards + big action buttons. Weak fits: long settings lists, file browsers, chat, data tables, forms with many fields — there, use soft surfaces for headers/cards/actions and flatter, higher-contrast rows inside.

---

## 3. Sources

- https://neumorphism.io/ — tool, defaults, controls; formulas verified against its shipped JS (shade function, shape gradients, light-source map, slider auto-rules).
- https://dribbble.com/tags/soft-ui — tag listing inventory (titles/views; images not inspected, crawl 2025-05-17).
- Pattern/accessibility synthesis cross-checked via search results:
  - https://skillmd.com/skills/curiositech/neumorphic-web-design
  - https://www.agencewagner.com/webdesigns/examples/Neumorphism.html
  - https://claude-design-skills.convoke.software/styles/neumorphism
  - https://www.boundev.ai/blog/neumorphic-ui-design-css-guide

## 4. Coverage limits

- Neumorphism.io: fully characterized (controls, ranges, defaults, formulas, shapes, light sources) from the rendered tool + its code. The blur CSS↔Flutter conversion factor is an approximation to verify visually; no Flutter code was compiled or device-tested in this research.
- Dribbble: listing-level only (24 first-page shots, text). No shot images were viewed, downloaded, or copied; visual-pattern claims are labeled synthesis from the search sources above, and specific-shot descriptions were deliberately not invented.
