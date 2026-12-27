---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8df495b9cc4310592040d36deb50a9191eda8162dcd5047a2817e3c0d03747f0
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.OpenPropertyDrawer(System.Type,Inno.Editor.Interactions.EditorInspectorTarget,System.String,System.String,System.Action{System.String},System.Func{System.Boolean})
title: IEditorInteractionHost.OpenPropertyDrawer
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: cf34b576227d4136d31f986b42c8acc89dc074b9add91068cab3c9dc08576fc5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targetType`:** The resolved declaration for registration lookup.

**Parameter `target`:** The selected target's neutral identity.

**Parameter `property`:** The exact serialized property name.

**Parameter `valueJson`:** The captured field value.

**Parameter `setValue`:** Submits edited JSON to the owning feature.

**Parameter `isCurrent`:** Checks whether the visible interval can still act on the target.

## Returns

The active field, or null for the standard field.
