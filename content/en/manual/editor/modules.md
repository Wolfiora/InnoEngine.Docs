---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: manual.editor.modules
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Interactions
  - Inno.Editor.Assets
  - Inno.Editor.Avalonia

# Authoring metadata. Edit these fields and the text below.
title: Inspect modules and services
description: List the modules and services of the Editor or the runtime, follow their dependencies and edit module configuration.
aliases:
  - modules panel
  - services
---
# Inspect modules and services

The Modules panel lists the modules and services that are registered in the Editor or in the runtime. Use it to check whether a module started, in which order, and what it depends on. The panel is closed by default; open it from the panel menu under Workspace. It docks at the bottom.

## Choose a scope

| Scope | Lists |
| --- | --- |
| Editor | Modules and services of the Editor itself |
| Runtime | Modules and services of the running Play session, or of the edit world when no session is running |

Changing the scope clears the search field.

## Read the list

Rows are grouped under **Modules** and **Services** and sorted by name. Each row shows the display name, the stable identifier, the lifecycle status and the registration source.

**Search modules and services** matches the name, identifier, source, status and type name without regard to case.

While the panel is visible it reads the list at most every 0.5 seconds and rebuilds rows only when the list changed. **Refresh** reads it on the next update.

## Inspect one entry

Select a row. The [Inspector](inspector.md) shows the entry instead of the Scene or asset selection:

| Field | Meaning |
| --- | --- |
| Type | Qualified implementation type |
| Assembly | Assembly that defines the type |
| Source | Where the entry was registered |
| Status | Lifecycle state when the list was read |
| Owner | Scope that owns the entry |
| Start order | Position in the active schedule; a dash when the module is not scheduled |
| Dependencies | Modules this module requires |
| Dependents | Modules that require this module |

Start order, Dependencies and Dependents appear for modules only. Dependencies and dependents are links: selecting one moves the selection to that module and scrolls the list to it. If the Inspector is locked to a module, following a link releases the lock.

## Edit module configuration

A module in the Editor scope whose status is `Started` shows a **Configuration** section with its visible configuration fields. Edits go through the Editor action system, in the same way as other Inspector edits. A field that cannot be read shows "Unavailable" with the reason in its tooltip, and a field without an edit revision is shown as read-only text.

A module can replace this section with its own Inspector or replace one field with a property drawer; see [Customize the Inspector](../../extending/inspectors.md).

Configuration is not shown for services, for modules that are not started, or in the Runtime scope.

## Related tasks

- [Create an Editor module](../../extending/editor-modules.md)
- [Compose module sources and catalog participants](../../extending/module-sources.md)
