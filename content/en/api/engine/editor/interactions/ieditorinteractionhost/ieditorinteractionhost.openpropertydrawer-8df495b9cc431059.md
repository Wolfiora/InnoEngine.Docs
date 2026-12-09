---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8df495b9cc4310592040d36deb50a9191eda8162dcd5047a2817e3c0d03747f0
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.OpenPropertyDrawer(System.Type,Inno.Editor.Interactions.EditorInspectorTarget,System.String,System.String,System.Action{System.String},System.Func{System.Boolean})
title: IEditorInteractionHost.OpenPropertyDrawer
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: ab6b195a621d391a44eeaf8eb52bfef770ca54c95944e2dcacada1b4454bd03f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targetType`:** The resolved live type for registration lookup.

**Parameter `target`:** The selected target's neutral identity.

**Parameter `property`:** The exact serialized property name.

**Parameter `valueJson`:** The captured field value.

**Parameter `setValue`:** Submits edited JSON to the owning feature.

**Parameter `isCurrent`:** Checks whether the visible interval can still act on the target.

## Returns

The active field, or null for the standard field.
