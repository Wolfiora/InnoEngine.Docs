---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d82b180a3ee27b7b97cd5e1065e38f59d1a6eb6e0e22b7bd9c752b9fab8555ef
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetPipeline.ExportRuntimeArtifactsIfChangedAsync(System.String,System.String,System.Threading.CancellationToken)
title: AssetPipeline.ExportRuntimeArtifactsIfChangedAsync
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 68dfbdb87aa3e9adfd427bcb20778212d0372ee9c979f6a5e78e123edd20f748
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

## Remarks

The export checks the committed catalog and drains pending watcher changes at the call boundary. Later notifications belong to the next update. The worker validates transitive inputs before reusing the snapshot.
