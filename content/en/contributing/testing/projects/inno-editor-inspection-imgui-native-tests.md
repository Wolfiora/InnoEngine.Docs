---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-inspection-imgui-native-tests
symbol: project:Inno.Editor.Inspection.ImGui.Native.Tests
title: Inno.Editor.Inspection.ImGui.Native.Tests
kind: project
owners:
- Inno.Editor.Inspection.ImGui.Native.Tests
sourceFingerprint: 39bdb6eac225071358db3b316265709b9a83293f49880e6481158c309c91f1ea
contracts: []
outdatedFor: e1f1102c12f0bd1fb1a0ef6c75b810727bcaef225b6242d0982f72162f06081d

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Verify predicate-selected peers and rejection of real ambiguity.
outdated: false
---
# Inno.Editor.Inspection.ImGui.Native.Tests

`Inno.Editor.Inspection.ImGui.Native.Tests` owns the behavior described below. Use this guide to find relevant assertions and their environment; the scenario list is not a current passing result.

## Behavior covered

`ConditionalInspectionTests` covers predicate-based drawer selection, ambiguous matches and property availability. [InspectionPipelineTests](https://github.com/Wolfiora/InnoEngine/blob/04bce4783d15b698e81136b2e6ba48edb239e0fc/tests/editor/presentation/Inno.Editor.Inspection.ImGui.Native.Tests/InspectionPipelineTests.cs) exercises the native ImGui context: nested controls submit a proposed value, disabled scopes remain balanced after a child failure, and a failed panel still ends its window.

## Environment and execution

The suite declares the `native` layer and the `editor` native product. Use the selected target and Editor deployment when running the inspection pipeline tests.

Generate and inspect [one validation plan](../../validate-change.md), then execute that plan with its evaluated target, product and output properties. A focused test filter helps diagnosis; it does not replace required owner evidence. [The pinned project file](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/editor/presentation/Inno.Editor.Inspection.ImGui.Native.Tests/Inno.Editor.Inspection.ImGui.Native.Tests.csproj) contains the actual references and metadata.

## Scenario reference

Representative entry points are checked against the pinned source. The linked files retain all assertions and parameterized cases.

### Conditional Inspection

[Read the complete assertions](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/editor/presentation/Inno.Editor.Inspection.ImGui.Native.Tests/ConditionalInspectionTests.cs). Representative entry points:

- `ConditionalInspectorPeersResolveByPredicateAndRejectActualAmbiguity`

## Extend safely

Follow [suite maintenance](../../validate-change.md#extend-a-suite-safely). Fixtures own their own sessions, temporary files and processes. Preserve thread, release and failure ordering; do not remove another owner’s lock or widen production visibility.
