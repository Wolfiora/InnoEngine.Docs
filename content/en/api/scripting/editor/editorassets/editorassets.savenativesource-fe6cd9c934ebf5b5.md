---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fe6cd9c934ebf5b5de79787c463e351c2014939a96dc99c40a7ecf860b0010e4
symbol: scripting:Inno.Assets.Pipeline:M:InnoEditor.Assets.EditorAssets.SaveNativeSource(InnoEngine.Assets.AssetPath,System.Byte[],System.String)
title: EditorAssets.SaveNativeSource
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: editor-script
sourceFingerprint: c7c2fce83dcd4b17cce391e67c786994671f458a357700b0f1e9a0d773174c93
apiScope: Editor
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
