---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.699c7db39c2a712e7c127412fa770073160373048aa3d2d81a771298bae0c83d
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModal.Prepare(Inno.Editor.Interactions.EditorContext,System.Numerics.Vector2)
title: EditorModal.Prepare
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 485dc0fdd8b73692ff9bf24e7d962e0e8f72454f96ed5c9201dd5cf4d46474e9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The owner-thread editor context for this frame.

**Parameter `availableContentSize`:** The bounded content area in current presentation coordinates, already scaled.

## Returns

The required content size, or null for an explicitly sized window.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The context is null.

**Exception `T:System.ArgumentOutOfRangeException`:** The available extent is not finite and positive.
