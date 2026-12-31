# Flutter official documentation — research notes for a Flutter programming skill

- **Date checked:** 2026-12-31
- **Primary source:** https://docs.flutter.dev/
- **Curated index traversed:** https://docs.flutter.dev/llms.txt
- **Version reflected by the docs at check time:** Flutter 3.50 (pages repeatedly state this; Dart 3.14 is named as the companion release in the index).
- **Important 3.50-era change to encode in the skill:** Material and Cupertino are moving to standalone pub.dev packages — `package:material_ui/material_ui.dart` and `package:cupertino_ui/cupertino_ui.dart` — with the in-framework design libraries deprecated in Flutter 3.50 (opt-in from 3.47). Older/existing projects commonly still import `package:flutter/material.dart` / `package:flutter/cupertino.dart`. **Rule: inspect the target project's Flutter version and pubspec first; match its imports; do not blindly rewrite imports in an existing app, and do not assume the new packages exist in an older SDK.** Source: https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui and https://docs.flutter.dev/ui

---

## 1. Section inventory covered

| Area | What was covered | Key entry URLs |
|---|---|---|
| Get started / install | VS Code quick install, manual install, editors (VS Code, Android Studio/IntelliJ), `flutter doctor`, PATH, target-platform setup, Flutter CLI reference | https://docs.flutter.dev/install · https://docs.flutter.dev/learn/pathway/quick-install · https://docs.flutter.dev/install/manual · https://docs.flutter.dev/tools/vs-code · https://docs.flutter.dev/tools/android-studio · https://docs.flutter.dev/reference/flutter-cli |
| Learn / pathway | Declarative UI intro, create-an-app tutorial, stateful widgets, adaptive layout, implicit animations, advanced UI (Cupertino Rolodex), learning resources, samples, cookbook | https://docs.flutter.dev/learn/pathway · https://docs.flutter.dev/flutter-for/declarative · https://docs.flutter.dev/learn/pathway/tutorial/create-an-app · https://docs.flutter.dev/learn/pathway/tutorial/stateful-widget · https://docs.flutter.dev/learn/pathway/tutorial/advanced-ui · https://docs.flutter.dev/reference/learning-resources |
| UI / widgets / layout | Building UIs, widget catalog (basics, layout single/multi-child, slivers, painting/effects, animation/motion, Material, Cupertino), layouts, constraints model, interactivity, scrolling/slivers | https://docs.flutter.dev/ui · https://docs.flutter.dev/ui/layout · https://docs.flutter.dev/ui/widgets/basics · https://docs.flutter.dev/ui/widgets/layout · https://docs.flutter.dev/ui/widgets/material · https://docs.flutter.dev/ui/widgets/cupertino · https://docs.flutter.dev/ui/interactivity · https://docs.flutter.dev/ui/layout/scrolling/slivers |
| Material / Cupertino | Material 3 default since 3.16, `ColorScheme.fromSeed`, component themes, Cupertino HIG widgets, standalone `material_ui`/`cupertino_ui` migration | https://docs.flutter.dev/ui · https://docs.flutter.dev/release/breaking-changes/material-3-migration · https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui |
| Navigation / routing | Navigator stack, named routes (discouraged for most apps), Router/declarative routing, go_router, deep linking, Android App Links, iOS universal links, nested navigation, passing/returning data, Hero | https://docs.flutter.dev/ui/navigation · https://docs.flutter.dev/ui/navigation/deep-linking · https://docs.flutter.dev/cookbook/navigation · https://docs.flutter.dev/cookbook/effects/nested-nav |
| State management | Ephemeral vs app state, setState, ValueNotifier/InheritedNotifier, InheritedWidget/InheritedModel, ChangeNotifier + provider, options page (community packages), architecture case study alternatives (Riverpod/Bloc/signals/streams/hooks) | https://docs.flutter.dev/data-and-backend/state-mgmt/ephemeral-vs-app · https://docs.flutter.dev/data-and-backend/state-mgmt/simple · https://docs.flutter.dev/data-and-backend/state-mgmt/options |
| Forms / input | TextField vs TextFormField, InputDecoration, controllers, onChanged, focus, Form+GlobalKey validation, autovalidateMode, retrieve value | https://docs.flutter.dev/cookbook/forms/text-input · https://docs.flutter.dev/cookbook/forms/validation · https://docs.flutter.dev/cookbook/forms/text-field-changes · https://docs.flutter.dev/cookbook/forms/retrieve-input · https://docs.flutter.dev/cookbook/forms/focus |
| Animations | Implicit (AnimatedContainer/Opacity, TweenAnimationBuilder), explicit (AnimationController, Tween, CurvedAnimation, AnimatedBuilder/AnimatedWidget, *Transition widgets), physics/spring, Hero shared-element, staggered/effects cookbook | https://docs.flutter.dev/ui/animations · https://docs.flutter.dev/ui/animations/implicit-animations · https://docs.flutter.dev/ui/animations/tutorial · https://docs.flutter.dev/ui/animations/overview · https://docs.flutter.dev/ui/widgets/animation · https://docs.flutter.dev/cookbook/effects |
| Assets / fonts | pubspec flutter section, assets (file/dir, flavor/platform variants, transformers), resolution-aware images (1.0x/2.0x/3.0x), AssetBundle, custom fonts (.ttf/.otf/.ttc, weight/style must be declared), uses-material-design, licenses | https://docs.flutter.dev/tools/pubspec · https://docs.flutter.dev/cookbook/design/fonts · https://docs.flutter.dev/cookbook/images |
| Accessibility | Screen readers (TalkBack/VoiceOver), Semantics/roles, contrast 4.5:1 small / 3:1 large, tap targets 48dp Android / 44pt iOS, text scaling, color-vision, accessibility guideline tests, web semantics/ARIA | https://docs.flutter.dev/ui/accessibility · https://docs.flutter.dev/ui/accessibility/ui-design-and-styling · https://docs.flutter.dev/ui/accessibility/accessibility-testing · https://docs.flutter.dev/ui/accessibility/web-accessibility |
| Internationalization / RTL | flutter_localizations + intl, delegates/supportedLocales, ARB + gen-l10n + l10n.yaml, generate:true, generated-into-source (no synthetic flutter_gen), Directionality/RTL behavior, WidgetSpan bidi order fix in 3.50 | https://docs.flutter.dev/ui/internationalization · https://docs.flutter.dev/release/breaking-changes/flutter-generate-i10n-source · https://docs.flutter.dev/release/breaking-changes/widgetspan-rtl-bidi-order |
| Networking / data / persistence | http package, networking permissions (Android/macOS), JSON, choose-a-database matrix, shared_preferences, sqflite vs drift, object DBs, hive_ce, flutter_secure_storage, files | https://docs.flutter.dev/data-and-backend/networking · https://docs.flutter.dev/cookbook/networking/fetch-data · https://docs.flutter.dev/data-and-backend/persistence/choose-a-database · https://docs.flutter.dev/cookbook/persistence/key-value · https://docs.flutter.dev/cookbook/persistence/sqlite |
| Firebase / backend | flutterfire configure, firebase_core init, Auth, Firestore, SQL Connect (PostgreSQL, generated SDK), Storage, Crashlytics, AI Logic, Cloud Functions (incl. experimental Dart), security rules responsibility | https://docs.flutter.dev/data-and-backend/firebase · https://docs.flutter.dev/cookbook/persistence/firestore |
| Platform integration | Android/iOS/web/desktop setup, platform channels (Method/Event/BasicMessage), Pigeon/FFIgen/JNIgen/FFI/build hooks, platform views, add-to-app concepts, plugins/packages (Dart/plugin/FFI/federated), using packages | https://docs.flutter.dev/platform-integration/platform-channels · https://docs.flutter.dev/packages-and-plugins/developing-packages · https://docs.flutter.dev/packages-and-plugins/using-packages · https://docs.flutter.dev/platform-integration/desktop · https://docs.flutter.dev/interop |
| Testing | Unit/widget/golden/integration, flutter_test (WidgetTester, Finder, Matcher, pump/pumpAndSettle), mocking, finders, tap/drag/text entry, scrolling tests, integration_test, patrol for native, performance profiling tests, CI | https://docs.flutter.dev/testing/overview · https://docs.flutter.dev/cookbook/testing/widget/introduction · https://docs.flutter.dev/cookbook/testing/integration/introduction · https://docs.flutter.dev/cookbook/testing/integration/profiling |
| Debugging / DevTools / performance | Build modes, debugging, DevTools (Inspector, Performance, CPU profiler, Memory, Network, Debugger, app size), performance overlay, jank/frame budget, best practices, isolates/concurrency, Impeller, shader jank, deferred components | https://docs.flutter.dev/testing/build-modes · https://docs.flutter.dev/testing/debugging · https://docs.flutter.dev/tools/devtools · https://docs.flutter.dev/perf/ui-performance · https://docs.flutter.dev/perf/best-practices · https://docs.flutter.dev/perf/isolates · https://docs.flutter.dev/perf/impeller |
| Build / release | Android (signing, R8, manifest, AAB/APK, split-per-abi, Play), iOS (Xcode/macOS required, Bundle ID, App Store Connect, IPA/TestFlight), web (JS + Wasm, embedding, headers/caching), Windows/macOS/Linux (bundle, packaging, Snap/deb/rpm pointers), versioning | https://docs.flutter.dev/deployment/android · https://docs.flutter.dev/deployment/ios · https://docs.flutter.dev/platform-integration/web/building · https://docs.flutter.dev/platform-integration/web/wasm · https://docs.flutter.dev/deployment/windows · https://docs.flutter.dev/deployment/macos · https://docs.flutter.dev/deployment/linux |
| Flavors | Android product flavors + build types = variants, iOS schemes/configurations concept, Windows/Linux flavor guides, appFlavor, per-flavor name/icon/assets/endpoints | https://docs.flutter.dev/deployment/flavors · https://docs.flutter.dev/deployment/flavors-windows · https://docs.flutter.dev/deployment/flavors-linux |
| Obfuscation / app size | --obfuscate + --split-debug-info (release only, keep symbols), web minification instead, measuring size (Play console / Xcode thinning report), debug size not representative, store splitting | https://docs.flutter.dev/deployment/obfuscate · https://docs.flutter.dev/perf/app-size |
| CI/CD | Codemagic/Bitrise/Appcircle all-in-one, fastlane with existing CI, local-first test of release process, encrypted env secrets, --dart-define caution | https://docs.flutter.dev/deployment/cd |
| Architecture | MVVM, UI/data layers, View/ViewModel, Repository/Service, domain layer conditional, unidirectional data flow, Commands, DI (provider in case study), Compass case study structure, architectural overview (layers/embedders/reactive UI) | https://docs.flutter.dev/app-architecture/guide · https://docs.flutter.dev/app-architecture/recommendations · https://docs.flutter.dev/app-architecture/case-study · https://docs.flutter.dev/resources/architectural-overview |
| Adaptive / responsive | Responsive vs adaptive distinction, MediaQuery.sizeOf vs LayoutBuilder, breakpoints (600dp example), NavigationBar↔NavigationRail, SafeArea, large screens/foldables, don't lock orientation, don't branch on device type/orientation, cap content width, state restoration across resize/fold | https://docs.flutter.dev/ui/adaptive-responsive · https://docs.flutter.dev/ui/adaptive-responsive/general · https://docs.flutter.dev/ui/adaptive-responsive/best-practices · https://docs.flutter.dev/ui/adaptive-responsive/safearea-mediaquery |
| Theming | ThemeData, ColorScheme.fromSeed/fromImageProvider, light/dark + ThemeMode, textTheme, component themes, ThemeExtension concept, CupertinoThemeData, dynamic color | https://docs.flutter.dev/cookbook/design/themes · https://docs.flutter.dev/release/breaking-changes/material-3-migration |
| Also in index | Security best practices, monetization (google_mobile_ads), AI-assisted dev (MCP/skills/GenUI), release notes/breaking changes, glossary, FAQ, flutter-for-* migration guides, API reference | https://docs.flutter.dev/security · https://docs.flutter.dev/ai/get-started · https://docs.flutter.dev/release/release-notes · https://docs.flutter.dev/release/breaking-changes · https://docs.flutter.dev/resources/glossary · https://docs.flutter.dev/resources/faq · https://api.flutter.dev/ |

