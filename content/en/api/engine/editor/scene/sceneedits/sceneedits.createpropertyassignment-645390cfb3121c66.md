---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.645390cfb3121c667e215c82701630cc12a0c7cd07d34a9d8211cff9dc1019cd
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.CreatePropertyAssignment(Inno.Scene.EngineObject,System.String,System.Object,System.String)
title: SceneEdits.CreatePropertyAssignment
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 5a609c3366ca5464fda35902f5cf88394a920b5391e63e1bc5aec2a735eb6e00
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** Borrowed current scene object whose metadata and references define the property contract.

**Parameter `propertyName`:** Exact persistent property key, never a reflected path or method name.

**Parameter `value`:** Proposed value assignable to the current declared property type, including null when permitted.

**Parameter `componentName`:** Optional public scalar component or Euler axis; null assigns the complete value.

## Returns

Caller-owned neutral arguments for `F:Inno.Editor.Scene.SceneActionIDs.SET_PROPERTY`.

## Remarks

Invoke on the scene owner thread. Read-only or hidden properties, incompatible values and cross-scene references are rejected. Execution resolves the target and validates these contracts again before applying the value through ordinary scene history.
