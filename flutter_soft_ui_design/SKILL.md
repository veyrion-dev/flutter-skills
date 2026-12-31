# Flutter Soft UI (Neumorphism) design

Use this skill whenever the user asks to design, restyle, review, or build a
Flutter interface in Soft UI / Neumorphism style — «تصميم Soft UI»،
«نيومورفيزم»، «واجهة ناعمة بظلال مزدوجة» — or when an app's agreed design
language is Soft UI and a screen, component, theme, or palette must be
produced or judged. It owns the visual system: color, shadow, shape, states,
components, motion feel, RTL behavior, accessibility, and paint cost.

Companion skill: `flutter_programming` in this repository (Dart/Flutter
engineering, version checks). This skill decides how Soft UI looks and
behaves; that one decides how the app is built and proven. Your project's own
master rules, where they exist, win on any conflict.

Grounding: the token values and component names below (`SoftThemeData`,
`SoftSurface`, `SoftButton`, …) come from an example reference design system.
Treat them as a concrete vocabulary to recreate locally in your project rather
than inventing a second system per screen.

## Direction: modern CLEAR Soft UI, not pure neumorphism

Pure 2020 neumorphism (monochrome everything, state shown by shadow alone)
is explicitly rejected. The standing direction:

- Soft extruded/inset surfaces with dual light/dark shadows and large corners.
- **One clear accent color** for the primary action, selected states, focus,
  and progress. Because surfaces are monochromatic, one accent reads loudly;
  two or three competing accents destroy the calm.
- **Dark, high-contrast primary text** on light base (near-white on dark).
  Softness lives in surfaces, never in information.
- **Colored icons and selected states**; secondary surfaces stay near the
  background color.
- Arabic + English, correct RTL/LTR, Auto/Arabic/English setting, dark mode.
- Spring press motion (scale ≈ 0.97, spring back), **no ripple anywhere**.
- Original icons designed for the app, never generic/stock/placeholder;
  in-app icons are real drawn shapes, never letters or generic glyphs.
- Quality over speed: inspect every screenshot yourself before sending it as
  proof; built / rendered / device-proven are separate claims.

## When Soft UI fits — and when it does not

Strong fits: control surfaces you "press" — media players, timers/clocks,
calculators and PIN keypads, smart-home/router toggles and dials, fitness
dashboards, summary cards + big action buttons (e.g. expense apps), settings
hubs with few large elements, brand/onboarding moments.

Weak fits — do not soften everything: dense lists, chat, data tables, file
browsers, long forms, scan-heavy or safety-critical flows. There, use soft
surfaces for headers, summary cards, and primary actions, and flatter,
higher-contrast rows (`SoftDepth.flat`/`low`) inside. Density is the enemy:
cramped Soft UI turns to mud, and dozens of blurred shadows jank scrolling.

## The core illusion and its two load-bearing rules

A Soft UI element looks molded from the same material as the screen —
extruded from it or pressed into it — defined **only** by two soft shadows.
There is no border and no fill contrast; edges exist where shadows fall.

1. **Same-color rule.** Surface color == background color, exactly (or so
   close that only shadows separate them). One base token drives scaffold
   background, cards, buttons, inputs. A surface on a differently colored
   parent must adopt that parent's color or the effect collapses into an
   ordinary card with weird shadows. Gradients/images/translucent fills
   behind an element destroy the reading; keep the backdrop flat base color.
   An element with shadows removed being invisible is correct, not a bug.
   In Flutter the color lives inside `BoxDecoration.color` (a `Container`
   cannot have both `color` and `decoration`).
2. **One light source app-wide.** Default: top-left (northwest), 45°
   diagonal. Raised element: light shadow toward the light
   `Offset(-d, -d)`, dark shadow away `Offset(+d, +d)`, equal blur/spread.
   Mixing light directions between components instantly breaks the illusion.
   Note the sign convention tutorials get wrong: +x is right, +y is down, so
   (+,+) is bottom-right (dark shadow) and (−,−) is top-left (highlight).

## Color system

### Base token and headroom

The base must sit in a mid-light (or mid-dark) band with headroom both ways:
pure white cannot get a lighter highlight, pure black cannot get a darker
shadow — both clamp and the effect dies on one side. Low-saturation neutrals,
often cool blue-gray or warm gray; one base hue tints everything, shadows
included.

