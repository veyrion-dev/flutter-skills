# Soft UI (Neumorphism) Flutter packages — research notes

Checked: **2026-12-31**. Sources read in full (package README + docs landing page) plus pub.dev versions/score metadata via search:
- https://pub.dev/documentation/flutter_inset_box_shadow/latest/
- https://pub.dev/packages/flutter_inset_box_shadow
- https://pub.dev/packages/flutter_neumorphism_ui
- Versions pages for both; score/publisher snippets for likes/points/downloads; successor-package changelog (`flutter_inset_shadow`).

All summaries are in my own words. Short parameter names/defaults are factual API surface.

---

## 1. flutter_inset_box_shadow — inner (inset) shadows

### Metadata (as shown on pub.dev, checked 2026-12-31)
| Field | Value |
|---|---|
| Latest version | **1.0.8** (9 versions total, 1.0.0–1.0.8) |
| First published | 2022-03-15 |
| Last updated (latest release) | **2022-04-08** — no release in ~4.7 years |
| Min Dart SDK | **2.12** (all versions; null-safety era floor, no upper bound shown) |
| Publisher | qoumo.dev (verified publisher) |
| License | **BSD-3-Clause** |
| Likes / pub points / downloads | **93 likes, 60/160 pub points, ~1.9–2.0k downloads** (score page for 1.0.7; publisher page shows same likes/points for 1.0.8) |
| Dependencies | Flutter only, no third-party deps |
| Platforms | Score analysis: **0 of 6 platforms** credited (analysis errors, see risks) |

### What it does / API surface
Flutter's built-in `BoxShadow` has no CSS-style `inset` mode, so a pressed/debossed neumorphic surface cannot be done with stock `BoxDecoration` alone. This package **replaces** two framework classes with drop-in versions:

- `BoxShadow` — same parameters as framework (`color`, `offset`, `blurRadius`, `spreadRadius`, `blurStyle`) **plus `inset: bool` (default `false`)**. All stock properties keep working; mixing inset and outset shadows in one `boxShadow` list is supported.
- `BoxDecoration` — replacement that knows how to paint the extended shadows; otherwise used like the framework one (`color`, `borderRadius`, `shape`, `boxShadow`, …).

Integration is an import swap in every file that uses it:
```dart
import 'package:flutter/material.dart' hide BoxDecoration, BoxShadow;
import 'package:flutter_inset_box_shadow/flutter_inset_box_shadow.dart';
```
Install: `flutter pub add flutter_inset_box_shadow`.

