---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3066051d761a719938d1824cabba268b546a7c99aca9c6d5abe61d9497535b63
symbol: scripting:Inno.UI:M:InnoEngine.UI.UIInputSnapshot.#ctor(InnoEngine.Input.InputSnapshot,InnoEngine.Mathematics.Vector2,System.Nullable{InnoEngine.Mathematics.Vector2})
title: UIInputSnapshot.Constructor
kind: api
owners:
- Inno.UI
apiSurface: editor-script
sourceFingerprint: f8a8001afe6d0fa6e40b0d7a26347348f7045c402cb2a94999d1430c8ce7fbc7
apiScope: Runtime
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
