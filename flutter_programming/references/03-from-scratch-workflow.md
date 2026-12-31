# freeCodeCamp — How to Develop a Flutter App From Scratch (research notes)

- **URL:** https://www.freecodecamp.org/news/how-to-develop-a-flutter-app-from-scratch/
- **Title as fetched:** Flutter Tutorial – How to Develop an App with Flutter From Scratch
- **Published:** 2024-04-26T18:11:29.000Z (shown in page "Additional Details"; no separate updated date was shown in the fetched text)
- **Nature / value:** A beginner, product-to-store *overview/workflow* article, not a reference. Its complement to official Dart/Flutter docs is the end-to-end sequence and product/design framing: idea → design → SDK/IDE → packages → first code → project organisation/state → theme/router/i18n → widget building blocks → splash → hot reload → manual positive/negative testing → style/packages → store publishing. Almost every technical step is shallow and several snippets are incomplete/incorrect; the skill must take APIs, commands, and current recommendations from official docs, and use this article only for workflow ordering and beginner pitfalls.
- **Author stance to note:** Written from a marketing/product perspective with help from a development team/company (Covent IT plug at the end); claims of accessibility ("almost anyone, even few technical skills") and several "Google recommends/suggests" statements are not sourced in the article and should not be repeated as official guidance without checking docs.flutter.dev.

## Outline actually covered

1. Prerequisites: choose VS Code (lightweight, Flutter extension, suggested for beginners) or Android Studio (if Android-focused); check PC meets official Flutter system requirements.
2. What Flutter is: Google open-source cross-platform toolkit, one codebase for Android/iOS/web/desktop.
   - Advantages claimed: multi-platform single codebase; low entry barrier / simple declarative widgets (e.g. `Text` with style).
   - Limitations claimed: native Kotlin/Swift can give lower latency/smoother UX and better optimisation for e.g. trading, real-time 3D, heavy sensor/hardware use — consider native there.
   - Backend: Flutter is front-end; complex/persisted state needs a backend. Author prefers Node.js, mentions Firebase Cloud Functions for startups, notes Dart can also be used server-side; links out for backend choice. No backend is actually built.
3. 11 steps (below).
4. Conclusion: start simple, keep code clean/organised, test as you build; use the community.

## Workflow steps taught (summarised in own words)

### Step 1 — Idea / vision / design first
- Get visual inspiration (Dribbble, Pinterest).
- Pick design route by skill: no design skill → Canva for design + MockFlow wireframes; some skill → Figma wireframes then full design; or hire freelancer/agency/friend.
- Mentions Figma-to-Flutter plugins (Figma2Flutter / FigmaToFlutter) that can generate code, with the useful warning that generated code may contain bugs you must be able to fix — so learn the process anyway.
- *Skill takeaway:* spec/wireframe before code; treat design-to-code generation as a draft, never as finished architecture.

### Step 2 — Install Flutter SDK
- Defer entirely to official Flutter download/install docs for OS/platform, software requirements, extra packages/hardware, and IDE choice; then return to the article.
- *Gap:* no `flutter doctor`, PATH, Android licenses, emulator/device setup, version pinning, or `flutter create` command is shown.

### Step 3 — Libraries and plugins
- Distinguishes (loosely): libraries = pre-built parts (buttons, forms, animations, UI/data/interaction help); plugins = bridge to native device features (camera, GPS) / extra functionality without writing it all.
- Discovery: pub.dev (official + community packages) and Flutter Awesome; packages often developed on GitHub; popularity/quality ratings reduce bug risk.
- *Gap/risk:* no `pubspec.yaml`, `flutter pub add`, version constraints, platform support check, maintenance/license/security evaluation, or plugin Android/iOS config/permissions. Rating alone is not a sufficient selection criterion.

### Step 4 — First code / Dart basics
- Dart pitch: Google, object-oriented (classes/inheritance/mixins), statically typed, JIT + AOT, garbage collection, built-in async, simple/consistent syntax; tight Flutter integration.
- Minimal app shape: `main()` → `runApp(...)` → `StatelessWidget` → `MaterialApp` → `Scaffold` + `AppBar` + centred styled `Text` ("Hello, Flutter!").
- Advise splitting code into logical parts from the start: UI, server communication, business logic, images/assets, translation, etc.
- *Gaps:* no `const` constructors/`Key`/`super.key`, no null-safety, no StatefulWidget lifecycle, no project anatomy (`lib/main.dart`, `pubspec.yaml`, platform folders).

