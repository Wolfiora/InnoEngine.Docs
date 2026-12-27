---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: extending.graph-canvas
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Graph
  - Inno.Editor.Avalonia
contracts:
  - project.inno-editor-graph

# Authoring metadata. Edit these fields and the text below.
title: Present a state graph
description: Show states and transitions on the shared node canvas while your
  feature keeps the document and History.
---
# Present a state graph

`AvaloniaStateGraph` in `Inno.Editor.Avalonia` displays a state machine on the Editor's shared node canvas. It presents snapshots and reports what the user did. Your feature owns the document, validates each edit and records History; see [Edit a graph document](graph-documents.md).

The general node canvas behind it is internal to the presentation. A host extension uses the state graph; it does not draw nodes or curves itself.

## Present a snapshot

Create one `AvaloniaStateGraph` and call `Present` with the current nodes and edges whenever the document changes.

| Type | Values |
| --- | --- |
| `AvaloniaStateGraphNode` | `id`, `title`, `position` (top-left corner in graph coordinates), `isDefault` (marks the entry state) and an optional packed ARGB `color`. |
| `AvaloniaStateGraphEdge` | `id`, `from` and `to`, a directed transition between two states. |

Node and edge IDs must be unique and non-empty, and every edge endpoint must be one of the supplied nodes. `Present` does not change the viewport, and selections that still exist survive it.

## Mount the canvas

`GetView<TView>()` returns the mountable canvas, for example as Avalonia's `Control`. It returns the same canvas for the graph's lifetime. Mount it in only one parent at a time. A type the canvas does not match throws `InvalidOperationException`.

## Commit edits in your document

The canvas reports intent and never edits your data.

| Member | When it fires | What you do |
| --- | --- | --- |
| `moveNodes` | A node drag completes, with the affected IDs and new graph-space positions. | Return `true` to keep the drag preview until the next snapshot, or `false` to restore the displayed positions. |
| `transitionRequested` | A connection gesture completes, with the source and destination node IDs. | Validate and add the transition in the document. |
| `nodeOpened` | The user double-clicks a node. | Open the state. |
| `selectionChanged` | The node or edge selection changes. | Read `selectedNodes` and `selectedEdge`. |

If the document later rejects a move you accepted, call `RejectMove` to restore the snapshot positions. Set `canEdit` to `false` to remove the movement and connection gestures, for example during Play Mode.

`SelectState` selects one node, or clears the selection for an empty ID. `FrameAll` fits the graph in the viewport.

## Highlight playback

`SetPlayback(state, destination, transition, progress)` highlights the current state and an active transition without replacing nodes, selections or the viewport. Pass an empty ID for `destination` and `transition` when no transition is active, and for `state` to clear the highlight. `progress` is the normalized position along the transition.

## Related guidance

- [Edit a graph document](graph-documents.md) covers persistent IDs, atomic edits and History.
- [Add an Editor panel](editor-panels.md) covers hosting the canvas in a panel.