### Deriving shadow shades (never hand-pick per surface)

Two equivalent derivations; pick one per project and tokenize the result:

- **Multiplicative (neumorphism.io's exact formula):** per RGB channel
  `c' = clamp(round(c × (1 ± intensity)), 0, 255)`; dark uses `−intensity`,
  light uses `+intensity`. Default intensity 0.15; working band ≈ 0.08–0.20
  in light theme (0.06–0.08 subtle/premium, 0.12–0.15 pronounced — the clear direction's
  clear direction defaults to the clearer end for interactive elements,
  subtler for large background cards). Dark theme usually needs slightly
  higher intensity; the light-side shadow does most of the work.
- **HSL lightness shift:** `HSLColor.fromColor(base)`, light = lightness
  +0.10…0.15, dark = −0.10…0.15 (clamped). Keeps hue/saturation of a tinted
  base in both shadows.

Derive **opaque** shades of the base. Low-alpha white/black overlays
(e.g. `Colors.white12`) depend on what's underneath and desaturate tinted
bases — the classic tutorial mistake. Worked check: base `#E0E0E0` at
intensity 0.15 → dark `#BEBEBE`, light clamps to `#FFFFFF`.

```dart
Color softShade(Color base, double factor) {
  int channel(double v) => (v * 255 * (1 + factor)).round().clamp(0, 255);
  return Color.fromARGB(255, channel(base.r), channel(base.g), channel(base.b));
}
// dark shadow: softShade(base, -intensity); light: softShade(base, intensity)
// (Color.r/g/b are the newer double accessors; older SDKs: red/green/blue.)
```

### Concrete palettes (example reference tokens)

Light — modern clear Soft UI:

| Token | Hex | Role |
|---|---|---|
| background / surface | `#E7EBF2` | base; scaffold == surfaces |
| shadowDark | `#C2C9D6` | bottom-right shadow |
| shadowLight | `#FFFFFF` | top-left highlight |
| textPrimary | `#1B2432` | dark high-contrast text |
| textSecondary | `#46536A` | secondary text (still AA on base) |
| accent / onAccent | `#067647` / `#FFFFFF` | primary action, selected, focus |
| error / warning / success | `#B42318` / `#B54708` / `#067647` | semantic, muted |

Dark — charcoal, not pure black:

| Token | Hex | Role |
|---|---|---|
| background / surface | `#23262E` | base with headroom both ways |
| shadowDark | `#15181F` | near-black dark shadow |
| shadowLight | `#31363F` | lifted highlight |
| textPrimary | `#F2F4F8` | near-white text |
| textSecondary | `#B9C2D2` | secondary text |
| accent / onAccent | `#32C48D` / `#04241A` | desaturate accent slightly on dark |
| error / warning / success | `#FF9A8A` / `#FFC46B` / `#32C48D` | semantic, lightened |

Classic alternatives for inspiration only: `#E0E0E0` neutral, `#E0E5EC`
blue-gray (dark shadow `#A3B1C6`), `#ECF0F3`. Changing the base means
re-deriving both shadows and re-checking text contrast — never swap the base
alone. Accent is per-app identity (pass `accent:`/`onAccent:` to the theme);
keep exactly one.

### Contrast guardrails (non-negotiable)

Pure neumorphism boundaries are sub-3:1 against the background and fail WCAG
non-text contrast (1.4.11); muted gray text on base commonly fails AA.
Mitigations are part of the style, not extras:

- Body text ≥ 4.5:1, large text ≥ 3:1 against the base; verify both themes.
- Primary actions get accent fill (or accent text/icon), never just shape.
- Selected/pressed/focused never by shadow alone: accent color, icon change,
  label weight, or an accent ring (1.5px `borderColor` on the surface).
- Optional hairline border (very low-opacity dark on light) on critical
  interactive elements — a deliberate small break from purity for usability.
- Embossed same-color text (`TextStyle.shadows` dual-shadow trick) is
  decoration only — headlines/watermarks, never labels or body text.

## Shadow system and depth scale

Parameters: `offset` distance `d` (relief height), `blurRadius` (softness;
too small reads as a border), `spreadRadius` (keep 0–1; large spread = halo
outline). Ratios: **blur ≈ 2–2.5× d** in Flutter (neumorphism.io's CSS model
is blur 2–3× distance, distance ≈ size/10; CSS blur looks softer than
Flutter's sigma-based blur at the same number, so start at half to
two-thirds of a CSS value and eyeball it on device).

Depth tokens (`SoftDepth` in the example token system; blur = offset × 2.2):

| Token | Offset | Blur | Use |
|---|---|---|---|
| `flat` | 0 | 0 | dense list rows, quiet surfaces |
| `low` | 4 | 8.8 | chips, small controls, list cards |
| `medium` | 7 | 15.4 | default cards/buttons |
| `high` | 10 | 22 | hero panels, floating bottom bar, dialogs |

Scale depth to element size: small elements d 3–5, cards/buttons d 6–10,
hero surfaces up to ~12. Depth is one knob — offset and blur move together;
never tune one shadow independently of its pair.

**Shadow breathing room:** a shadow reaches roughly `d + blur` beyond the
element on each side. Budget padding ≥ that reach around soft elements,
especially at screen edges and in scroll views; `ClipRRect`, tight
`ListView` padding, and hard-clipping `Stack`s slice the soft edge. Reserve
bottom padding for a floating bottom bar plus its margins on every screen.

## Shape, spacing, typography

- **Radius scale** (`SoftRadii`): sm 14 (small controls), md 20 (buttons,
  icon buttons), lg 28 (cards, default surface), xl 36 (panels/sheets),
  pill 999 (chips, segmented, switch track), circle for icon buttons/knobs.
  Radius ≈ 1/6 of element size is the generator's proportion; beyond ~30% of
  the smaller dimension a rectangle becomes a pill — intentional only for
  chips/buttons. No sharp 90° corners on soft surfaces. Clip children with
  the same radius so images/content don't poke out.
- **Spacing scale** (`SoftSpacing`): 2/4/8/12/16/24/32/48. Generous by
  necessity — ≥24 between major soft elements so shadows don't overlap into
  mud. Use tokens, not magic numbers.
- **Typography:** rounded-friendly geometric sans pairing; headings heavy
  (700–800), body regular, line-height ≈1.35–1.6, modest scale (ratio ≈1.2).
  Reference scale: display 32/800, headline 26/800 & 22/700, title 19/700 &
  16/700, body 16 & 14, small 12.5 secondary, labels 15/700, 13/600,
  11.5/600. Font family is the app's choice but must truly cover its
  scripts — for Arabic + Latin bundle a proven Arabic companion plus a Latin
  face and pass `fontFamily`/`fontFamilyFallback` to the theme; never ship a
  family that renders Arabic as boxes or fallback mush. Primary text always
  the high-contrast token; never light-gray text on the soft base.

## Surface states

| State | Construction | Typical use |
|---|---|---|
| Flat | base fill, no shadow (`SoftDepth.flat`) | dense rows, quiet areas |
| Raised | base fill + dual outer shadows | cards, resting buttons |
| Convex | raised + gradient light→dark (top-left→bottom-right), stops `shade(+0.07)`→`shade(−0.10)`, midpoint = base | domed knobs, hero circular buttons |
| Concave | raised + gradient reversed `shade(−0.10)`→`shade(+0.07)` | shallow wells, dials |
| Pressed / inset | shadows inside: dark inner top/left walls, light inner bottom/right | active button, selected well, text field, slider track |
| Disabled | flatten + desaturate content + fade text/icon | never shadow-removal alone |
| Selected | inset or raised **plus accent** fill/icon/label | chips, tabs, toggles |
| Focus | accent ring 1.5px around the surface | keyboard/switch access, field focus |
| Hover (desktop/web) | deepen slightly or accent tint; keep light direction | pointer platforms only |

Flutter's `BoxShadow` has **no inset flag** (unlike CSS). Pressed/inset is
painted by hand: a `CustomPainter` drawing a hollowed rounded-rect frame
(page minus shape, even-odd fill) blurred and clipped inside the shape —
dark frame shifted toward the light, light frame away. That is exactly what
The example system's inset painter does (offset ×0.8, blur ×0.7 of depth).
Cheap fake when true inset is overkill: slightly darker flat fill + outer
shadows removed + 1px inner top highlight. Animate raised→pressed over
120–200 ms (decoration interpolation / scale), spring curve
`Cubic(0.34, 1.4, 0.64, 1)`; respect `MediaQuery.disableAnimationsOf`.

## Component recipes

Default to your own design-system components; recipes below name an example API and
the design rule each encodes. Hand-rolling equivalents must match behavior:
semantics on every control, ≥48dp targets, spring press, no ripple.

### Theme installation (ThemeExtension + Material 3)

```dart
MaterialApp(
  theme: SoftTheme.light(accent: myAccent, fontFamily: myFont),
  darkTheme: SoftTheme.dark(accent: myAccentDark, fontFamily: myFont),
  themeMode: ThemeMode.system, // + in-app Auto/Arabic/English & theme choice
  home: const HomePage(),
)
```

`SoftThemeData` rides as a `ThemeExtension` (with `copyWith`/`lerp`), read
via `context.soft.accent` etc.; `SoftTheme` also builds the Material 3
`ColorScheme` (primary = accent, surface = base, outline = shadowDark),
text theme, `scaffoldBackgroundColor = background`, and
`splashFactory: NoSplash` + transparent highlight so no ripple sneaks back
through stock widgets. Custom palette: build `SoftThemeData` directly and
use `SoftTheme.fromData`. Never hardcode white/gray shadows in widgets —
tokens per brightness or the dark theme breaks.

### SoftSurface / SoftCard — the foundation

```dart
SoftSurface(
  style: SoftSurfaceStyle.raised, // raised | inset | flat
  depth: SoftDepth.medium,
  radius: SoftRadii.lg,
  padding: const EdgeInsets.all(SoftSpacing.lg),
  child: content,
)
SoftCard(onTap: open, semanticLabel: '…', child: content) // pressable card
```

Raised = dual outer shadows from theme tokens; inset = inner-shadow painter;
flat = no shadow for long lists. `borderColor` draws the focus/accent ring.
Hand-rolled equivalent:

```dart
Container(
  decoration: BoxDecoration(
    color: soft.surface, // == scaffold background
    borderRadius: BorderRadius.circular(SoftRadii.lg),
    boxShadow: soft.raisedShadows(SoftDepth.medium),
  ),
  child: ClipRRect(borderRadius: BorderRadius.circular(SoftRadii.lg), child: child),
)
```

### Buttons — one clear action per screen

`SoftButton(label, onPressed, variant, icon, loading, expand)`:
`primary` = accent fill + onAccent label (the one clear action);
`secondary` = raised soft surface, high-contrast label; `ghost` = flat, for
quiet actions inside cards/dialogs. Min height 52, press scale 0.97 spring,
no ripple, loading state blocks re-tap. `SoftIconButton(icon, onPressed,
selected, size: 52, radius: SoftRadii.md)` — selected = accent treatment,
semantic label required (icon-only controls are invisible to screen readers
without it). Press behavior is shared via `SoftPressable` (scale + semantics
button/selected/toggled/checked + reduced-motion respect); reuse it for any
custom tappable soft element instead of raw `GestureDetector`.

### Inset text field

`SoftTextField` — inputs sit *in* the page while buttons rise *from* it:
inset surface, focus draws accent ring, error text shown under the field and
announced (never color alone), label/hint in secondary→primary contrast.
Search boxes same recipe. Keep ≥48dp height, reserve keyboard-open layout
checks in QA, and never put a raised field next to raised buttons — the
in/out contrast is what makes forms scannable.

### Switch, checkbox, radio, slider

- `SoftSwitch`: inset track, raised thumb, accent fill when on;
  direction-aware (thumb travels toward inline end); toggled semantics.
- `SoftCheckbox`: inset well empty, accent-filled with check when on —
  state is shape + color, never color alone.
- `SoftRadio<T>`: one-of-many, same well/accent language.
- `SoftSlider`: inset track, accent fill from inline start, raised thumb,
  RTL-aware, adjustable via accessibility increase/decrease actions.
  Knob/dial variants may use convex gradient on the thumb.

### Chip and segmented control

`SoftChip`: unselected = quiet raised pill; selected = accent fill +
on-accent label (reads instantly). `SoftSegmentedControl<T>` (2–5
`SoftSegment`s): inset track with a raised pill sliding with spring under
the selected segment, RTL/LTR correct. Selected state always accent-backed,
not inset-only.

### Bottom bar

`SoftBottomBar` (2–5 `SoftBottomBarItem`s): floating raised bar, pill
indicator slides with spring under the selected destination (accent
icon/label), optional raised accent center action (even destination count so
it sits in the middle). Reserve bottom content padding = bar height +
margins + safe area on every screen; check keyboard-open state. Selected
destination must differ by accent + indicator, not shadow depth alone.

### Card, list tile, icon badge, feedback

- `SoftCard`: raised content card; `onTap` adds standard press + semantics.
- `SoftListTile`: row on soft surface; in long scrolling lists force
  `SoftDepth.flat`/`low` (blur budget, below).
- `SoftIconBadge`: small soft badge, **colored** icon inside (category icons
  in expense-style lists) — chrome monochromatic, data ink colored.
- `SoftProgressBar`: inset track, accent fill animating to value 0–1, fills
  from inline start. Charts/progress rings likewise accent-drawn on soft
  surface.
- Dialogs/bottom sheets: raised surface, xl top corners, drag handle on
  sheets, clear `SoftButton` actions (confirm = primary, cancel = ghost/
  secondary); scrim keeps the sheet's base color reading correctly.

### Keypads, players, dials

Uniform soft keys (circle or md radius), generous gaps (≥12–16), pressed =
inset + accent glyph flash; circular transport buttons convex/flat flipping
to inset when active; gauges/knobs concave/convex gradients with accent
needle/value. These are Soft UI's home turf — spend depth budget here.

## RTL and Arabic rules

- **Light direction is physical, not directional:** keep light from top-left
  in both LTR and RTL; do not mirror shadows with `Directionality`, or the
  app's lighting flips per language. (Package comments say "top-start" —
  treat the shipped behavior as the reference and keep it consistent; the
  rule is one direction everywhere, decided once.)
