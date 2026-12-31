# Soft UI / Neumorphism in Flutter — tutorial research notes

Checked: 2026-12-31. Summaries in my own words; short values/code patterns noted for the design skill. No large copied text.

## Sources

1. **Medium / Flutter Community — "Basics of Neumorphism in Flutter"** by Oliver Atienza.
   URL: https://medium.com/flutter-community/basics-of-neumorphism-in-flutter-f4d678ef08d1
   Published **2020-01-18**, ~3 min read. Short trend-era explainer.
   **Access limit:** the page text fetched fully, but its code samples are embedded as images ("Press enter or click to view image in full size"), so the exact numeric values in its screenshots were **not** extractable from the fetched text. Everything below from this source is what its prose states; no values were invented for it.

2. **GeeksforGeeks — "Neumorphism in Flutter"**.
   URL: https://www.geeksforgeeks.org/flutter/neumorphism-in-flutter/
   Published **2022-04-08**, last updated **2025-07-23**. Beginner step-by-step with full code, no external packages.
   **Access:** full text and code fetched (300 lines). Note the "updated" date did not modernise the code (see weaknesses).

---

## 1. Core concept (both sources agree)

- Neumorphism / Soft UI makes an element look **extruded from (or pressed into) the same material as the screen**, rather than floating above it like Material elevation or sitting flat on it.
- The illusion is created **only by two soft shadows**: one lighter than the surface on the side facing an imaginary light source, one darker on the opposite side. There is no visible border and no fill contrast — the element's edges exist only where the two shadows fall.
- Medium frames it as a "gradual emboss" achieved by playing with `boxShadow`/`shadows` values on any widget that exposes them (workaround needed otherwise); GFG frames it as an elevation effect from two opposite edges relative to a light source.
- In Flutter this is cheap to express because `BoxDecoration.boxShadow` takes a **list** of `BoxShadow`s — exactly the dual-shadow pair the style needs, no custom painting required for the basic raised look.

## 2. The same-colour rule (the load-bearing rule)

- **Surface colour == background colour, exactly.** Both tutorials state this as the essential precondition:
  - Medium: the container's colour must match the background; he recolours the `Scaffold` background to show it, and warns the screen will show "nothing" until shadows are added — that invisibility is correct, not a bug.
  - GFG: widget colour must equal background colour; separation from the background is created purely by `boxShadow`.