---

## 2. Get started, install, editors, CLI

Sources: https://docs.flutter.dev/install · https://docs.flutter.dev/learn/pathway/quick-install · https://docs.flutter.dev/tools/vs-code · https://docs.flutter.dev/tools/android-studio · https://docs.flutter.dev/reference/flutter-cli

Key rules:
- Two install routes: (a) recommended quick install via VS Code / Code OSS Flutter extension (downloads SDK, adds to PATH); (b) manual SDK bundle download + PATH. Installing Flutter also installs Dart — do not install a separate Dart SDK for Flutter work and expect it to be the one used.
- After install, set up only the target platforms you need (Android toolchain, Xcode for iOS/macOS, browser for web, desktop devtools per OS) and an editor (VS Code extension or Android Studio/IntelliJ plugin; Flutter plugin pulls Dart plugin).
- Validate with `flutter doctor`. Only the checkmarks for Flutter + your target platforms matter; warnings for platforms you don't target can be ignored or disabled via `flutter config --no-enable-<platform>`.
- New terminals / editor restart are often needed after PATH changes — a classic false "flutter not found".
- Hot reload injects updated code into the running Dart VM preserving state; it cannot apply changes to global/static initializers or `main()` — those need hot restart. In terminal: `r` reload, `R` restart, `h` help. Native code, assets added to pubspec, and some structural changes also need restart/rebuild.
- The `flutter` CLI is the source of truth even when using an IDE; IDEs shell out to it.

Essential commands:
```bash
flutter doctor -v
flutter create my_app                 # full template, all platforms
flutter create my_app --empty         # minimal starter
flutter create --platforms=android,web my_app
flutter create --org com.example my_app   # sets applicationId/bundle prefix — decide BEFORE publishing
cd my_app
flutter pub get
flutter pub add http provider         # add deps (updates pubspec + lock)
flutter pub outdated / flutter pub upgrade
flutter run -d <device-id>            # flutter devices lists targets
flutter run --profile                 # performance work
flutter run --release
flutter analyze
dart format .
flutter test
flutter build apk --split-per-abi
flutter build appbundle
flutter build ipa
flutter build web            # or: flutter build web --wasm
flutter build windows|macos|linux
flutter clean                # last resort for stale build state, not a first step
flutter upgrade / flutter channel / flutter --version
flutter gen-l10n
flutter config --no-enable-ios   # silence irrelevant doctor noise
```

Pitfalls:
- Choosing `--org`/applicationId carelessly: changing it after store publication creates a different app; updates break.
- Debugging install problems by reinstalling everything before reading `flutter doctor -v` output line by line.
- Treating emulator/simulator/debug performance as representative (see §14).

Project anatomy the skill should recognize on sight: `lib/` (Dart code, `main.dart` entry), `pubspec.yaml`/`pubspec.lock`, `analysis_options.yaml`, `test/`, `integration_test/`, platform folders `android/ ios/ web/ windows/ macos/ linux/`, `assets/` (convention only — Flutter has no required asset folder), generated files (e.g. l10n output, `firebase_options.dart`) that must not be hand-edited.

## 3. Core mental model: declarative UI, widgets, constraints

Sources: https://docs.flutter.dev/ui · https://docs.flutter.dev/ui/layout · https://docs.flutter.dev/flutter-for/declarative · https://docs.flutter.dev/resources/architectural-overview

