---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: project.inno-native-imguizmo-tests
kind: project

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Native.ImGuizmo.Tests

# Authoring metadata. Edit these fields and the text below.
title: ImGuizmo loading and borrowed-state tests
description: Verify loading, owned style retirement and parent-state restoration.
---
# ImGuizmo loading and borrowed-state tests

`Inno.Native.ImGuizmo.Tests` validates the engine's integration lifetime rather than publishing a generated native API manual.

`InitShouldLoad` checks actual loading. `OwnedStyleCanRetireWithoutReleasingTheGlobalBorrow` distinguishes an owned style from borrowed global state. `IntegerScopeAndSingleStringIdRestoreTheirParentState` preserves the parent state after scoped selection.

## Required product and execution

The suite requests the `editor` native product for the selected target and configuration. [The unified plan](../../contributing/validate-change.md#native-and-process-requirements) prepares its deployed closure; missing deployment fails instead of searching neighboring outputs for a library.

Keep owned and borrowed state distinct during cleanup, including failure paths. Native smoke tests do not replace gizmo interaction, camera, scene or Editor product acceptance.

[Browse the pinned assertions](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/backends/ImGui/native/Inno.Native.ImGuizmo.Tests/ImGuizmoInitTests.cs) and [engine integration boundary](inno-native-imguizmo.md).