- Practical consequences for the skill:
  - Define **one base colour token** and use it for scaffold background, cards, buttons, inputs — every neumorphic surface. If a surface sits on a differently coloured parent (e.g. a sheet over a scrim, a card on a coloured section), the effect breaks unless the surface adopts that parent's colour.
  - When using `Container` + `BoxDecoration`, the colour must live **inside** `BoxDecoration.color` (a `Container` cannot have both `color` and `decoration`); Medium calls this move out explicitly.
  - Gradients, images, or translucent fills behind/under the element destroy the "same material" reading. Keep the backdrop a flat solid of the base colour.
  - The base colour should be a **mid/light tone with headroom both ways**: pure white cannot get a lighter highlight, pure black cannot get a darker shadow. Neither tutorial states this, but it follows directly from the dual-shadow mechanism and explains why examples use light greys (GFG: `Colors.grey[300]`, i.e. #E0E0E0). For dark mode pick a dark-but-not-black base (e.g. #2A2D34-ish) so a lighter highlight still exists. *(Synthesis, not from the tutorials.)*

## 3. Light source and dual-shadow math

### Direction convention (both sources)

- Pick **one light-source angle for the whole screen/app** and never vary it per element — inconsistent light direction is the fastest way to make Soft UI look broken.
- The common choice in both tutorials: light from the **top-left (northwest)**. Medium names this as a 135° angle; GFG takes the top-left corner as the light source.
- Therefore, for a **raised (convex/flat-extruded)** element:
  - **Light shadow** (highlight): offset toward the light → `Offset(-d, -d)`, colour lighter than base.
  - **Dark shadow**: offset away from the light → `Offset(+d, +d)`, colour darker than base.
  - Offsets are **equal and opposite**; Medium states the light shadow takes the opposite offset values of the dark one. Keep blur (and spread) equal on both so the surface reads as evenly lit from one direction. *(Equal-blur is implied by both examples; state it as a rule in the skill.)*

### Parameters

- `offset` (distance `d`): how far each shadow is displaced. Larger `d` = element appears to rise higher / deeper relief.
- `blurRadius`: softness/haziness of the shadow edge (GFG's word). Larger blur = softer, more diffuse, "puffier" surface; too small = hard edge that reads as a border, not soft UI.
- `spreadRadius`: grows/shrinks the shadow shape before blurring. GFG uses `1`. Keep it small (0–1, occasionally negative to tighten); large spread makes a visible halo/outline.
- Working ratio from the examples: **blur ≈ 1.5×–3× the offset distance**. GFG's final code: offset 10, blur 30 (3×, very soft). Its intermediate snippet: offset 10, blur 6 (0.6× — much harder-edged; inconsistent with its own final code, see §8). A sane default for cards/buttons: `d = 6–10`, `blur = 12–24`, `spread = 0–1`, scaled down for small elements (chips, icon buttons: `d = 3–5`, `blur = 6–10`) so shadows don't overwhelm the element. *(Ranges synthesised from the examples + ratio; tutorials give single points, not scales.)*
- Shadow reach matters for layout: a shadow extends roughly `d + blur` beyond the element on each side. Parents that clip (`ClipRRect`, tight `ListView` padding, `Stack` with hard clip) will slice the soft edge. Budget padding ≥ shadow reach around neumorphic elements, especially at screen edges and in scroll views. *(Synthesis; neither tutorial mentions clipping.)*

### GFG's concrete values

- Base/background: `Colors.grey[300]` (#E0E0E0).
- Element: 200×200 container, `BorderRadius.circular(50)` (very round — radius = 25% of size), padding 8, image child in final code.
- Intermediate snippet: dark `Colors.grey` (#9E9E9E) at `Offset(10, 10)`, light `Colors.white12` at `Offset(-10, -10)`, both `blurRadius: 6`, `spreadRadius: 1`.
- Final complete code: dark `Color(0xFFBEBEBE)` at `Offset(10, 10)`, light `Colors.white` at `Offset(-10, -10)`, both `blurRadius: 30`, `spreadRadius: 1`.

## 4. Colour derivation (lighten / darken)

- Neither tutorial gives a formula; both hand-pick colours. What their picks imply:
  - Base #E0E0E0 → dark shadow #BEBEBE is about **34/255 ≈ 13% darker** in each channel; light shadow pure white #FFFFFF is **31/255 ≈ 12% lighter** (clamped at white). So roughly **±10–15% lightness** around the base is the working band for a clearly visible but soft effect.
  - The intermediate snippet's `Colors.white12` (white at 12% opacity over #E0E0E0) is a much weaker highlight — effectively ~#E4E4E4 — and would look almost invisible; the final code's switch to opaque white is the usable version. Lesson: **derive opaque shades of the base colour**, don't rely on low-alpha white/black overlays, whose result depends on what's underneath.
- Recommended derivation for the skill *(synthesis, consistent with the values above)*:
  - Use HSL lightness shifting so hue/saturation of a tinted base (e.g. a warm grey or pale blue-grey) carry into both shadows: `HSLColor.fromColor(base)`, light = lightness +0.10…0.15 (clamp ≤ 1.0), dark = lightness −0.10…0.15 (clamp ≥ 0.0). This keeps shadows looking like the same material in light/shade instead of grey dirt on a coloured surface.
  - Pure black/white shadows at low opacity are the common shortcut (e.g. black 15–20%, white 60–80%) and work on neutral bases, but on saturated/tinted bases they desaturate the shadow; prefer shifted shades of the base.
  - Intensity knob: ±0.06–0.08 lightness = subtle/premium; ±0.12–0.15 = pronounced. The recommended direction is "modern clear Soft UI" with clear accents, so default to the clearer end for interactive elements, subtler for large background cards. *(Tutorials don't cover intensity choice.)*
  - Dark mode: same ±lightness logic around a dark base; highlight must stay visibly lighter than base and dark shadow darker — verify both directions still read, since dark bases compress the dark side.

## 5. States: flat / convex / concave / pressed

The tutorials only build **one state: raised**. Medium shows a finished design screenshot; GFG shows one container. Neither names or implements convex/concave/pressed variants. The skill needs the full state system; the standard model (synthesis, consistent with the dual-shadow mechanism and with how inset-shadow packages model it) is:

- **Flat / raised (default card, resting button):** solid base colour + dual outer shadows as in §3. This is what both tutorials build.
- **Convex (domed, bulging toward viewer):** raised shadows **plus a subtle linear gradient** across the surface from slightly lighter (top-left, light side) to slightly darker (bottom-right). Gradient stops are small shifts of the base (±0.03–0.05 lightness). Reads as a rounded pillow; good for primary buttons / hero elements. Note: with a gradient, `BoxDecoration.color` is replaced by `gradient`; the gradient's midpoint should equal the base colour so edges still blend with the background.
- **Concave (dished, curving away):** raised outer shadows kept (element still sits on the surface) but gradient **reversed** — darker top-left, lighter bottom-right. Reads as a shallow bowl; used for wells, tracks, input fields in some systems. Subtle; easy to overdo.
- **Pressed / inset (active button, selected toggle, text field):** shadows move **inside** the element: dark shade along the top/left inner edges, light along bottom/right inner edges (light still from top-left, so the inner wall facing away from light is dark). Flutter's `BoxShadow` has **no inset flag** (unlike CSS `box-shadow: inset`), so this state needs one of:
  1. `flutter_inset_box_shadow` package — drop-in `BoxShadow(inset: true)` via its own decoration class.
  2. Custom paint / layered gradients faking inner shading.
  3. Cheap approximation: swap to a slightly darker flat fill + remove outer shadows + 1px inner top highlight — reads "pressed" without true inset.
  Animating raised → pressed on tap (shadow distance/blur shrinking, then inset) is the signature Soft UI interaction; use `AnimatedContainer` with a short duration (~120–200 ms) so the decoration interpolates. *(All synthesis — flag in the skill as beyond the two tutorials, to be covered by the package research.)*
- **Disabled:** flatten (shadows near-zero), desaturate content, lower text/icon opacity; never rely on shadow removal alone to signal disabled.
- **Focus/selected:** Soft UI shadows alone are too low-contrast to signal state accessibly — add a clear accent (coloured icon/text, accent ring/border, or filled accent chip). This matches the "clear accent for primary actions, coloured icons/selected states" rule.

## 6. Border radius

- Rounded corners are part of the style: soft geometry, no sharp 90° corners on neumorphic surfaces. Medium adds `borderRadius` to the `BoxDecoration` as the shape-defining step; GFG uses `BorderRadius.circular(50)` on a 200×200 box.
- Scale radius to element size: small controls ~12–16, cards ~20–28, large panels/sheets ~28–36, circular icon buttons = half the size (pill/circle). Radius larger than ~30% of the smaller dimension turns rectangles into pills — intentional only for chips/buttons. *(Scale is synthesis; tutorials give one example each.)*
- Shadows follow the border radius automatically in `BoxDecoration`; keep child clipping (`ClipRRect` with same radius) for images/content so corners don't poke out.

## 7. Code patterns

### Minimal raised container (pattern from both tutorials, cleaned)

```dart
Container(
  width: 200,
  height: 200,
  decoration: BoxDecoration(
    color: baseColor, // == Scaffold backgroundColor
    borderRadius: BorderRadius.circular(28),
    boxShadow: [
      BoxShadow( // dark, away from light (bottom-right)
        color: darkShade,
        offset: Offset(10, 10),
        blurRadius: 24,
        spreadRadius: 1,
      ),
      BoxShadow( // light, toward light (top-left)
        color: lightShade,
        offset: Offset(-10, -10),
        blurRadius: 24,
        spreadRadius: 1,
      ),
    ],
  ),
  child: child,
)
```

Order of the two shadows in the list doesn't matter visually (they fall on opposite sides); keep a consistent order (dark first, light second, as GFG does) for readability.

### Neumorphic text (Medium)

- Same dual-shadow trick via `TextStyle.shadows` (list of `Shadow` with colour + offset + blurRadius): light shadow offset toward light, dark opposite, text colour = base colour. Produces embossed display text.
- Use sparingly: embossed text has **terrible legibility** (same colour as background). Decorative headlines/watermarks only, never body text, labels, or anything the user must read. *(Caution is synthesis; Medium presents it as a fun trick without warnings.)*

### Reusable widget structure

- GFG wraps the demo in a `StatelessWidget` (`NeumorphicDesign`) but hard-codes every value; neither tutorial builds a parameterised reusable component. For the skill, the reusable shape should be a theme-driven component, e.g. `SoftSurface({child, radius, depth, state, padding, onTap})` reading base/light/dark colours and shadow tokens from a `ThemeExtension`, with `depth` scaling offset+blur together. One token set per theme (light/dark) guarantees the single light direction and same-colour rule app-wide. *(Synthesis.)*
- Make decorations `const` where values allow (GFG marks its `BoxShadow`s const) so identical surfaces don't repaint/rebuild shadow objects.

## 8. Errors and weak/outdated advice in the tutorials

### GeeksforGeeks (2022, "updated" 2025 — code not actually modernised)

- **Swapped shadow comments:** the snippet labels the `Offset(10, 10)` dark shadow "top-left corner" and the `Offset(-10, -10)` light shadow "bottom-right" — both backwards. Positive offset moves the shadow **down-right**; the dark shadow sits bottom-right, highlight top-left. The prose also says dark shade for "bottom-left" in one sentence. Anyone copying the comments learns the light model wrong.
- **Wrong offset note:** it claims `Offset(+ve, +ve)` means bottom-left and `(-ve, -ve)` top-right. In Flutter, +x is right, +y is down: (+,+) = **bottom-right**, (−,−) = **top-left**.
- **Inconsistent values between snippet and final code:** blur 6 → 30, light colour `white12` → `white`, dark `Colors.grey` → `#BEBEBE`, with no explanation. The snippet version would look noticeably worse (hard edges, invisible highlight).
- **Final code drops the background colour:** the complete-code `Scaffold` has no `backgroundColor`, so it renders on the default (near-white) background while the container is `grey[300]` — violating the article's own same-colour rule; the screenshot still "works" because grey-on-white reads as a grey card, teaching the wrong lesson.
- **Dated Dart/Flutter style:** `Key? key` + `super(key: key)` instead of `super.key`; missing `const` constructors in places; a `Container` used where `DecoratedBox`/`SizedBox` would do; class named `HomePage` in one snippet, `NeumorphicDesign` in another. Harmless but not current idiom — the skill should use modern style (`super.key`, const where possible).
- **No states, no interaction, no theming, no dark mode, no accessibility, no performance notes.** One static container with an image. Fine as a first demo; not a design system.

### Medium (2020 trend piece)

- Values locked in screenshots (see access limit); prose says "play around with offset, color and blurRadius until you're happy" — no ratios, no colour derivation, no scale guidance. The skill must supply the numbers (§3–§4).
- Presents neumorphic **text** without legibility warning.
- 2020 framing ("design for 2020") — pure neumorphism as a whole-app style has since been widely criticised for usability; current practice is **Soft UI surfaces + clear accents/contrast for content and actions**, not monochrome everything.

### Shared blind spots (skill must fill these)

- **Accessibility/contrast:** the style is inherently low-contrast — shadow-vs-background contrast is typically well under WCAG 3:1 for identifying controls (1.4.11), and same-colour surfaces give no boundary for low-vision users. Mitigations: keep text/icons high-contrast dark-on-light, never encode state/actionability by shadow alone, add accent colour/ring for selected/focused/primary, keep tap targets ≥48dp, test with largest text scale, and don't use embossed text for content.
- **Performance:** every neumorphic surface = two large-radius blurred shadows. Blur is one of the most expensive paint operations; dozens of soft cards in a scrolling list (especially with big blurRadius) can jank on mid-range phones. Mitigations: modest blur (≤24 for cards), `const` decorations, `RepaintBoundary` around static soft surfaces in lists, avoid animating blurRadius on many elements at once, avoid `BackdropFilter` blur on scrolling cards entirely, profile in release mode on a real device before calling it smooth.
- **Dark mode:** unaddressed by both; needs its own base/shade tokens (§2, §4).
- **RTL:** light direction is a physical screen property — keep light from top-left in both LTR and RTL (do not mirror shadows with directionality), or the whole app's lighting flips per language. *(Synthesis; worth stating for ar/en apps.)*

## 9. Takeaways to encode in the skill

1. One base colour token = background = every soft surface; element invisible until shadows added is expected.
2. One light direction app-wide (top-left default); light shadow `Offset(-d,-d)`, dark `Offset(+d,+d)`, equal blur/spread.
3. Default depth: `d` 6–10, blur ≈ 2–2.5×`d` (12–24), spread 0–1; scale down for small elements; budget layout padding for shadow reach, watch clipping.
4. Derive opaque light/dark shades by HSL lightness ±0.10–0.15 from base (subtler ±0.06–0.08); no low-alpha white/black shortcuts on tinted bases; base must have headroom both ways (no pure white/black).
5. Radius scales with element (12–16 controls, 20–28 cards, 28–36 panels, circle for icon buttons).
6. Full state set: flat/raised, convex (gradient light→dark), concave (gradient reversed), pressed/inset (needs inset-shadow package or fake — `BoxShadow` has no inset), disabled (flatten + fade), selected/focus (accent, never shadow alone). Animate raised→pressed ~120–200 ms.
7. Embossed text = decoration only.
8. Accessibility and performance guardrails are part of the style, not optional extras: high-contrast content, accent-signalled states, ≥48dp targets, blur budget, repaint boundaries, real-device profiling.
9. Correct the tutorials' errors explicitly: offset sign meanings, shadow corner labels, background colour in final code, modern Dart style.