- Layout uses directional geometry: `EdgeInsetsDirectional`,
  `AlignmentDirectional`, start/end padding; isolate Arabic text containing
  Latin names/numbers/URLs for correct bidi order.
- Direction-aware controls flip their *travel*, not their lighting: switch
  thumb, slider/progress fill, segmented indicator, bottom-bar indicator
  move toward inline end in RTL.
- Verify Arabic and English device locales, not only the build machine
  default; language setting Auto/Arabic/English applies immediately and
  persists. Check Arabic font rendering, digit shaping choice, and largest
  text scale in both languages before calling a screen done.

## Accessibility checklist

- Tap targets ≥ 48dp (buttons/icon buttons ship 52); spacing prevents
  shadow-overlap mis-taps.
- Semantics on every control: button/selected/toggled/checked/enabled +
  label; icon-only controls always labeled; errors announced, not just red.
- State never by shadow or color alone — pair with accent, icon, check,
  label weight, or shape change.
- Visible focus ring (accent, 1.5px) for keyboard/switch/remote navigation;
  hover state on pointer platforms.
- Text contrast verified per theme (≥4.5:1 body); test bright-light
  legibility mentally — if a boundary vanishes outdoors, add accent/hairline.
- Reduced motion: `disableAnimations` kills press scale/spring travel.
- Largest text scale + bold text: no clipped labels inside fixed-height
  soft controls; allow growth or ellipsis with semantics intact.

