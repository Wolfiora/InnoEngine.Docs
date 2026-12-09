---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e0cd057880f3d2a3e410c74d70526691c3bafb5510d87c5e48207786b42c8c45
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModalExtension.TryPrepare(Inno.Editor.Interactions.EditorContext,Inno.Editor.Interactions.EditorModalExtension.Presentation,System.Numerics.Vector2,System.Nullable{System.Numerics.Vector2}@)
title: EditorModalExtension.TryPrepare
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: d4a54747945bdcb74f8ebcef6aa6f0130bba5ef611de8c9ff071679fba0435ee
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The active owner-thread context.

**Parameter `presentation`:** The window policy already captured for this presentation attempt.

**Parameter `availableContentSize`:** The bounded content size in current presentation coordinates.

**Parameter `contentSize`:** The measured extent, or null for explicit sizing or failed preparation.

## Returns

True when preparation succeeded; false when this extension is quarantined.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The context is null.
