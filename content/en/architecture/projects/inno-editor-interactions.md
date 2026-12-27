---
# Generated metadata. Maintained by project synchronization tooling.
uid: api.projects.inno-editor-interactions
symbol: project:Inno.Editor.Interactions
title: Inno.Editor.Interactions
kind: project
owners:
- Inno.Editor.Interactions
sourceFingerprint: 1be4ede12a6f3a61203b2abcd5c10694477d57fcc654f7faea9668fae7d19dce
contracts:
- architecture.editor-generations
- manual.identity-and-missing
outdatedFor: 4dcc8b804c29f05e0bc2a0e06cb99d79784f9321e6c9d35737591f72b89620d2

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Presentation-independent actions, menus, selection, drag and drop, history and extension activation.
outdated: false
---
# Inno.Editor.Interactions

Interactions defines the language shared by Editor features: the Editor context, the panel, modal and module base classes, and discovered actions, queries, menus, toolbars, shortcuts, drops, History, documents and scene-view tools. It references Assets and Core contracts, but no presentation framework, Scene feature or panel implementation.

## Start with a task

- [Register an action and menu](../../extending/editor-actions.md).
- [Select targets and move data](../../extending/editor-selection.md).
- [Record undoable changes](../../extending/editor-history.md).
- [Preserve extension state](../../extending/editor-state.md).
- [Understand generation activation](../editor-generations.md).

## Context and extension contracts

`EditorContext` provides the project, the current frame and the shared capabilities an extension uses: `actions`, `queries`, `documents` and `history`. `EditorRuntime` defines the presentation-independent lifecycle of an Editor runtime.

| Contract | Responsibility |
| --- | --- |
| `EditorModule` | A feature shared across panels, started and stopped with its generation. |
| `EditorPanel` | A discovered dockable body whose window and lifecycle belong to the host. |
| `EditorContentPanel` | A script panel whose content uses the active Editor's controls and theme. |
| `EditorModal` | A discovered non-dockable overlay, optionally blocking interaction. |
| `EditorInspector`, `EditorPropertyDrawer` | Discovered Inspector content for a target or a property type. |
| `EditorState` | Neutral values passed to extension capture and restore hooks. |
| `IEditorPanelReloadState` | Additional neutral bytes retained across panel-generation replacement. |

`EditorPanelAttribute`, `EditorModalAttribute` and `EditorModuleAttribute` supply the stable identity. A panel title is presentation text and can change independently. `EditorPanelModes` limits a panel to Edit Mode, Play Mode or both.

The context also owns the project's `editor.ini` document. The presentation stores its dock layout through `presentationLayout` and `SetPresentationLayout`; extensions store named sections. Neither overwrites the other, and saves replace the file atomically. Business preferences belong to the Settings system rather than `editor.ini`.

## Shared interaction model

A feature owns its stable area/action constants. An area describes where interaction occurs; an action describes the semantic operation. Passing an area to `For` or an attribute uses it without a separate registration table. Blank IDs fail and matching is ordinal.

The actual target determines typed action/drop matching. Resolution considers exact area, target-type distance and declared priority. Features use the same resolver through menus, shortcuts and toolbars. They do not introduce an additional command/context service or a marker type solely to identify an area.

## Generation and lifetime contracts

The runtime constructs a candidate extension catalog from one TypeCache snapshot. Identity conflicts and failed construction reject the candidate. Activation, compensation, quarantine and shutdown follow the [shared generation protocol](../editor-generations.md).

Deferred targets, focus, selection and drag data resolve through Core Identity before use. A stale generation is rejected. Temporary domain registration borrows an allocator and returns an owner-thread routing lease; it does not own allocator destruction or copy its object table. Duplicate registration, a wrong thread or registration after retirement fails. Release the route only after restoring its previous selection/owner state successfully.

History stores neutral protocol data and current-generation handlers, not collectible delegates. Documents are owned independently of whether a visible panel currently presents them. Neither transient interactions nor an Undo stack become project layout data.

## Document ownership

`IEditorDocumentService` manages shared authoring drafts, including identity, dirty state, Save/Revert/Close, restoration and provider-generation reconnection. A Shader editor or Inspector presents the draft; the service does not create an extra visible panel.

Both persistent asset ID and normalized source path must remain unique. A clean stale context can retire after provider callbacks. A context with unsaved changes rejects replacement until the user explicitly saves, reverts or closes it. Reconnection must not silently discard the draft.

## Host and Editor script surfaces

Host source uses `Inno.Editor.Interactions`. Selected Editor scripts use `InnoEditor.Interactions`, with only explicitly exported contracts. Router internals, catalog snapshots, host selection coordination and temporary History isolation are not inferred script capabilities.

`IEditorSelectionCoordinator` is a host integration boundary for atomic instance replacement. Ordinary panels select through `EditorInteraction.Select`. `BeginHistoryIsolation` is also host-only: a temporary session borrows an isolated empty branch, then restores the complete previous Undo/Redo/fault state when its scope ends. Isolated entries remain subject to the same memory and disk budgets.

Resolve availability for the calling action client before execution. A running result carries an operation ID; a client can query its status and distinguish a completed action from a cancellation request.

## API reference

Exact overloads, immutable models, protected action/drop hooks and failure contracts are derived from the selected source surface. A declaration's presence does not certify its script projection or a product journey.

[Browse Editor Interaction types](../../api/engine/editor/interactions/index.md).

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
