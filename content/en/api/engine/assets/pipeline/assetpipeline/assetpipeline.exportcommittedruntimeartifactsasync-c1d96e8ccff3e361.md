---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c1d96e8ccff3e361e37464e7acf7cef881456f6980b1c558f40599278d79a2c4
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetPipeline.ExportCommittedRuntimeArtifactsAsync(System.Func{System.ValueTuple{System.String,System.String}},System.Threading.CancellationToken)
title: AssetPipeline.ExportCommittedRuntimeArtifactsAsync
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: dbfd413f3069a72594eae4ca60ea0f9ab2278f290475d063e1cf91113bdb9a9d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `prepareDestination`:** Prepares an empty destination and returns its retained snapshot identity, if available. Runs on the background Jobs lane.

**Parameter `cancellationToken`:** Cancels export.

## Returns

The verified identity of the committed runtime content.
