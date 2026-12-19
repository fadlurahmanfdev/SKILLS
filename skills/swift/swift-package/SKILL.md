---
name: swift-package
description: >-
  Placeholder. Guides the structure of reusable Swift packages built with Swift
  Package Manager. Use when creating or organizing a Swift package that other
  apps consume.
metadata:
  internal: true
---

# Swift Package

This file is an entry point. Pick the task and read the file named below.

Status: directory structure is written. API design, binary compatibility, tooling and publishing are still TODO.

| Task | Read |
|------|------|
| Organize targets and decide what consumers can see | [practices/directory-structure.md](practices/directory-structure.md) |

If a task has no file yet, say so. Do not invent rules.

## All packages

- A package MUST ship its own minimal example that shows how to use its public API.
- Every public function MUST have a documentation comment (`///`).
- `Configuration` is what the consumer passes to the package. `Model` is what the package returns. Both also exist under `Internal` for the implementation. Public and internal types MUST be kept apart and mapped at the boundary. See "Configuration and model" in [practices/directory-structure.md](practices/directory-structure.md).
