# realm_generator (fork)

A fork of [`realm_generator` 20.1.1](https://pub.dev/packages/realm_generator/versions/20.1.1)
from [realm/realm-dart](https://github.com/realm/realm-dart), ported to analyzer 10.
It is licensed under Apache-2.0, like the original (see [LICENSE](LICENSE)).

Only the code generator is forked. The Realm runtime (`realm` / `realm_dart`, including the
native library) is still the official package, so database files, schemas and migrations
are not affected.

## Why this fork exists

`realm` / `realm_dart` pull in `realm_generator` as a regular dependency. Upstream is no
longer maintained: 20.2.0 is the last release, and it still requires `analyzer ^7.3.0`.
That conflicts with the rest of the code generation stack (`build_runner`, `freezed`,
`json_serializable`, `mockito`) and with `test` 1.31.0, which Flutter 3.44 pins and which
needs analyzer 8–12. Analyzer 7 also cannot parse Dart 3.12 code.

## Usage

```yaml
dependency_overrides:
  realm_generator:
    git:
      url: https://github.com/techocmoc/realm-generator.git
      ref: v20.1.1-fork.1
```

The package must go under `dependency_overrides`, because `realm_dart` depends on it.
Apps also need `analyzer: ^10.2.0` in their own `dev_dependencies` or overrides, and
`build_runner` 2.15 or later.

## Changes from upstream 20.1.1

To see the full diff, compare this repository with the upstream package on
[pub.dev](https://pub.dev/packages/realm_generator/versions/20.1.1) or with
`packages/realm_generator` at tag `20.1.1` in realm/realm-dart.

- `pubspec.yaml`: requires analyzer ^10.2.0, build ^4, source_gen ^4 and dart_style ^3.1.7.
  The unused `build_resolvers` dependency and all dev dependencies were removed, along with
  `analysis_options.yaml` and `dartdoc_options.yaml`, which depended on them.
- `TypeChecker.fromRuntime(...)` changed to `TypeChecker.typeNamed(..., inPackage: 'realm_common')`.
  `fromRuntime` was removed in source_gen 4.
- `ResolvedLibraryResult.getElementDeclaration(element)` changed to
  `getFragmentDeclaration(element.firstFragment)`.
- `enclosingElement3` renamed to `enclosingElement`, `Identifier.staticElement` to `element`,
  and `PropertyAccessorElement.variable2` to `variable`.
- `Element.name` is nullable in the new element model, so `!` was added where a name always exists.

Each modified file has a notice below its license header.

## Releases

Releases are tagged `v<upstream version>-fork.<n>`, for example `v20.1.1-fork.1`. Apps pin to
these tags, so never move an existing tag. A new fix gets a new tag and a `CHANGELOG.md` entry.

## How it was verified

In a production app with 57 Realm models (Flutter 3.44.9 / Dart 3.12.2), all `*.realm.dart`
files were regenerated with this fork. Apart from the order of the two header comment
lines (a source_gen change), the output is byte-for-byte identical to the files that
upstream 20.1.1 generated.

## Known follow-ups

- `withNullability` and `isSynthetic` are deprecated in analyzer 10. They still work, but they
  have to be replaced before analyzer is upgraded past 10.x.
- There is no automated test suite yet. Upstream's golden tests live in the realm-dart repo
  under `packages/realm_generator/test` and could be brought over.
