---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.201e2422178f52502a6539f572167eee8b8330070cd20756f05c52b1b74b1c29
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.Play(Inno.Animation.AnimationClipAsset,Inno.Animation.AnimationTarget)
title: AnimationModule.Play
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: f7be3731fd2b4199b99a73a9d62194bfb7a1c877e083c883b4da9812307a4901
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `clip`:** Valid clip to sample until completion or explicit stop.

**Parameter `target`:** The weak destination or explicit sampling-only policy.

## Returns

A generation-checked handle owned by this runtime.

## Exceptions

**Exception `T:System.ObjectDisposedException`:** Thrown when this runtime has been disposed.

**Exception `T:System.ArgumentNullException`:** Thrown when `clip` is null.

**Exception `T:System.InvalidOperationException`:** Thrown when the clip is structurally invalid.
