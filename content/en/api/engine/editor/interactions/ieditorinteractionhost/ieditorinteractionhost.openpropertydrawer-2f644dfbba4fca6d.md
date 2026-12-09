---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2f644dfbba4fca6dcda0b8dbfcaf5b17fd78df90b8b45225d79fed359234c733
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.OpenPropertyDrawer(Inno.Editor.Interactions.EditorObjectReference,System.String,System.String)
title: IEditorInteractionHost.OpenPropertyDrawer
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: f1f7973f74f4fda8da91c982517cfa67e13b0282b6a7dd54769e08c4bd5133a3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The exact target reference captured by the Inspector.

**Parameter `property`:** The serialized property key.

**Parameter `valueJson`:** The captured property value in the shared Editor value format.

## Returns

The visible interval's controls, or null when no applicable drawer is active.

## Remarks

The presentation owns closing the returned content when it stops displaying the field.
