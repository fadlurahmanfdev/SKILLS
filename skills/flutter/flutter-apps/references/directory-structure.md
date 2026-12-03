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
├── di
├── presentation
└── main.dart
```


## `core/` Structure

```text
lib/
├─ core
├─── keys
├─── constants
```

- `core` is a shared directory, where it can be used for layer data, domain, and presentation. `core` is not allowed depends on di, data, domain or presentation.
- `keys` where list of key constant can be saved, such as firebase remote config key, widget key for instrument test or automation test.
- `constants` where list of code or constant saved, such as error code from BE for specific handling failures, etc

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

## `presentation/` Structure

```text
lib/
├─ presentation
├─── {features_a}
├────── screens
├────── states
```

- `presentation` is a layer where user interacts with. presentation usually have many feature, (e.g., Transaction, Authentication, Activation, etc).
- `presentation` is only allowed to depends on domain  or core, and not allowed to depends on data, and di.
- every `{feature}`, usually have a screens where each screen lives, and states for every state management lives (e.g., bank_transfer_bloc, bank_transfer_event, or bank_transfer_state).

## Dependency & Import Rules

- Search best potential and top like or top star library in pub dev.
- prefer not used library directly from github unless its requires, always give a warning for this library.

## File & Folder Naming Conventions

- always use suffix type of file. (e.g., transaction_remote_datasource, transaction_remote_datasource_impl, transaction_repository, transaction_repository_impl, transfer_to_other_bank_usecase, transfer_confirmation_screen)

## Adding a New Feature Checklist

- [ ] TODO: Step 1
- [ ] TODO: Step 2
- [ ] TODO: Step 3
