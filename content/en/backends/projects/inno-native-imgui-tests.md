---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: project.inno-native-imgui-tests
kind: project

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Native.ImGui.Tests

# Authoring metadata. Edit these fields and the text below.
title: ImGui deployment and ABI tests
description: Verify native layouts, context lifetime and selected symbol loading.
---
# ImGui deployment and ABI tests

`Inno.Native.ImGui.Tests` checks the engine's ImGui deployment boundary. It retains real native correctness evidence without documenting third-party binding members as engine APIs.

## Behavior covered

- `ExplicitManagedLayoutsMatchNativeHeaders` checks the explicitly declared managed layouts against the native header contracts.
- `CreateAndDestroyContextShouldSucceed` exercises an actual native context lifetime.
- `TextDisabledUsesTheLoadedCimguiSymbol` verifies dispatch through the loaded native symbol.

## Required product and execution

The suite requests the `editor` native product for the same target and configuration as its formal build. Use [the validation plan](../../contributing/validate-change.md#native-and-process-requirements); the selected deployment index is authoritative. A DLL from another output or cache cannot fill a missing deployment.

Fixtures release their own contexts and preserve thread and failure cleanup. These checks do not certify full Editor layout, user interaction or device behavior; those remain with their relevant presentation and product owners.

[Browse the pinned assertions](https://github.com/Wolfiora/InnoEngine/tree/7eeefaf1c3fa432b2151f48c98f118f910f2b554/tests/backends/ImGui/native/Inno.Native.ImGui.Tests) and [engine integration boundary](inno-native-imgui.md).
