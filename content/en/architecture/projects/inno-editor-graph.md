---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-graph
symbol: project:Inno.Editor.Graph
title: Inno.Editor.Graph
kind: project
owners:
- Inno.Editor.Graph
sourceFingerprint: 0bce71285cd589aa062bfe2e096926d82d32ddee808c7f3928191e800c492214
contracts: []
outdatedFor: 6092ff00aad52020e29cc21a1faffb9213d9680217df58596585a0649dd80aa9

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Neutral graph editing sessions, weak controllers, canvas interaction state and recoverable History.
outdated: false
---
# Inno.Editor.Graph

Neutral graph editing sessions, weak controllers, canvas interaction state and recoverable History.

Read the linked task or ownership explanation before using the exact API below.

## Begin with document identity

[Edit a graph document](../../extending/graph-documents.md) explains persistent IDs, the 128-document bound, controller invalidation, atomic edits, gesture History and Missing/reload recovery. This layer has no Shader or presentation semantics.

GraphEditorModule owns sessions through a resource collection and indexes them using its allocator and persistent document IDs. GraphDocumentController carries a weak identity; it cannot keep a session alive or operate on a later reopened generation. GraphCanvasState is transient presentation state, with frozen selection snapshots rather than exposed mutable sets.

## Keep history neutral

Before/after graph data is encoded as bytes through EditorInteractions.history. Types, node instances, GPU objects and delegates do not enter History. Paste remapping is synchronous and part of the same atomic edit; a failing callback rolls back the whole change.

Reload uses the common reference-recovery transaction and validates complete graph data before publication. Rollback restores revision, dirty state and availability. The editable GraphDocument is not an immutable runtime snapshot; callbacks and compiled outputs need independent copies.

## Source boundary

[The source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/editor/framework/Inno.Editor.Graph/Inno.Editor.Graph.csproj) defines the selected host declarations. Script projection and platform execution require their separate evidence.

## API reference

[Types and exact member contracts](../../api/engine/editor/graph/index.md) preserve captured declarations and source XML.

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
