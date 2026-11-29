# Changelog

All notable changes to this project are documented in this file.
The project follows [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-11-29

### Added

- `takeWhile(predicate, inclusive?)` operator. Emits values while
  `predicate(value, index)` returns `true`; on the first value for which it
  returns `false`, automatically unsubscribes from the source. With
  `inclusive: true` that value is emitted as well. Type-guard predicates
  narrow the stream type.

  ```ts
  emitter
    .asObservable()
    .pipe(takeWhile((value) => value < 3))
    .subscribe((value) => console.log(value));
  ```

No breaking changes: existing APIs behave exactly as in 1.1.0.

## [1.1.0] - 2026-11-15

### Added

- `Observable` class returned by `asObservable()`, with `pipe()` for composing operators.
- Operators: `filter`, `map`, `take`.
- `OperatorFunction<T, R>` type.
- Russian and Ukrainian translations of the README.
- `repository` field in `package.json`, so npm links to GitHub.

### Deprecated

- `subscribeOnce` on `EventEmitter`, `BehaviorEventEmitter`, `IObservable`
  and `Observable`. Use `pipe(take(1))` instead. The method keeps working
  exactly as before.

[1.2.0]: https://github.com/StanislavDovhusha/event-emitter/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/StanislavDovhusha/event-emitter/compare/v1.0.3...v1.1.0
