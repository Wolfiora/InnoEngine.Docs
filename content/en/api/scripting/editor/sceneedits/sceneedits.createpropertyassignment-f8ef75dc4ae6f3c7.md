---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f8ef75dc4ae6f3c7175a4871a9adefa5412276c16959210342fcae965ab40c24
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneEdits.CreatePropertyAssignment(InnoEngine.Scene.EngineObject,System.String,System.Object,System.String)
title: SceneEdits.CreatePropertyAssignment
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: f83febf1b615b49b17126963e54669fae79a6508bd4dac6fc09096dfa58e18c8
apiScope: Editor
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

Caller-owned neutral arguments for `F:InnoEditor.Scene.SceneActionIDs.C_SET_PROPERTY`.

## Remarks

Invoke on the scene owner thread. Read-only or hidden properties, incompatible values and cross-scene references are rejected. Execution resolves the target and validates these contracts again before applying the value through ordinary scene history.
