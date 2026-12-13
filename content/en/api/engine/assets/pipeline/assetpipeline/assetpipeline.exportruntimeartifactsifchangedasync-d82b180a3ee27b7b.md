---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d82b180a3ee27b7b97cd5e1065e38f59d1a6eb6e0e22b7bd9c752b9fab8555ef
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetPipeline.ExportRuntimeArtifactsIfChangedAsync(System.String,System.String,System.Threading.CancellationToken)
title: AssetPipeline.ExportRuntimeArtifactsIfChangedAsync
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 0b48d308e8e081b057adbe6b5d1888824c70721c07a41f4cfb9815e4358c05e2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `destinationContentRoot`:** An empty destination. A matching snapshot leaves it empty.

**Parameter `existingIdentity`:** The identity of the caller's retained immutable snapshot, or null to export unconditionally.

**Parameter `cancellationToken`:** Cancels validation or export before the result is returned.

## Returns

The verified identity of the current content closure.
