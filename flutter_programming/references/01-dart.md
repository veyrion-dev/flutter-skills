# Dart — research notes for a Flutter programming skill

- **Checked:** 2026-12-31
- **Primary source:** https://dart.dev/ (official Dart documentation)
- **Site version note on pages checked:** “documentation reflects Dart 3.14” on most pages; homepage banner mentions Dart 3.14, `dart migrate`, re-engineered DartPad, faster WebAssembly. Treat 3.12–3.14-only syntax as version-sensitive (see §19) and do not emit it for a project whose SDK constraint is lower without checking `pubspec.yaml` / `dart --version`.

---

## 0. Coverage inventory (sitemap as traversed)

### Covered in depth (page text read)
| Area | Pages / URLs |
|---|---|
| Overview | https://dart.dev/ |
| Variables & null safety | https://dart.dev/language/variables ; https://dart.dev/null-safety/understanding-null-safety ; https://dart.dev/resources/dart-cheatsheet |
| Built-in types / collections | https://dart.dev/language/built-in-types ; https://dart.dev/language/collections#control-flow-operators ; https://dart.dev/language/records |
| Operators | https://dart.dev/language/operators |
| Control flow | https://dart.dev/language/branches ; https://dart.dev/language/loops |
| Functions | https://dart.dev/language/functions |
| Classes / methods / constructors | https://dart.dev/language/classes ; https://dart.dev/language/methods ; https://dart.dev/language/constructors (also returned as https://dart.dev:443/language/constructors) |
| Class modifiers / sealed | https://dart.dev/language/class-modifiers ; https://dart.dev/language/modifier-reference ; https://dart.dev/language/class-modifiers-for-apis |
| Mixins | https://dart.dev/language/mixins |
| Generics | https://dart.dev/language/generics |
| Enums | https://dart.dev/language/enums#declaring-enhanced-enums |
| Extensions / extension types | https://dart.dev/language/extension-methods ; https://dart.dev/language/extension-types |
| Patterns | https://dart.dev/language/patterns ; https://dart.dev/language/pattern-types |
| Libraries & imports | https://dart.dev/language/libraries ; https://dart.dev/language/comments |
| Error handling | https://dart.dev/language/error-handling |
| Concurrency / async / isolates | https://dart.dev/language/concurrency ; https://dart.dev/language/isolates ; https://dart.dev/libraries/dart-async ; https://dart.dev/libraries/async/using-streams |
| Core libraries overview | https://dart.dev/libraries ; https://dart.dev/libraries/dart-core ; https://dart.dev/libraries/dart-io |
| Effective Dart | https://dart.dev/effective-dart ; https://dart.dev/effective-dart/style ; https://dart.dev/effective-dart/usage ; https://dart.dev/effective-dart/design |
| Tools | https://dart.dev/tools ; https://dart.dev/tools/dart-tool ; https://dart.dev/tools/analysis ; https://dart.dev/tools/dart-compile ; https://dart.dev/tools/testing ; https://dart.dev/tools/webdev ; https://dart.dev/tools/hooks ; https://dart.dev/tools/cli-distribution |
| Pub / packages | https://dart.dev/tools/pub/packages ; https://dart.dev/tools/pub/pubspec ; https://dart.dev/tools/pub/dependencies ; https://dart.dev/tools/pub/versioning ; https://Dart.dev/tools/pub/create-packages ; https://dart.dev/tools/pub/cmd/pub-add ; https://dart.dev/tools/pub/writing-package-pages ; https://Dart.Dev/tools/pub/semver-rules |
| Interop | https://dart.dev/interop/c-interop ; https://dart.dev/interop/objective-c-interop |
| Migration / versioning | https://dart.dev/resources/dart-3-migration ; https://dart.dev/resources/dart-4-migration ; https://dart.dev/resources/whats-new ; https://dart.dev/resources/glossary ; https://dart.dev/resources/breaking-changes |

