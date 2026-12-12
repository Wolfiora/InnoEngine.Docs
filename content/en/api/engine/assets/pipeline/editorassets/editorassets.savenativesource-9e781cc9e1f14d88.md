---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9e781cc9e1f14d88f03d3252aee7f176059e54a90776589a43386bbb7da8989a
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.EditorAssets.SaveNativeSource(Inno.Assets.AssetPath,System.Byte[],System.String)
title: EditorAssets.SaveNativeSource
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: d802db46eb75c3a6999628e3efae5277a1543c1bcf076683a2e4b89d1a279975
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `path`:** The existing writable mounted source.

**Parameter `bytes`:** The complete serialized native source.

**Parameter `expectedFingerprint`:** The fingerprint of the last source snapshot or successful write.

## Returns

The committed source fingerprint and whether import succeeded. The source remains saved if import fails.

## Exceptions

**Exception `T:System.IO.IOException`:** The source no longer matches the expected fingerprint or the source write failed.

**Exception `T:System.InvalidOperationException`:** The destination is read-only or the caller does not own the current authoring pipeline.
