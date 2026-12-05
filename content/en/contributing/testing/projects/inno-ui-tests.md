---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: project.inno-ui-tests
kind: project

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.UI.Tests

# Authoring metadata. Edit these fields and the text below.
title: UI frame-context tests
description: Backend-neutral UI runtime input and script-facade binding without native preparation.
---
# UI frame-context tests

`Inno.UI.Tests` verifies the neutral `UIRuntime` frame boundary through a replaceable backend. This domain suite does not reference RmlUi or require a window, GPU or native deployment.

## Behavior covered

`UIRuntimeTests.FrameScopeCapturesInputAndBindsTheScriptFacade` checks that the frame scope captures input and supplies the UI script facade with the appropriate context. The fixture releases its runtime and borrowed boundaries at the end of the scenario.

RmlUi importing, fonts, DOM, Context and native lifetime assertions belong to the separate `Inno.Adapter.UI.RmlUi.Native.Tests` backend suite. This managed test does not certify those capabilities.

## Run and maintain

Use [the shared validation workflow](../../validate-change.md) for an actual change. A focused diagnostic can run directly from the engine root:

```powershell
dotnet test tests/services/ui/Inno.UI.Tests/Inno.UI.Tests.csproj --configuration Debug --disable-build-servers -m:1 -nodeReuse:false
```

The xUnit entry is test infrastructure, not a public product or protected extension contract. Preserve the neutral backend boundary when extending the scenario.

[Read the assertions and project references](https://github.com/Wolfiora/InnoEngine/tree/04bce4783d15b698e81136b2e6ba48edb239e0fc/tests/services/ui/Inno.UI.Tests).
