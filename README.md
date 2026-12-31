# Flutter Skills — مهارات فلاتر

Two production-grade AI-assistant skills for building Flutter apps, in English
with Arabic triggers and first-class Arabic/English (RTL/LTR) guidance.
By Ahmed ([@veyrion-dev](https://github.com/veyrion-dev)). MIT licensed.

مهارتان احترافيتان لمساعد ذكاء اصطناعي لبناء تطبيقات Flutter، بالإنجليزية مع
عبارات تفعيل عربية ودعم أصيل للعربية والإنجليزية (RTL/LTR). برخصة MIT.

## The skills / المهارتان

### 1. [flutter_programming](flutter_programming/SKILL.md) — مهارة البرمجة بفلاتر

Program in Flutter and Dart end to end: Dart language and null safety,
declarative UI, layout, Material 3/Cupertino theming, navigation, state
management and MVVM architecture, networking, persistence, Arabic/English RTL
internationalization, accessibility, animations, testing, DevTools
performance, platform channels and plugins, build and release for
Android/iOS/web/desktop, CI/CD, security, and building an app from scratch.
Includes a version-check rule (the docs reflected Flutter 3.50 / Dart 3.14
when checked on 2026-12-31) and a corrected from-scratch workflow.

برمجة Flutter وDart من الصفر حتى النشر: لغة Dart وNull Safety، الواجهات،
إدارة الحالة ومعمارية MVVM، الشبكات والتخزين، العربي والإنجليزي وRTL،
الاختبارات، الأداء، والبناء والإصدار لكل المنصات.

### 2. [flutter_soft_ui_design](flutter_soft_ui_design/SKILL.md) — مهارة تصميم Soft UI

Design modern clear Soft UI (Neumorphism) in Flutter: dual-shadow
extruded/inset surfaces, base-color tokens and shade derivation, light/dark
palettes, depth/radius/spacing scales, component recipes (surface, button,
inset field, switch, slider, chip, bottom bar), ThemeExtension + Material 3
theming, Arabic/English RTL, accessibility and blur-performance guardrails,
package verdicts, and design QA.

تصميم Soft UI (نيومورفيزم) حديث وواضح في Flutter: أسطح بارزة وغائرة بظلال
مزدوجة، ألوان وحالات ومكوّنات، عربي وإنجليزي، وضع ليلي، وقواعد وصول وأداء.

## Layout / بنية المستودع

```text
flutter_programming/
  SKILL.md          # main skill (start here)
  skill.yaml        # name/title/description metadata
  references/
    01-dart.md
    02-flutter.md
    03-from-scratch-workflow.md
flutter_soft_ui_design/
  SKILL.md
  skill.yaml
  references/
    01-tutorials.md
    02-packages.md
    03-tools-inspiration.md
```

## How to use / طريقة الاستخدام

Give your AI assistant the `SKILL.md` of the skill you need (and its
`references/` for depth), or install the folder wherever your assistant loads
skills from. The main file stands alone; references are the detailed notes
behind it. Trigger phrases include "Flutter", "Dart", "فلاتر", "برمجة
بفلاتر", "Soft UI", "نيومورفيزم", and "تصميم Soft UI".

أعطِ مساعدك الذكي ملف `SKILL.md` للمهارة اللي تحتاجها (ومجلد `references/`
للتعمق)، أو ثبّت المجلد في المكان اللي مساعدك بيحمّل منه المهارات. الملف
الرئيسي قائم بذاته، والمراجع هي الملاحظات المفصلة وراءه.

## Sources / المصادر

Built 2026-12-31 from these sources, summarized in original words with short
original snippets. Official docs outrank tutorials where they differ.

- Flutter documentation — https://docs.flutter.dev/
- Dart documentation — https://dart.dev/
- freeCodeCamp, "How to Develop a Flutter App From Scratch" (2024-04-26) —
  https://www.freecodecamp.org/news/how-to-develop-a-flutter-app-from-scratch/
  (workflow sequence only; its outdated technical items are corrected in the
  skill)
- Flutter Community (Medium), "Basics of Neumorphism in Flutter" (2020-01-18)
  — https://medium.com/flutter-community/basics-of-neumorphism-in-flutter-f4d678ef08d1
- GeeksforGeeks, "Neumorphism in Flutter" —
  https://www.geeksforgeeks.org/flutter/neumorphism-in-flutter/
- flutter_inset_box_shadow documentation —
  https://pub.dev/documentation/flutter_inset_box_shadow/latest/
  (verdict in the skill: abandoned and broken on current Flutter — do not add)
- flutter_neumorphism_ui — https://pub.dev/packages/flutter_neumorphism_ui
  (verdict in the skill: prototype-only)
- Neumorphism.io shadow/color tool — https://neumorphism.io/
- Dribbble soft-ui tag (visual patterns only, no designs copied) —
  https://dribbble.com/tags/soft-ui

## Honest limits / حدود بصراحة

These skills are a comprehensive traversal of the sources' structure and
load-bearing pages, not a literal read of every API page, cookbook recipe, or
linter rule — look up individual widget/API details on demand. Package
figures are 2026-12-31 snapshots and will age; re-check versions before
depending on them. Code snippets are illustrative patterns: verify with
`flutter analyze`, tests, screenshots, and a real device in your project
before calling anything proven.

المهارتان تغطية شاملة لبنية المصادر وصفحاتها الأساسية، مش قراءة حرفية لكل
صفحة API. أرقام الحزم لقطة بتاريخ 2026-12-31. أمثلة الكود أنماط للتحقق
منها في مشروعك بالتحليل والاختبارات وجهاز حقيقي.

## License / الترخيص

[MIT](LICENSE) — free to use, including commercially, with attribution.
