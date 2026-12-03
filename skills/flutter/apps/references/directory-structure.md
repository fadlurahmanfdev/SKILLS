# Flutter App Directory Structure

For non-multi-repo or non-multi-package flutter application, prefer use domain layer first architecture

## Top-Level Project Layout

```text
project_root/
├── assets/
├── lib/
├── test/
└── pubspec.yaml
```

- assets is a directory where all of importable assets lives, such as image, icons, json, txt.
- ignore json or txt, etc file that might be a secret, explain warning to the user why it should not put secret file in assets.

## `lib/` Structure

```text
lib/
├── core
├── data
├──── datasources
├─────── local
├─────── remote
├──── dtos
├─────── request
├─────── response
├──── entities
├──── repositories
├── di
├── domain
├──── usecases
├──── models
├──── failures
├── presentation
├──── {features_a}
├─────── screens
├─────── states
└── main.dart
```

- `core` is a shared directory, where it can be used for layer data, domain, and presentation.
- `data` is a layer for datasource, it get data from remote datasource like api, get data from local storage os. `data` is who send the information for `domain` layer. data may depends on core, data depends on domain, data is not allowed to depends on presentation and di

## `data/` Structure

```text
lib/
├─ data
├─── datasources
├───── local
├───── remote
├─── dtos
├───── request
├───── response
├─── entities
├─── repositories
```

- `data` is a layer for the datasource (local & remote) it get data from remote datasource like api, get data from local datasource like storage. 
- `data` may depends on core, provides data to `domain` layer but data is not allowed to depends on presentation layer and di layer

## `domain/` Structure

```text
lib/
├─ domain
├─── usecases
├─── models
├─── failures
```

- `domain` is a business layer, all of business orchestrator running here.
- `usecases` is place where logic of business running.
- `models` is a data class that clean to can display such as info to user (e.g., BankAccount, UserInfo).
- `failures` is a place where business failures class belongs, its not a technical exception, its a business failures such as `InsufficientBalance`, `EligibleTransfer`
- `domain` might depends on `core`, but not allowed to depends on `data`, `presentation`, `di`.

## Feature / Layer Layout

```text
lib/...
└── TODO: fill single feature or layer tree
```

- TODO: Define internal layers/subfolders (e.g., `data/`, `domain/`, `presentation/`) and what goes into each.

## Dependency & Import Rules

- TODO: Define which folders/layers may import which, and what is forbidden.
- TODO: Specify package imports vs relative imports convention.

## File & Folder Naming Conventions

| Artifact | Convention | Example |
|----------|------------|---------|
| Folder | TODO | TODO |
| Screen / Page | TODO | TODO |
| Widget | TODO | TODO |
| State / Controller / Bloc | TODO | TODO |
| Repository / Data source | TODO | TODO |
| Model / DTO / Entity | TODO | TODO |
| Test file | TODO | TODO |

## Adding a New Feature Checklist

- [ ] TODO: Step 1
- [ ] TODO: Step 2
- [ ] TODO: Step 3