Pressed look = two inset shadows on a surface colored exactly like the background: a light one offset toward the light source (e.g. `Offset(-20,-20)`, white, large blur) and a dark one offset away (`Offset(20,20)`, gray ~`0xFFBEBEBE`), both `inset: true`. Raised look = same pair with `inset: false`. Toggling pressed/raised is just swapping the shadow list (animate with `AnimatedContainer`; note the package's stated transition behavior: when a shadow property changes mid-transition, the old shadow fades out before the new one fades in — i.e. no true interpolation of inset↔outset, expect a crossfade-ish effect, verify visually).

How it renders (per docs): same approach as Blink/Chromium — draw a rectangle hollowed out by an inner rounded rectangle, then blur that hollow shape, clipped inside the box. Implication for the skill: inset blur is real paint work per surface; many large inset surfaces in a scrolling list cost raster time — profile, don't sprinkle everywhere.

### Risks — important, encode as guardrails
1. **Abandoned under this name.** Author lost access to the verified publisher and re-published the same code as **`flutter_inset_shadow`** (2.0.0 changelog says exactly this; latest seen 2.0.3, first published 2024-01-18, last updated 2024-04-04, BSD-3-Clause, ~36–38 likes, 150/160 points, ~33.9k downloads, all 6 platforms). The original name will never get fixes.
2. **Broken on current Flutter.** Pub.dev's own analysis (Flutter 3.50.1 / Dart 3.14.0) reports an **error**: `hashValues` isn't defined for `BoxShadow` (`lib/src/box_shadow.dart:124`) — `hashValues` was removed from the framework — plus deprecated `withOpacity`. Score 60/160, 0/50 for code issues, 0 platforms. Treat `flutter_inset_box_shadow` 1.0.8 as **not compilable on current stable** until proven otherwise in the target project; do not add it to a new app.
3. **Import shadowing friction.** Hiding framework `BoxDecoration`/`BoxShadow` per-file is error-prone: files that forget the `hide` get ambiguous-import errors; other packages/widgets expecting framework `BoxDecoration` (e.g. `ThemeData` decorations, `InputDecoration` borders are different types but similar) won't accept the replacement type where the framework type is required. Keep usage contained in the design-system layer.
4. **No theming/state help.** It's a paint primitive only: no tokens, no pressed-state widget, no animation curve, no accessibility semantics. All of that is on us.
5. Null safety: min Dart 2.12 means null-safe, but the code predates modern lints/APIs (`withOpacity`, `Key? key` style in example). SDK constraint won't block resolution; the compile error above is the real blocker.

### Verdict for the skill
- **Do not depend on `flutter_inset_box_shadow` by that name.** If an inset-shadow package is wanted, evaluate the successor `flutter_inset_shadow` (^2.0.3) in the actual project (analyze + golden screenshot) — same API/import pattern, maintained at least into 2024, far better score/downloads — or vendor a minimal inset painter ourselves (BSD-3 allows with attribution).
- Hand-rolling is very feasible and often better for production apps: raised = two stock `BoxShadow`s (no package at all); pressed = `CustomPainter`/`Decoration` drawing the hollowed-rounded-rect + blur (the Blink trick above), or fake it with inner gradient + border highlight. Hand-rolled = zero dependency risk, full control of tokens/animation, works with framework types everywhere. Package only wins for a quick prototype or many varied inset surfaces where the painter code would be repeated.

---

## 2. flutter_neumorphism_ui — ready-made neumorphic container

### Metadata (as shown on pub.dev, checked 2026-12-31)
| Field | Value |
|---|---|
| Latest version | **1.0.2** (10 versions, 0.0.1–1.0.2; README install line `flutter_neumorphism_ui: ^1.0.2`) |
| First published | 2023-11-16 |
| Last updated (latest release) | **2026-04-28** (~8 months before check date; previous 1.0.1 was ~2 years earlier — sporadic cadence) |
| Min Dart SDK | **3.1** (all versions) |
| Publisher | sanjaysharma.info (verified publisher) |
| License | **MIT** |
| Likes / pub points / downloads | **8 likes, 140/160 pub points, ~792 downloads** (publisher page) |
| Platforms | Android, iOS, Linux, macOS, web, Windows (publisher listing) |
| Dependencies | Not listed in README; no third-party deps advertised (pure widget package — verify in pubspec.lock on adoption) |

### Component inventory — it is ONE widget, not a kit
Despite the name, there is no button/slider/switch/text-field set. You get a single neumorphic **surface container** and compose everything else yourself (the example app builds smart-home, music-player and profile screens purely from this container + stock widgets):

- **`FlutterNeumorphism`** (current API): required `child`; optional `style` (`NeumorphismStyle`), `onTap` (`VoidCallback?` — omit for non-interactive), `width`/`height` (omit = size to content), `padding` (default `EdgeInsets.all(16)`), `margin`.
- **`NeumorphismStyle`**: `color` (default `0xFFE8EDF2`), `borderRadius` (default 16, ignored for circle), `depth` (default 8, documented range 0–20; drives shadow offset+blur together), `type` (`NeumorphismType.flat` = raised, `.pressed` = inset; default flat), `shape` (`BoxShape.rectangle`/`circle`), `lightShadow`/`darkShadow` (`Color?`, auto-computed from `color` when omitted — the package's main convenience).
- **`FlutterNeumorphisms`** (legacy, kept for backward compat): flat parameter list — `backgroundColor`, `topLeftShadowColor`/`bottomRightShadowColor`, per-side blur/spread radii, `topLeftOffset`/`bottomRightOffset`, `borderRadius`, `borderWidth`, `width`/`height`, `onTap`, `child`. No pressed type, no auto shadows. Skill rule: never use the legacy widget in new code.

### Usage patterns worth encoding
- Minimal: `FlutterNeumorphism(child: …)` — auto shadows, sizes to content.
- Card: style with base color + radius + depth, padding, child.
- Circular icon button: `shape: BoxShape.circle`, fixed 60×60, zero padding, `onTap`, icon child.
- Toggle/active state: switch `type` flat↔pressed and reduce `depth` (e.g. 8→3) on tap via `setState` — this is the canonical pressed pattern; note there is **no built-in animation** between states (instant swap unless wrapped in `AnimatedContainer`-style manual interpolation — but the widget exposes no lerp, so animating depth/type smoothly means rebuilding style per frame from an `AnimationController` ourselves).
- Custom shadow colors when auto-computation looks off (dark mode, colored surfaces): pass `lightShadow`/`darkShadow` explicitly.

### Theming
- **No ThemeExtension / InheritedWidget theming.** Style is per-widget; consistency = our own token class/constants passed everywhere. Default color is a fixed light blue-gray — dark mode means explicitly passing dark base + shadow colors per surface; auto-shadow derivation quality on dark/colored bases is unproven by the README (examples are light-theme only).
- No text/icon color guidance, no contrast/accessibility handling, no semantics beyond tap. `onTap` presumably a gesture detector — no Material ink, no focus/keyboard support, no `Semantics(button:)` documented; for real buttons we must add semantics/focus ourselves or wrap.

### Risks
1. **Tiny adoption**: 8 likes, ~792 downloads. Few users = bugs surface late; example-driven development.
2. **Sporadic maintenance**: long gaps (1.0.1 → 1.0.2 took ~2 years, landing 2026-04-28). Recent release is a good sign; cadence is not a guarantee. 140/160 points suggests clean analysis on current SDK at last check.
3. **Single-surface scope**: sliders, switches, inputs, nav bars, pressed text fields all still hand-built; the package saves maybe the shadow math for cards/buttons only.
4. **Pressed implementation unknown from README**: whether `pressed` uses true inset painting or a gradient/border fake isn't documented — must golden-test on device before trusting the look, especially circle + pressed + large radius.
5. **No animation, no theming, no a11y** (above) — the parts a quality bar cares about are exactly the parts we still own.
6. SDK: Dart ≥3.1 is fine for current projects; null-safe. No native code → no Android/Gradle risk, negligible size.

### Verdict for the skill
- Acceptable for a **quick prototype or a single-screen demo** where auto shadow computation speeds things up.
- For production apps, **hand-roll a `SoftSurface`/`SoftButton` in your own design system**: stock dual `BoxShadow` for raised, own inset painter (or successor inset package) for pressed, tokens from theme (light/dark), spring press animation, semantics/focus, RTL-safe. It's one widget's worth of code, removes a low-adoption dependency, and matches the clear Soft UI direction (clear accent, high-contrast text, colored selected states) which this package's monochrome defaults don't provide.
- If used at all: pin `^1.0.2`, use only `FlutterNeumorphism`+`NeumorphismStyle`, never legacy `FlutterNeumorphisms`, wrap it behind our own widget so it can be swapped out, and verify pressed/circle/dark rendering with screenshots before shipping.

---

## 3. Package vs hand-roll — decision table for the skill

| Need | Recommendation |
|---|---|
| Raised cards/buttons only | Hand-roll with two stock `BoxShadow`s. No package. |
| True inset/pressed surfaces, few places | Hand-roll `CustomPainter` inset (hollow rounded-rect + blur, clip inside) inside our `SoftSurface`. |
| True inset everywhere, prototype speed | Try successor `flutter_inset_shadow` ^2.0.3 (not the abandoned `flutter_inset_box_shadow`); verify analyze + goldens on current Flutter first. |
| Whole neumorphic look fast, throwaway/demo | `flutter_neumorphism_ui` ^1.0.2 acceptable behind a wrapper. |
| Production app (ar/en, dark mode, a11y, spring motion, accent states) | Own design-system widgets; packages at most as paint primitive. Neither package provides theming/animation/semantics. |

Cross-cutting rules:
- Surface color must equal background color for the effect; shadows are derived lighter/darker variants of that base — tokenize base/light/dark per brightness, never hardcode white/gray shadows in dark mode.
- Depth is one knob (offset ≈ depth, blur ≈ 2×depth as starting point); keep light direction consistent app-wide (conventionally top-start light → light shadow top-start, dark shadow bottom-end; decide once, document, mirror deliberately for RTL or keep physical — pick one).
- Pressed = inset pair + reduced depth + accent icon/text for selected state (shadow alone is a weak, low-contrast state cue — accessibility).
- Budget paint cost: blurred shadows are raster-expensive; limit count/size in scrolling lists, prefer `RepaintBoundary`, profile on a real mid-range device before calling it smooth.
- Verify any package on the project's actual Flutter/Dart version (analyze + screenshot) — pub.dev scores/dates above are 2026-12-31 snapshots and both packages have maintenance caveats.

## Limits of this research
- Read README/docs landing pages, versions and score/publisher metadata in full; did **not** read package source code, GitHub issues, or changelogs beyond the successor rename note, and did not compile/run either package. Pressed-rendering quality, auto-shadow math, animation behavior and current-SDK compilation of `flutter_neumorphism_ui`/`flutter_inset_shadow` are therefore **unproven** and must be checked in a real project. Likes/points/downloads are point-in-time pub.dev figures.
