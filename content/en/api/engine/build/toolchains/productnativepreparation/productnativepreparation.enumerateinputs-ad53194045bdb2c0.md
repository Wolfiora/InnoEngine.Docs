---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ad53194045bdb2c06af5cfdcd57476418a91618806559981f3899f01f91dc985
symbol: engine:Inno.Build.Toolchains:M:Inno.Build.Toolchains.ProductNativePreparation.EnumerateInputs(Inno.Build.Toolchains.NativeBuildContext,System.Collections.Generic.IReadOnlyList{Inno.Build.Toolchains.NativeBuildRecipe},System.Threading.CancellationToken)
title: ProductNativePreparation.EnumerateInputs
kind: api
owners:
- Inno.Build.Toolchains
apiSurface: source-clr
sourceFingerprint: 1e772e9109e688b78b355102c486d21c183d518a3fe2c09898983b581a53a7c1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The operation with its selected SDK.

**Parameter `recipes`:** The actual recipes of the target product, including component-owned exclusions.

**Parameter `cancellationToken`:** Cancels directory enumeration.

## Returns

Absolute input locations. Membership is enumerated anew on every call.