- Flutter UI is declarative: widgets are immutable descriptions of UI for a given configuration+state. When state changes, you build a new widget description; the framework diffs and updates the element/render trees minimally. You never mutate a widget in place.
- "Everything is a widget": layout, padding, alignment, gestures, theme, navigation — all widgets. Composition over inheritance; build small focused widgets.
- Three trees: Widget (configuration) → Element (instantiation/lifecycle, holds State) → RenderObject (layout/paint). `BuildContext` is a handle to a widget's location in the element tree — using a context above the widget you need (e.g. calling `Scaffold.of`/`Theme.of`/`Navigator.of` from the same build that created the Scaffold/MaterialApp) is the classic bug; insert a `Builder` or split into a child widget.
- Layout protocol: **constraints go down, sizes go up, parent sets position.** A widget cannot choose a size outside its incoming `BoxConstraints`; unbounded constraints (e.g. inside a scrollable along its axis, or a Row/Column child without flex) cause the famous "unbounded height/width" errors. Fixes: `Expanded`/`Flexible`, `SizedBox`, `ConstrainedBox`, `IntrinsicHeight/Width` (expensive — last resort), or restructuring with slivers.
- Overflow (yellow/black stripes in debug) means content exceeds constraints: make it scrollable, flex it, wrap text (`Flexible`+`Text`), or shrink — never silence by clipping blindly.
- Keys: identity for elements when widgets move/reorder in a list or switch type at the same slot. `ValueKey(id)` for list items with state; `GlobalKey` sparingly (form state, accessing State) — overuse is expensive and can cause duplicate-key crashes. `PageStorageKey` preserves scroll/state across recreation.
- `const` constructors wherever possible: identical const widgets short-circuit rebuilds. Extract subtrees that don't depend on changing state into const/separate widgets.
- Lifecycle: `initState` (subscribe/create controllers), `didChangeDependencies`, `didUpdateWidget` (react to new config, e.g. recreate controller if a parameter changed), `dispose` (always dispose controllers, focus nodes, subscriptions, animation controllers). Never call `setState` after dispose — guard async completions with `if (!mounted) return;`.
- `build()` must be pure and fast: no I/O, no network, no heavy computation, no side effects, no creating controllers/futures that restart work on every rebuild (create the `Future` once in `initState`/ViewModel, pass it to `FutureBuilder`).

Minimal original skeleton:
```dart
void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Demo',
      theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal)),
      home: const HomePage(),
    );
  }
}
```
(Import line depends on SDK era: `package:flutter/material.dart` in existing apps; `package:material_ui/material_ui.dart` on the 3.50 standalone-package route.)

## 4. Widgets, layout, scrolling

Sources: https://docs.flutter.dev/ui/widgets/basics · https://docs.flutter.dev/ui/widgets/layout · https://docs.flutter.dev/ui/layout/scrolling/slivers · https://docs.flutter.dev/cookbook/lists/floating-app-bar

Catalog families to know: basics (Text, Image, Icon, Row, Column, Stack, Container), single-child layout (Align, Center, Padding, SizedBox, ConstrainedBox, AspectRatio, FractionallySizedBox, FittedBox, Transform), multi-child (Row/Column/Wrap/Flow/Stack/ListView/GridView/CustomMultiChildLayout), slivers (CustomScrollView, SliverAppBar, SliverList, SliverGrid, SliverToBoxAdapter, SliverPersistentHeader), painting/effects (Opacity, ClipRRect, DecoratedBox, CustomPaint, BackdropFilter), interaction (GestureDetector, InkWell, Dismissible, Draggable/DragTarget, Listener), async builders (FutureBuilder, StreamBuilder), Material and Cupertino sets.

