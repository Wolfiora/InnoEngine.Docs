---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ed140a6c96d199fcbd93eb907bf5d011772a344ca572a13788731b73ac011b0e
symbol: engine:Inno.Editor.Animation:M:Inno.Editor.Animation.AnimationDocuments.FindSelectedPlayer(Inno.Editor.Interactions.EditorContext,System.Guid)
title: AnimationDocuments.FindSelectedPlayer
kind: api
owners:
- Inno.Editor.Animation
apiSurface: source-clr
sourceFingerprint: 31b918ff6039806c81003df7a8be81b5ec2cc778f446dccf4ba34aa4f996d0b2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The editor workspace supplying the active scenes and selection.

**Parameter `assetID`:** The persistent identity of the open animation.

## Returns

The live controller only for the duration of the current editor update, or null if none is selected.
