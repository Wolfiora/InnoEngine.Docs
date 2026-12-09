---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-playmode-native-tests
symbol: project:Inno.Editor.PlayMode.Native.Tests
title: Inno.Editor.PlayMode.Native.Tests
kind: project
owners:
- Inno.Editor.PlayMode.Native.Tests
sourceFingerprint: 39bdb6eac225071358db3b316265709b9a83293f49880e6481158c309c91f1ea
contracts: []
outdatedFor: f913f375bc950f40064015be0d7ef66cd74b7e028860d2f332356ed9ed8b4c8d

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Verify compilation transitions, captured game input and retained diagnostics.
outdated: false
---
# Inno.Editor.PlayMode.Native.Tests

`Inno.Editor.PlayMode.Native.Tests` owns the behavior described below. Use this guide to find relevant assertions and their environment; the scenario list is not a current passing result.

## Behavior covered

Play entry waits for compilation and can be canceled before scripts are ready. Failure returns to Edit without replacing scenes; pending stop retains history and blocks a new generation until work drains. Exit restores editing history.

For viewport input routing, pointer bounds and release on window exit, use the [Editor Application tests](inno-editor-application-tests.md).

Clear-on-Play and manual history clear preserve current diagnostics until their causes resolve. Completed sessions retain every runtime severity; failed entry keeps preparation diagnostics because simulation never started.

Play mode lifecycle tests use the shared `Inno.Testing.Editor.Native` fixture.

## Environment and execution

The project declares the `native` layer. Prepare the selected Editor native product and deployment through the plan. This owner declares successful results non-reusable across runs. Disable automatic imgui.ini output; persistence scenarios own temporary state rather than writing into compilation output.

Generate and inspect [one validation plan](../../validate-change.md), then execute that plan with its evaluated target, product and output properties. A focused test filter helps diagnosis; it does not replace required owner evidence. [The pinned project file](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/editor/features/Inno.Editor.PlayMode.Native.Tests/Inno.Editor.PlayMode.Native.Tests.csproj) contains the actual references and metadata.

## Scenario reference

Representative entry points are checked against the pinned source. The linked files retain all assertions and parameterized cases.

### Editor Play Mode

[Read the complete assertions](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/editor/features/Inno.Editor.PlayMode.Native.Tests/EditorPlayModeTests.cs). Representative entry points:

- `EntryWaitsForCompilationAndExitRestoresEditingHistory`
- `PendingStopRetainsHistoryAndBlocksNewGenerationUntilWorkDrains`
- `CompilationFailureReturnsToEditWithoutReplacingScenes`
- `EnteringPlayCanBeCancelledBeforeScriptsBecomeReady`

### Play Mode Log Retention

[Read the complete assertions](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/editor/features/Inno.Editor.PlayMode.Native.Tests/PlayModeLogRetentionTests.cs). Representative entry points:

- `ClearOnPlayRemovesOldLogsButRetainsCurrentDiagnostics`
- `ManualClearRemovesHistoryButKeepsCurrentIssuesUntilResolved`
- `CompletedPlaySessionRetainsEveryRuntimeSeverity`
- `FailedEntryRetainsPreparationDiagnosticsBecauseSimulationNeverStarted`

## Extend safely

Follow [suite maintenance](../../validate-change.md#extend-a-suite-safely). Fixtures own their own sessions, temporary files and processes. Preserve thread, release and failure ordering; do not remove another owner’s lock or widen production visibility.
