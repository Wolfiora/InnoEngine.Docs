---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e557747db4a460234b677de5eff79ec6b277e984ca35cf377d1a7a6923f8dc6f
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.TrySetSelection(System.Collections.Generic.IReadOnlyList{Inno.Editor.Interactions.EditorObjectReference},System.Nullable{Inno.Editor.Interactions.EditorObjectReference})
title: IEditorInteractionHost.TrySetSelection
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 6c10daec93c046b51e4391ae1e58acca4a03f1df21501c4d91b63deb78d8d3a8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `references`:** The targets in selection order.

**Parameter `anchor`:** The range anchor, or null to use the first target.

## Returns

False if any reference retired; the existing selection is unchanged in that case.