## Performance: the blur budget

Two large-blur shadows per element are GPU-expensive raster work; inset
painting adds a blurred frame per surface. Rules:

- Modest blur: cards ≤ ~22 (`SoftDepth.high`), list rows flat/low; fewer,
  larger soft surfaces beat softening every row.
- `const` decorations/widgets where values allow; identical surfaces should
  not rebuild shadow objects.
- `RepaintBoundary` around static soft surfaces in scrolling lists; keep
  animated elements (pressing button, sliding indicator) in their own layer.
- Never animate `blurRadius` on many elements at once; animate scale/offset
  of one element. No `BackdropFilter` blur on scrolling cards, ever.
- Profile in release/profile mode on a real mid-range phone before calling a list smooth; emulator smoothness
  proves nothing. Count blurred surfaces on the longest list screen during
  review and cut depth there first.

## Packages verdict (checked 2026-12-31 — re-verify before adopting)

Default: **hand-roll** your own components. Raised = two stock
`BoxShadow`s, no package; inset = own painter. Zero dependency risk, full
token/animation/semantics control, framework types everywhere.

- **`flutter_inset_box_shadow` 1.0.8 — never add.** Abandoned (last release
  2022-04-08; author lost publisher access and re-published as
  `flutter_inset_shadow`), and pub.dev analysis on Flutter 3.50.1/Dart 3.14
  reports a compile error (`hashValues` removed) — treat as broken on
  current Flutter. Its import-swap pattern (`hide BoxDecoration, BoxShadow`)
  is also friction-prone.
