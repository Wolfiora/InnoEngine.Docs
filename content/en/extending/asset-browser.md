---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: extending.asset-browser
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Assets
  - Inno.Editor.Annotations
contracts:
  - project.inno-editor-assets

# Authoring metadata. Edit these fields and the text below.
title: Extend asset browsing and presentation
description: Validate asset operations, add commands and declare an icon
  without taking over file transactions.
---
# Extend asset browsing and presentation

The Files panel is part of the Editor presentation and has no public extension surface of its own. An extension changes how one asset type behaves in it through an `AssetEditor`, adds commands through ordinary Editor actions, and declares an icon with `IconAttribute`.

## Validate behavior without moving files yourself

Derive from `AssetEditor` in `Inno.Editor.Assets` and apply `AssetEditorAttribute` with the imported asset type. Every callback receives an `AssetEditorContext`, an immutable source and catalog snapshot for the operation.

| Member | Purpose |
| --- | --- |
| `CanOpen`, `Open` | Open an entry when no more specific typed open action handled it. `CanOpen` returns `false` by default. |
| `ValidateRename` | Accept or reject a move to a normalized source-relative path before the transaction begins. |
| `OnRenamed` | Runs after a move transaction commits, with the old and new paths. |
| `ValidateDelete` | Accept or reject a deletion before the transaction begins. |
| `OnDeleted` | Runs after a deletion transaction commits. |

A validation returns `AssetOperationValidation.valid`, or a diagnostic that describes the rejection.

AssetPipeline owns the source and metadata transaction, including changes that come from outside the Editor. Do not move source, metadata or artifact files from a callback. The `On…` callbacks observe a committed operation; they are not a second transaction.

## Add commands

Use ordinary typed Editor actions and menus for extra commands; see [Register an action and menu](editor-actions.md). Asset entries are `AssetFileEntry` targets.

Create templates remain [the asset creation protocol](asset-drafts.md). Use the shared creation and rename requests for custom assets so undo restores the original persistent ID.

## Declare an icon

Apply `IconAttribute` from `Inno.Editor.Annotations` to a class to select its Editor icon. Pass a built-in ID from `IconIDs`, or a namespaced ID for a registered font glyph. The declaration applies to the exact class only and is omitted from Player script assemblies.

## Related guidance

- [Browse project files](../manual/editor/files.md) describes the panel from the user's side.
- [Add an Inspector drawer](inspectors.md) covers custom asset inspection.
