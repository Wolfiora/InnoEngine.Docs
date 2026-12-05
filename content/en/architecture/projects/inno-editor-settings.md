---
# Generated metadata. Maintained by project synchronization tooling.
uid: api.projects.inno-editor-settings
symbol: project:Inno.Editor.Settings
title: Inno.Editor.Settings
kind: project
owners:
- Inno.Editor.Settings
sourceFingerprint: 9d1a4f57194d5a104bf3a226649b3958d1f1cc9742278118278304663f71a4bc
contracts:
- architecture.editor-generations
- architecture.ownership
outdatedFor: 8f7c0c6bb8fce628d6f45b8b1d9dfc527763ec78f89ff7cdf0621c8b2c84d7a0

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Editor preferences and Project setting drawers share a frontend while preserving separate persistence owners.
outdated: false
---
# Inno.Editor.Settings

This project provides Editor preference definitions and optional Editor presentations of strongly typed Project settings. The Settings frontend also exposes host-owned Build defaults. Sharing a window, search tree and Apply button does not combine three documents into one atomic transaction.

## Choose the correct settings owner

| Scope | Definition and persistence | Product availability |
| --- | --- | --- |
| `Editor/...` | `EditorSetting` and `EditorSettingObject`; `Settings.Editor.inno` | Editor only; no plugin default contributions. |
| `Project/...` | Runtime setting definition with optional `ProjectSettingEditor<TSetting>`; `Settings.Project.inno` | Runtime/plugin-readable and included where the product requires it. |
| `Build/...` | Host-owned typed Build settings; `Settings.Build.inno` | Team authoring/build defaults; not a Player or plugin runtime protocol. |

All three use Inno Serialization and the shared document-store mechanics for current-format validation, capture/restore and atomic file writes. Their stores and lifetimes remain distinct. The Settings frontend coordinates dirty scopes in one in-process History transaction with rollback; it does not promise a crash-atomic multi-file commit.

## Define an Editor preference

An `EditorSettingPath` is `Editor` or starts with `Editor/`. The entire path is the registration identity, read address and serialization property key. A definition without an overridden `OnDraw` describes a page; one with a draw override describes a field.

`EditorSettingObject` offers controlled Boolean, integer, floating-point, string and array access. It cannot retain `Type`, delegates, runtime objects or GPU resources. Read through `EditorSettings.Get(path)` and edit the isolated returned value. `Apply(values, resets)` is the mutation boundary that writes atomically through Serialization and records Editor History. Subscribe to `changed` for an Editor-only consumer, and release that subscription with its owner.

The Console's Clear-on-Play preference has one identity: `Editor/Diagnostics/Console/Clear on Play`, defaulting to true. Apply, Undo and Redo update the effective backend policy; the panel does not maintain another toolbar/layout copy.

## Present a Project setting

Project runtime definitions belong to Core Settings. A drawer derives from `ProjectSettingEditor<TSetting>` and declares a `ProjectSettingPath` for placement. The catalog reads the protocol identity from `TSetting`'s `ProjectSettingDefinitionAttribute`; a drawer does not repeat a separate editable `settingID`.

The drawer edits an isolated staging copy for the current generation. Apply compares it against the composed Host + Plugin baseline. A protocol with a composer writes semantic delta; one without a composer writes a complete replacement. Reset removes the project's contribution and recomposes the baseline. Returning to the baseline removes the override instead of retaining an empty record.

One setting protocol can have multiple placements when their `TSetting` is identical. They share the staging object, dirty state, reset, apply and history transaction. Each placement path remains globally unique. Split the interface into coherent sections without fragmenting the runtime protocol solely for layout.

## Identity and use contracts

Project settings retain their `ProjectSettingID` and stable type identity. Their UI path controls placement. The built-in Project ID drawer accepts a portable lowercase namespace. Project-owned layer/tag/sorting definitions store local keys and resolve as `projectID.name`; game/plugin export identity reads the same Project ID. Build defaults and export drafts do not introduce another editable identity.

Candidate settings/drawers are constructed under TypeRegistry ownership and validated before publication. Conflicts compensate newly created instances. Retirement errors aggregate and fault the generation; diagnostics do not stand in for cleanup. Definition collections do not expose mutable internal arrays.

Do not statically retain generation-specific setting objects or subscribe without an owner. Changing a path requires migrating its current callers/data in the approved change rather than retaining an indefinite alias. Export dialogs borrow copied Build defaults as temporary drafts, not another persisted store.

Dispatch `settings/apply-editor` for an Editor preference and `settings/apply-project` for project settings. The owning action records the result in shared history.

## API reference

The source reference covers definitions, paths, staging objects, editor stores and Project drawer contracts. Script-facing namespaces and erasure/export rules are checked independently from the CLR surface.

[Browse Settings types](../../api/engine/editor/settings/index.md).

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
