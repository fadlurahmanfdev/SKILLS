---
name: flutter-library
description: >-
  Guides the structure of reusable Flutter and Dart libraries. Use when
  creating or organizing a Flutter package or plugin that other apps consume.
metadata:
  internal: true
---

# Flutter Library

This file is an entry point. Pick the library type and read the file named below.

| Library type | Read |
|--------------|------|
| Pure Dart/Flutter package (no native code) | [flutter-package/directory-structure.md](flutter-package/directory-structure.md) |
| Flutter plugin (native Android/iOS code) | [flutter-plugin/directory-structure.md](flutter-plugin/directory-structure.md) (placeholder) |

## All libraries

- A library MUST ship its own minimal example that shows how to use its public API.
- Every public function MUST have a documentation comment (`///`).

## Flutter plugin only

- Calls from Dart to native code MUST be type safe. Use generated code, such as [Pigeon](https://pub.dev/packages/pigeon), instead of hand-written untyped channel calls.
- This does not apply to a pure Dart/Flutter package.

If a task has no file yet, say so. Do not invent rules.
