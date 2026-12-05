---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.59ffa6991c087d6b6d8a0cecd432aede531b18cee7a900da1614946d77290e00
symbol: engine:Inno.UI:M:Inno.UI.UIInputSnapshot.#ctor(Inno.Input.InputSnapshot,Inno.Core.Mathematics.Vector2,System.Nullable{Inno.Core.Mathematics.Vector2})
title: UIInputSnapshot.Constructor
kind: api
owners:
- Inno.UI
apiSurface: source-clr
sourceFingerprint: 2bc1630c1e20ce0bf24a9d8d87930a0028ef5c4c745053aacfa3efddb5afc063
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `snapshot`:** The immutable frame admitted by the owning viewport, including ordered transitions.

**Parameter `origin`:** The surface origin in source coordinates, subtracted before scaling.

**Parameter `scale`:** Positive finite scale per axis; null selects one surface unit per source unit.

## Exceptions

**Exception `T:System.ArgumentException`:** A mapping value is not finite or a scale is not positive.
