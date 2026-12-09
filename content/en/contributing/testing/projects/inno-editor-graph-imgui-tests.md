---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-graph-imgui-tests
symbol: project:Inno.Editor.Graph.ImGui.Tests
title: Inno.Editor.Graph.ImGui.Tests
kind: project
owners:
- Inno.Editor.Graph.ImGui.Tests
sourceFingerprint: 39bdb6eac225071358db3b316265709b9a83293f49880e6481158c309c91f1ea
contracts: []
outdatedFor: 42e9fc45522b7eb6b089bbb4d7e7919b82e6e3f0f44505696051e0ade4c950da

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Verify graph canvas projection, hit testing, selection, navigation and port geometry.
outdated: false
---
# Inno.Editor.Graph.ImGui.Tests

`Inno.Editor.Graph.ImGui.Tests` owns graph canvas behavior that requires the actual Graph ImGui implementation. Managed document history and Missing recovery remain in [Graph transaction tests](inno-editor-graph-tests.md), which stay independent of this presentation dependency.

## Behavior covered

Graph canvas fixtures cover projection, hit testing, marquee selection, navigation and port geometry.

[ShiftBoxSelectionKeepsTheExistingSelectionAndAddsIntersectingNodes](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/editor/presentation/Inno.Editor.Graph.ImGui.Tests/GraphCanvasPointerTests.cs) is a source entry point for this suite.

## Environment and execution

Inspect [the actual plan](../../validate-change.md) rather than interpreting a layer label as proof of native independence. Test filtering cannot remove a build dependency.

[Browse the pinned graph canvas owner](https://github.com/Wolfiora/InnoEngine/tree/04bce4783d15b698e81136b2e6ba48edb239e0fc/tests/editor/presentation/Inno.Editor.Graph.ImGui.Tests).
