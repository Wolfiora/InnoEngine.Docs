---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.320e6a1cbd47111e4982ae94f294d425e6d41d393dcea4cc7b020851e37d3a11
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.CopyComponentValuesAsync(Inno.Editor.Scene.SceneObjectSnapshot,System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.SceneObjectSnapshot},System.Threading.CancellationToken)
title: SceneEdits.CopyComponentValuesAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: c92922e237c62ead2bfe45a851b29c80da309c5f6b25587d814ffe0ccaad4c8d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `source`:** The component whose values are copied.

**Parameter `destinations`:** The editable components that receive the values.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The outcome and the number of destinations whose values changed.