### Step 5 — Organise the project (the most substantive section)
- **State management choice:** define it as controlling how UI controls (fields/buttons/checkboxes) affect each other for smooth UX. Choose by project complexity, team familiarity, and project needs. Article says start basic ("Vanilla" — presumably plain `setState`/built-in), then frames MVVM and a Provider-vs-BLoC choice:
  - Provider (+MVVM): smaller projects / short deadlines; claimed trade-off slightly slower performance and lower scalability.
  - BLoC: mid-size/large projects; claimed flexibility/scale. Attributed to Google without a precise citation; links flutter_bloc, provider, and official state-management docs.
- **Folder per screen:** e.g. separate splash and login folders; keep UI code separate from business-logic code in separate files. (Directory tree shown only as an image, not text.)
- **Highly decomposed system:** break each screen into small parts; a product list is its own file and even a single list item is its own file. Decomposition eases change/support/scale. Generic systems tips: define goals/features/users/limitations and boundaries; divide into independent pieces; give each component a function/interface and define interactions; test components and interactions; refine from feedback/performance.
- **Colors and styles / theme:** centralise button colors, fonts, icons in one place; pick bright or dark scheme; then transitions/patterns. Example uses app-level style/padding helpers (e.g. `AppStyles`, `AppPaddings`) and a localised `TextField` with borderless `InputDecoration`.
- **Router / navigation:** two routes — built-in `Navigator` (stack push/pop, named and anonymous routes) for simple forward/back, or a routing library (`go_router` / `auto_router`) for complex navigation, deep links, fine-grained stack control. Example: `Navigator.push` + `MaterialPageRoute` to a second screen. Links official navigation docs.
- **Languages / localisation:** plan localisation early so users can select a language or get it automatically; start with translations for one language, add more later; example reads a localised string from context. Links official i18n guidance.
- Ordering insight worth keeping: after styles + localisation + screen structure + transitions exist, then program each screen.

### Step 6 — Code UI elements and interactions (widgets)
- Core idea: everything is a widget; reusable building blocks, one object model (vs separate layouts/controllers in other strategies); same tools the Flutter team uses. Warning: widget nesting in large apps can reach ~10 layers for one element, so plan structure.
- Eight must-have elements, each a short snippet:
  1. Lists: `ListView.builder` + `ListTile`, `onTap` → `SnackBar` via `ScaffoldMessenger`.
  2. API request: `http.get(Uri.parse(...))`, check `statusCode == 200`, `json.decode(response.body)`, else print failure. (No model class, timeout, headers/auth, loading/error UI state, or `FutureBuilder`/repository.)
  3. Styling text: `Column` of `Text` with `TextStyle` (color/size/weight/italic).
  4. Custom button: `MaterialButton` with elevation/height/shape/color + padded styled `Text`, `onPressed` → `SnackBar`. (See outdated note below.)
  5. Icons: `Icon(Icons.star, color:, size:)`.
  6. Network images: `Image.network(url, width:, height:, fit: BoxFit.cover)`. (No placeholder/errorBuilder/caching.)
  7. Simple animation: `AnimatedContainer` toggling width/height from a bool, `duration` + `curve: Curves.easeInOut`. (Implicit animation pattern.)
  8. Text input: `TextField` with `InputDecoration`, hint, coloured focused/enabled `OutlineInputBorder`s. (No controller/validation/Form in this snippet.)
- Also frames the real task behind snippets: e.g. browse products from a remote server, select an item, convert a data model into a list item widget.