Rules/patterns:
- Prefer the specific widget over `Container` with many properties; Container is convenience composition (padding+decoration+constraints), not a default wrapper.
- Lists: `ListView.builder`/`GridView.builder` for long/unknown length (lazy building); plain `ListView(children:)` only for short fixed content. Give items stable keys when stateful/reorderable. `itemExtent`/`prototypeItem` when uniform height helps scrolling performance.
- Nested scrollables in same direction: use `CustomScrollView` + slivers instead of `shrinkWrap: true` hacks (shrinkWrap defeats laziness and can be very slow). `NeverScrollableScrollPhysics` + shrinkWrap only for genuinely small embedded lists.
- `Stack`+`Positioned` for overlays; remember non-positioned children size the stack. `IndexedStack` to keep tab states alive; `PageView` for paged flows.
- Text: respect `textScaler` (don't hard-clamp), `maxLines`+`overflow: TextOverflow.ellipsis` where truncation is intended, `softWrap` decisions explicit. Rich text via `Text.rich`/`WidgetSpan` (note 3.50 bidi ordering fix — remove old RTL workarounds).
- Images: `Image.asset/network/file/memory`, `fit: BoxFit.cover` etc., provide `width/height` or aspect ratio to avoid layout jumps, `cacheWidth/cacheHeight` to decode at display size (memory), placeholder/error builders for network images.
- Gestures: `InkWell` inside `Material` for ripple; `GestureDetector` for custom; mind gesture arena conflicts (nested tap/drag). Minimum tap target 48×48dp (see accessibility).

## 5. Material, Cupertino, theming

Sources: https://docs.flutter.dev/ui · https://docs.flutter.dev/cookbook/design/themes · https://docs.flutter.dev/release/breaking-changes/material-3-migration

- Three tiers: style-neutral `widgets` library (SDK), Material 3 (`material_ui` package on new route), Cupertino/HIG (`cupertino_ui`). Reusable packages should depend on `widgets` only unless they truly need a design system, so they work in both app types.
- Material 3 is default since Flutter 3.16; appearance is driven by `ThemeData.colorScheme` + `textTheme` + component themes (e.g. `snackBarTheme`, `segmentedButtonTheme`, `inputDecorationTheme`, `filledButtonTheme`). Build schemes with `ColorScheme.fromSeed(seedColor: ..., brightness: ...)` for harmonious, contrast-safe palettes; `fromImageProvider` for content-based color; dynamic color on supported Android.
- Dark mode: provide `theme`, `darkTheme`, and `themeMode` (system/light/dark) — and persist the user's choice. Test both; never hard-code `Colors.white/black` for surfaces/text — use `colorScheme.surface/onSurface/primary/...`. Deprecated roles: `background→surface`, `onBackground→onSurface`, `surfaceVariant→surfaceContainerHighest`; new tone-based surface container roles exist.
- Centralize design tokens: one theme file (colors, typography, radii, spacing), `ThemeExtension` for custom tokens (e.g. brand/soft-UI shadow colors) so widgets read `Theme.of(context)` instead of literals. This is exactly how a custom Soft UI system should be expressed.
- Cupertino: `CupertinoApp` + `CupertinoPageScaffold`, `CupertinoNavigationBar/TabBar/Button/ActionSheet`, `CupertinoThemeData` brightness. Adaptive apps may render Material on Android and Cupertino on iOS, but maintaining two full design languages doubles QA — decide deliberately; many cross-platform apps ship one design system everywhere.
- Typography: define `textTheme` once (display/headline/title/body/label scales), set default `fontFamily` in ThemeData, per-widget overrides via `style:` merging (`Theme.of(context).textTheme.bodyLarge?.copyWith(...)`).

```dart
MaterialApp(
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF00696D)),
    useMaterial3: true, // default on modern Flutter; explicit only if needed
  ),
  darkTheme: ThemeData(
    colorScheme: ColorScheme.fromSeed(
      seedColor: const Color(0xFF00696D), brightness: Brightness.dark),
  ),
  themeMode: ThemeMode.system,
  home: const HomePage(),
)
```

## 6. Navigation and routing

Source: https://docs.flutter.dev/ui/navigation (+ cookbook/navigation, deep-linking)

- Vocabulary: `Route` = stack entry (screen/dialog); `Page` = declarative route configuration; deep link = URL to specific content.
- Small apps: imperative `Navigator.push/pop` with `MaterialPageRoute`/`CupertinoPageRoute` is fine and simplest. Pass data via constructor; return data via `await Navigator.push<T>(...)` + `pop(result)`.
- Named routes (`MaterialApp.routes` + `pushNamed`): docs explicitly do **not** recommend for most apps — deep-link behavior is fixed (always pushes), no browser forward-button support on web, weak typing for arguments.
- Complex/deep-link/web/multi-navigator apps: declarative Router via a package such as **go_router** (`MaterialApp.router`). Same URL ⇒ same screen stack; supports redirects/guards (auth), nested shells (bottom nav with per-tab stacks), path/query params.
- Deep linking requires platform config too: Android App Links (`AndroidManifest.xml` intent filters + `assetlinks.json` on your domain), iOS universal links (Associated Domains entitlement + `apple-app-site-association`), web URL strategy. Validate with DevTools deep-links view.
- Nested `Navigator` for self-contained flows (setup wizards, per-tab stacks); handle system back correctly (`PopScope` — successor of WillPopScope — for confirm-exit/unsaved-changes; nested navigators need back-button delegation care).
- Dialogs/bottom sheets are routes: `showDialog`, `showModalBottomSheet`, `showSnackBar` (via `ScaffoldMessenger`, not Scaffold.of in modern code). Don't use BuildContext across async gaps after navigation (`mounted` check).

```dart
final result = await Navigator.of(context).push<bool>(
  MaterialPageRoute(builder: (_) => const EditPage(id: 7)),
);
if (!context.mounted) return; // context may be gone after await
```

## 7. State management

Sources: https://docs.flutter.dev/data-and-backend/state-mgmt/ephemeral-vs-app · https://docs.flutter.dev/data-and-backend/state-mgmt/simple · https://docs.flutter.dev/data-and-backend/state-mgmt/options

Decision ladder (encode this in the skill):
1. **Ephemeral/UI state** (selected tab index, animation value, form field local state, expanded tile): `StatefulWidget` + `setState`, contained in one widget. No library needed.
2. **Shared/app state** (auth session, cart, settings, data shared across screens or persisted): lift state above consumers; use a proper approach.
3. Built-in tools: `ValueNotifier`+`ValueListenableBuilder`, `InheritedWidget/InheritedModel/InheritedNotifier` (low-level; what provider builds on), `ChangeNotifier`+`ListenableBuilder`.
4. Docs' teaching default: **provider** (`ChangeNotifier` + `ChangeNotifierProvider` + `Consumer`/`context.watch/read/select`). Concepts transfer to other libraries. `context.read` in callbacks (no rebuild), `context.watch`/`select` in build (rebuild, narrowly with select).
5. Community options named in docs/case study: Riverpod, flutter_bloc (Bloc/Cubit), signals, streams/rxdart, flutter_hooks. Choice is team preference; consistency and testability matter more than the logo. Don't mix three state libraries in one app.
- State lives above the widgets that use it; widgets are rebuilt with new data rather than mutated (`MyCart(contents)`, not `myCart.updateWith(...)`).
- Keep rebuild scope small: `Consumer`/`Selector`/`select` around the leaf that changes, const subtrees elsewhere.
- Dispose notifiers/controllers you create; providers created with `.value` don't dispose — know who owns the object.
- Restoration: `RestorationManager`/`RestorationBucket`/`RestorableProperty` + `restorationScopeId` to survive process death (navigation/scroll/form state) — often skipped, valuable on Android low-memory devices.

```dart
class CounterModel extends ChangeNotifier {
  int _count = 0;
  int get count => _count;
  void increment() { _count++; notifyListeners(); }
}
// provide: ChangeNotifierProvider(create: (_) => CounterModel(), child: ...)
// read in callback: context.read<CounterModel>().increment();
// watch in build: final count = context.watch<CounterModel>().count;
```


## 8. Forms and input

Sources: https://docs.flutter.dev/cookbook/forms/validation · https://docs.flutter.dev/cookbook/forms/text-input · https://docs.flutter.dev/cookbook/forms/text-field-changes

- `TextField` = standalone input; `TextFormField` = TextField + Form integration (validator, onSaved, reset). Use the latter inside a `Form`.
- Pattern: `final _formKey = GlobalKey<FormState>();` → `Form(key: _formKey, child: ...)` → submit handler: `if (_formKey.currentState!.validate()) { _formKey.currentState!.save(); ... }`. Validator returns error String or null.
- `autovalidateMode`: `disabled` (default; validate on submit), `always`, `onUserInteraction` (usually best UX after first submit attempt). Old boolean `autovalidate` is deprecated.
- Controllers: `TextEditingController` to read/set text and selection; create in State, dispose in `dispose()`. For simple change reactions, `onChanged` callback suffices. Use `characters` package semantics for user-perceived length (emoji/combining marks) — `text.characters.length`, not `text.length`.
- Input quality: correct `keyboardType` (email/number/phone/url), `textInputAction` (next/done/search), `autofillHints`, `obscureText` for passwords (+ visibility toggle), `inputFormatters` for masks/limits, `maxLength` with counter behavior decided, `FocusNode` + `FocusScope` for field-to-field flow, dismiss keyboard on submit/scroll where appropriate.
- Decoration via theme (`inputDecorationTheme`) for consistency; per-field `InputDecoration(labelText, hintText, helperText, errorText, prefixIcon, border: OutlineInputBorder())`. Error text must not shift layout jarringly — reserve/helper space if needed.
- Other inputs: Checkbox/Switch/Radio/SegmentedButton/DropdownMenu/Slider/DatePicker/TimePicker — all should participate in form state or ViewModel state consistently; custom fields via `FormField<T>` builder.
- Validation belongs in two layers: field validators for format/presence (UX), domain/repository validation for business rules (truth). Server errors must map back to fields or a form-level error, not vanish into a toast only.

```dart
final formKey = GlobalKey<FormState>();
// in build:
Form(
  key: formKey,
  autovalidateMode: AutovalidateMode.onUserInteraction,
  child: TextFormField(
    keyboardType: TextInputType.emailAddress,
    autofillHints: const [AutofillHints.email],
    decoration: const InputDecoration(labelText: 'Email'),
    validator: (v) => (v == null || !v.contains('@')) ? 'Enter a valid email' : null,
  ),
)
```

## 9. Animations

Sources: https://docs.flutter.dev/ui/animations · https://docs.flutter.dev/ui/animations/implicit-animations · https://docs.flutter.dev/ui/animations/tutorial

Choose the simplest that fits:
1. **Implicit** (`AnimatedContainer`, `AnimatedOpacity`, `AnimatedPadding`, `AnimatedAlign`, `AnimatedSwitcher`, `AnimatedCrossFade`): change a property via setState; framework animates over `duration`+`curve`. No controller management.
2. **Custom implicit**: `TweenAnimationBuilder<T>` for arbitrary values.
3. **Built-in explicit** (`FadeTransition`, `SlideTransition`, `ScaleTransition`, `RotationTransition`, `SizeTransition`): driven by an `Animation` you control.
4. **Custom explicit**: `AnimationController` + `Tween`/`CurvedAnimation` + `AnimatedBuilder` (rebuild only the animated subtree; pass static `child` through) or `AnimatedWidget`.
5. **Physics**: `SpringSimulation`/`FrictionSimulation` via `controller.animateWith(...)` / `fling` — natural motion for drags/gestures.
6. **Shared element**: `Hero(tag: ...)` on both routes; tags must match and be unique per route.

Rules:
- `AnimationController` needs `vsync` (`SingleTickerProviderStateMixin` / `TickerProviderStateMixin`) so offscreen animations don't burn resources; always `dispose()` it. Default range 0.0–1.0.
- An `Animation<T>` holds a value over time; it does not render. Rendering happens when a widget reads `.value` during build (via listener+setState, AnimatedBuilder, or a Transition widget — prefer the latter two to limit rebuilds).
- Respect reduced-motion/accessibility settings (`MediaQuery.disableAnimationsOf`) for non-essential motion; keep durations purposeful (roughly 150–350ms for UI transitions); use curves (`Curves.easeOutCubic` etc.), not linear, for UI.
- Stagger with `Interval` curves on one controller rather than many controllers.
- Animated list insertions/removals: `AnimatedList`/`SliverAnimatedList` with keys.

```dart
AnimatedContainer(
  duration: const Duration(milliseconds: 250),
  curve: Curves.easeOutCubic,
  width: expanded ? 220 : 120,
  decoration: BoxDecoration(
    color: expanded ? scheme.primaryContainer : scheme.surfaceContainerHighest,
    borderRadius: BorderRadius.circular(16),
  ),
)
```

## 10. Assets, images, fonts, pubspec

Sources: https://docs.flutter.dev/tools/pubspec · https://docs.flutter.dev/cookbook/design/fonts · https://docs.flutter.dev/cookbook/images

- Everything bundled is declared in `pubspec.yaml` under `flutter:` — `assets:` (files or directories; directory entries include files directly inside, variants resolved automatically), `fonts:`, `uses-material-design: true` (required for Material Icons font), `generate: true` (l10n), `licenses:`. Asset paths are relative to pubspec; folder names are convention (`assets/`, `images/`, `fonts/`), not enforced.
- Resolution-aware images: base `images/icon.png` + `images/2.0x/icon.png` + `images/3.0x/icon.png`; declare only the base; Flutter picks by `devicePixelRatio`. Prefer vector (SVG via package) or appropriately sized WebP/PNG; oversized images waste size and memory — decode at display size with `cacheWidth`.
- Read non-image assets via `rootBundle.loadString('assets/data.json')` / `AssetBundle`.
- Fonts: `.ttf`, `.otf`, `.ttc` supported (`.woff/.woff2` not on desktop). Declare each weight/style explicitly — Flutter does **not** infer weight/style from filenames:
```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/images/
  fonts:
    - family: Cairo
      fonts:
        - asset: fonts/Cairo-Regular.ttf
        - asset: fonts/Cairo-Bold.ttf
          weight: 700
```
- Arabic typography note: bundle a font with full Arabic coverage and proper weights; verify shaping/line-height on device; set it as ThemeData `fontFamily` (and consider `fontFamilyFallback`).
- Adding an asset/font to pubspec requires full restart/rebuild, not hot reload. Missing-asset errors at runtime usually mean: not declared, wrong path/case, or directory entry missing trailing slash semantics.
- Version in pubspec `version: 1.2.3+45` = build name + build number; stores require increasing build numbers. Dependency constraints: caret versions, commit `pubspec.lock` for apps (reproducible builds), not necessarily for libraries.

## 11. Accessibility

Sources: https://docs.flutter.dev/ui/accessibility · https://docs.flutter.dev/ui/accessibility/ui-design-and-styling · https://docs.flutter.dev/ui/accessibility/accessibility-testing · https://docs.flutter.dev/ui/accessibility/web-accessibility

Release checklist distilled:
- Screen readers: every control describable and intelligible with TalkBack (Android) and VoiceOver (iOS). Standard widgets provide semantics; custom widgets need `Semantics(label:, button:, ...)` / `MergeSemantics` / `ExcludeSemantics` as appropriate. Icon-only buttons need `tooltip` or semantic label. Images: `semanticLabel` or exclude if decorative.
- Contrast: ≥4.5:1 small text, ≥3:1 large text (18pt+ regular / 14pt+ bold), disabled components excepted. Don't convey meaning by color alone; test colorblind/grayscale.
- Tap targets: ≥48×48dp Android, ≥44×44pt iOS.
- Text scaling: UI must stay usable at large system font/display scale (test up to 200%); use `TextScaler` APIs (not deprecated `textScaleFactor`); avoid fixed heights around text.
- Focus order & keyboard: logical traversal, visible focus for desktop/web, Escape closes dialogs/menus on web.
- Automated checks: `tester.ensureSemantics()` + `meetsGuideline(androidTapTargetGuideline / iOSTapTargetGuideline / labeledTapTargetGuideline / textContrastGuideline)` in widget tests.
- Web: semantics tree becomes ARIA DOM; off by default for performance until enabled by user or `SemanticsBinding.instance.ensureSemantics()`; assign `SemanticsRole` for custom components.
- `MediaQuery` exposes `highContrast`, `boldText`, `disableAnimations`, `accessibleNavigation` — honor them where feasible.

## 12. Internationalization and RTL (critical for ar/en apps)

Source: https://docs.flutter.dev/ui/internationalization

Setup recipe:
1. Add `flutter_localizations: sdk: flutter` + `intl: any` to dependencies; `flutter: generate: true` in pubspec.
2. `l10n.yaml` at project root: `arb-dir: lib/l10n`, `template-arb-file: app_en.arb`, `output-localization-file: app_localizations.dart` (output now generated into source tree; synthetic `package:flutter_gen` is gone — import the generated file from your source path).
3. ARB files per locale (`app_en.arb`, `app_ar.arb`) with placeholders/plurals/selects described via `@key` metadata.
4. Wire app: `localizationsDelegates: AppLocalizations.localizationsDelegates` (includes GlobalMaterial/Cupertino/Widgets delegates), `supportedLocales: AppLocalizations.supportedLocales`, optional `locale:` override for in-app language switcher (Auto/Arabic/English pattern: null = system).
5. Access: `AppLocalizations.of(context)!.hello(name)`; regenerate with `flutter gen-l10n` (also runs on pub get/build when configured).
6. On Flutter 3.50+ with material_ui/cupertino_ui, ensure ≥3.50.2 so gen-l10n emits correct delegates, else non-English locales can silently fall back to English.

RTL rules:
- Directionality follows locale automatically (ar/he/fa/ur ⇒ RTL) when delegates are set. Use directional APIs everywhere: `EdgeInsetsDirectional`, `AlignmentDirectional`, `PositionedDirectional`, `BorderRadiusDirectional`, `TextAlign.start/end` — never hard `left/right` for layout that should mirror.
- Icons that imply direction (back/forward arrows) should mirror; media controls, clocks, logos should not. Use `Directionality.of(context)` checks sparingly and deliberately.
- Numbers/dates/currency via `intl` `NumberFormat`/`DateFormat` with locale; decide Arabic-Indic vs Western digits per audience and be consistent. Phone numbers/URLs/code stay LTR inside RTL text (bidi isolation where needed).
- Test both locales at large text scale; Arabic strings are often longer/shorter differently and line-height needs differ — design flexible layouts, no fixed-width text containers.
- Platform side: Android per-app language / `android:supportsRtl`, iOS `CFBundleLocalizations` — configure so store/OS language settings match in-app support.

## 13. Networking, data, persistence

Sources: https://docs.flutter.dev/data-and-backend/networking · https://docs.flutter.dev/cookbook/networking/fetch-data · https://docs.flutter.dev/data-and-backend/persistence/choose-a-database

Networking:
- Default client: `http` package (`flutter pub add http`); `Uri.parse`, `http.get/post`, check `statusCode`, `jsonDecode(response.body)`. Create a reusable `http.Client` for connection reuse; close it when done. Alternatives (dio etc.) only when interceptors/retries/upload progress justify them.
- Platform permissions: Android `INTERNET` permission in main manifest for release (debug manifest has it — classic "works in debug, fails in release"); macOS network client entitlement. Cleartext HTTP blocked by default on Android/iOS ATS — use HTTPS.
- Robustness: timeouts (`.timeout(...)`), retry with backoff for idempotent requests only, cancellation where supported, typed models with `fromJson` (manual, json_serializable, or freezed), never `dynamic` maps leaking into UI. Offload huge JSON parsing to an isolate (`compute`/`Isolate.run`) to avoid frame drops.
- UI states for every async operation: loading / data / empty / error (+retry). `FutureBuilder`/`StreamBuilder` snapshot handling must cover `connectionState` and `hasError` explicitly; don't create the future inside `build`.
- Secrets: API keys in client apps are extractable; `--dart-define` values are compiled in, not secret. Real secrets belong on a backend; client uses auth tokens + server-side rules.

Persistence decision matrix (from choose-a-database):
| Need | Default choice |
|---|---|
| Cloud NoSQL, realtime sync, offline cache | Cloud Firestore (`cloud_firestore`) |
| Cloud relational/PostgreSQL, generated type-safe SDK | Firebase SQL Connect (`firebase_data_connect`) |
| On-device relational, queries/migrations | SQLite: `drift` (type-safe, reactive streams, migrations, cross-platform) or `sqflite` (direct SQL) |
| On-device objects queried by fields | Object DB (e.g. objectbox) |
| Simple settings/preferences | `shared_preferences` (small key-value only; not for large/relational data; not encrypted) |
| Larger key-value | `hive_ce` |
| Tokens/sensitive values | `flutter_secure_storage` (Keychain/Keystore-backed) |
| Files | `path_provider` app documents/temp dirs + `dart:io` (not available on web — abstract storage per platform) |

Rules: schema migrations planned from v1 (drift/sqflite `onUpgrade`), backups/export for user data, transactions for multi-write consistency, indexes for queried columns, test upgrade path with old-version fixture data. Offline-first: local DB as source of truth + sync queue when connectivity returns, conflict policy decided explicitly.

```dart
final res = await http.get(Uri.parse('https://api.example.com/items'))
    .timeout(const Duration(seconds: 15));
if (res.statusCode != 200) throw HttpException('HTTP ${res.statusCode}');
final items = (jsonDecode(res.body) as List)
    .map((e) => Item.fromJson(e as Map<String, dynamic>)).toList();
```

## 14. Firebase / backend integration overview

Source: https://docs.flutter.dev/data-and-backend/firebase

- Setup: install Firebase CLI (`firebase login`), FlutterFire CLI (`dart pub global activate flutterfire_cli`), `flutter pub add firebase_core`, then `flutterfire configure` from project root → generates `lib/firebase_options.dart` + platform config. Initialize before runApp:
```dart
WidgetsFlutterBinding.ensureInitialized();
await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
runApp(const MyApp());
```
- Services are separate plugins; add only what's needed: `firebase_auth` (email/phone/Google/Apple), `cloud_firestore` (documents/collections, `snapshots()` streams + StreamBuilder, offline persistence default on mobile), `firebase_data_connect` (SQL Connect/PostgreSQL), `firebase_storage` (uploads/downloads), `firebase_messaging` (FCM push), `firebase_analytics`, `firebase_crashlytics`, `firebase_ai` (Gemini/Imagen client access), `cloud_functions` client + experimental Dart `firebase_functions` server SDK (share models/validation between client and server).
- Security is server-side: Firestore/Storage Security Rules and Auth custom claims are the real boundary; client checks are UX only. Never ship service-account keys/admin SDK in the app. Test rules with the emulator suite.
- Cost awareness: Firestore reads/writes/deletes bill per operation — paginate, denormalize deliberately, cache, avoid chatty listeners; set budget alerts. (Firebase's free tier can work, but design queries to stay inside it and say so.)
- Alternatives exist (Supabase, own REST backend, Appwrite, etc.) — docs present Firebase as Google's default, not the only option; the skill should choose based on cost, SQL vs NoSQL, auth needs, and lock-in, and isolate the choice behind repositories (§18) so it can change.

## 15. Platform integration: channels, plugins, packages, native interop

Sources: https://docs.flutter.dev/platform-integration/platform-channels · https://docs.flutter.dev/packages-and-plugins/developing-packages · https://docs.flutter.dev/packages-and-plugins/using-packages · https://docs.flutter.dev/interop

- First choice: existing pub.dev package/plugin. Evaluate: platform support matrix, maintenance recency, likes/pub points, license, size/native deps, null-safety/SDK constraints. Add with `flutter pub add <pkg>`; read its README platform setup (permissions, manifest/plist entries, min SDK) — most integration failures are skipped native setup steps.
- Package kinds: Dart package (pure Dart), plugin package (Dart API + platform implementations), FFI package (native C/C++ via dart:ffi), federated plugin (app-facing + platform interface + per-platform packages — the scalable structure for multi-platform plugins).
- Platform channels: `MethodChannel` (request/response), `EventChannel` (native→Dart streams), `BasicMessageChannel` (custom codecs). Channel names unique, domain-prefixed (`com.example.app/battery`). `StandardMessageCodec` carries JSON-like values (bool/num/String/bytes/List/Map) across Dart↔Kotlin/Swift/etc. Handle `PlatformException` and `MissingPluginException` on Dart side; reply exactly once on native side.
- Modern recommendation for new code: **Pigeon** for type-safe generated platform bindings (Dart↔Kotlin/Swift/etc.), **FFIgen** for C/Objective-C headers, **JNIgen** for Java/Kotlin APIs, build hooks (`hook/build.dart`) to compile/bundle native code. Raw channels remain for low-level/existing code.
- Platform views embed native UI (Android Views / iOS UIKit views) inside Flutter — powerful but performance/compositing costs; use only when a native view is truly required (maps/webview-class components).
- Per-platform native config the skill must check: Android `AndroidManifest.xml` (permissions, intent filters, `android:label`, icon), `build.gradle.kts` (min/target/compile SDK, signing, flavors), iOS `Info.plist` (usage descriptions for camera/location/etc. — missing strings = App Store rejection/crash), entitlements, `Podfile`/Swift Package Manager, web `index.html` (base href, meta, loading), desktop window/runner code.
- Conditional imports for platform-specific Dart (`dart:io` unavailable on web): `if (dart.library.io)` import patterns or a platform abstraction behind an interface.
- Creating packages: `flutter create --template=package|plugin|plugin_ffi`, example app included, README/CHANGELOG/LICENSE, `dart pub publish --dry-run` before publishing; semantic versioning; platform support declared in pubspec `flutter.plugin.platforms`.

```dart
static const _channel = MethodChannel('com.example.app/device');
Future<int?> batteryLevel() async {
  try {
    return await _channel.invokeMethod<int>('getBatteryLevel');
  } on PlatformException {
    return null; // surface a graceful fallback in UI
  }
}
```

## 16. Testing: unit, widget, golden, integration

Source: https://docs.flutter.dev/testing/overview (+ cookbook/testing/*)

- Pyramid: many unit + widget tests (fast, cheap), enough integration tests for critical journeys (slow, highest confidence). Track coverage (`flutter test --coverage`) as a signal, not a target to game.
- Unit tests: plain Dart `test` package for logic/models/repositories/ViewModels. Mock dependencies (mockito/mocktail) at boundaries (HTTP client, DB, clock) — test success AND error paths.
- Widget tests: `flutter_test`, `testWidgets`, `WidgetTester.pumpWidget`, `Finder` (`find.text/byType/byKey/byIcon`), matchers (`findsOneWidget/findsNothing/findsNWidgets`), interactions (`tester.tap/drag/enterText/scrollUntilVisible`), then `tester.pump()` / `pumpAndSettle()` (beware infinite animations/timers — pumpAndSettle times out; pump fixed durations instead). Wrap widget under test in `MaterialApp` (and providers/localizations) as needed. Fake async for timers; `tester.runAsync` for real async.
- Golden tests: `matchesGoldenFile('name.png')` for pixel-level regression of key components/themes/locales; generate/update with `flutter test --update-goldens`; goldens are platform/font-sensitive — run in consistent CI environment, load real fonts if text rendering matters, review diffs rather than blindly updating.
- Integration tests: `integration_test` package, run on real device/emulator (`flutter test integration_test/...` or `flutter drive` for profiling), cover login→core flow→logout class journeys; `patrol` when native interactions (permissions dialogs, notifications) must be automated.
- Performance tests: integration test + `binding.traceAction(...)` → TimelineSummary; assert frame/build/raster budgets in CI where feasible.
- Accessibility tests: guideline matchers (§11) in widget tests.
- Test naming/structure mirrors `lib/`; arrange-act-assert; one behavior per test; no network/real backend in unit/widget tests (fakes/fixtures).

```dart
testWidgets('tapping + increments counter', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: CounterPage()));
  await tester.tap(find.byIcon(Icons.add));
  await tester.pump();
  expect(find.text('1'), findsOneWidget);
});
```

## 17. Debugging, DevTools, performance

Sources: https://docs.flutter.dev/testing/build-modes · https://docs.flutter.dev/tools/devtools · https://docs.flutter.dev/perf/ui-performance · https://docs.flutter.dev/perf/best-practices

Build modes:
- Debug: assertions on, service extensions, JIT/hot reload, unminified web — development only; size/perf not representative.
- Profile: near-release compilation + enough debugging for profiling; disabled on emulator/simulator (not representative).
- Release: AOT optimized, assertions/debug stripped, minified+tree-shaken web — ship this.
- Headless test mode for `flutter test`.

DevTools suite (bundled with SDK): Widget Inspector (tree, layout explorer, select widget mode), Performance view (frames chart, timeline, frame analysis), CPU Profiler (call tree/bottom-up/flame), Memory (heap snapshots, allocation tracing, leak hunting), Network profiler, Debugger (breakpoints), Logging, App Size tool, Deep Links validator. Launch via IDE or `flutter pub global run devtools` / `dart devtools`; connect to running app via VM service URL.

Performance rules:
- Frame budget ~16ms at 60fps (~8ms at 120Hz); UI thread (Dart build/layout/paint recording) and raster thread (GPU) both must fit. Diagnose which graph is red first (performance overlay / DevTools) — fix UI-thread Dart jank before GPU issues even if both show.
- Profile on a real, preferably low-end, physical device in profile mode. Never optimize from debug/emulator numbers.
- Best practices: const widgets; split widgets so rebuilds are local; `ListView.builder` laziness; avoid `saveLayer` triggers (Opacity/clip/shadow misuse — prefer `AnimatedOpacity`/`FadeTransition`, `ClipRRect` only where needed); `RepaintBoundary` around frequently repainting subtrees; cache images at display size; avoid expensive work in build (sorting, JSON, regex compile); `compute`/`Isolate.run` for heavy CPU (parsing, image processing, crypto) — isolates have separate memory, message-pass copies, so chunk data sensibly.
- Startup: defer non-critical initialization after first frame, lazy-load heavy features (deferred components on Android/web), keep `main()` lean, measure with timeline/`--trace-startup`.
- Memory: dispose controllers/subscriptions, cancel timers/streams, watch image cache size, use Memory view snapshots diff to find leaks (retained State/contexts).
- Shader compilation jank largely addressed by Impeller on supported platforms; still test first-run animations on device.
- Error handling: `FlutterError.onError`, `PlatformDispatcher.instance.onError`, `runZonedGuarded` for reporting (e.g. Crashlytics) — log with context, show recoverable UI, never swallow silently in release.

## 18. App architecture recommendations

Sources: https://docs.flutter.dev/app-architecture/guide · https://docs.flutter.dev/app-architecture/recommendations · https://docs.flutter.dev/app-architecture/case-study

Official recommendation (MVVM-flavored, guidelines not law):
- **Separation of concerns is the top principle.** Two layers:
  - UI layer: Views (widgets; render + forward events; only trivial logic — show/hide flags, animation, layout-by-size, simple routing) + ViewModels (UI logic, hold UI state, expose commands; one ViewModel per View).
  - Data layer: Repositories (source of truth per data type, business logic, caching/sync policy) + Services (thin wrappers over APIs/plugins/platform).
  - Optional domain layer (use-cases/interactors) only when logic is complex or repeated across ViewModels.
- Repository pattern isolates data access: UI never knows whether data came from REST, Firestore, SQLite, or cache.
- **Unidirectional data flow:** data flows data→UI; user events flow UI→ViewModel→Repository; state updates flow back down. No two-way binding surprises.
- Commands pattern for async user actions: encapsulate running/completed/error state so UI renders progress and prevents double-submit/render errors.
- State exposure: ChangeNotifier/Listenable recommended as the simple built-in; streams/Riverpod/Bloc equally valid — pick one, apply consistently.
- Dependency injection: constructor injection + provider (case study) or a DI package; no global singletons/service locators hidden in widgets; testability = swap repositories/services with fakes.
- Immutable models (final fields, copyWith, equality) — prevents malformed shared state; codegen (freezed/json_serializable) optional but common.
- Project structure from case study: `lib/ui/<feature>/` (view+viewmodel), `lib/data/repositories|services|models`, `lib/config`, `lib/utils`, `lib/routing`, multiple `main_*.dart` entrypoints per flavor/environment.
- Scale honesty: a tiny single-screen utility doesn't need full MVVM ceremony; a growing multi-feature app without layers becomes untestable. Match architecture weight to app size, but keep the UI/data boundary from day one — it's cheap early, expensive to retrofit.

```
lib/
  main.dart
  app.dart                  # MaterialApp, theme, router, localization wiring
  routing/
  ui/
    home/home_view.dart, home_viewmodel.dart
    settings/...
    core/widgets/           # shared design-system widgets
    core/theme/
  data/
    models/
    repositories/
    services/               # api, db, storage, platform
  l10n/                     # .arb files
test/  integration_test/
```

## 19. Adaptive / responsive design

Sources: https://docs.flutter.dev/ui/adaptive-responsive · https://docs.flutter.dev/ui/adaptive-responsive/general · https://docs.flutter.dev/ui/adaptive-responsive/best-practices

- Responsive = fits the space; adaptive = usable in the space (layout + input + platform conventions). Design for window size, not device type: apps run in split-screen, foldables, resizable desktop/web windows.
- Measure correctly: `LayoutBuilder` constraints for local decisions (preferred for components), `MediaQuery.sizeOf(context)` for whole-window decisions (rebuilds on size change only — prefer the `sizeOf`/`paddingOf` granular accessors over `MediaQuery.of` to limit rebuilds).
- Breakpoints: Material window size classes; canonical example <600dp bottom `NavigationBar`, ≥600dp `NavigationRail` (+ extended rail / permanent drawer on large). List→grid, single pane→list-detail two-pane as width grows.
- Don't lock orientation (except truly justified cases); don't branch layout on orientation or `Platform.isX`/device model for sizing — branch on available space; branch on platform only for conventions/capabilities.
- Don't stretch content full-width on large screens: cap content width (`ConstrainedBox(maxWidth: ...)`, centered), readable line lengths.
- `SafeArea` for notches/status bars; nest safely (it zeroes consumed padding for children). Keyboard insets: `resizeToAvoidBottomInset`, scrollable forms.
- Input adaptivity: touch vs mouse/keyboard (hover states, focus traversal, shortcuts via `Shortcuts/Actions`, scrollbars on desktop/web), stylus where relevant.
- Preserve state across resize/rotate/fold: state in ViewModels/restoration, `PageStorageKey` for scroll positions; test fold/unfold and window resize for state loss.

```dart
LayoutBuilder(builder: (context, c) {
  final wide = c.maxWidth >= 600;
  return Scaffold(
    body: Row(children: [
      if (wide) const NavigationRail(destinations: [...], selectedIndex: 0),
      const Expanded(child: ContentPane()),
    ]),
    bottomNavigationBar: wide ? null : NavigationBar(destinations: [...]),
  );
})
```

## 20. Build, release, flavors, obfuscation, size, CI/CD

Sources: https://docs.flutter.dev/deployment/android · https://docs.flutter.dev/deployment/ios · https://docs.flutter.dev/deployment/flavors · https://docs.flutter.dev/deployment/obfuscate · https://docs.flutter.dev/perf/app-size · https://docs.flutter.dev/deployment/cd · https://docs.flutter.dev/platform-integration/desktop · https://docs.flutter.dev/platform-integration/web/wasm

Per platform:
- **Android:** launcher icon (adaptive icon), review manifest (permissions minimal, label, intent filters), signing (upload key + Play App Signing; keystore backed up securely — losing it is catastrophic for updates outside Play signing reset), R8 shrinking on by default in release, multidex automatic (min API 24+ in current Flutter), `flutter build appbundle` for Play (store splits by ABI/density/language), `flutter build apk --split-per-abi` for direct distribution (per-ABI APKs, versionCode offsets handled by tool), `flutter install` to device. Version from pubspec `version: x.y.z+build`.
- **iOS:** requires macOS + Xcode; Apple Developer Program for store; register Bundle ID + App Store Connect record; review Xcode settings (deployment target, signing team, capabilities/entitlements, Info.plist usage strings, launch image/icons); `flutter build ipa` → `.xcarchive` + `.ipa`; upload via Xcode/Transporter/fastlane; TestFlight for beta. `--export-method development|ad-hoc|enterprise` for non-store.
- **Web:** `flutter build web` (JS, minified, tree-shaken) or `--wasm` (WebAssembly; check browser support, server headers for Wasm, pre-compression, cache-busting hashed assets, base-href for subpath hosting, SPA fallback routing on host). Embedding Flutter views in existing web apps is supported. SEO/first-load: Flutter web is app-like, not document-like — choose accordingly.
- **Windows/macOS/Linux:** `flutter build windows|macos|linux` on the respective OS; distribute bundle directory + dependencies (Linux: GTK etc. system libs, `ldd` to inspect; packaging via Snap/deb/rpm guides; macOS: signing/notarization for Gatekeeper; Windows: installer/MSIX + signing). Add platforms to existing project: `flutter create --platforms=windows,macos,linux .`
- **Flavors/environments:** Android product flavors × build types = variants (`stagingDebug`, `productionRelease`); iOS schemes + configurations; Windows/Linux flavor guides exist. Flavor drives app name/icon/applicationId suffix, API endpoints, feature flags, logging. Run/build with `--flavor <name>` (+ `-t lib/main_staging.dart` entrypoints); read at runtime via `appFlavor`. Per-flavor assets supported in pubspec. Keep flavor count minimal (dev/staging/prod); config via `--dart-define-from-file` JSON for non-secret config.
- **Obfuscation:** release-only; `flutter build <target> --obfuscate --split-debug-info=<dir>` renames Dart symbols; **archive the symbols directory per release** to de-obfuscate crash stack traces (`flutter symbolize`). Does not encrypt assets or prevent reverse engineering. Web: minification instead (no obfuscation flag).
- **App size:** debug and universal release packages overstate user download size; stores split/thin per device. Measure via Play Console app-size (from AAB) and Xcode App Thinning report (from IPA). Reduce: split-per-abi/appbundle, remove unused assets/fonts, compress images (WebP), tree-shaking (avoid reflection-like dynamic usage), deferred components, `--analyze-size` with DevTools size tool to find bloat (packages, fonts, native libs).
- **CI/CD:** options named by docs: Codemagic, Bitrise, Appcircle (Flutter-aware all-in-one), or fastlane integrated with existing CI (GitHub Actions etc.). Prove the release process locally first, then automate. Secrets in CI encrypted env vars; never echo them; ephemeral credentials; cache pub/Gradle/CocoaPods carefully; pipeline gates: format check → analyze → test → build → (sign) → distribute to internal track/TestFlight. Pin Flutter version in CI (match local stable) — floating "latest" breaks builds silently.
- **Release hygiene:** changelog/release notes, staged rollout, crash reporting wired before launch, privacy declarations (Play Data Safety / Apple privacy labels) matching actual SDK data collection, store listing assets per locale (ar/en), minimum OS versions decided and tested.

## 21. Security, monetization, AI, miscellany in the docs

Sources: https://docs.flutter.dev/security · https://docs.flutter.dev/llms.txt (monetization/AI entries)

- Security: treat client as untrusted; TLS everywhere (+ pinning only with rotation plan), secure storage for tokens, biometric unlock via plugin where appropriate, input validation both sides, least-privilege permissions requested in context with rationale, keep dependencies updated (supply-chain), obfuscation as speed-bump only.
- Monetization: `google_mobile_ads` official plugin for AdMob; store in-app purchases via platform billing plugins; ads/IAP require store policy + privacy consent (UMP/GDPR) handling.
- AI-assisted development section exists (Dart/Flutter MCP server, agent skills, GenUI SDK, Firebase AI Logic, Genkit) — relevant when building AI features or using AI tooling; verify current APIs before use, they move fast.
- Breaking changes/release notes: check per Flutter upgrade; `dart fix --apply` for automated migrations; upgrade deliberately (read breaking-change guides, run full tests, device-test) rather than chasing every release mid-feature.
- Glossary/FAQ/flutter-for-* guides are useful translation layers when explaining Flutter to developers from Android/iOS/React Native/web backgrounds.

## 22. Cross-cutting pitfalls checklist (encode as skill guardrails)

1. BuildContext used above its widget / across async gaps without `mounted` check.
2. Creating futures/controllers in `build()`; forgetting `dispose()`.
3. Unbounded constraints in scrollables; overflow stripes shipped; `shrinkWrap` on huge lists.
4. State in widgets that should be in ViewModel/repository; business logic in Views.
5. Named routes + deep links; missing platform deep-link config.
6. Hard-coded left/right, colors, strings (breaks RTL, dark mode, i18n).
7. Debug-only success: INTERNET permission, signing, ProGuard/R8 keep rules, iOS usage strings, release-mode-only crashes (asserts removed, tree-shaking).
8. Secrets in app/`--dart-define`; trusting client-side checks; Firebase rules left in test mode.
9. Oversized images/fonts/assets; universal APK shipped where split/AAB expected; symbols not archived for obfuscated builds.
10. Testing only on emulator/debug; no low-end physical device, no large-text, no RTL, no dark-mode pass.
11. Mixing state-management libraries; global mutable singletons; prop-drilling through many layers instead of InheritedWidget/provider.
12. Upgrading Flutter/plugins without reading breaking changes; floating CI Flutter version; uncommitted `pubspec.lock` for apps.
13. Assuming new-SDK APIs/imports (material_ui/cupertino_ui) exist in an older project, or vice versa — always check `flutter --version` + pubspec SDK constraint first.
14. Golden tests updated blindly; pumpAndSettle with infinite animations; integration tests hitting production backends.
15. Locking orientation, branching UI on device model, full-width text on desktop.

## 23. Honest coverage limits

- This is a **comprehensive traversal of the official docs' structure and load-bearing pages**, not a literal read of every page: the full site includes hundreds of cookbook recipes, per-widget API reference pages (api.flutter.dev), codelabs, videos, release-note archives, and flutter-for-* migration guides. Those were inventoried via the curated index and sampled where they carry unique rules; individual widget API details should be looked up on demand rather than memorized in a skill.
- Docs reflect Flutter 3.50 at check date (2026-12-31), including the material_ui/cupertino_ui standalone-package transition. Projects on older SDKs will differ (imports, deprecated APIs, min platform versions). The skill must version-check before applying 3.50-specific guidance.
- Firebase, store policies (Play/App Store), and third-party packages (go_router, drift, Riverpod, Bloc, patrol, etc.) have their own docs that change independently; this file covers their Flutter-docs-level overview and integration points, not their full APIs.
- Platform release steps that require accounts/hardware (Apple Developer, Play Console, macOS/Xcode, signing keys) are described, not executed or verified here.
- No code in this file was compiled or device-tested; snippets are illustrative patterns distilled from the docs, to be verified by analyze/test/device runs in real projects.
