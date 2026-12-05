---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-graph-imgui-tests
symbol: project:Inno.Editor.Graph.ImGui.Tests
title: Inno.Editor.Graph.ImGui.Tests
kind: project
owners:
- Inno.Editor.Graph.ImGui.Tests
sourceFingerprint: d609df243c0ebf28afb1352978f7d6c166ee9b13997aa6612d1358f777b31785
contracts: []
outdatedFor: 170de747fff646f79dbab59ea14309d0e1cd1218d58a98b56837da88a6c11f1d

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

[Browse the pinned graph canvas owner](https://github.com/Wolfiora/InnoEngine/tree/baed28a5cf8aa268df22d254c314f3ec86a8eb2f/tests/composition/editor/presentation/Inno.Editor.Graph.ImGui.Tests).
