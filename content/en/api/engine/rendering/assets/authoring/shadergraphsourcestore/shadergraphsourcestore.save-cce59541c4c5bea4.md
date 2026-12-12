---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cce59541c4c5bea44c80494b18a8f1d33ac64aa50fe4e2aef6a5ed1039d4014c
symbol: engine:Inno.Rendering.Assets.Authoring:M:Inno.Rendering.Assets.Authoring.ShaderGraphSourceStore.Save(Inno.Assets.AssetPath,Inno.Core.Collections.GraphDocument,System.String)
title: ShaderGraphSourceStore.Save
kind: api
owners:
- Inno.Rendering.Assets.Authoring
apiSurface: source-clr
sourceFingerprint: cf86c18fc940b9441dbd1956476a33162c6c3145bc3f3a7eb5cb8d8bfaf2175c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `path`:** Exact destination within a writable active mount.

**Parameter `graph`:** Complete graph, including missing nodes and unresolved ports.

**Parameter `expectedHash`:** Fingerprint from the last read/save; null requires a new, nonexistent file.

## Returns

The saved fingerprint. Import runs separately through the normal asset watcher.

## Exceptions

**Exception `T:System.IO.IOException`:** The source changed externally, disappeared, or could not be written.

**Exception `T:System.InvalidOperationException`:** The mount is unavailable or read-only.
