---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6e8e0e9865907b3d3ab54174bf520c9daf2f9064e65452facd0da8cc878cb8c7
symbol: engine:Inno.Editor.ProjectTests:M:Inno.Editor.ProjectTests.PlayTestContext.Input(Inno.Editor.PlayMode.EditorRuntimeInput)
title: PlayTestContext.Input
kind: api
owners:
- Inno.Editor.ProjectTests
apiSurface: source-clr
sourceFingerprint: d596c1852067bf47fef7d2ca0b850c37779544d3a7da544b9043ee4b213ef4e9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `input`:** The event or focus operation. Acquire focus with the current output generation before ordinary input.

## Exceptions

**Exception `T:System.ArgumentNullException`:** `input` is `null`.

**Exception `T:System.InvalidOperationException`:** The preview output is unavailable or stale, the test does not own virtual focus, or the preview scope has ended.
