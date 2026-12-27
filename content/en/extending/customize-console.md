---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: extending.console-style
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Diagnostics
  - Inno.Editor.Avalonia
contracts:
  - architecture.ownership
  - manual.editor.console

# Authoring metadata. Edit these fields and the text below.
title: Customize Console presentation
description: Locate Console-specific styles and preserve the panel's behavior and lifecycle.
---
# Customize Console presentation

The Console view belongs to `Inno.Editor.Avalonia`, under `Panels/Console`. Its level colors are the `EditorConsoleInfoBrush` and `EditorConsoleWarningBrush` theme resources; errors use the shared `EditorErrorBrush`. History, grouping and the Clear-on-Play policy belong to `Inno.Editor.Diagnostics`. None of these values is a script API or a serialized contract.

## Locate the actual owner

Inspect the Console view before changing a shared theme resource. The Editor theme expresses reusable base colors; Console policy belongs to the Console.

Distinguish a color adjustment from changes to layout, input, selection, or the rendering lifecycle. Those changes carry different behavioral obligations even when they occur in the same panel.

## Preserve the interaction model

- Keep logs distinct from current diagnostics.
- Keep filtering, Collapse, expanded details, and copy operations consistent.
- Follow new entries only when the reader is already at the bottom.
- Preserve the single scrolling entry region.
- Do not persist transient log content or selection state as project data.

Read [logs and diagnostics](../manual/editor/console.md) for user-visible behavior.

## Respect host-driven lifetime

The host creates and drives the panel, and creates the Console view for each visible interval. The panel is not an entry point for another extension. A failure is handled through the existing quarantine and retirement behavior; it must not leave subscriptions or borrowed references behind.

Entry identities distinguish log and diagnostic sources and preserve the complete sequence identity. Do not replace that identity with a shortened hash that can alias different entries.

## Verify the changed behavior

Use the engine's validation planner to select the owning checks. Verify the actual appearance and any interaction you changed. A local style edit does not, by itself, establish that script export, every build tool, or scale benchmarks changed; broader checks need a real dependency or behavioral reason.
