---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f1a775886b0fdc2d355337164de7b62cb89a083b008117a538dae94b14ca3d83
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.TryFindController(Inno.Animation.AnimationTarget,System.Guid,Inno.Animation.AnimationPlaybackHandle@)
title: AnimationModule.TryFindController
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: 6aa4b6a74ab4876bf5c5d7d89d80652632cc1415cfd5fd5a038acbfa8c9ad8cf
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The current runtime destination.

**Parameter `assetID`:** Persistent identity of the authored asset.

**Parameter `handle`:** Receives the matching generation-checked handle.

## Returns

True for a unique live match. Multiple instances require explicit selection by handle.
