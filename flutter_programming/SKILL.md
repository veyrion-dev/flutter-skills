# Flutter programming — مهارة البرمجة بفلاتر

Use this skill whenever the task is to write, design, review, debug, test, refactor, build, or release Flutter/Dart code: a new app from scratch, a feature, a bug fix, a widget, state management, networking, persistence, Arabic/English localization, performance work, platform integration, or a store/GitHub release. Trigger phrases include "Flutter", "Dart", "فلاتر", "دارت", "برمجة بفلاتر", "تطبيق فلاتر", and any request that implies them.

This skill is the *language/framework* layer. It complements, and never overrides, your project's own master rules: if the project has a governing playbook (product rules, release process, CI error log), read it before app work and let it win on any conflict.

## Source hierarchy and honesty about coverage

Built 2026-12-31 from three sources, in this order of authority:

1. **https://docs.flutter.dev/** — official Flutter docs (reflecting Flutter 3.50 / Dart 3.14 at check time). Wins on every Flutter API, command, and recommendation.
2. **https://dart.dev/** — official Dart docs (Dart 3.14). Wins on language semantics, Effective Dart, pub, and tooling.
3. **freeCodeCamp, "How to Develop a Flutter App From Scratch"** (2024-04-26, https://www.freecodecamp.org/news/how-to-develop-a-flutter-app-from-scratch/) — used **only** for the beginner end-to-end workflow sequence. Its technical snippets are shallow and partly outdated; §20 lists the corrections. Never copy its code or its unattributed "Google recommends" claims.

Honest coverage limits: this skill is a comprehensive traversal of the official docs' structure and load-bearing pages, **not** a literal read of every page. It does not contain every `api.flutter.dev` / `api.dart.dev` class page, every cookbook recipe, every linter rule, codelabs, or the formal Dart language specification. Look up individual widget/API details on demand instead of guessing them. Firebase, store policies, and third-party packages (go_router, drift, Riverpod, Bloc, patrol…) have their own docs that change independently; this skill covers their integration points, not their full APIs. Summaries here are in original words; snippets are short and original.

Deep notes shipped with this skill (read the relevant one before deep work):

- `references/01-dart.md` — Dart language, libraries, pub, tools, Effective Dart, version-sensitive syntax, pitfall checklist.
- `references/02-flutter.md` — Flutter UI, architecture, data, testing, performance, build/release, pitfalls.
- `references/03-from-scratch-workflow.md` — the freeCodeCamp 11-step workflow, what to keep, and every outdated item with its correction.

## Rule zero: version-check before writing code

Flutter bundles its own Dart SDK, so the project's Flutter version decides which Dart and which APIs exist. Before writing or changing code in an existing project, inspect:

```bash
flutter --version        # Flutter + bundled Dart versions
dart --version
cat pubspec.yaml         # environment.sdk constraint, dependencies
```

- Match the project's SDK constraint and imports. Do not emit syntax or APIs newer than the constraint allows, and do not blindly rewrite an existing app to the newest style.
- **Flutter 3.50 material_ui / cupertino_ui transition:** Material and Cupertino moved to standalone pub.dev packages — `package:material_ui/material_ui.dart` and `package:cupertino_ui/cupertino_ui.dart` — with the in-framework design libraries deprecated in 3.50 (opt-in from 3.47). Existing/older projects import `package:flutter/material.dart` / `package:flutter/cupertino.dart`. Inspect first; use whichever the project already uses; on a brand-new project on 3.50+, prefer the standalone packages if the SDK in use supports them.
- **gen-l10n changes:** generated localizations now land in the source tree; the synthetic `package:flutter_gen` is gone — import the generated file from its source path. On Flutter 3.50 with material_ui/cupertino_ui, use ≥3.50.2 so gen-l10n emits correct delegates, otherwise non-English locales can silently fall back to English.
- **Dart syntax by SDK constraint:** records, patterns, sealed classes, class modifiers, switch expressions need Dart 3.0+ (raise the pubspec lower bound to ≥3.0 to unlock them). Extension types need 3.3+. Primary constructors, private named parameters, concise `new`/`factory` in-body constructors, null-aware collection elements, and record `.wait` are 3.12–3.14-era and partly experimental — emit classic syntax by default and use newer syntax only after confirming the project's SDK accepts it.
- Deprecated things to stop generating: `MaterialButton` and other Material 2 button APIs, `WillPopScope` (use `PopScope`), `textScaleFactor` (use `TextScaler`), `background`/`onBackground`/`surfaceVariant` color roles (use `surface`/`onSurface`/`surfaceContainerHighest`), boolean `autovalidate` (use `autovalidateMode`), `dart:html`/`dart:js` (use `dart:js_interop` + `package:web`), named routes as a default (see §8).

## Recommended project conventions (apply by default)

These conventions outrank generic advice where they differ, unless the project owner decides otherwise:

- **Flutter, Arabic + English**, correct RTL/LTR, with an Auto/Arabic/English language setting (null locale = system).
- **Design:** modern clear Soft UI — soft extruded surfaces, dual light/dark shadows, a clear accent for primary actions, dark high-contrast primary text, coloured icons and selected states; iPhone-glass floating controls with spring motion where the master skill calls for them; dark mode included. Express Soft UI tokens as a `ThemeExtension`, not literals.
- **Icon:** design it yourself — original, distinctive, recognizable at launcher size, never generic/stock/placeholder; professional adaptive icon (round/monochrome variants where supported). Same rule for in-app icons: real drawn shapes, never letters or generic glyphs.
- **Quality over speed; verify before claiming.** Built, tested, rendered, installed, published, and device-proven are separate claims (§22). Look at every screenshot yourself before sending it as proof — a test-font render full of boxes (Arabic/icons) is not evidence; load real fonts.
- **Add nothing unasked.** Optional extras go in a numbered list for the user to pick from; once they choose, build fully without re-litigating the choice.
- **Usual update system in every app, unasked:** embedded update check against a manifest (`update.json`) on the GitHub release; ApkDiffPatch delta patches per architecture with hash verification and full-APK fallback; CI builds patches + manifest beside the APKs; one fixed signing key per app so updates install over the old version. A debug-signed build cannot prove updates — say so and ask for the fixed key when ready.
- **Split APKs per architecture** (arm64-v8a, armeabi-v7a, x86_64 where supported) using split-per-abi only, never combined with `ndk abiFilters`; verify each APK contains a single architecture from its `lib/` folder.
- **GitHub publishing:** whole app as one grouped snapshot with one approval where tooling allows; workflow files go through the GitHub web UI (the GitHub App lacks workflow permission); fix CI errors autonomously and keep retrying until green, recording every error/cause/fix. Public descriptions show only current specifications; a fictional demo stays labelled fictional.
- **Core function free;** light ads only if the app owner approves them for that app. Confirm which payout methods the owner can actually receive before planning monetization around one. A plan whose running cost lands on the owner needs a zero-cost-to-them version first.
- **Bandwidth-conscious:** one single downloadable file over split parts, small delta patches over re-downloads, few well-maintained dependencies over heavy ones; check the offline pub cache before adding a package.
- **Secrets** (API keys, cloud keys, passwords) live only inside the app or its secure storage — never in chat, memory, or the repository.
- **Honest proof levels in every report** (§22), deliverable and location first, one clear decision at a time for steps only the user can take.

## 1. Setup, CLI, project anatomy

Install routes: (a) VS Code / Code OSS Flutter extension quick install (downloads SDK, sets PATH) — recommended; (b) manual SDK bundle + PATH. Installing Flutter also installs Dart; do not install a separate Dart SDK for Flutter work and expect it to be the one used. Set up only target platforms (Android toolchain, Xcode for iOS/macOS, browser for web, desktop tools per OS). Validate with `flutter doctor`; only Flutter + your target platforms need checkmarks — silence the rest with `flutter config --no-enable-<platform>`. New terminal/editor restart is often needed after PATH changes.

```bash
flutter doctor -v
flutter create my_app --org com.example   # org sets applicationId prefix — decide BEFORE publishing
flutter create my_app --empty             # minimal starter
flutter create --platforms=android,web my_app
cd my_app
flutter pub get
flutter pub add http provider             # updates pubspec + lock
flutter pub outdated && flutter pub upgrade
flutter devices
flutter run -d <device-id>
flutter run --profile                     # performance work (real device)
flutter analyze
dart format .
flutter test
flutter gen-l10n
flutter build apk --split-per-abi
flutter build appbundle                   # Google Play
flutter build ipa                         # iOS (macOS + Xcode)
flutter build web                         # or: flutter build web --wasm
flutter build windows|macos|linux
flutter clean                             # last resort for stale state, not a first step
```

Hot reload (`r`) injects code into the running VM preserving state; it cannot apply changes to global/static initializers or `main()` — those need hot restart (`R`). Native code, new pubspec assets, and some structural changes also need restart/rebuild. The `flutter` CLI is the source of truth even when using an IDE.

Project anatomy: `lib/` (Dart code, `main.dart` entry), `pubspec.yaml` / `pubspec.lock`, `analysis_options.yaml`, `test/`, `integration_test/`, platform folders `android/ ios/ web/ windows/ macos/ linux/`, `assets/` by convention only, generated files (l10n output, `firebase_options.dart`) that must not be hand-edited. Changing `--org`/applicationId after store publication creates a different app and breaks updates.

## 2. Dart language essentials

Dart is strongly typed, object-oriented, soundly null-safe (mandatory in Dart 3+), with inference, AOT native compilation, JIT in development, and JS/Wasm for web. Everything in a variable is an object; non-null top type is `Object`, anything-including-null is `Object?`.

### Variables, final/const/late

- `var` infers; `final` = assign once (runtime value OK); `const` = compile-time constant, deeply immutable/canonicalized. Prefer `final` for locals not reassigned (or one consistent local rule).
- Non-nullable variables must be definitely assigned before use; nullable default to `null` — don't write `= null` explicitly.
- `late` defers initialization (field set later, or lazy `late final x = expensive();`). Reading before assignment throws `LateInitializationError` at runtime — it moves the check from compile time to runtime. Prefer constructor injection or nullable + promotion.
- `dynamic` opts out of static checking; prefer `Object?` + `is`/pattern checks except at JSON/FFI boundaries. `var x;` infers `dynamic` — almost always a bug. `final list = []` can infer `List<dynamic>` — pin it: `final list = <String>[]`.
- Wildcard `_` for unused parameters/pattern parts. `void` = value unused; `Never` = bottom type (always throws).

### Types and collections

- `int` (64-bit native; web JS-number precision caveats >2^53), `double`, `num`; `~/` truncating division, `%` modulo; `int.tryParse` over `int.parse` for user input.
- `bool` only — no truthiness. `assert` is dev-only, never input validation.
- `String` is immutable UTF-16; interpolation `'$name'` / `'${expr}'`, adjacent literals concatenate, `r'...'` raw for regex. For user-perceived characters (emoji, Arabic combining marks) use `package:characters`, not `length`/indices. Build many pieces with `StringBuffer`.
- `List<E>`, `Set<E>` (`<int>{}` — bare `{}` is a Map), `Map<K,V>` (missing key lookup returns null). `where`/`map` return lazy `Iterable` — materialize with `toList()` when you need a list or iterate repeatedly; iterating a lazy iterable twice re-runs side effects.
- Collection elements are the idiomatic way to build widget/child lists: spread `...xs`, null-aware spread `...?xs`, collection-if `if (cond) item`, collection-for `for (final x in xs) f(x)`.
- `==` defaults to identity; collections do **not** deep-compare. Value classes override `==` and `hashCode` together (or use records / `package:collection` equality). Don't mutate fields used in a hash while the object is a Set element/Map key.
- `DateTime`: store UTC, convert for display, parse ISO-8601. Prefer `Uri.parse`/`Uri.https` over string-built URLs.

```dart
final tags = <String>{'flutter', 'dart'};
final scores = {'math': 18, 'physics': 15};
final labels = [for (final e in scores.entries) '${e.key}: ${e.value}'];
final maybeExtra = <String>?['bonus'];
final all = ['core', ...?maybeExtra, if (scores.isNotEmpty) 'graded'];
```

### Operators and control flow

- Null-aware: `a?.b`, `a?[i]`, `a ?? fallback`, `a ??= value`, `a!` null-assert (throws if null — a proof obligation; prefer promotion or a null-check pattern). Each `?.` is a separate null path: `a?.b.c` still errors if `b` is nullable; write `a?.b?.c`.
- Type: `x is T` (promotes locals in the true branch), `x is! T`, `x as T` (throws if wrong; only when sure). Cascade `..` / `?..` operates on the same object ignoring returns; parenthesize when mixing with other operators.
- `if-case`: `if (value case [int x, int y]) { ... }` with optional `when` guard. Switch cases are patterns; non-empty cases don't fall through; logical-or `case a || b:` shares a body.
- **Switch expressions** map value→value (status→label/color/icon): `final label = switch (x) { pattern => value, _ => fallback };`
- **Exhaustiveness:** enums, sealed subtypes, bool, and records of exhaustive types switch exhaustively without a default. In app code prefer exhaustive-without-default so adding a case later is a compile error that finds every site; a default/wildcard hides that signal.
- `for-in` loop variables are fresh per iteration (closures capture safely). Avoid nested ternaries; use a switch expression or if.

### Functions

- First-class, typed: `int Function(int, int)`. Prefer tear-offs (`list.map(print)`) over wrapper lambdas when signatures match.
- Parameters: required positional, then **either** named `{...}` **or** optional positional `[...]` (not both). Named are optional unless `required`; defaults must be compile-time constants. Mirror Flutter style: named+required for >2 params and for booleans — never positional booleans.
- Arrow `=>` for single expressions. Closures capture by reference. `typedef JsonMap = Map<String, Object?>;` generic function-type alias syntax. Generators: `sync*`/`yield` → lazy Iterable, `async*`/`yield` → Stream.

```dart
typedef ScoreFilter = bool Function(int score);
String greet({required String name, String title = 'Mr.'}) => '$title $name';
```

### Classes, constructors, modifiers, sealed, mixins, enums

- Single inheritance (`extends`), implicit interface from every class (`implements` takes the interface only and must reimplement everything, including other libraries' private members — a runtime trap), mixins (`with`) for reuse. No public/private keywords: leading `_` is **library-private**, not class-private; same-library classes see each other's `_members`.
- Instance variables generate implicit getter (+setter if non-final). Start with a field, wrap in getter/setter later without breaking callers. Computed property = getter; expensive/side-effectful/parameterized = method.
- Constructors: generative, named, `const` (all fields final, canonicalized), redirecting (`: this(...)`), factory (may return cached/subtype, no `this`). Initializing formals `this.x`; super parameters `super.key`, `{required super.name}`. Initializer list runs before the body and can set final fields and `assert`. Constructors are not inherited.
- `static` belongs to the class; avoid class-with-only-statics — use top-level functions/constants. `@override` is analyzer-checked. Avoid `covariant` unless a framework requires it.
- Immutable value class recipe: final fields, const constructor, `==`/`hashCode`, `copyWith` (note: copyWith can't set a nullable field back to null without a sentinel trick — handle or document it), `toString` for debugging only.
- **Class modifiers** (Dart 3+, control use *outside* the defining library): `base` (extend, not implement), `interface` (implement, not extend), `final` (neither), `sealed` (implicitly abstract, subtypes in same library, **exhaustive switch**), `abstract` combinations, `mixin class`, `mixin`. Guidance: app state/result types → `sealed`; library APIs → choose deliberately (`final` lets you add members later without breaking implementers). Don't sprinkle modifiers without reason.
- Mixins: no `extends`, no generative constructors; declare dependencies via abstract members, `implements`, or an `on` clause. Later mixins override earlier ones.
- Enhanced enums: final fields, const constructors, methods/getters. `.name` is stable to persist; `.index` is declaration order — **never persist by index**. `values.byName('x')` throws if absent. Adding a value breaks exhaustive-switch consumers (SemVer MAJOR for published packages).
- Extension methods resolve on the **static** type; instance members win; name them UpperCamelCase. Use for small ergonomic helpers (`BuildContext` shortcuts), not core domain logic on foreign types.
- Extension types (3.3+): zero-cost compile-time wrapper (`extension type UserId(int value) {}`) for type-safe IDs/units; `is`/`as` see the representation type, so use a real class when identity or encapsulation must hold.

```dart
final class Money {
  const Money(this.cents, {this.currency = 'EGP'});
  final int cents;
  final String currency;
  Money operator +(Money other) {
    assert(currency == other.currency);
    return Money(cents + other.cents, currency: currency);
  }
  @override
  bool operator ==(Object other) =>
      other is Money && cents == other.cents && currency == other.currency;
  @override
  int get hashCode => Object.hash(cents, currency);
}
```

### Generics

- Reified: `xs is List<String>` works at runtime. Bounds: `T extends Comparable<T>`, `T extends Object` = non-nullable T (default bound `Object?` allows nullable type arguments).
- Covariance is unsound for writes: `List<Sub>` is a subtype of `List<Base>`, but adding a `Base` through the Base view throws at runtime. Be careful exposing mutable collections typed by supertype.
- Avoid raw types (`List` = `List<dynamic>`); enable `strict-raw-types`.

### Records and patterns

- Records: anonymous immutable aggregates, positional `(1, 'a')`, named `(name: 'x', age: 3)`; structural typing; automatic `==`/`hashCode`; access `r.$1`, `r.name`; single positional field needs a trailing comma `(value,)`. Use for multiple return values and local grouping; graduate to a class when behavior, invariants, JSON, or public-API stability matters.
- Patterns match and/or destructure in declarations, for-in, if-case, switch cases, and collection elements. Kinds: logical-or/and, relational (`>= c`), cast `p as T`, null-check `p?` (no match, no throw), null-assert `p!` (throws), constant, variable, wildcard `_`, list `[p, ...rest]`, map `{'k': p}` (missing key throws in destructuring context — guard), record `(p, name: p)` / shorthand `(:name, :age)`, object `ClassName(field: p)`. Guards with `when`.
- Idioms: JSON validation via map/object patterns + guards; sealed-state handling via switch expression; swap `(a, b) = (b, a);`. Prefer the null-check pattern over `!` for promotion.

```dart
(String, int) parsePair(Object? json) => switch (json) {
  {'name': String name, 'age': int age} => (name, age),
  _ => throw const FormatException('bad shape'),
};
final (name, age) = parsePair(decoded);
```

### Null safety deep rules

- `T` non-nullable, `T?` nullable, `Null` the type of null, `Never` bottom, `Object?` top, `dynamic` top-like but unsafe.
- Promotion works for locals after `!= null`, `is T`, pattern null-check, or early return/throw. It fails for fields/getters and closure-written captures. Fixes: copy to a local (`final x = this.x; if (x != null) ...`), pattern (`if (x case final v?) ...`), or restructure.
- Validate at boundaries: decoded JSON is `Object?`/`dynamic`; convert to non-nullable models at the edge and keep the interior null-free. Model absence explicitly — don't overload null for error+empty+loading.

### Async, streams, isolates

- Each isolate: single thread, own heap, event loop + microtask queue (microtasks run before the next event). Long synchronous CPU work blocks the Flutter UI — chunk it or move it to an isolate.
- `async` returns a `Future<T>` immediately; the body runs synchronously until the first `await`. `await` suspends the function, not the thread. Errors complete the future with an error.
- Prefer `async/await` + try/catch over `then/catchError` chains. `Future.wait([...])` runs in parallel (first error wins, others still run). `.timeout(...)` does not cancel the underlying operation; futures aren't cancellable — cancellation is cooperative (tokens, closing clients, cancelling subscriptions).
- Pitfalls: forgotten `await` (race, lost error — use `unawaited(f)` to make fire-and-forget explicit); `await` in a loop serializing independent calls (start futures first, then wait); sync try/catch around a non-awaited call; using `BuildContext` after an await (check `mounted`).
- Streams: `await for` (error thrown into the loop) or `listen(onData, onError:, onDone:)` returning a subscription that **must** be cancelled (Flutter: in `dispose`). Single-subscription vs broadcast. Close controllers/sinks. Transforms: `map`, `where`, `asyncMap` (serial async), `distinct`; debounce via packages, don't hand-roll timing logic.
- Isolates: true parallelism, separate memory, message passing only (values copied). `Isolate.run(() => heavy())` is the default for one-off CPU work (large JSON, image/crypto/compression); Flutter's `compute()` wraps the same idea. Long-lived workers via `Isolate.spawn` + ports for frequent tasks — measure first. Web isolates differ; conditional imports if targeting web.

### Errors and Result

- Throw `Exception` subtypes for expected recoverable failures, `Error` subtypes for programmatic bugs. `try { } on Specific catch (e, stack) { } finally { }` — first matching clause wins. `rethrow` preserves the stack trace; `throw e` resets it. Wrap with `Error.throwWithStackTrace(newError, stack)`. Never bare-catch and swallow; don't catch `Error`.
- App-layer pattern: data layer throws typed exceptions → repository maps to a sealed `Result`/`Failure` → UI switches exhaustively. Never show raw exception text to the user; log with stack in debug, sanitize in release.

```dart
sealed class Result<T> { const Result(); }
final class Ok<T> extends Result<T> { const Ok(this.value); final T value; }
final class Err<T> extends Result<T> { const Err(this.message); final String message; }
String describe(Result<int> r) => switch (r) {
  Ok(:final value) => 'value $value',
  Err(:final message) => 'error $message',
};
```

### Libraries, imports, core libraries

- Every file (+ its `part`s) is a library; the library is the privacy unit. Imports: `dart:` core, `package:` packages, relative within the package; `as` prefixes, `show`/`hide`, deferred imports for web code-splitting, conditional imports (`if (dart.library.io)`) for platform implementations with identical API + stub.
- Barrel file `lib/<pkg>.dart` exports public API from `lib/src/...`; never import another package's `src/`; prefer relative imports inside `lib`, `package:` from `test`/`bin`.
- Core map: `dart:core` (auto), `dart:async` (Future/Stream/Timer/Zone), `dart:collection`, `dart:convert` (json/utf8/base64), `dart:math` (`Random.secure()` for tokens), `dart:typed_data`, `dart:io` (native only — **not web**; async-first, sync variants block; in Flutter prefer plugins for app dirs), `dart:isolate`, `dart:ffi`, `dart:developer`, `dart:js_interop` + `package:web` for web. Avoid `dart:mirrors` (deprecated, no Flutter/AOT).

### Effective Dart (the rules that matter daily)

- Naming: types/extensions UpperCamelCase; packages/files/import prefixes lowercase_with_underscores; everything else lowerCamelCase including constants and enum values; acronyms >2 letters like words (`HttpClient`).
- Import order: `dart:`, then `package:`, then relative, each alphabetical; exports after imports. `dart format` always; ≤80 cols; braces for all flow control; trailing commas in multi-line lists.
- Doc comments `///` on public APIs; first sentence is the summary; refer to identifiers in `[brackets]`; explain params/returns/exceptions in prose, not Javadoc tags.
- Usage: don't init to null; don't compare bool to true/false; `isEmpty`/ `isNotEmpty`; for-in over `Iterable.forEach` with a literal; collection literals/spread/if/for over imperative building; interpolation over concatenation; async/await over raw futures; don't mark a function `async` if it just returns a future; catch with `on` clauses; `rethrow`; tear-offs over wrappers; initializing formals and super parameters; `;` empty body over `{}`.
- Design: consistent terms, code reads like a sentence; bool properties are non-imperative verb phrases (`isEmpty`, `hasData`); getter = property-like, cheap, no surprising side effects, otherwise a method; annotate public API types; avoid one-member abstract classes (use a typedef) and only-static classes (use top-level); accept `FutureOr<T>` where generous input helps, return `Future<T>`; don't return nullable Future/Stream/collection where empty/non-null works.

### Packages, pubspec, versioning

- `pubspec.yaml` fields: `name` (lowercase_with_underscores), `version` (SemVer; `1.2.3+45` in Flutter = build name + build number), `description`, `environment: sdk:` (required; lower bound sets language version), `dependencies`, `dev_dependencies`, `dependency_overrides`, `publish_to: none` for apps/private packages, plus the `flutter:` section.
- Caret constraints: `^1.2.3` = `>=1.2.3 <2.0.0`; pre-1.0 `^0.2.3` = `>=0.2.3 <0.3.0`. Avoid `any` and exact pins in libraries. Commit `pubspec.lock` for applications, generally not for published libraries.
- Commands: `dart pub get|add|remove|upgrade [--major-versions]|outdated|deps`, `dart pub publish --dry-run` before publishing (published versions are immutable). `dependency_overrides` only apply in the root package — never ship them expecting consumers to inherit.
- SemVer for package authors: MAJOR = remove/rename public declaration or named parameter, add enum value, reorder persisted enum; MINOR = add declaration/member/optional parameter; PATCH = bugfix, no API change. Principle: require less, provide more.
- Analyzer: `analysis_options.yaml` with `include: package:lints/recommended.yaml` (or `flutter_lints` / `very_good_analysis`); strict modes `strict-casts`, `strict-inference`, `strict-raw-types` for new packages if feasible. Zero analyzer errors before claiming done; justify every `// ignore:`; never silence lints globally to make a build pass.

```yaml
name: my_app
publish_to: none
environment:
  sdk: ^3.5.0
dependencies:
  http: ^1.2.0
dev_dependencies:
  test: ^1.25.0
  lints: ^5.0.0
```

(Version numbers illustrative — resolve against the actual SDK/pub.dev at build time; prefer few, well-maintained dependencies.)

## 3. Flutter core mental model

- **Declarative UI:** widgets are immutable descriptions of UI for a given configuration+state. State changes → build a new widget description → the framework diffs and updates element/render trees minimally. Never mutate a widget in place.
- "Everything is a widget" — layout, padding, gestures, theme, navigation. Composition over inheritance; small focused widgets.
- Three trees: Widget (configuration) → Element (instantiation/lifecycle, holds State) → RenderObject (layout/paint). `BuildContext` is a handle to a location in the element tree. Calling `Scaffold.of` / `Theme.of` / `Navigator.of` from the same build that created the Scaffold/MaterialApp is the classic bug — insert a `Builder` or split into a child widget.
- **Layout protocol: constraints go down, sizes go up, parent sets position.** A widget cannot choose a size outside its incoming `BoxConstraints`. Unbounded constraints (scrollable axis, Row/Column child without flex) cause "unbounded height/width" errors; fix with `Expanded`/`Flexible`, `SizedBox`, `ConstrainedBox`, slivers, or restructuring (`IntrinsicHeight/Width` is expensive — last resort). Overflow stripes mean content exceeds constraints: scroll it, flex it, wrap text, or shrink — never silence by clipping blindly.
- **Keys** give elements identity when widgets move/reorder or switch type at the same slot: `ValueKey(id)` for stateful list items, `GlobalKey` sparingly (form state, accessing State — overuse is expensive and can crash with duplicate keys), `PageStorageKey` for scroll/state.
- `const` constructors wherever possible: identical const widgets short-circuit rebuilds. Extract subtrees that don't depend on changing state into const/separate widgets.
- Lifecycle: `initState` (subscribe/create controllers), `didChangeDependencies`, `didUpdateWidget` (react to new config), `dispose` (always dispose controllers, focus nodes, subscriptions, animation controllers). Never `setState` after dispose — guard async completions with `if (!mounted) return;`.
- `build()` must be pure and fast: no I/O, network, heavy computation, side effects, or creating controllers/futures that restart work every rebuild (create the `Future` once in `initState`/ViewModel, pass it to `FutureBuilder`).

```dart
void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Demo',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal)),
      home: const HomePage(),
    );
  }
}
```

(Import line depends on SDK era — see Rule zero.)

## 4. Layout, scrolling, slivers

Catalog families: basics (Text, Image, Icon, Row, Column, Stack, Container), single-child layout (Align, Center, Padding, SizedBox, ConstrainedBox, AspectRatio, FractionallySizedBox, FittedBox, Transform), multi-child (Row/Column/Wrap/Flow/Stack/ListView/GridView), slivers (CustomScrollView, SliverAppBar, SliverList, SliverGrid, SliverToBoxAdapter, SliverPersistentHeader), painting/effects (Opacity, ClipRRect, DecoratedBox, CustomPaint, BackdropFilter), interaction (GestureDetector, InkWell, Dismissible, Draggable/DragTarget), async builders (FutureBuilder, StreamBuilder), Material and Cupertino sets.

- Prefer the specific widget over `Container` with many properties; Container is convenience composition, not a default wrapper.
- Lists: `ListView.builder`/`GridView.builder` for long/unknown length (lazy building); plain `ListView(children:)` only for short fixed content. Stable keys for stateful/reorderable items; `itemExtent`/`prototypeItem` when uniform height helps scrolling.
- Nested same-direction scrollables: `CustomScrollView` + slivers instead of `shrinkWrap: true` hacks (shrinkWrap defeats laziness and can be very slow). `NeverScrollableScrollPhysics` + shrinkWrap only for genuinely small embedded lists.
- `Stack`+`Positioned` for overlays (non-positioned children size the stack); `IndexedStack` keeps tab states alive; `PageView` for paged flows.
- Text: respect `textScaler` (don't hard-clamp), `maxLines` + `overflow: TextOverflow.ellipsis` where truncation is intended, explicit `softWrap`. Rich text via `Text.rich`/`WidgetSpan` (3.50 fixed bidi ordering — remove old RTL workarounds).
- Images: `Image.asset/network/file/memory`, `fit: BoxFit.cover`, explicit size/aspect ratio to avoid layout jumps, `cacheWidth/cacheHeight` to decode at display size, placeholder/error builders for network images.
- Gestures: `InkWell` inside `Material` for ripple; `GestureDetector` for custom; mind gesture-arena conflicts. Minimum tap target 48×48dp.

## 5. Material 3, Cupertino, theming

- Three tiers: style-neutral `widgets` library, Material 3, Cupertino/HIG. Reusable packages should depend on `widgets` only unless they truly need a design system.
- Material 3 is default since Flutter 3.16. Appearance is driven by `ThemeData.colorScheme` + `textTheme` + component themes (`inputDecorationTheme`, `filledButtonTheme`, `snackBarTheme`, …). Build schemes with `ColorScheme.fromSeed(seedColor:, brightness:)` for harmonious, contrast-safe palettes; `fromImageProvider` for content-based color; dynamic color on supported Android.
- Buttons are `FilledButton`/`ElevatedButton`/`TextButton`/`OutlinedButton` styled via `ButtonStyle`/`styleFrom` and theme — never legacy `MaterialButton` with direct color/height/shape.
- Dark mode: `theme`, `darkTheme`, `themeMode` (system/light/dark), persist the user's choice, test both. Never hard-code `Colors.white/black` for surfaces/text — use `colorScheme.surface/onSurface/primary/…`.
- Centralize design tokens in one theme file; use `ThemeExtension` for custom tokens (brand/Soft-UI shadow colors) so widgets read `Theme.of(context)` instead of literals. This is how a Soft UI system should be expressed.
- Cupertino: `CupertinoApp`, `CupertinoPageScaffold`, `CupertinoNavigationBar/TabBar/Button/ActionSheet`, `CupertinoThemeData`. Rendering Material on Android and Cupertino on iOS doubles QA — decide deliberately; many cross-platform apps ship one design system everywhere.
- Typography: define `textTheme` once (display/headline/title/body/label), set `fontFamily` in ThemeData, override per widget by merging (`Theme.of(context).textTheme.bodyLarge?.copyWith(...)`).

```dart
MaterialApp(
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF00696D)),
  ),
  darkTheme: ThemeData(
    colorScheme: ColorScheme.fromSeed(
      seedColor: const Color(0xFF00696D), brightness: Brightness.dark),
  ),
  themeMode: ThemeMode.system,
  home: const HomePage(),
)
```

## 6. Responsive and adaptive design

- Responsive = fits the space; adaptive = usable in the space (layout + input + platform conventions). Design for **window size, not device type**: split-screen, foldables, resizable desktop/web windows.
- Measure correctly: `LayoutBuilder` constraints for local decisions; `MediaQuery.sizeOf(context)` / `paddingOf` granular accessors for whole-window decisions (rebuild only on that aspect).
- Breakpoints: Material window size classes; canonical example <600dp bottom `NavigationBar`, ≥600dp `NavigationRail` (extended rail / permanent drawer on large); list→grid and single-pane→list-detail as width grows.
- Don't lock orientation without strong justification; don't branch layout on orientation or device model — branch on available space; branch on platform only for conventions/capabilities.
- Cap content width on large screens (`ConstrainedBox(maxWidth: …)`, centered); readable line lengths, no full-width text on desktop.
- `SafeArea` for notches/status bars; keyboard insets via `resizeToAvoidBottomInset` and scrollable forms.
- Input adaptivity: hover states, focus traversal, `Shortcuts/Actions`, scrollbars on desktop/web. Preserve state across resize/rotate/fold (ViewModel/restoration, `PageStorageKey`); test fold/resize for state loss.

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

## 7. Forms and input

- `TextField` standalone; `TextFormField` inside a `Form` (validator, onSaved, reset). Pattern: `GlobalKey<FormState>` → submit: `if (_formKey.currentState!.validate()) { _formKey.currentState!.save(); }`. Validator returns an error String or null.
- `autovalidateMode: AutovalidateMode.onUserInteraction` is usually the best UX after the first submit attempt.
- `TextEditingController` to read/set text and selection; create in State, dispose in `dispose()`. `onChanged` suffices for simple reactions. Use `text.characters.length` for user-perceived length.
- Input quality: correct `keyboardType`, `textInputAction`, `autofillHints`, `obscureText` + visibility toggle for passwords, `inputFormatters`, decided `maxLength` counter behavior, `FocusNode`/`FocusScope` flow, dismiss keyboard appropriately.
- Decoration via theme `inputDecorationTheme`; per-field `InputDecoration` (label/hint/helper/error, prefix icon, `OutlineInputBorder`). Error text must not shift layout jarringly.
- Checkbox/Switch/Radio/SegmentedButton/DropdownMenu/Slider/date & time pickers participate in form/ViewModel state consistently; custom fields via `FormField<T>`.
- Two validation layers: field validators for format/presence (UX), domain/repository validation for business rules (truth). Server errors map back to fields or a form-level error — never vanish into a toast only. Manual positive **and negative** cases (wrong email, empty fields) are part of testing, with understandable prompts.

```dart
final formKey = GlobalKey<FormState>();
Form(
  key: formKey,
  autovalidateMode: AutovalidateMode.onUserInteraction,
  child: TextFormField(
    keyboardType: TextInputType.emailAddress,
    autofillHints: const [AutofillHints.email],
    decoration: const InputDecoration(labelText: 'Email'),
    validator: (v) =>
        (v == null || !v.contains('@')) ? 'Enter a valid email' : null,
  ),
)
```

## 8. Navigation and routing

- Vocabulary: `Route` = stack entry; `Page` = declarative route configuration; deep link = URL to specific content.
- Small apps: imperative `Navigator.push/pop` with `MaterialPageRoute`/`CupertinoPageRoute`. Pass data via constructor; return data via `await Navigator.push<T>(...)` + `pop(result)`.
- Named routes (`MaterialApp.routes` + `pushNamed`) are **not recommended for most apps**: fixed deep-link behavior, no web forward-button support, weak argument typing.
- Complex/deep-link/web/multi-navigator apps: declarative Router via **go_router** (`MaterialApp.router`) — the official architecture guidance prefers it for most apps. Same URL ⇒ same screen stack; redirects/guards (auth), nested shells (bottom nav with per-tab stacks), path/query params.
- Deep linking needs platform config too: Android App Links (manifest intent filters + `assetlinks.json`), iOS universal links (Associated Domains + `apple-app-site-association`), web URL strategy. Validate with the DevTools deep-links view.
- Nested `Navigator` for self-contained flows; handle system back with `PopScope` (confirm-exit/unsaved-changes). Dialogs/bottom sheets are routes: `showDialog`, `showModalBottomSheet`, `ScaffoldMessenger` for snack bars. Never use `BuildContext` across async gaps without a `mounted` check.

```dart
final result = await Navigator.of(context).push<bool>(
  MaterialPageRoute(builder: (_) => const EditPage(id: 7)),
);
if (!context.mounted) return;
```

## 9. State management and app architecture

### Decision ladder

1. **Ephemeral/UI state** (tab index, animation value, local field state, expanded tile): `StatefulWidget` + `setState`, contained in one widget.
2. **Shared/app state** (auth, cart, settings, cross-screen or persisted data): lift state above consumers; use a proper approach.
3. Built-ins: `ValueNotifier` + `ValueListenableBuilder`, `InheritedWidget/InheritedModel/InheritedNotifier`, `ChangeNotifier` + `ListenableBuilder`.
4. Docs' teaching default: **provider** (`ChangeNotifier` + `ChangeNotifierProvider` + `Consumer` / `context.watch/read/select`). `context.read` in callbacks (no rebuild), `context.watch`/`select` in build (rebuild narrowly with select).
5. Community options named in the docs: Riverpod, flutter_bloc (Bloc/Cubit), signals, streams/rxdart, flutter_hooks. Consistency and testability beat the logo; **don't mix three state libraries in one app**. There is no official "Provider is slower/less scalable, BLoC for large" ranking — choose by complexity, team familiarity, and testability.
6. State lives above its consumers; widgets rebuild with new data rather than being mutated. Keep rebuild scope small (`Consumer`/`select` at the leaf, const subtrees elsewhere). Dispose notifiers you create; know who owns objects provided with `.value`.
7. Restoration: `RestorationManager`/`RestorableProperty` + `restorationScopeId` survive process death (navigation/scroll/form state) — valuable on low-memory Android devices.

```dart
class CounterModel extends ChangeNotifier {
  int _count = 0;
  int get count => _count;
  void increment() { _count++; notifyListeners(); }
}
// ChangeNotifierProvider(create: (_) => CounterModel(), child: ...)
// callback: context.read<CounterModel>().increment();
// build:    final count = context.watch<CounterModel>().count;
```

### Official architecture (MVVM, repositories, UDF)

Separation of concerns is the top principle. Two layers, optional third:

- **UI layer:** Views (widgets; render + forward events; only trivial logic) + ViewModels (UI logic, hold UI state, expose commands; one per View).
- **Data layer:** Repositories (source of truth per data type, business logic, caching/sync policy) + Services (thin wrappers over APIs/plugins/platform). UI never knows whether data came from REST, Firestore, SQLite, or cache.
- **Domain layer** (use-cases) only when logic is complex or repeated across ViewModels.
- **Unidirectional data flow:** data flows data→UI; events flow UI→ViewModel→Repository; state updates flow back down.
- **Commands** encapsulate async action state (running/completed/error) so UI renders progress and prevents double-submit.
- **Dependency injection:** constructor injection + provider (case study) or a DI package; no global singletons/service locators hidden in widgets; testability = swap repositories/services with fakes.
- Immutable models (final fields, copyWith, equality); codegen (freezed/json_serializable) optional but common.
- Scale honesty: a tiny utility doesn't need full MVVM ceremony; a growing multi-feature app without layers becomes untestable. Keep the UI/data boundary from day one — cheap early, expensive to retrofit.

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

Decompose screens into small widgets/files (a product list is its own widget, a list item is its own widget), keep UI code separate from business logic, and centralize design tokens. Generated design-to-code output (Figma plugins) is a draft/reference at best — usually unmaintainable absolute positioning with no state/responsive behavior; hand-write production UI.

## 10. Animations

Simplest that fits, in order:

1. **Implicit** (`AnimatedContainer`, `AnimatedOpacity`, `AnimatedPadding`, `AnimatedAlign`, `AnimatedSwitcher`, `AnimatedCrossFade`): change a property via setState; framework animates over duration+curve.
2. **Custom implicit:** `TweenAnimationBuilder<T>` for arbitrary values.
3. **Built-in explicit** (`FadeTransition`, `SlideTransition`, `ScaleTransition`, `RotationTransition`, `SizeTransition`).
4. **Custom explicit:** `AnimationController` + `Tween`/`CurvedAnimation` + `AnimatedBuilder` (rebuild only the animated subtree; pass static `child` through) or `AnimatedWidget`.
5. **Physics:** `SpringSimulation`/`FrictionSimulation` via `controller.animateWith(...)` / `fling` — natural motion for drags and spring controls.
6. **Shared element:** `Hero(tag: …)` on both routes; tags match and are unique per route.

Rules: `AnimationController` needs `vsync` (`SingleTickerProviderStateMixin`/`TickerProviderStateMixin`) and must be disposed. An `Animation<T>` holds a value; rendering happens when a widget reads it in build — prefer AnimatedBuilder/Transition widgets over listener+setState to limit rebuilds. Respect `MediaQuery.disableAnimationsOf`; durations ~150–350ms for UI transitions; curves (`Curves.easeOutCubic`), not linear. Stagger with `Interval` curves on one controller. `AnimatedList`/`SliverAnimatedList` with keys for list insertions/removals.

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

## 11. Assets, fonts, icons, splash

- Everything bundled is declared in `pubspec.yaml` under `flutter:`: `assets:` (files or directories — directory entries include files directly inside, variants resolved automatically), `fonts:`, `uses-material-design: true` (required for Material Icons), `generate: true` (l10n), `licenses:`. Paths are relative to pubspec.
- Resolution-aware images: base `images/icon.png` + `images/2.0x/icon.png` + `images/3.0x/icon.png`; declare only the base. Prefer vector (SVG via package) or sized WebP/PNG; decode at display size with `cacheWidth`. Read non-image assets via `rootBundle.loadString(...)`.
- Fonts `.ttf`/`.otf`/`.ttc`; declare each weight/style explicitly — Flutter does **not** infer them from filenames:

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

- Arabic typography: bundle a font with full Arabic coverage and proper weights; verify shaping/line-height on device; set ThemeData `fontFamily` (consider `fontFamilyFallback`).
- Adding an asset/font to pubspec needs full restart/rebuild, not hot reload. Missing-asset errors usually mean: not declared, wrong path/case, or directory-entry semantics.
- **App icon:** original distinctive design, adaptive icon (foreground/background, round/monochrome where supported), all densities.
- **Splash:** native launch screen (Android/iOS) + fast first frame. An in-app Flutter splash with a progress bar can mask slow startup and duplicate the native screen; load data with proper loading states and **never artificial delay**. Initialize before `runApp` only what the first frame needs; defer the rest.

## 12. Internationalization and RTL Arabic specifics

Setup recipe:

1. Add `flutter_localizations: sdk: flutter` + `intl: any`; `flutter: generate: true` in pubspec.
2. `l10n.yaml` at project root: `arb-dir: lib/l10n`, `template-arb-file: app_en.arb`, `output-localization-file: app_localizations.dart` (output generated into the source tree; no synthetic `flutter_gen`).
3. ARB files per locale (`app_en.arb`, `app_ar.arb`) with placeholders/plurals/selects via `@key` metadata.
4. Wire: `localizationsDelegates: AppLocalizations.localizationsDelegates`, `supportedLocales: AppLocalizations.supportedLocales`, optional `locale:` override for the in-app switcher (Auto/Arabic/English: null = system).
5. Access `AppLocalizations.of(context)!.hello(name)`; regenerate with `flutter gen-l10n`. Flutter 3.50 + material_ui/cupertino_ui needs ≥3.50.2 for correct delegates (Rule zero).
6. Plan localization **early** — scaffolding theme/router/i18n before building screens; retrofitting strings is expensive. Start with one language's translations complete, add more later, but never hard-code user-visible strings in widgets.

RTL rules:

- Directionality follows locale automatically (ar/he/fa/ur ⇒ RTL) when delegates are set. Use directional APIs everywhere: `EdgeInsetsDirectional`, `AlignmentDirectional`, `PositionedDirectional`, `BorderRadiusDirectional`, `TextAlign.start/end` — never hard `left/right` for layout that should mirror.
- Direction-implying icons (back/forward arrows) mirror; media controls, clocks, logos do not. Check `Directionality.of(context)` sparingly and deliberately.
- Numbers/dates/currency via `intl` `NumberFormat`/`DateFormat` with locale; decide Arabic-Indic vs Western digits per audience, consistently. Phone numbers/URLs/code stay LTR inside RTL text (bidi isolation where needed).
- Test both locales at large text scale; Arabic string lengths and line-height differ — flexible layouts, no fixed-width text containers.
- Platform side: Android per-app language / `android:supportsRtl`, iOS `CFBundleLocalizations` — match store/OS settings to in-app support.
- Store listing assets per locale (ar/en) at release time.

## 13. Accessibility

- Screen readers: every control describable with TalkBack/VoiceOver. Standard widgets provide semantics; custom widgets need `Semantics(label:, button:, …)` / `MergeSemantics` / `ExcludeSemantics`. Icon-only buttons need `tooltip` or a semantic label; decorative images excluded, meaningful images get `semanticLabel`.
- Contrast ≥4.5:1 small text, ≥3:1 large text; never meaning by color alone; test colorblind/grayscale.
- Tap targets ≥48×48dp Android, ≥44×44pt iOS.
- Text scaling usable to 200%; `TextScaler` APIs; no fixed heights around text.
- Logical focus order, visible focus on desktop/web, Escape closes dialogs/menus on web.
- Automated: `tester.ensureSemantics()` + `meetsGuideline(androidTapTargetGuideline / iOSTapTargetGuideline / labeledTapTargetGuideline / textContrastGuideline)` in widget tests.
- Web: semantics tree becomes ARIA DOM (off by default until enabled or `SemanticsBinding.instance.ensureSemantics()`); `SemanticsRole` for custom components.
- Honor `MediaQuery` `highContrast`, `boldText`, `disableAnimations`, `accessibleNavigation` where feasible.

## 14. Data: networking, JSON, persistence, offline, background

### Networking

- Default client: `http` package; `Uri.parse`, check `statusCode`, `jsonDecode`. Reuse an `http.Client`; close it when done. Alternatives (dio) only when interceptors/retries/upload progress justify them.
- Platform permissions: Android `INTERNET` in the **main** manifest for release (debug manifest has it — classic "works in debug, fails in release"); macOS network-client entitlement. Cleartext HTTP blocked by default — use HTTPS.
- Robustness: timeouts, retry with backoff for idempotent requests only, typed models with `fromJson` (manual, json_serializable, or freezed), never `dynamic` maps leaking into UI. Offload huge JSON parsing to `compute`/`Isolate.run`.
- Every async operation has UI states: loading / data / empty / error (+retry). `FutureBuilder`/`StreamBuilder` must handle `connectionState` and `hasError` explicitly; never create the future inside `build`.
- Secrets: API keys in client apps are extractable; `--dart-define` values are compiled in, not secret. Real secrets belong on a backend; the client uses auth tokens + server-side rules.

```dart
final res = await http.get(Uri.parse('https://api.example.com/items'))
    .timeout(const Duration(seconds: 15));
if (res.statusCode != 200) throw HttpException('HTTP ${res.statusCode}');
final items = (jsonDecode(res.body) as List)
    .map((e) => Item.fromJson(e as Map<String, dynamic>)).toList();
```

### Persistence decision matrix

| Need | Default choice |
|---|---|
| Cloud NoSQL, realtime sync, offline cache | Cloud Firestore (`cloud_firestore`) |
| Cloud relational/PostgreSQL, generated type-safe SDK | Firebase SQL Connect (`firebase_data_connect`) |
| On-device relational, queries/migrations | SQLite: `drift` (type-safe, reactive, migrations) or `sqflite` (direct SQL) |
| On-device objects queried by fields | Object DB (e.g. objectbox) |
| Simple settings/preferences | `shared_preferences` (small key-value; not large/relational; not encrypted) |
| Larger key-value | `hive_ce` |
| Tokens/sensitive values | `flutter_secure_storage` (Keychain/Keystore-backed) |
| Files | `path_provider` app dirs + `dart:io` (not on web — abstract per platform) |

Rules: plan schema migrations from v1 (`onUpgrade`), backups/export for user data, transactions for multi-write consistency, indexes for queried columns, test the upgrade path with old-version fixture data. Local persistence covers offline/single-device state — a backend is needed only for shared/multi-device/server-authoritative data. **Offline-first:** local DB as source of truth + sync queue when connectivity returns, conflict policy decided explicitly. Background work (sync, notifications, periodic tasks) goes through platform mechanisms/plugins with their permission and battery constraints — design for the OS killing the process, persist queue state, and prove behavior on a real device, not an emulator.

### Firebase / Supabase-level guidance

- Firebase setup: Firebase CLI + FlutterFire CLI, `flutter pub add firebase_core`, `flutterfire configure` → `lib/firebase_options.dart`; initialize before `runApp`:

```dart
WidgetsFlutterBinding.ensureInitialized();
await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
runApp(const MyApp());
```

- Add only needed services: `firebase_auth`, `cloud_firestore` (streams + offline persistence on mobile), `firebase_data_connect`, `firebase_storage`, `firebase_messaging`, `firebase_analytics`, `firebase_crashlytics`, `firebase_ai`, `cloud_functions`.
- Security is server-side: Firestore/Storage Security Rules and Auth claims are the real boundary; client checks are UX only. Never ship service-account keys/admin SDK in the app. Test rules with the emulator. Never leave rules in test mode.
- Cost: Firestore bills per read/write/delete — paginate, denormalize deliberately, cache, avoid chatty listeners, set budget alerts. Design to stay inside free/low tiers and say so up front.
- Alternatives (Supabase/Postgres, own REST backend, Appwrite) are chosen by cost, SQL vs NoSQL, auth needs, and lock-in — and isolated behind repositories (§9) so the choice can change. Supabase-style: Postgres + row-level security as the boundary, publishable/anon key in the client is fine **only** with RLS on; service-role keys never in the app or repo.

## 15. Packages, plugins, platform channels, Pigeon, FFI

- First choice: an existing pub.dev package/plugin. Evaluate platform support matrix, maintenance recency, likes/pub points, license, size/native deps, SDK constraints — ratings alone are not sufficient. Add with `flutter pub add <pkg>` and read its README platform setup (permissions, manifest/plist entries, min SDK); most integration failures are skipped native setup steps. Audit every plugin's native Android files before adopting it — a green analyze does not prove the Android side builds.
- Package kinds: Dart package (pure Dart), plugin package (Dart API + platform implementations), FFI package (native C/C++), federated plugin (app-facing + platform interface + per-platform packages).
- Platform channels: `MethodChannel` (request/response), `EventChannel` (native→Dart streams), `BasicMessageChannel` (custom codecs). Channel names unique and domain-prefixed (`com.example.app/battery`). `StandardMessageCodec` carries JSON-like values. Handle `PlatformException` and `MissingPluginException`; reply exactly once on the native side.
- Modern recommendation for new code: **Pigeon** for type-safe generated platform bindings, **FFIgen** for C/Objective-C headers, **JNIgen** for Java/Kotlin APIs, build hooks (`hook/build.dart`) to compile/bundle native code. Raw channels remain for low-level/existing code.
- `dart:ffi` (native only): define native + Dart signature typedefs, `DynamicLibrary.open/process`, `lookupFunction`. `package:ffi` helpers for strings/allocators — every allocation freed (try/finally or Arena). FFI bypasses Dart type/memory safety: a wrong signature is a crash, not an exception. Generate bindings with `package:ffigen` instead of hand-writing large surfaces. Prefer channels/Pigeon unless a hot loop or existing C library (SQLite, crypto, codecs) demands FFI.
- Platform views embed native UI — powerful but with performance/compositing costs; only when a native view is truly required (maps/webview class).
- Per-platform native config to check: Android `AndroidManifest.xml` (permissions, intent filters, label, icon), Gradle (min/target/compile SDK, signing, flavors); iOS `Info.plist` usage descriptions (missing strings = rejection/crash), entitlements, Podfile/SPM; web `index.html` (base href, meta); desktop runner/window code.
- Conditional imports for platform-specific Dart (`dart:io` unavailable on web) or a platform abstraction behind an interface.
- Creating packages: `flutter create --template=package|plugin|plugin_ffi`, example app, README/CHANGELOG/LICENSE, `dart pub publish --dry-run`, SemVer, platform support declared in pubspec.

```dart
static const _channel = MethodChannel('com.example.app/device');
Future<int?> batteryLevel() async {
  try {
    return await _channel.invokeMethod<int>('getBatteryLevel');
  } on PlatformException {
    return null; // graceful fallback in UI
  }
}
```

## 16. Testing pyramid and commands

Many unit + widget tests (fast, cheap), enough integration tests for critical journeys (slow, highest confidence). Coverage is a signal, not a target to game.

```bash
dart format --set-exit-if-changed .   # CI gate
flutter analyze                       # zero errors/warnings to claim done
flutter test                          # unit + widget
flutter test --coverage
flutter test --update-goldens         # regenerate goldens (review diffs!)
flutter test integration_test/app_test.dart -d <device-id>
dart test                             # pure Dart packages
```

- **Unit tests:** plain `test` package for logic/models/repositories/ ViewModels. Mock at boundaries (HTTP client, DB, clock) with mockito/mocktail or hand-written fakes (prefer fakes for small surfaces). Test success **and** error paths. Arrange-act-assert, one behavior per test, no network/real backend.
- **Widget tests:** `flutter_test`, `testWidgets`, `tester.pumpWidget`, finders (`find.text/byType/byKey/byIcon`), matchers (`findsOneWidget/findsNothing`), interactions (`tap/drag/enterText/scrollUntilVisible`), then `pump()` / `pumpAndSettle()` (infinite animations/timers make pumpAndSettle time out — pump fixed durations). Wrap in `MaterialApp` + providers/localizations as needed. Real I/O in widget tests deadlocks in the fake-async zone — wrap in `tester.runAsync(...)`.
- **Golden tests:** `matchesGoldenFile('name.png')` for key components/themes/locales (ar + en, light + dark). Platform/font-sensitive: consistent CI environment, load real fonts (default test font renders Arabic/icons as boxes), review diffs instead of blindly updating.
- **Integration tests:** `integration_test` on a real device/emulator for login→core-flow→logout journeys; `patrol` when native interactions (permission dialogs, notifications) must be automated. Never hit production backends.
- **Accessibility tests:** guideline matchers (§13) in widget tests.
- **Performance tests:** integration test + `binding.traceAction(...)` → TimelineSummary; assert frame/build/raster budgets in CI where feasible.
- **Manual testing still matters:** positive and negative cases, platform features (Bluetooth/NFC/camera/notifications) on real targets, both locales, dark mode, large text. Automated tests don't replace a device pass; a device pass doesn't replace automated tests.
- Simulate the fresh CI checkout: tests must pass with only committed files present — no build evidence, golden binaries, or local-only fixtures the push cannot carry.

```dart
testWidgets('tapping + increments counter', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: CounterPage()));
  await tester.tap(find.byIcon(Icons.add));
  await tester.pump();
  expect(find.text('1'), findsOneWidget);
});
```

## 17. Debugging, DevTools, performance profiling

Build modes: **debug** (assertions, JIT/hot reload — development only, size/perf not representative), **profile** (near-release + profiling hooks; disabled on emulator/simulator), **release** (AOT optimized, assertions stripped — ship this).

DevTools (bundled): Widget Inspector (tree, layout explorer), Performance (frames chart, timeline, frame analysis), CPU Profiler, Memory (heap snapshots, leak hunting), Network profiler, Debugger, Logging, App Size tool, Deep Links validator. Launch via IDE or `dart devtools`.

Performance rules:

- Frame budget ~16ms at 60fps (~8ms at 120Hz); UI thread (build/layout/ paint recording) and raster thread (GPU) must both fit. Diagnose which graph is red first; fix UI-thread Dart jank before GPU issues.
- Profile on a real, preferably low-end, physical device in profile mode. Never optimize from debug/emulator numbers.
- Best practices: const widgets; split widgets so rebuilds are local; `ListView.builder` laziness; avoid `saveLayer` triggers (prefer `AnimatedOpacity`/`FadeTransition`, `ClipRRect` only where needed); `RepaintBoundary` around frequently repainting subtrees; cache images at display size; no expensive work in build (sorting, JSON, regex compile); `compute`/`Isolate.run` for heavy CPU.
- Startup: defer non-critical initialization after first frame, lazy-load heavy features (deferred components on Android/web), lean `main()`, measure with timeline/`--trace-startup`.
- Memory: dispose controllers/subscriptions, cancel timers/streams, watch image cache, diff Memory-view snapshots to find leaks (retained State/contexts).
- Shader jank is largely addressed by Impeller on supported platforms; still test first-run animations on device.
- Error handling: `FlutterError.onError`, `PlatformDispatcher.instance.onError`, `runZonedGuarded` for reporting (e.g. Crashlytics) — log with context, show recoverable UI, never swallow silently in release.

## 18. Build and release, all platforms

Version from pubspec `version: x.y.z+build`; stores require increasing build numbers. Prove the release process locally first, then automate.

- **Android:** adaptive launcher icon; minimal manifest permissions; signing with one fixed key (upload key + Play App Signing for Play; keystore backed up securely — losing it is catastrophic for updates); R8 shrinking on by default in release (keep rules for reflection-heavy plugins); `flutter build appbundle` for Google Play (store splits by ABI/density/language); `flutter build apk --split-per-abi` for direct/GitHub distribution (verify single architecture per APK from `lib/`). APK is for non-Play distribution; Play wants the AAB.
- **iOS:** macOS + Xcode required; Apple Developer Program for the store; Bundle ID + App Store Connect record; deployment target, signing team, capabilities/entitlements, Info.plist usage strings, icons/launch image; `flutter build ipa`; upload via Xcode/Transporter/fastlane; TestFlight beta. `--export-method development|ad-hoc|enterprise` for non-store.
- **Web:** `flutter build web` (JS, minified, tree-shaken) or `--wasm` (check browser support, server headers, pre-compression, cache-busting, base-href for subpath hosting, SPA fallback routing). Flutter web is app-like, not document-like — SEO/first-load accordingly.
- **Windows/macOS/Linux:** build on the respective OS; distribute the bundle + dependencies (Linux system libs via `ldd`, Snap/deb/rpm packaging; macOS signing/notarization; Windows installer/MSIX + signing). Add platforms with `flutter create --platforms=windows,macos,linux .`
- **Flavors/environments:** Android product flavors × build types; iOS schemes + configurations. Flavor drives name/icon/applicationId suffix, endpoints, flags, logging. `--flavor <name>` + `-t lib/main_staging.dart`; read via `appFlavor`. Keep flavor count minimal (dev/staging/prod); non-secret config via `--dart-define-from-file`.
- **Obfuscation:** release-only `flutter build <target> --obfuscate --split-debug-info=<dir>`; **archive the symbols directory per release** to symbolize crash traces (`flutter symbolize`). It renames symbols; it does not encrypt assets or prevent reverse engineering. Web: minification instead.
- **App size:** debug/universal packages overstate download size; stores split/thin per device. Measure via Play Console (from AAB) / Xcode App Thinning (from IPA). Reduce: split-per-abi/appbundle, remove unused assets/fonts, WebP images, tree-shaking, deferred components, `--analyze-size` + DevTools size tool.
- **Release hygiene:** changelog/release notes, staged rollout, crash reporting wired before launch, privacy declarations (Play Data Safety / Apple privacy labels) matching actual SDK collection, store assets per locale (ar/en), minimum OS versions decided and tested, internal/closed testing tracks before production.

### CI/CD

Options: Codemagic/Bitrise/Appcircle (Flutter-aware), or fastlane with existing CI (e.g. GitHub Actions). Pipeline gates: format check → analyze → test → build → sign → distribute (internal track/TestFlight/ GitHub release with split APKs + update manifest + delta patches). Pin the Flutter version in CI to match local stable — floating "latest" breaks builds silently. Secrets in CI encrypted env vars, never echoed; ephemeral credentials; cache pub/Gradle/CocoaPods carefully. Fix CI errors autonomously, classify transient vs deterministic, record every error and its fix in a project log.

## 19. Security checklist

- Treat the client as untrusted; TLS everywhere (pinning only with a rotation plan); secure storage for tokens; biometric unlock where appropriate; validation on both sides; least-privilege permissions requested in context with rationale; dependencies kept updated (supply-chain); obfuscation is a speed-bump only.
- No secrets in the app, `--dart-define`, or the repository; no service-account/admin keys client-side; Firebase/Supabase rules are the boundary and are tested, never left in test mode.
- Ads/IAP (only if approved): `google_mobile_ads`, platform billing, store policy + privacy consent (UMP/GDPR) handling.
- User data: export/backup path, deletion path, privacy declarations that match reality.

## 20. From-scratch workflow (freeCodeCamp skeleton, corrected)

Use this sequence for a new app. It keeps the article's good journey shape and replaces every technical detail with official-docs practice.

1. **Idea/spec/design first.** Define goals, features, users, limitations, boundaries; wireframe (Figma/Canva/MockFlow by skill) before code. Design-to-code generators produce drafts to fix, not finished architecture. Propose a distinctive ar/en name, v1 scope, what v1 deliberately does not do, and numbered optional extras — the user chooses, then build fully.
2. **Install and verify the toolchain.** Official install docs, then `flutter doctor -v`, PATH, Android licenses, device/emulator, version pinned. (Article gap: none of this was shown.)
3. **Create the project deliberately.** `flutter create --org <id> <name>` with the applicationId decided before publishing; `analysis_options.yaml` with recommended lints; format + analyze clean from commit one.
4. **Choose packages by evaluation, not ratings.** pub.dev discovery, then platform support, maintenance, license, size, native setup. Few and well-maintained; `flutter pub add`. (Article gap: no pubspec/version/ permission guidance.)
5. **First code with modern Dart.** `main()` → `runApp` → app widget with `const` constructors, `super.key`, null safety, Material 3 theme from `ColorScheme.fromSeed`. Split UI / services / business logic / assets / translations from the start.
6. **Organize before building screens.** Architecture decision (§9: UI/data layers, repositories, ViewModels, DI), state-management choice by complexity/familiarity (not invented performance rankings), folder per feature/screen, list and list-item as separate widgets, centralized theme/design tokens, router (go_router for most apps; imperative Navigator for small ones — named routes not the default), localization scaffolding (ARB/gen-l10n, ar/en, RTL) **before** screens.
7. **Build feature by feature.** Widgets + models + services/repositories; every async operation gets loading/data/empty/error states; typed `fromJson`, timeouts, secure token storage — never the article's bare `http.get` + `print` pattern beyond a first experiment. Modern buttons and theming, never `MaterialButton`. Network images get placeholder/error builders and caching decisions. Forms get controllers, validation, helpful negative-case prompts.
8. **Icon and splash.** Original adaptive icon; native splash + fast first frame; no fake-delay in-app splash.
9. **Hot-reload inner loop.** Reload preserves state; restart resets it and is required for `main()`/initializer/native/asset changes. Verify on a real device regularly, not only emulator/web.
10. **Test as you build.** Unit + widget (+ golden for ar/en, light/dark) tests, integration tests for critical journeys, manual positive/negative cases, platform features on real targets, accessibility guidelines, DevTools performance pass in profile mode on a low-end device. (Article gap: manual cases only, no automated testing at all.)
11. **Style enforced by tooling.** `dart format`, `flutter analyze` zero issues, Effective Dart naming, CI gates. (Article gap: no formatter/ analyzer/lints named.)
12. **Release properly.** Version/build numbers, fixed signing key backed up, `flutter build appbundle` for Play / split APKs for GitHub, obfuscation + archived symbols, privacy/data-safety forms, internal testing track → staged rollout; iOS via Xcode/App Store Connect/ TestFlight. Crash reporting and the update system wired before launch. Launch is the beginning: monitor, fix, update.

Corrections to the article, explicitly: `MaterialButton` → Material 3 buttons/theme; Provider-vs-BLoC claims → decision ladder without invented rankings; named routes as neutral equal → go_router preferred for most apps; manual testing → automated pyramid + manual; "app bundle or just an APK" for Play → AAB + Play App Signing, APK for direct distribution; bare http+print → hardened networking; incomplete/buggy snippets → never copy, rewrite and verify; "stored state needs a backend" → local persistence first, backend for shared/server-authoritative data; splash progress bar → native splash + loading states; "easy peasy" → honest proof levels (§22).

## 21. Common pitfalls checklist

Dart layer:

1. `dynamic` leaking from JSON → validate at the boundary into models.
2. `!` sprinkled to silence the analyzer → promotion, pattern, or redesign nullability.
3. `late` read before init (especially async init) → Future/nullable state.
4. Mutable collection exposed; lazy Iterable iterated twice; `where/map` without `toList()` where a List is expected.
5. `==` without `hashCode`; collection-equality assumption; enum index persisted.
6. Forgotten `await` / unhandled unawaited-future error; serial await-in-loop; stream subscription/controller not cancelled/closed.
7. CPU-heavy sync work on the UI isolate → `Isolate.run`/`compute`.
8. `dart:io` import breaking web; conditional imports without stub parity.
9. Raw generics, inferred `List<dynamic>`, covariant list write crash.
10. Switch default hiding a new enum/sealed case; bare catch swallowing bugs; `throw e` losing the stack trace.
11. Pub: `any`/exact pins in a library, shipped overrides, wrong lockfile policy, heavy dependency for a trivial function, SDK constraint lower than the syntax used.
12. FFI signature/memory errors; unfreed native allocations; hand-written bindings where ffigen exists.

Flutter layer:

13. `BuildContext` above its widget / across async gaps without `mounted`.
14. Futures/controllers created in `build()`; forgotten `dispose()`.
15. Unbounded constraints in scrollables; overflow stripes shipped; `shrinkWrap` on huge lists.
16. Business logic in Views; state in widgets that belongs in ViewModel/repository.
17. Named routes + deep links; missing platform deep-link config.
18. Hard-coded left/right, colors, strings (breaks RTL, dark mode, i18n).
19. Debug-only success: INTERNET permission, signing, R8 keep rules, iOS usage strings, release-only crashes (asserts removed, tree-shaking).
20. Secrets in app/`--dart-define`; trusting client-side checks; Firebase rules in test mode.
21. Oversized images/fonts/assets; universal APK where split/AAB expected; symbols not archived for obfuscated builds.
22. Testing only on emulator/debug; no low-end physical device, large-text, RTL, or dark-mode pass.
23. Mixing state-management libraries; global mutable singletons; prop-drilling instead of InheritedWidget/provider.
24. Upgrading Flutter/plugins without reading breaking changes; floating CI Flutter version; uncommitted `pubspec.lock` for apps.
25. Assuming new-SDK imports (material_ui/cupertino_ui) exist in an older project, or vice versa — version-check first (Rule zero).
26. Golden tests updated blindly; `pumpAndSettle` with infinite animations; integration tests hitting production backends.
27. Locking orientation; branching UI on device model; full-width text on desktop.
28. Copying tutorial snippets (especially freeCodeCamp's) without rewriting and verifying them.

## 22. Definition of done and honest proof reporting

Done for a code change means, as applicable: formatted (`dart format`), analyzer clean (`flutter analyze`, zero errors/warnings), tests pass with numbers stated (X/Y), and the claim matches the evidence level actually reached. Report these levels separately and never blur them:

- **Written** — code exists; nothing run yet.
- **Analyzed** — format + analyze clean.
- **Tested** — unit/widget/golden/integration results with counts.
- **Built** — the named artifact (split APKs verified single-architecture from `lib/`, AAB, IPA, web bundle) exists, with path/link and size/hash where relevant. A green CI build is not a delivered download until assets are verified.
- **Installed / device-proven** — run on a real phone; name exactly what was checked there. Feel, speed, notifications, background work, and installation are unproven until then.
- **Published** — release/store listing live at a stated link; store approval is its own level beyond upload.

Every delivery leads with what exists, where it is, what is blocked, and what only the user can decide/do next — one clear decision at a time. State running-cost and zero-cost options up front. When something is unproven, say so plainly and name the exact check that would prove it. Never claim compilation, device, or store proof that was not actually obtained.

## Sources

Checked 2026-12-31. Principal sources; full URL inventories are in the reference files.

- Flutter docs: https://docs.flutter.dev/ and curated index https://docs.flutter.dev/llms.txt — install, UI/layout/widgets, navigation, state management, architecture guide/recommendations/case study, internationalization, accessibility, networking, persistence, Firebase, platform channels, packages/plugins, testing, DevTools, performance, deployment (Android/iOS/web/desktop), flavors, obfuscation, app size, CI/CD, security, breaking changes (Material 3, material_ui/cupertino_ui, gen-l10n source output, WidgetSpan RTL bidi).
- Dart docs: https://dart.dev/ — language tour pages (variables, types, collections, operators, branches, loops, functions, classes, constructors, methods, class modifiers, mixins, generics, enums, extensions, extension types, records, patterns, libraries, error handling, concurrency, isolates), null safety, core libraries, Effective Dart (style/documentation/usage/design), tools (dart CLI, analysis, compile, testing, hooks), pub (pubspec, dependencies, versioning, packages), interop (C/Objective-C), migration/whats-new/breaking-changes.
- freeCodeCamp: https://www.freecodecamp.org/news/how-to-develop-a-flutter-app-from-scratch/ (published 2024-04-26) — workflow sequence only; corrections in §20 and `references/03-from-scratch-workflow.md`.

## References index

- `references/01-dart.md` — Dart research notes: language, null safety, records/patterns, modifiers/sealed, async/isolates, Effective Dart, pub, tools, FFI, version-sensitive syntax, Dart pitfall checklist, source list.
- `references/02-flutter.md` — Flutter research notes: CLI, declarative UI, layout/slivers, Material/Cupertino, navigation, state, forms, animations, assets/fonts, accessibility, i18n/RTL, networking/persistence, Firebase, platform integration, testing, DevTools/performance, architecture, adaptive design, build/release/flavors/obfuscation/size/CI-CD, security, cross-cutting pitfalls, coverage limits.
- `references/03-from-scratch-workflow.md` — freeCodeCamp article notes: 11 steps, what to keep, outdated/risky items with corrections, mapping into this skill.
