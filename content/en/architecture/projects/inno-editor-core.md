---
# Generated metadata. Maintained by project synchronization tooling.
uid: api.projects.inno-editor-core
symbol: project:Inno.Editor.Core
title: Inno.Editor.Core
kind: project
owners:
- Inno.Editor.Core
sourceFingerprint: 310be35535edf798517f9db1dae7a81e6b534a8026aeb1bf8f95795e05940e50
contracts:
- architecture.editor-generations
- architecture.ownership
outdatedFor: a861d1c012c6ed90b78738b4d7fc5c910a6bbd2cadd9ee1fa8acec60e103c6b9

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Presentation-independent Editor frame, statistic, code-editing, timeline and reload coordination contracts.
outdated: false
---
# Inno.Editor.Core

Editor Core holds the small value and coordination contracts that every Editor layer can share. It references no presentation framework, Assets, Scene or feature project. The Editor context and the panel, modal and module base classes belong to [Inno.Editor.Interactions](inno-editor-interactions.md).

## Start with a task

- [Add an Editor panel](../../extending/editor-panels.md).
- [Create an Editor module](../../extending/editor-modules.md).
- [Publish frame statistics](../../manual/editor/statistics.md).
- [Understand generation changes](../editor-generations.md).

## Frame and statistics

`EditorFrame` describes one immutable Editor frame: `deltaTime` and `totalTime` in seconds, and `isFocused`, which reports whether an Editor viewport owns application focus.

`EditorStatistic` describes one presentation-ready statistic. `EditorStatisticID` and `EditorStatisticGroupID` identify the item and its group. A statistic does not retain the provider's instance or type.

`EditorKeyboardPolicy` carries the keyboard conventions selected by the Editor product composition. It is immutable.

## Code editing

The code-editing contracts let an extension supply language analysis for an open text document without referencing the text control.

| Contract | Responsibility |
| --- | --- |
| `EditorTextSnapshot` | Detached text and edit state for one revision of an open document. |
| `IEditorTextLanguage` | Immediate, synchronous analysis on the owner thread. |
| `IEditorTextSemanticLanguage` | Asynchronous, position-aware analysis of a detached draft. |
| `IEditorTextLanguageProvider` | Tracking of external analysis inputs shared by both capabilities. |
| `EditorTextAnalysis` | The result: `EditorTextSpan`, `EditorTextDiagnostic`, `EditorTextSymbol` and `EditorTextCompletion` values. |

The snapshot's `languageID` selects the provider. An empty or unregistered identifier selects plain text. Analysis results must not carry references to compiler or extension instances. A language can implement the synchronous interface, the semantic interface or both; until semantic analysis arrives, the Editor shows the synchronous output, or the source without highlighting.

## Lifecycle and failure contracts

`EditorReloadCoordinator` coordinates weakly registered feature migrations around an atomic assembly reload session. A feature implements `IEditorReloadParticipant` to contribute its live state, and `IEditorReloadGuard` to report whether it has released the state a generation change requires. `IEditorAuthoringProjection` projects detached authoring contributions into a host-owned registry.

See [generation changes](../editor-generations.md) for fault and quarantine boundaries.

## Other shared values

- `EditorTypeSpecificity` ranks assignable extension targets by class ancestry, with interface registrations one step away.
- `EditorTimelineKey` identifies a key on an Editor timeline by a stable identity and a zero-based frame, with an optional displayed span.
- `EditorDisplayNames` formats readable labels without a UI session.

## Host and script surfaces

The text snapshot, analysis, range, span, style, symbol, diagnostic, completion and edit types are exported to Editor scripts. The reference below describes evaluated CLR source declarations. Script projection is separately validated and must not be inferred by renaming a namespace.

## API reference

The bound source reference covers public and relevant protected contracts. Its type pages retain exact overloads and source XML; tasks explain the owning workflow.

[Browse Editor Core types](../../api/engine/editor/core/index.md).

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
