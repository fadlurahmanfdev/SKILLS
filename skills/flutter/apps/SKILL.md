---
name: flutter-apps
description: >-
  Guides general Flutter app development. Use when building,
  structuring, or maintaining Flutter applications.
metadata:
  internal: true
---

# Flutter

TODO: Replace this stub with real skill instructions.

## When to use

- Building or maintaining Flutter apps and packages.
- Questions about Flutter project structure, state, navigation, or testing.

## Dependency Injection

- Use Get It - https://pub.dev/packages/get_it for dependency injection library
- Split registering function for each section (services, datasources, repositories, usecase, blocs/state-management)
- Prefer registered singleton if possible except state management.
- Always registered the interface if possible and always use generic if possible `<...>` `registerLazySingleton<Repository>(() => RepositoryImpl(...))`

```dart
Future<void> registerDI() async {
  await registerDI();
  await registerDataSources();
  await registerRepositories();
  await registerUseCases();
  await registerBlocs();
}

Future<void> registerDataSources() async {
  registerRemoteDataSources()
  registerLocalDataSources()
}

Future<void> registerRemoteDataSources() async {
  /// register remote datasources
}

Future<void> registerLocalDataSources() async {
  /// register local datasources
}

Future<void> registerRepositories() async {
  /// register repositories
}

Future<void> registerUseCases() async {
  /// register usecases
}

Future<void> registerBlocs() async {
  /// register blocs
}
```

## Handling Exception
- Split between Technical Exception and Business Failure.
- Technical Exception not allowed displayed to presentation, Technical Exception such as (TimeoutException, NullPointerException, etc)
- Business Failure is a failure that presenting a business failed, such as InsufficientBalance, NotEligibleTransfer.
- There is two type of business failure, first is Feature Specific Business Failure, second is Shared Business Failure. Feature Specific Business Failure is a failure that only available for specific feature, such as InsufficientBalance for Transaction Feature, IncorrectPassword for Authentication Feature. Shared Business Failure is a failure that can happened through all feature, such as NoInternetConnection, LowInternetConnection, UnableToConnectToServer. Feature Specific Business Failure have depends on Shared Business Failure.
- Prefer sealed class that can mapping using `switch` on presentation.

## Instructions

1. TODO: Document preferred project structure and conventions (see [references/directory-structure.md](references/directory-structure.md)).
2. TODO: Document UI, state management, and navigation patterns.
3. TODO: Document testing, linting, and platform-specific guidance.

## References

- [Directory Structure](references/directory-structure.md) — project layout, layer rules, and naming conventions.
- [Security](references/security.md) — security related such as public key pinning, secret file, etc.
