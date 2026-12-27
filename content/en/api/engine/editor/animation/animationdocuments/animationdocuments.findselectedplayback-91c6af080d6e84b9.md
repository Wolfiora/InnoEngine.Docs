---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.91c6af080d6e84b9887dbbc740257b55adeaf1afc344783275ffee41038122f4
symbol: engine:Inno.Editor.Animation:M:Inno.Editor.Animation.AnimationDocuments.FindSelectedPlayback(Inno.Editor.Interactions.EditorContext,System.Guid,Inno.Editor.Scene.ScenePropertyObservation)
title: AnimationDocuments.FindSelectedPlayback
kind: api
owners:
- Inno.Editor.Animation
apiSurface: source-clr
sourceFingerprint: af03796a0f20d93495d9a0c6cb6d46a981e2c8d27a0e8aeb5a2ae122e00fe149
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The editor workspace supplying the active scenes and selection.

**Parameter `assetID`:** The persistent identity of the open animation.

**Parameter `interest`:** The playback consumer's property projection interest.

## Returns

The latest matching sample, or null while unavailable.