- **`flutter_inset_shadow` ^2.0.3 — evaluate-only.** Same API, maintained
  into 2024, healthy score. Only if inset surfaces are everywhere and
  prototype speed matters; verify analyze + golden screenshots on the
  project's actual Flutter first, contain it in the design-system layer.
- **`flutter_neumorphism_ui` ^1.0.2 — prototype/demo only.** One surface
  widget (`FlutterNeumorphism` + `NeumorphismStyle`, auto shadows, flat/
  pressed, circle), not a kit: no theming, no animation, no semantics/focus,
  light-theme examples only, tiny adoption (~8 likes). If used: pin version,
  wrap behind own widget, **never the legacy `FlutterNeumorphisms` widget**,
  golden-test pressed/circle/dark before shipping. Production apps:
  own design-system widgets; packages at most as paint primitive.

Audit any design package before adoption: maintenance date, pub points,
license, SDK floor, native code (none expected), and whether it respects
tokens/dark/RTL/semantics. A pretty README screenshot is not evidence.

## Neumorphism.io workflow

Use https://neumorphism.io/ to tune a base color interactively (color,
size, radius, distance, intensity, blur, shape flat/pressed/concave/convex,
light corner; palette shareable via URL hash), then translate — never paste
CSS numbers blindly:

| CSS from tool | Flutter |
|---|---|
| `background` on element and page | `BoxDecoration(color: base)`, base == scaffold |
| `box-shadow: d d b dark, -d -d b light` | `boxShadow: [BoxShadow(color: dark, offset: Offset(d, d), blurRadius: b'), BoxShadow(color: light, offset: Offset(-d, -d), blurRadius: b')]` with b' ≈ ½–⅔ of CSS blur, verified visually |
| `box-shadow: inset …` (Pressed) | not supported by `BoxShadow` → inset painter / package verdict above |
| `linear-gradient(145deg, c1, c2)` | `LinearGradient(begin: Alignment.topLeft, end: Alignment.bottomRight, colors: [c1, c2])` for top-left light |
| `border-radius: r` / `50%` | `BorderRadius.circular(r)` / `BoxShape.circle` (square only) |
| Size slider | not exported; use ratios: distance ≈ size/10…size/15, blur ≈ 2–3× distance as upper bound, tuned down for repeated elements |
| Intensity | shade formula above; tokenize result per brightness |

