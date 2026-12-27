---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0fffda4eb86e14ccbff4551142805ea5ae336a27ad798adce3b1b75e22510853
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.Play(Inno.Animation.AnimationClipAsset,Inno.Animation.AnimationTarget,Inno.Animation.AnimationPlayOptions)
title: AnimationModule.Play
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: 50343cda617b71125d2389682b8ac34a01d045924a9d44d5e15e1e9ccde11587
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `clip`:** Valid clip to sample until completion or explicit stop.

**Parameter `target`:** The weak destination or explicit sampling-only policy.

**Parameter `options`:** Playback options validated before a runtime slot is allocated.

## Returns

A generation-checked handle owned by this runtime.

## Exceptions

**Exception `T:System.ObjectDisposedException`:** Thrown when this runtime has been disposed.

**Exception `T:System.ArgumentNullException`:** Thrown when `clip` is null.

**Exception `T:System.ArgumentException`:** Thrown when `options` contains a non-finite or unsupported value.

**Exception `T:System.InvalidOperationException`:** Thrown when the clip is structurally invalid.
