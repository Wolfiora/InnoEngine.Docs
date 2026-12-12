---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9c0769e2ea8cbfbc334151fb960b35dbf1d7f84cf68c6ef030ce160acf2b83b2
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.IAssetChildWriter.Add``1(System.Guid,``0,Inno.Assets.Pipeline.AssetChildPresentation,System.ReadOnlyMemory{System.Byte},Inno.Assets.Pipeline.AssetDeploymentScope)
title: IAssetChildWriter.Add
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: d358e688aed27dd527c5aa8d2897883b3e15ef878aa58229b3152ce4fffd339d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TAsset`:** The assignable child asset type. The concrete asset type must have a stable type identity.

## Parameters

**Parameter `localID`:** The persistent producer-local identity. Preserve this value across renames and reordering.

**Parameter `asset`:** The completed child object. The producer transfers ownership and must not mutate it after adding it.

**Parameter `presentation`:** The label and optional icon for editor presentation.

**Parameter `runtimePayload`:** The optional immutable payload read by the child at runtime.

**Parameter `deploymentScope`:** The child's deployment scope, further constrained by the parent source scope.