Record the chosen base/intensity/depth as tokens in the theme; the tool is
for exploration, the token file is the source of truth.

## Inspiration use (Dribbble and elsewhere)

Browse https://dribbble.com/tags/soft-ui for pattern vocabulary — players,
banking, fitness, dials/gauges, keypads, element kits — where the style is
strongest: controls you press. Rules: extract patterns (component shapes,
palette families, spacing generosity), **never copy a design**, layout, or
asset; recognizable-product redesigns are concepts, not specs. Most shots
are pure-neumorphism demos with no accessibility/dark/RTL story — apply
the clear direction and this skill's guardrails before building anything
inspired by them. State the pattern you borrowed and what you changed.

## Design QA checklist

Before calling any Soft UI screen done, render and inspect it yourself:

- [ ] Light + dark, Arabic RTL + English LTR screenshots of every core
      screen (home, main task, settings, empty/first-run, changed screens).
- [ ] Same-color rule holds: no surface floats on a mismatched parent;
      shadows unclipped at edges/in scroll views (breathing room present).
- [ ] One light direction everywhere; pressed/inset states read correctly.
- [ ] Exactly one primary accent action per screen; selected/focus states
      visible without squinting; disabled reads disabled.
- [ ] Text contrast both themes; no embossed/gray body text; Arabic glyphs
      real (no boxes), bidi order correct with numbers/Latin mixed in.