### Step 7 — Splash screen
- Purpose: logo/loading indicator while app prepares/loads data; build it as the first screen using widgets already learned.
- Snippet: centred column with `FlutterLogo`, spacing (`Gap`), and a rounded `LinearProgressIndicator` inside a decorated container, using app design tokens (`AppSizes`, `AppColors`, `AppBordersRadius`, `AppPaddings`).
- *Risk:* this is an in-app Flutter splash, not the native launch screen; no native Android/iOS splash, no actual initialisation/navigation-away logic, no minimum-display/anti-pattern warning (don't fake-delay startup).

### Step 8 — Demonstrating changes (hot reload / hot restart)
- After finishing a section, use Android Studio button to see changes quickly; hot reload/hot restart avoids full rebuild/restart, changes appear on phone/web "in a second".
- *Gap:* difference between hot reload (state preserved, code changes) vs hot restart (state reset) and when each fails (e.g. `main()`/init changes, enum/type changes) is not explained.

### Step 9 — Test your app
- Why: a new feature can break another; platform-dependent elements (Bluetooth/NFC) must be checked in-app.
- Positive vs negative cases: correct login/password should work; negative = deliberately wrong data (e.g. `11111111` instead of email) to minimise user error and produce understandable prompts ("Please, enter your email here").
- "Example" is not an automated test: it's a name-entry screen that validates empty input on button press and shows a `SnackBar` (empty → prompt; otherwise → display name).
- *Major gap vs official docs:* no unit/widget/integration test categories, no `flutter_test`/`testWidgets`/finders/matchers, no `flutter test`, coverage, golden tests, CI, or device/emulator matrix. Official docs: many unit+widget tests tracked by coverage plus enough integration tests for important use cases (https://docs.flutter.dev/testing/overview).

### Step 10 — Code styles
- Follow consistent standards (naming variables/methods, dimensions); Android Studio analyser plugins flag code and suggest changes as you write. Links official style docs.
- Recommended packages listed (oddly under "code styles"): Dio (network), flutter_bloc/bloc/bloc_concurrency (BLoC), Provider, auto_route + auto_route_generator (routing); mentions cached network images and native splash generation packages exist.
- *Gap:* no `dart format`, `dart analyze`, `analysis_options.yaml`/flutter_lints, Effective Dart naming, or CI enforcement named.

### Step 11 — Publish your app
- Test performance on target platforms (iOS/Android/Web) before publishing.
- General: create developer account per store, pay (Apple yearly), upload, store review for compliance/standards/laws, then release; launch is the beginning / discoverability matters.
- App Store: register Apple Developer Program, signing certificates, App Store Connect account, upload via Xcode, add screenshots/description/pricing.
- Google Play: Play Developer account, link Google Wallet Merchant account for in-app purchases if needed, meet technical/guideline requirements (signing, privacy policy, content rating), fill store listing, upload app bundle or APK, configure pricing/distribution, wait for review, publish; can schedule release date/time and manage production releases.
- *Gaps:* no build commands (`flutter build appbundle`/`ipa`), version/build numbers, release signing keystore/`key.properties` handling, obfuscation/R8, target API/privacy/data-safety forms, internal/closed testing tracks, staged rollout, crash reporting/analytics, or update strategy.

## What this adds beyond official docs (keep for the skill)

1. A memorable beginner sequence with product/design before code, and store submission as part of "done" — official docs are reference-shaped, this is journey-shaped.
2. Decomposition discipline: folder per screen/feature, UI vs business logic separation, list and list-item as separate files/widgets, centralised design tokens/theme, router + localisation scaffolding before building screens.
3. State-management decision framed by complexity/deadline/familiarity (even though its specific Provider-vs-BLoC claims need correction, below).
4. Positive + negative manual test thinking and input-validation prompts as UX, plus checking platform-dependent features (Bluetooth/NFC) on real targets.
5. Package discovery habit (pub.dev ratings, Flutter Awesome) and design-to-code plugin caution.
6. Hot reload as the inner loop; splash screen as first visible screen; "start simple, clean/organised, test as you build" as the closing heuristic.

## Outdated / risky / incorrect advice vs current official docs

Checked against docs.flutter.dev search results on 2026-12-31 (docs then reflecting Flutter 3.50). Items marked [article-internal] are evident from the article itself.

1. **`MaterialButton` custom-button example (Steps 6 & 9):** legacy Material 2-era approach with direct `color`/`height`/`shape` properties. Current Material 3 (default since Flutter 3.16, Nov 2023) uses `FilledButton`/`ElevatedButton`/`TextButton`/`OutlinedButton` styled via `ButtonStyle`/`styleFrom` and theme `ColorScheme`. Skill must teach the modern buttons and theming, not copy this snippet. (https://docs.flutter.dev/release/breaking-changes/material-3-migration , https://docs.flutter.dev/release/breaking-changes/buttons)
2. **State-management framing is oversimplified and partly unattributed:** "Google recommends Vanilla", "Provider = small/slower/less scalable", "Google suggests BLoC for mid/large" are not the current official position. Official architecture guidance: separate UI/data layers, repository pattern, MVVM ViewModels/Views, unidirectional data flow, dependency injection (provider package recommended for DI), `ChangeNotifier`/`Listenable` conditional; other libraries (riverpod, flutter_bloc, signals, streams) can still satisfy the rules; simple-state page suggests provider/`ChangeNotifier` as a starting approach if no strong reason otherwise. No official "Provider is slower" claim was found. Skill should present a decision table (setState/ValueNotifier → ChangeNotifier+provider → Riverpod/BLoC/etc.) without inventing performance rankings. (https://docs.flutter.dev/app-architecture/recommendations , https://docs.flutter.dev/data-and-backend/state-mgmt/simple , https://docs.flutter.dev/data-and-backend/state-mgmt/options)
3. **Navigation:** article presents `Navigator` named/anonymous routes and go_router/auto_router as neutral equals. Current official architecture recommendation: use `go_router` for navigation in most apps (preferred for ~90% of Flutter apps per that page), with imperative `Navigator` for specific cases. Also its snippet is syntactically incomplete [article-internal: missing closing `);`]. (https://docs.flutter.dev/app-architecture/recommendations)
4. **Testing section is not automated testing:** manual positive/negative cases + a validation UI snippet only. Skill must add unit/widget/integration tests, `flutter_test`, coverage, CI, and real-device checks from official docs. (https://docs.flutter.dev/testing/overview)
5. **Publishing "upload app bundle or just an APK":** for Google Play, current official guidance is to build/sign an AAB (`flutter build appbundle`) with upload key + Play App Signing; APK is for non-Play distribution. Article also omits signing-key custody (losing it is a classic beginner disaster), versioning, and Play/App Store policy forms. (https://docs.flutter.dev/deployment/android)
6. **API snippet is production-unsafe as a pattern:** bare `http.get` + `print`, no timeout/retry, typed model/`fromJson`, error/loading/empty states, auth/token storage, or separation into service/repository. Teach it only as the smallest possible fetch, then immediately harden it.
7. **Several snippets are incomplete or buggy [article-internal]:** navigation snippet unclosed; Step 9 code has duplicated `borderSide`, missing commas (e.g. after `fontSize: 12`), mismatched brackets; examples reference undefined helpers/controllers (`AppStyles`, `controller`, `textEditingController`, `Gap`, localisation classes) without imports/setup. Never copy-paste from this article into the skill; rewrite and compile-check every example.
8. **Missing modern essentials entirely:** null safety, `const`/`Key`, `flutter create`/`flutter doctor`/`flutter analyze`/`dart format`, `pubspec.yaml` dependency management, Material 3 theming/`ColorScheme.fromSeed`, accessibility/semantics, responsive/adaptive layout, offline persistence, error handling/crash reporting, performance profiling (DevTools), CI/CD, and app-icon/adaptive-icon + native splash configuration.
9. **Backend claim needs nuance:** "if your app has state that needs to be stored, you need additional back-end technology" overstates it — local persistence (files/SQLite/key-value) covers offline/single-device state; a backend is needed for shared/multi-device/server-authoritative data. Firebase/Node/Dart-server are options, not defaults; cost/privacy/lock-in must be decided per app.
10. **Figma-to-code plugins:** article itself warns generated code may have bugs; add that generated widget trees are usually unmaintainable (absolute positioning, no state/responsive behaviour) — use for reference/assets, hand-write production UI.
11. **Splash screen:** in-app splash with a progress bar can mask slow startup and duplicate the native launch screen; prefer fast first frame + native splash, load data with proper loading states, never artificial delay.
12. **Tone/claims:** "accessible to almost anyone", "easy peasy", "sounds pretty easy" understate signing, store review, platform config, and state/architecture decisions. Skill should keep the encouraging sequence but be honest about proof: built ≠ tested ≠ device-proven ≠ store-approved.

## Suggested mapping into the Flutter skill

- Use the 11 steps as the skill's *from-scratch checklist* skeleton, but replace every technical detail with official-docs practice: setup (`flutter doctor`, create, analyze/format/lints) → design/spec → architecture/state decision → theme/router/i18n scaffolding → feature-by-feature widgets with models/services/repositories → hot-reload loop → automated + manual negative testing → release build/signing → store/internal distribution → monitoring/updates.
- Keep its good habits: design first, decompose screens/widgets, centralise tokens, localise early, validate inputs with helpful prompts, test platform features on device, start simple and test as you build.
- Explicitly blacklist copying its snippets (MaterialButton, bare http+print, incomplete Navigator/test code) and its unattributed "Google recommends" claims.