### Touched only via search snippets / overviews (not full read)
- Individual `dart:*` API reference pages on api.dart.dev (only library-level inventory).
- Tutorial track (https://dart.dev/learn/tutorial/advanced-oop , https://dart.dev/learn/tutorial/error-handling) — sampled, not followed lesson-by-lesson.
- Linter-rule and diagnostic pages — sampled examples only (e.g. `use_super_parameters`, `use_rethrow_when_possible`); the full rule catalogue was not enumerated.
- Blog release posts (Dart 3, 3.2, 3.12) — used only for version-sensitive feature dating.

### Not read / honest limits
- The formal language specification PDF (https://spec.dart.dev/DartLangSpecDraft.pdf) — contents page seen only; semantics below come from the guide pages, not the spec.
- Every `api.dart.dev` class/member page; every diagnostic/linter page; DartPad, DevTools deep pages; server/web deployment guides beyond tool inventory; `dart migrate` details beyond the banner/whats-new mention.
- No code was compiled/run for this note; snippets are illustrative and follow documented syntax. A skill built from this should still verify with `dart analyze` / `dart test` in the target project.

---

## 1. What Dart is (mental model for the skill)

- Client-optimized, strongly typed, object-oriented language; everything placeable in a variable is an object; every class except `Null` descends from `Object` (top type for non-null is `Object`, for anything incl. null is `Object?`).
- Sound null safety is mandatory in Dart 3+ (introduced opt-in in 2.12, completed in 3.0): if a type does not end in `?`, the value is never null — the compiler/analyzer enforces this, turning null-dereference runtime crashes into edit-time errors.
- Type annotations are often optional because of inference, but public APIs should be annotated (Effective Dart).
- Compilation targets: AOT native machine code (ARM/x64/RISC-V; mobile/desktop/backend, instant startup), JIT during development (hot reload in Flutter), JavaScript and WebAssembly for web.
- Single-threaded event-loop concurrency per isolate + isolate-based parallelism (message passing, no shared mutable state).
- Familiar C-family syntax; concise features: collection-if/for, spread, cascades, pattern matching, records.

Skill rule: default to idiomatic modern Dart 3 (null-safe, records/patterns where they clarify, sealed/enum exhaustiveness) but gate any post-3.0 syntax on the project's SDK constraint.

## 2. Variables, inference, `final`/`const`/`late`

Sources: https://dart.dev/language/variables , https://dart.dev/resources/dart-cheatsheet

- `var name = 'Sara';` infers `String`; later assignment must fit inferred type. Variables hold references.
- `Object` = any non-null value; `dynamic` = opt out of static checking (runtime checks, no promotion, no extension methods). Prefer `Object?` + pattern/`is` checks over `dynamic` except at JSON/FFI boundaries.
- `final` = assign once (runtime value OK). `const` = compile-time constant, deeply immutable/canonicalized; const collections are unmodifiable. Prefer `final` for locals not reassigned (or consistently `var` — Effective Dart asks for one consistent local rule).
- Non-nullable variables must be definitely assigned before use; nullable ones default to `null`. Don't write `= null` explicitly (lint `avoid_init_to_null`).
- Top-level/static variables are lazily initialized on first use.
- `late` has two uses: (a) non-nullable field initialized after declaration (e.g. in `initState`-like setup), (b) lazy initialization (`late final x = expensive();` runs on first read). Pitfall: reading a `late` before assignment throws `LateInitializationError` at runtime — it moves the check from compile time to runtime, so use only when flow analysis truly can't prove initialization. Prefer constructor injection / nullable + promotion when possible.
- Wildcard `_`: non-binding placeholder for unused parameters, catch params, pattern parts, generic params. Multiple `_` allowed.
- `void`: value never used (return type). `Never`: bottom type, no values, subtype of everything (functions that always throw; exhaustive switch helpers).

```dart
final title = 'Sarfti';          // inferred String, assign-once
const maxItems = 50;             // compile-time constant
String? nickname;                // nullable, defaults to null
late final String deviceId;      // must assign before first read
```

Pitfalls: `var x;` (no initializer) infers `dynamic` — almost always a bug; annotate. `final list = []` infers `List<dynamic>` in some contexts — write `<String>[]` or `final list = <String>[]`.

## 3. Built-in types & collections

Sources: https://dart.dev/language/built-in-types , https://dart.dev/language/collections#control-flow-operators , https://dart.dev/libraries/dart-core

- Numbers: `int` (64-bit on native; on web compiled to JS numbers — beware >2^53 precision / bitwise differences), `double` (64-bit float), `num` supertype. `~/` truncating division, `%` modulo. `int.parse` throws `FormatException`; `int.tryParse` returns null. Literal `1` is int, `1.0` double; in a `double` context an int literal is accepted.
- `bool`: only `true`/`false`; conditions must be bool (no truthiness). `assert` for dev-only checks (ignored in production, args not evaluated).
- `String`: immutable UTF-16 code units. Interpolation `'$name'` / `'${expr}'`; adjacent literals concatenate; `'''...'''` multiline; `r'...'` raw (no escapes/interpolation — good for regex). For user-perceived characters (emoji, Arabic combining marks) use `package:characters`, not `length`/`substring` indices. Build many pieces with `StringBuffer`.
- `List<E>`: ordered, indexable; literals infer element type; `<int>[]` to pin. Growable by default; `List.filled`, `List.generate`, `List.unmodifiable`. `where`/`map` return lazy `Iterable` — materialize with `toList()` when you need a list or will iterate repeatedly / mutate source.
- `Set<E>`: unique elements, no index; literal `{1, 2}` vs map `{}` ambiguity — `{}` alone is a Map; `<int>{}` is a Set.
- `Map<K,V>`: unique keys; lookup of missing key returns null (value type effectively `V?`); `putIfAbsent`, `update`, `entries`, `keys`/`values` are lazy views.
- Collection elements: spread `...xs`, null-aware spread `...?xs`, collection-if `if (cond) item`, collection-for `for (final x in xs) f(x)`, and (newer) null-aware element `?expr` inserting only when non-null — verify SDK support before using the last. These are the idiomatic way to build widget/child lists in Flutter instead of imperative `add` in `build`.
- `Iterable<E>`: lazy pipeline (`map`, `where`, `expand`, `take`, `skip`, `fold`, `reduce`, `any`, `every`, `firstWhere(orElse:)`). Pitfall: iterating a lazy iterable twice re-runs side effects; `length` on a mapped iterable walks it.
- `DateTime`, `Duration`, `Uri`, `RegExp`, `BigInt`, `Symbol`, `Runes` live in `dart:core`. Prefer `Uri.parse`/`Uri.https` over string-built URLs. `DateTime` timezone pitfalls: store UTC, convert for display; parse ISO-8601.
- Equality: `==` defaults to identity unless overridden; collections do **not** deep-compare with `==`. For value classes override `==`+`hashCode` together (or use records / `package:collection` `ListEquality` etc.). Hash must be consistent: equal objects ⇒ equal hash; don't mutate fields used in hash while in a Set/Map key.

```dart
final tags = <String>{'flutter', 'dart'};
final scores = {'math': 18, 'physics': 15};
final labels = [for (final e in scores.entries) '${e.key}: ${e.value}'];
final maybeExtra = <String>?['bonus'];
final all = ['core', ...?maybeExtra, if (scores.isNotEmpty) 'graded'];
```

## 4. Operators

Source: https://dart.dev/language/operators

- Precedence (high→low, approx.): postfix `x++ x-- () [] ?[] . ?. !`; prefix `-x !x ~x ++x --x await`; `* / % ~/`; `+ -`; shifts `<< >> >>>`; `& ^ |`; relational/type `>= > <= < as is is!`; equality `== !=`; `&&`; `||`; `??`; ternary `?:`; cascade `.. ?..`; assignment `= += -= *= ... ??=`.
- Null-aware: `a?.b` (null if a null), `a?[i]`, `a?..cascade()`, `a ?? fallback`, `a ??= value`, `a!` null-assert (throws if null — a promise you must be able to keep; prefer promotion/patterns).
- Type: `x is T` (promotes in true branch for locals), `x is! T`, `x as T` (throws `TypeError` if wrong; only when sure).
- Cascade `..` operates on same object ignoring return values; `?..` short-circuits whole cascade if receiver null. Pitfall: cascade binds looser than most operators — parenthesize when mixing; don't cascade on a value you also need transformed.
- Spread `...` / `...?` in collection literals only.
- Overloadable operators in classes: `< > <= >= == ~ - + / ~/ * % | ^ & << >>> >> [] []=` (unary `-` distinguished by no parameter). Keep operator semantics unsurprising; `==` override requires `hashCode`.

```dart
final len = nickname?.length ?? 0;
final buffer = StringBuffer()..write('a')..write('b');
```

## 5. Control flow, branches, loops, switch

Sources: https://dart.dev/language/branches , https://dart.dev/language/loops

- `if/else` condition must be bool. `if-case`: `if (value case [int x, int y]) { ... }` matches one pattern, binds variables in branch; optional `when` guard.
- Switch statement: cases are patterns; non-empty case does not fall through (implicit break); empty cases share body; `default` or `_` wildcard; logical-or `case a || b:` shares body; guards `case p when cond:`.
- Switch expression: `final label = switch (x) { pattern => value, _ => fallback };` — produces a value, usable anywhere an expression is (not at start of expression statement). Prefer switch expressions for mapping value→value (status→label/color/icon in Flutter).
- Exhaustiveness: compiler errors if a switch can receive a value matching no case. Exhaustive without default for: enums, sealed class subtypes, bool, records of exhaustive types, etc. Adding a default/wildcard disables the useful error when a new enum/sealed subtype is added later — in app code prefer exhaustive without default; in library code consider future-proofing trade-off (see SemVer §14).
- Loops: classic `for`, `for-in` over Iterable (loop var is fresh per iteration; closures capture per-iteration value — safe to store callbacks), `while`, `do-while`, `break`/`continue`, labels for nested loops (rare; extract a function instead). Pattern in for-in: `for (final (:name, :age) in people) ...`.
- Ternary for simple value choice; avoid nested ternaries (use switch expression / if).

## 6. Functions

Source: https://dart.dev/language/functions

- Functions are first-class objects with function types: `int Function(int, int)`, `void Function({required String name})`. Tear-offs: referencing `obj.method` / top-level function without `()` creates closure with same signature — prefer tear-off over wrapper lambda `list.map(print)` style when signatures match.
- Parameters: required positional, then **either** named `{...}` **or** optional positional `[...]` (not both). Named are optional unless `required`; non-nullable named/optional need default or `required`; defaults must be compile-time constants. Call named as `name: value`, order-free. Flutter APIs lean heavily on named+required — mirror that in own APIs with >2 params or bool params (avoid positional booleans).
- Arrow `=> expr` for single-expression bodies (also getters). Don't use arrow for void side-effect chains that read better as block.
- Anonymous functions/closures capture variables by reference from lexical scope. Local (nested) functions can capture and be recursive.
- `main()` returns void, optional `List<String> args`; `Future<void> main() async` allowed.
- `typedef` aliases: `typedef JsonMap = Map<String, Object?>;`, `typedef Predicate<T> = bool Function(T);` — use generic function-type alias syntax, not old `typedef int Cmp<T>(T a, T b);`. Alias is transparent (same type), unlike extension types.
- Generators: `sync*` + `yield`/`yield*` → lazy `Iterable`; `async*` + `yield` → `Stream`. 
- Equality of closures/tear-offs: instance method tear-offs of same object+method are equal; lambdas generally not — matters for `==` on callbacks / rebuild comparisons.

```dart
typedef ScoreFilter = bool Function(int score);
String greet({required String name, String title = 'Mr.'}) => '$title $name';
int clampScore(int v, [int min = 0, int max = 100]) => v.clamp(min, max);
```

## 7. Classes, OOP, constructors, methods

Sources: https://dart.dev/language/classes , https://dart.dev/language/methods , https://dart.dev/language/constructors

- Single inheritance (`extends`), implicit interface from every class (`implements` = take interface only, must reimplement everything incl. private members of other libraries — runtime trap, see modifiers), mixins (`with`) for reuse across hierarchies. No `public/private` keywords: leading `_` = library-private (not class-private!). Same-library classes can see each other's `_members` — remember when splitting files vs `part of`.
- Instance variables generate implicit getter (+setter if non-final). Start with field, later wrap in getter/setter without breaking callers. Computed property = getter; expensive/side-effectful or parameterized = method.
- Constructors: generative, default (no-arg, only if none declared), named (`Point.origin()`), const (all fields final; canonicalized instances; const constructor can be called non-const), redirecting (`: this(...)`, empty body), factory (may return cached/subtype instance, no `this`, must return value), redirecting factory (`factory A() = B;`).
- Initializing formals `this.x`; super parameters `super.key` / `{required super.name}` (forward without redeclaring type/default); initializer list `: x = ..., assert(...)` runs before body, fields final can be set there; superclass constructor call via `: super(...)` or implicit no-arg.
- Constructors are not inherited; subclass must declare its own (super params ease forwarding).
- `static` members belong to class, no `this`; static fields lazy. Avoid class-with-only-statics; use top-level functions/constants (Effective Dart).
- Abstract classes/methods (`;` body) define interface + partial implementation; abstract class with factory can appear instantiable.
- Override: `@override` annotation (analyzer-checked), covariant parameter narrowing is unsound-ish (runtime check) — avoid `covariant` unless framework requires. `super.method()` calls superclass implementation; mixin linearization determines `super` target.
- `toString`, `==`, `hashCode`, `runtimeType` from Object. Override `toString` for debugging (not for UI strings / parsing).
- Immutable value class recipe: final fields, const constructor, `==`/`hashCode`, `copyWith` (pitfall: copyWith can't set nullable field back to null without sentinel pattern — use `Object? x = _sentinel` trick or accept limitation explicitly), `toString`. Or use records for purely local aggregates.
- Version-sensitive: primary constructors (`class Point(final int x, final int y);`, declaring parameters, `new`/`factory` in-body constructor syntax, private named parameters `this._x` called as `x:`) — experimental in 3.12, documented more in 3.13/3.14 per whats-new. Skill must NOT generate these unless project SDK + experiment flag confirmed. Default to classic constructor syntax for Flutter projects.

```dart
final class Money {
  const Money(this.cents, {this.currency = 'EGP'});
  final int cents;
  final String currency;
  Money operator +(Money other) {
    assert(currency == other.currency);
    return Money(cents + other.cents, currency: currency);
  }
  @override bool operator ==(Object other) =>
      other is Money && cents == other.cents && currency == other.currency;
  @override int get hashCode => Object.hash(cents, currency);
}
```

## 8. Class modifiers, sealed, mixins, enums, extensions, extension types

Sources: https://dart.dev/language/class-modifiers , https://dart.dev/language/modifier-reference , https://dart.dev/language/mixins , https://dart.dev/language/enums#declaring-enhanced-enums , https://dart.dev/language/extension-methods , https://dart.dev/language/extension-types

### Modifiers (Dart 3+, control use *outside* defining library)
| Declaration | Construct | Extend | Implement | Mix in | Exhaustive switch |
|---|---|---|---|---|---|
| `class` | yes | yes | yes | no | no |
| `base class` | yes | yes | no | no | no |
| `interface class` | yes | no | yes | no | no |
| `final class` | yes | no | no | no | no |
| `sealed class` | no (implicitly abstract; factory OK) | no* | no* | no | **yes** |
| `abstract class` | no | yes | yes | no | no |
| `abstract interface class` | no | no | yes | no | no |
| `abstract base/final class` | no | restricted accordingly | | | |
| `mixin class` | yes | yes | yes | yes | no |
| `mixin` | no | no | yes | yes | no |
(* sealed subtypes must live in same library; subclasses themselves unrestricted unless further modified. Subtype of `base`/`final` must be marked `base`/`final`/`sealed`. Invalid combos: sealed+abstract/base/interface/final; mixin+interface/final/sealed.)

Skill guidance: app-internal state/result types → `sealed` for exhaustive handling; library API → choose modifier deliberately (final = can add members later without breaking implementers; interface = pure contract; base = guarantee real inheritance incl. private members). Don't sprinkle modifiers on ordinary app classes without reason.

### Mixins
- `mixin M { ... }`, use `class C extends B with M1, M2 {}`; linearization: later mixins override earlier / superclass. Mixins/mixin classes: no `extends`, no generative constructors.
- Dependencies: declare abstract members in mixin, `implements` an interface, or `on` clause (`mixin M on Base {}` restricts to subclasses of Base and types `super` calls).
- Pre-3.0 any class could be mixed in; Dart 3 requires explicit `mixin`/`mixin class`.

### Enums (enhanced)
- Fixed constant instances; can have final fields, const generative constructors, methods/getters, implement interfaces, mix in mixins. Cannot extend other class (Enum auto), cannot override `index`/`hashCode`/`==`, cannot declare `values`.
- `.index` (declaration order — don't persist by index; reordering breaks stored data), `.name` (identifier string), `EnumType.values`, `values.byName('x')` (throws if absent). Exhaustive switch over enum. Adding a value is breaking for exhaustive-switch consumers (SemVer MAJOR for published packages).

```dart
enum LoadState {
  idle, loading, ready, failed;
  bool get isBusy => this == LoadState.loading;
}
```

### Extension methods
- `extension Name on Type { ... }` adds methods/getters/setters/operators without subclassing; resolved on **static** type (not dynamic, not runtime type); instance member wins over extension; conflicts resolved via `show`/`hide`, explicit application `Name(value).member`, or import prefix. Unnamed extensions visible only in own library. Generic extensions: `extension<T> on List<T>`.
- Skill use: small ergonomic helpers (`String?.isBlank`, `Duration` formatting, `BuildContext` shortcuts in Flutter) — but don't hide core domain logic in extensions on foreign types; name extensions in UpperCamelCase.

### Extension types (Dart 3.3+)
- Compile-time wrapper over representation type, zero runtime cost/trace: `extension type UserId(int value) { ... }`. Interface only applies when static type is the extension type; `is`/`as`/switch see representation type (unsafe abstraction — can leak). Members: methods/getters/setters/operators, constructors; no non-external instance variables, no abstract members. Can `implements` supertype of representation / other extension types to reuse members.
- Use for type-safe IDs/units over int/String/record without allocation; use a real class when identity, runtime type, or encapsulation must hold.

## 9. Generics

Source: https://dart.dev/language/generics

- Parameterized types `List<T>`, `Map<K,V>`, generic classes/functions/methods/extensions/typedefs. Reified: type arguments exist at runtime (`xs is List<String>` works; unlike Java erasure).
- Bounds: `T extends Comparable<T>` (F-bound), `T extends Object` = non-nullable T (default bound `Object?` allows nullable type args).
- Inference from context/arguments; pin explicitly in literals/constructors when inference would widen (`<Base>[Sub()]`, `Set<String>.of(names)`).
- Covariance: `List<Sub>` is subtype of `List<Base>` — unsound for writes, runtime type check on mutation (`list.add(base)` through Base view throws). Pitfall when exposing mutable collections typed by supertype.
- Avoid raw types (`List` without args = `List<dynamic>`); enable `strict-raw-types` etc. (§13). Don't use `dynamic` as generic argument to dodge design.

```dart
T firstOr<T>(List<T> items, T fallback) => items.isEmpty ? fallback : items.first;
final class Cache<T extends Object> { final _store = <String, T>{}; }
```

## 10. Records & patterns

Sources: https://dart.dev/language/records , https://dart.dev/language/patterns , https://dart.dev/language/pattern-types , https://dart.dev/language/branches

### Records
- Anonymous immutable aggregate: positional `(1, 'a')`, named `(name: 'x', age: 3)`, mixed. Type annotation mirrors shape: `(String, int)`, `({String name, int age})`. Structural typing: shape (field types + named-field names) is the type; positional field names in annotation are documentation only. Auto `==`/`hashCode`; no identity; fields accessed `r.$1`, `r.name`. Single positional field needs trailing comma `(value,)`. Typedef can alias record shape.
- Use: multiple return values, local grouping. Graduate to class when behavior, invariants, JSON, or public API stability matters.

### Patterns
- A pattern can match, destructure, or both. Places: variable declaration/assignment, for/for-in, if-case, switch case, collection control-flow elements.
- Kinds (low→high precedence): logical-or `p1 || p2` (branches bind same variables), logical-and `p1 && p2` (no overlapping bindings), relational `== c`, `< c`, `>= c`…, cast `p as T` (throws), null-check `p?` (null = no match, no throw), null-assert `p!` (null throws), constant, variable (`var x`, `final x`, typed `int x`), wildcard `_`, list `[p, ..., ...rest]`, map `{'k': p}` (missing key throws StateError in destructuring context — guard), record `(p, name: p)` / shorthand `(:name, :age)`, object `ClassName(field: p)` / shorthand getters.
- Guards `when expr` after case/if-case; guard false = no match, falls to next case.
- Destructuring assignment/declaration requires match (throws if shape mismatch where match is forced); switch/if-case treat mismatch as branch not taken.
- Idioms: JSON validation via map/object patterns + guards; sealed-state handling via switch expression; swap ` (a, b) = (b, a);`; extract with defaults via null-check patterns. Prefer null-check pattern over `!` for promotion (Effective Dart update noted in whats-new).

```dart
(String, int) parsePair(Object? json) => switch (json) {
  {'name': String name, 'age': int age} => (name, age),
  _ => throw const FormatException('bad shape'),
};
final (name, age) = parsePair(decoded);
```

## 11. Null safety deep rules

Sources: https://dart.dev/language/variables , https://dart.dev/null-safety/understanding-null-safety

- `T` non-nullable, `T?` nullable; `Null` is type of null; `Never` bottom. `Object?` top; `dynamic` top-like but unsafe.
- Promotion: flow analysis promotes local variables after `!= null`, `is T`, pattern null-check, early return/throw. Promotion fails for fields/getters (could change between check and use), captured variables written in closures, etc. Fixes: copy to local `final x = this.x; if (x != null) ...`, pattern `if (x case final v?) ...`, or restructure. (Docs added a promotion-troubleshooting guide — whats-new.)
- `!` asserts non-null, throws `TypeError` if wrong; each `!` is a proof obligation. `?.` chains: each `?.` is separate null path; `a?.b.c` — if a non-null but b nullable, `.c` still errors; need `a?.b?.c`.
- Late, required, defaults interplay in §2/§6. Generic `T` may be nullable unless `T extends Object`.
- JSON boundary: decoded values are `Object?`/`dynamic`; validate into non-nullable models at edge, keep interior null-free. Model absence explicitly (nullable vs empty vs sealed state) — don't overload null for error+empty+loading.

## 12. Async, Futures, Streams, concurrency, isolates

Sources: https://dart.dev/language/concurrency , https://dart.dev/language/isolates , https://dart.dev/libraries/dart-async , https://dart.dev/libraries/async/using-streams

### Event loop model
- Each isolate: single thread, own heap/globals, event loop + microtask queue. Synchronous code runs to completion; microtasks run before next event; I/O/timers/events queue. Long synchronous CPU work blocks UI/frame in Flutter main isolate — chunk it or move to isolate.
- `async` function returns `Future<T>` immediately, body runs synchronously until first `await`. `await` suspends function, not thread. Errors in async fn complete future with error (not throw synchronously to caller) — except errors before any await still go to future. `async*` returns Stream; `sync*` Iterable.

### Futures
- `Future<T>` completes once with value or error. Prefer `async/await` + try/catch over `then/catchError` chains. `Future.wait([...])` parallel + collects (first error wins, others still run; `eagerError` option). Record-of-futures `.wait` extension in newer SDKs. `Future.delayed`, `Future.microtask`, `scheduleMicrotask`, `unawaited(future)` to explicitly fire-and-forget (otherwise lint `unawaited_futures` in async context — unhandled async errors crash/report to zone).
- Timeout: `.timeout(duration, onTimeout:)` — underlying operation not cancelled. Cancellation is cooperative/manual (tokens, closing clients, stream subscription cancel); Futures themselves aren't cancellable. `package:async` `CancelableOperation` when needed.
- Pitfalls: forgetting `await` (race, lost error); `await` in loop serializing independent calls (start futures first, then wait); catching async error with sync try around non-awaited call; using `BuildContext` after await in Flutter (check `mounted` — Flutter rule, Dart cause is suspension).

```dart
Future<List<int>> loadAll(Future<int> a, Future<int> b) async {
  final (x, y) = await (a, b).wait; // record wait; or Future.wait([a, b])
  return [x, y];
}
```

(If record `.wait` unavailable in target SDK, use `Future.wait`.)

### Streams
- Async sequence of events; `await for` consumes (error thrown into loop, ends it); `listen(onData, onError:, onDone:, cancelOnError:)` returns `StreamSubscription` — must cancel to avoid leaks (Flutter: dispose). Pause/resume for backpressure.
- Single-subscription (ordered parts of whole, listen once) vs broadcast (many listeners, events only while listening). `StreamController` (single) / `.broadcast()`; close controllers/sinks. Transform: `map`, `where`, `expand`, `asyncMap` (serial async), `distinct`, `debounce`-like via packages (`rxdart`/`stream_transform`) — don't hand-roll timing logic casually.
- `Stream.periodic`, `Stream.fromIterable`, `Stream.fromFuture`, `yield*` delegation. Errors are events; a stream may emit error then continue (broadcast/controller) or terminate.

### Isolates
- True parallelism, separate memory/event loop, message passing only (values copied; some transferable types move memory, e.g. `TransferableTypedData`, `Isolate.exit` result). No shared mutable state ⇒ no locks/data races, but serialization/copy cost and sendability limits (closures capturing unsendable objects, ports, etc.).
- `Isolate.run(() => heavy())` — spawn, run, return result/error, terminate; default choice for one-off CPU work (JSON parse of large payload, image/crypto/compression). Result must be sendable. In Flutter, `compute()` wraps similar idea.
- Long-lived worker: `Isolate.spawn(entry, message)` + `ReceivePort`/`SendPort` two-way protocol; entry must be top-level/static function; handle onError/onExit ports, kill/close ports. Repeated `Isolate.run` has spawn overhead — pool/long-lived for frequent small tasks, but measure first.
- Web: isolates not available same way (workers differ); `dart:isolate` limited on web — conditional imports if targeting web.

## 13. Libraries, imports, privacy, core libraries

Sources: https://dart.dev/language/libraries , https://dart.dev/libraries , https://dart.dev/libraries/dart-core , https://dart.dev/libraries/dart-io , https://dart.dev/libraries/dart-async

- Every Dart file (+ its `part`s) is a library; library = privacy unit (`_name` private to library). `library;` directive for doc comment/metadata; named libraries discouraged, `part of 'file.dart';` string form preferred.
- Imports: `dart:` core, `package:` packages, relative paths within package. Prefix `as p`, `show`/`hide` combinators, deferred `import '...' deferred as x;` + `x.loadLibrary()` (web code-splitting). Conditional import/export on `dart.library.io` / `dart.library.js_interop` for platform implementations with identical API + stub.
- Exports: barrel file `lib/<pkg>.dart` exports public API from `lib/src/...`; never import another package's `src/`; don't use `/lib/` or `../` escaping lib in import paths; prefer relative imports inside lib, `package:` from test/bin/outside.
- Core library map:
  - `dart:core` (auto-imported): types, collections, String/num, DateTime, Uri, RegExp, Error/Exception, Comparable, Iterable.
  - `dart:async`: Future, Stream, Timer, Zone, scheduleMicrotask, unawaited, StreamController, Completer.
  - `dart:collection`: Queue, LinkedHashMap/Set, SplayTreeMap, UnmodifiableListView, IterableMixin etc. (+ `package:collection` Equality, groupBy, PriorityQueue…).
  - `dart:convert`: jsonEncode/jsonDecode, utf8, base64, LineSplitter, codecs/converters for stream transforms.
  - `dart:math`: min/max, pow, sqrt, trig, Random (use `Random.secure()` for tokens), constants pi/e.
  - `dart:typed_data`: Uint8List/ByteData etc. for binary/perf/FFI buffers.
  - `dart:io` (native only, NOT web): File/Directory, HttpClient/HttpServer, Socket/WebSocket, Process, Platform, stdin/stdout, exit codes. Async-first API; sync variants (`readAsStringSync`) block — avoid in UI isolate. In Flutter, prefer plugins/path_provider for app dirs; raw `dart:io` breaks web build if imported unconditionally.
  - `dart:isolate`, `dart:ffi` (native), `dart:developer` (logging/timeline/debugger), `dart:js_interop` + `package:web` (web; legacy `dart:html`/`dart:js` deprecated, removal planned Dart 4), `dart:mirrors` deprecated/legacy (avoid; no Flutter/AOT).
- Zones: async context/error handling (`runZonedGuarded`) — framework-level; app code usually relies on Flutter error handlers instead of hand-rolled zones.

## 14. Packages, pubspec, pub, versioning

Sources: https://dart.dev/tools/pub/packages , https://dart.dev/tools/pub/pubspec , https://dart.dev/tools/pub/dependencies , https://dart.dev/tools/pub/versioning , https://Dart.dev/tools/pub/create-packages , https://dart.dev/tools/pub/cmd/pub-add , https://Dart.Dev/tools/pub/semver-rules

- Package = directory with `pubspec.yaml`. Fields: `name` (lowercase_with_underscores, `[a-z0-9_]`), `version` (SemVer; required to publish; omitted = 0.0.0 local), `description` (60–180 chars for pub.dev), `homepage`/`repository`, `environment: sdk:` constraint (required; lower bound sets language version), `dependencies`, `dev_dependencies`, `dependency_overrides`, `executables`, `publish_to` (`none` for apps/private), plus Flutter section in Flutter apps.
- Dependency sources: hosted (pub.dev default), `git:` (url/ref/path/tag_pattern), `path:` (local), `sdk:` (Flutter). List only direct dependencies; pub solves transitive graph, one version per package in resolution.
- Constraints: caret `^1.2.3` = `>=1.2.3 <2.0.0`; pre-1.0 caret `^0.2.3` = `>=0.2.3 <0.3.0` (minor is breaking zone). Ranges `'>=1.0.0 <2.0.0'`, exact pin (discouraged for libraries), `any` (avoid). Libraries: widen constraints as far as truly supported; apps: lockfile pins reality.
- `pubspec.lock`: commit for applications (reproducible deploys), generally not for published libraries. `.dart_tool/package_config.json` generated mapping — don't edit/commit manually.
- Commands: `dart pub get` (resolve+download to cache), `dart pub add pkg` / `add dev:pkg` / `add override:pkg@ver`, `dart pub remove`, `dart pub upgrade [--major-versions]`, `dart pub outdated`, `dart pub deps`, `dart pub publish --dry-run` then publish (published version immutable), `dart pub global activate` / newer `dart install` for CLI tools.
- `dependency_overrides` = local forcing (path/git/version) — powerful, don't ship overrides in published package expecting consumers to inherit them (overrides only apply in root package).
- Workspaces/monorepo: pub workspace support in recent SDKs (root pubspec `workspace:` members) — verify SDK before prescribing.
- SemVer for package authors: MAJOR = remove/rename public declaration or named param, require more/provide less, add enum value (breaks exhaustive switch), reorder enum if index persisted; MINOR = add declaration/member/optional param, widen param, narrow return; PATCH = bugfix no API change. Public API = exports of public libraries (`lib/` not `lib/src/`), minus `@internal`. Principle: require less, provide more.
- Package layout: `lib/` public, `lib/src/` implementation, `bin/` executables, `test/`, `example/`, `hook/` native build hooks. README with short description, visuals, usage example with ```dart fences, ≤80-char lines.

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

(Version numbers illustrative — resolve against actual SDK/pub.dev at build time, prefer few, well-maintained deps; check the offline cache before adding when bandwidth is limited.)

## 15. Tools: dart CLI, analyzer, formatter, test, compile, doc

Sources: https://dart.dev/tools , https://dart.dev/tools/dart-tool , https://dart.dev/tools/analysis , https://dart.dev/tools/dart-compile , https://dart.dev/tools/testing , https://dart.dev/tools/webdev , https://dart.dev/tools/cli-distribution

```bash
dart --version
dart create -t console my_app      # templates: console, package, server-shelf, web, cli...
dart pub get
dart analyze                       # static analysis + lints
dart format .                      # formatter ( --set-exit-if-changed in CI )
dart test                          # package:test; -p chrome for web, --coverage etc.
dart run bin/my_app.dart           # JIT run; dart run pkg:exe for package executables
dart compile exe bin/my_app.dart -o build/my_app
dart compile js web/main.dart -o build/main.js
dart compile wasm web/main.dart -o build/main.wasm
dart doc .                         # API docs from /// comments
dart fix --apply                   # automated fixes for some lints/deprecations
dart pub outdated / upgrade
dart help <command>
```

- Unified `dart` tool replaced dartfmt/dartanalyzer/pub/dart2js etc. (removed by Dart 3). Newer: `dart build` (app incl. code assets; `dart build cli` since 3.9), `dart install` (global CLI, AOT bundle), `dart migrate` (3.14 banner — verify availability).
- Analyzer: `analysis_options.yaml` at package root; `include: package:lints/recommended.yaml` (or flutter_lints / very_good_analysis); strict modes `strict-casts`, `strict-inference`, `strict-raw-types` under `analyzer: language:`; `exclude:`, severity overrides, `ignore:` / `ignore_for_file:` comments (justify each; `cannot-ignore` can forbid suppressing). Formatter config section can set page width etc. — default 80 cols; trailing commas influence formatting breaks.
- Recommended analysis posture: recommended lints on, strict modes on for new packages if feasible, zero analyzer errors before claiming done, format before commit. Don't silence lints globally to make build pass.
- Testing: `package:test` — `test()`, `group()`, `setUp/tearDown`, matchers `expect(x, equals/isNull/throwsA(...))`, async tests just return/await Future, `@TestOn`, `@Tag`, `dart_test.yaml` config. Unit vs component/widget (Flutter) vs integration/e2e. `package:mockito` (+ build_runner codegen) or hand-written fakes — prefer fakes for small surfaces. Coverage via `dart test --coverage` / package:coverage.
- Compile outputs: `exe` self-contained native executable (arch-specific), `aot-snapshot` (needs dartaotruntime), `jit-snapshot`, `kernel` (portable IR), `js` (+source map), `wasm` (+ .mjs runtime + source map; strip/minify options). Cross-compile limits: exe generally targets host OS/arch (check `--target-os/arch` support per SDK).
- `dart doc`: generates HTML API reference; needs good `///` comments; warnings for unresolved references.
- DevTools: debugger, profiler, logging, inspector (Flutter) — via IDE/`dart devtools` / webdev `--debug`.
- Web: `webdev serve` (dev compiler, incremental) / `webdev build` (production JS) with build_runner + build_web_compilers; modern path increasingly `dart compile js/wasm` + package:web.

## 16. Effective Dart (style, documentation, usage, design)

Sources: https://dart.dev/effective-dart , https://dart.dev/effective-dart/style , https://dart.dev/effective-dart/usage , https://dart.dev/effective-dart/design

Themes: be consistent, be brief (economical not dense). DO / DON'T / PREFER / AVOID / CONSIDER strength ladder; many rules have linter equivalents.

### Style
- Types/extensions UpperCamelCase; packages/dirs/files/import prefixes lowercase_with_underscores; other identifiers lowerCamelCase incl. constants & enum values; acronyms >2 letters capitalized like words (`HttpClient`, not `HTTPClient` — existing API exceptions aside).
- `_` only for truly private; wildcard `_` for unused callback params (anonymous/local only).
- Import order: `dart:` then `package:` then relative, each alphabetical, exports after imports in own section; sort sections alphabetically.
- `dart format` always; prefer ≤80 chars; curly braces for all flow control; trailing commas for multi-line argument/parameter lists (formatter-friendly, cleaner diffs).

### Documentation
- `///` doc comments on public APIs (consider private too); first sentence = summary paragraph; noun phrase for properties/types, third-person verb for side-effect functions; refer to identifiers in `[brackets]`; explain params/returns/exceptions in prose (not Javadoc tags); code samples in fenced blocks; avoid redundancy/markdown excess/HTML; doc comment before annotations; don't document both getter and setter.
- Regular comments: sentence format, explain why not what; no block comments for documentation.

### Usage (selected high-value rules)
- `part of` with URI string; don't import others' `src/`; don't reach into/out of `lib` with relative paths; prefer relative imports within lib.
- Don't init to null / default null; don't compare bool to true/false; use `isEmpty/isNotEmpty`; avoid `Iterable.forEach` with literal (use for-in); consistent var/final local rule; avoid storing what you can calculate; use `whereType<T>()` to filter by type; prefer collection literals, spread, if/for elements; prefer `??`/`?.` idioms, null-check pattern for promotion; don't use `!` where check works.
- Strings: interpolation over concatenation; adjacent literals for long strings; `StringBuffer` in loops.
- Async: prefer async/await over raw futures; don't make function async if it just returns a future (return it directly) unless error handling; `unawaited` explicit; avoid `async` void except event handlers (Flutter `Future<void>`).
- Errors: catch with `on` type clauses (no bare catch swallowing Error/asserts); don't discard caught errors silently; throw `Error` subtypes only for programmatic bugs; `rethrow` not `throw e`; don't catch `Error`.
- Constructors/functions: initializing formals, super params, `;` empty body over `{}`, arrow for one-liners, tear-offs over wrappers, avoid positional booleans, named params for clarity.

### Design (API)
- Consistent terms, avoid abbreviations, most descriptive noun last, code reads like sentence; noun phrase non-bool property, non-imperative verb phrase bool (`isEmpty`, `hasData`, `canClose`); verb phrase methods; getter vs method: getter = property-like, no args, cheap/idempotent-ish, no surprising side effects; otherwise method.
- Annotate public API types; generic function typedef syntax; type parameter naming (T/S/U, E element, K/V, descriptive when needed).
- Avoid one-member abstract class (use function typedef), avoid only-static class (top-level), avoid implementing non-interface classes; use class modifiers to declare intent; prefer pure mixin/class over mixin class; constructor → factory change is breaking for subclasses.
- Accept `FutureOr<T>` where generous input helps; return `Future<T>` (not FutureOr) from async APIs. Don't return nullable Future/Stream/collection where empty/non-null works. Parameters: required named for mandatory, defaults for optional; don't use bool positional; consider records for multiple returns in internal APIs, classes for public.

## 17. Error handling

Source: https://dart.dev/language/error-handling

- All exceptions unchecked; can throw any non-null object, but throw `Exception` subtypes for expected recoverable failures, `Error` subtypes for bugs (ArgumentError, StateError, RangeError, UnsupportedError, AssertionError). Custom exception implements Exception with message + fields.
- `try { } on SpecificException catch (e, stack) { } on Exception catch (e) { } finally { }` — first matching clause wins; `on` filters type, `catch` binds object (+ optional stack trace). `finally` always runs (cleanup; don't return/throw in finally masking original).
- `rethrow` preserves stack trace; `throw e` resets it. Partial handling: log/context then rethrow. Convert low-level to domain exception with `Error.throwWithStackTrace(newError, stack)` when wrapping.
- `assert(cond, msg)` dev-only invariant; never for user-input validation / control flow.
- Async errors: await inside try; unawaited future errors go to zone (crash/report) — handle or `unawaited` consciously with error handler attached. Stream errors via onError/await-for throw.
- Skill pattern for app layers: data layer throws typed exceptions → repository maps to sealed Result/Failure → UI switches exhaustively; never show raw exception text to user; log with stack in debug, sanitize in release.

```dart
sealed class Result<T> { const Result(); }
final class Ok<T> extends Result<T> { const Ok(this.value); final T value; }
final class Err<T> extends Result<T> { const Err(this.message); final String message; }
String describe(Result<int> r) => switch (r) {
  Ok(:final value) => 'value $value',
  Err(:final message) => 'error $message',
};
```

## 18. FFI / interop / native assets

Sources: https://dart.dev/interop/c-interop , https://dart.dev/interop/objective-c-interop , https://dart.dev/tools/hooks , https://dart.dev/libraries (native table)

- `dart:ffi` (native platforms only): call C APIs, allocate/read/write native memory. Define native signature typedef (`ffi.Int32 Function(ffi.Pointer<Utf8>)`) + Dart typedef, `DynamicLibrary.open/process/executable`, `lookupFunction<C, Dart>('symbol')` or `lookup<NativeFunction<...>>().asFunction()`. `package:ffi` helpers: Utf8/Utf16 string conversion, `calloc`/`malloc` allocators — every allocation freed (use try/finally or Arena). Structs via `final class MyStruct extends ffi.Struct` with `@ffi.Int32()` field annotations; unions, arrays, packed. Callbacks: `NativeCallable.listener/isolateLocal`, `Pointer.fromFunction` (top-level only, limited). `@Native` external functions with code assets.
- Safety: FFI bypasses Dart type/memory safety — wrong signature = crash/corruption, not exception. Generate bindings with `package:ffigen` from headers (C and Objective-C/Swift via generated ObjC headers; needs LLVM) instead of hand-writing large surfaces. Java/Kotlin via `package:jnigen` (evolving). In Flutter, platform channels / Pigeon often simpler than FFI unless hot loop / existing C library (SQLite, crypto, codecs).
- Native assets & hooks: `hook/build.dart` (+ `hook/link.dart`) scripts using packages `hooks`, `code_assets` (+ `native_toolchain_c` to compile C) compile/download native libraries at build time, bundle as CodeAsset, call via `@Native`. Hooks run semi-hermetic, dependency-ordered, parallel with compilation; assets/metadata flow from dependencies. This replaces manual per-platform bundling hacks — verify Flutter/SDK support level in target project before prescribing.
- Web interop: `dart:js_interop` static interop (`@JS`, extension types over JS objects) + `package:web` DOM; legacy `dart:html`/`dart:js`/`package:js` deprecated, don't compile to Wasm, slated removal Dart 4.

## 19. Version-sensitive notes (checked 2026-12-31)

- Docs reflect Dart 3.14; homepage highlights `dart migrate`, new DartPad, faster Wasm.
- Dart 3.0: sound null safety only, records, patterns, class modifiers, switch expressions/exhaustiveness; classes no longer usable as mixins by default; language version from pubspec sdk lower bound (raise to ≥3.0 to use Dart 3 features).
- 3.3-ish: extension types. 3.9: `dart build cli`. 3.12: private named parameters; primary constructors experimental (`--enable-experiment=primary-constructors`). 3.13/3.14 docs: concise `new`/`factory` in-body constructors, expanded primary-constructor docs, `final`/`var` reserved for declaring parameters (breaking-change note), null-aware collection elements, record `.wait`. **Skill rule: emit classic syntax by default; use newer syntax only after confirming project's SDK constraint + analyzer accepts it.**
- Dart 4 (tentative Q2 2027 per migration page): removes language versions <3.0, legacy web/JS interop libraries, `dart:mirrors`/`dart:cli` legacy, 32-bit IA32. Audit: `dart analyze` with recommended lints, web build `--no-deprecated-js-interop`, replace mirrors with analyzer/codegen/enum APIs.
- Flutter bundles its own Dart SDK — Flutter version determines available Dart; check `flutter --version` / `dart --version` in project, not latest dart.dev.

## 20. Pitfall checklist for the skill (Dart layer)

1. `dynamic` leaking from JSON → validate at boundary into models/records/patterns.
2. `!` sprinkled to silence analyzer → promotion, pattern, or redesign nullability.
3. `late` field read before init (esp. async init) → Future/nullable state machine.
4. Mutable collection exposed / const confusion; lazy Iterable iterated twice; `where/map` without toList where List expected.
5. `==` without hashCode; collection equality assumption; enum index persistence.
6. Forgotten await / unawaited future error; serial await-in-loop; stream subscription/controller not cancelled/closed; async gap + stale context/state.
7. CPU-heavy sync work on UI isolate → Isolate.run/compute; unsendable closure capture.
8. `dart:io` import breaking web; conditional imports missing stub parity.
9. Raw generics, inferred `List<dynamic>`, covariant list write crash.
10. Switch default hiding new enum/sealed case; bare catch swallowing bugs; `throw e` losing stack.
11. Pub: `any`/exact pins in library, overrides shipped, lockfile policy wrong, adding a heavy dep for a trivial function (download/size cost), SDK constraint lower than syntax used.
12. FFI signature/memory errors; unfreed native allocations; hand-written bindings where ffigen exists.
13. Formatting/lints ignored; analyzer warnings treated as success. Done = format + analyze clean + tests pass, stated honestly.

## 21. Source list (principal)

- https://dart.dev/
- https://dart.dev/language/variables
- https://dart.dev/language/built-in-types
- https://dart.dev/language/collections#control-flow-operators
- https://dart.dev/language/operators
- https://dart.dev/language/branches
- https://dart.dev/language/loops
- https://dart.dev/language/functions
- https://dart.dev/language/classes
- https://dart.dev/language/constructors
- https://dart.dev/language/methods
- https://dart.dev/language/class-modifiers
- https://dart.dev/language/modifier-reference
- https://dart.dev/language/mixins
- https://dart.dev/language/generics
- https://dart.dev/language/enums#declaring-enhanced-enums
- https://dart.dev/language/extension-methods
- https://dart.dev/language/extension-types
- https://dart.dev/language/records
- https://dart.dev/language/patterns
- https://dart.dev/language/pattern-types
- https://dart.dev/language/libraries
- https://dart.dev/language/error-handling
- https://dart.dev/language/concurrency
- https://dart.dev/language/isolates
- https://dart.dev/libraries
- https://dart.dev/libraries/dart-core
- https://dart.dev/libraries/dart-async
- https://dart.dev/libraries/async/using-streams
- https://dart.dev/libraries/dart-io
- https://dart.dev/effective-dart
- https://dart.dev/effective-dart/style
- https://dart.dev/effective-dart/usage
- https://dart.dev/effective-dart/design
- https://dart.dev/tools/dart-tool
- https://dart.dev/tools/analysis
- https://dart.dev/tools/dart-compile
- https://dart.dev/tools/testing
- https://dart.dev/tools/pub/pubspec
- https://dart.dev/tools/pub/dependencies
- https://dart.dev/tools/pub/packages
- https://dart.dev/tools/pub/versioning
- https://dart.dev/interop/c-interop
- https://dart.dev/interop/objective-c-interop
- https://dart.dev/tools/hooks
- https://dart.dev/null-safety/understanding-null-safety
- https://dart.dev/resources/dart-cheatsheet
- https://dart.dev/resources/dart-3-migration
- https://dart.dev/resources/dart-4-migration
- https://dart.dev/resources/whats-new