- [ ] Largest text scale, keyboard open, gesture + 3-button navigation,
      bottom-bar clearance, rotation/resize where supported.
- [ ] Empty/loading/error/offline/permission states designed, not just the
      happy path; no dead buttons or placeholder surfaces.
- [ ] Press feel: scale 0.97 spring, no ripple anywhere (check stock
      widgets too), reduced-motion respected.
- [ ] Blur budget: count soft surfaces on longest list; depth cut where
      needed; profiled on real mid-range device or explicitly unproven.
- [ ] Golden tests for core components/screens where the project uses them;
      report exact test counts and unchecked areas honestly.

## Pitfalls (each one seen in tutorials, packages, or practice)

1. Surface color ≠ background (incl. forgetting `Scaffold.backgroundColor`)
   — teaches a gray card, not Soft UI.
2. Pure white/black base — highlight/shadow clamps, effect half-dead.
3. Low-alpha white/black shadow overlays instead of opaque derived shades.
4. Wrong offset signs / swapped corner comments copied from tutorials:
   dark shadow is bottom-right (+,+), highlight top-left (−,−) for
   top-left light.
5. Inconsistent light direction per component, or mirroring shadows in RTL.
6. Blur too small (hard border look) or huge everywhere (mud + jank);
   spread > 1 halo outlines.
7. Shadows clipped by tight padding/`ClipRRect`/scroll viewport edges.
8. State by shadow alone: selected/focused/disabled invisible to many users.
9. Monochrome primary action; or accent sprayed everywhere until nothing
   is primary.
10. Embossed or light-gray text for content; contrast never checked in dark.
11. Ripple left enabled on stock widgets inside a soft screen.
12. Adding `flutter_inset_box_shadow` (abandoned/broken) or the legacy
    `FlutterNeumorphisms` widget; adopting any package from screenshots.
13. Hardcoded shadow colors in widgets — dark theme silently broken.
14. Softening dense lists/chat/tables wholesale; depth not cut in lists.
15. Copying a Dribbble shot's layout/assets instead of borrowing patterns.
16. Calling it smooth/done from emulator or a single happy-path screenshot;
    device proof and both-language/theme renders are separate claims.
17. Dated Dart style from tutorials (`Key? key`, missing `const`) — write
    modern code (`super.key`, const where possible); verify APIs against
    the project's actual Flutter/Dart SDK (version-check rule).

## Sources and honest limits

Checked 2026-12-31; summaries in own words, short values/patterns only:

- Medium / Flutter Community, "Basics of Neumorphism in Flutter"
  (2020-01-18): https://medium.com/flutter-community/basics-of-neumorphism-in-flutter-f4d678ef08d1
  — trend-era basics; its code values live in screenshots and were not
  extractable; no ratios/derivation/accessibility guidance.
- GeeksforGeeks, "Neumorphism in Flutter" (2022-04-08, updated 2025-07-23):
  https://www.geeksforgeeks.org/flutter/neumorphism-in-flutter/ — full
  no-package demo; contains the offset/comment/background errors corrected
  above; one static raised container, no states/theming/dark/a11y.
- flutter_inset_box_shadow docs + pub.dev metadata (1.0.8, abandoned,
  analysis error on current Flutter):
  https://pub.dev/documentation/flutter_inset_box_shadow/latest/ and
  https://pub.dev/packages/flutter_inset_box_shadow ; successor
  `flutter_inset_shadow` noted from its changelog.
- flutter_neumorphism_ui pub.dev (1.0.2):
  https://pub.dev/packages/flutter_neumorphism_ui — README/metadata read;
  source not audited, pressed rendering unproven.
- Neumorphism.io: https://neumorphism.io/ — controls/formulas verified
  against the tool itself; CSS→Flutter blur factor is an approximation to
  verify visually.
- Dribbble soft-ui tag: https://dribbble.com/tags/soft-ui — listing-level
  category inventory only; shot images not inspected/downloaded/copied.
- An example local design-system package: token
  values, component inventory, and API quoted from its source.

Limits: no code was compiled or device-tested for this skill; snippets are
patterns to verify with analyze/tests/screenshots in the real project.
Package figures are 2026-12-31 snapshots — re-check maintenance/score/SDK
compatibility at adoption time. Detailed research notes ship in
`references/` (01-tutorials, 02-packages, 03-tools-inspiration).
