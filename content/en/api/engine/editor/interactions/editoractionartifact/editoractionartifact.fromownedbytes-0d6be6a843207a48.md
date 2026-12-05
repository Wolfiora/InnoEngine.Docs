---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0d6be6a843207a48b01ec83f440b4a2337f413885eb2e51fc20f4096d8fa9b0f
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionArtifact.FromOwnedBytes(System.String,System.Byte[])
title: EditorActionArtifact.FromOwnedBytes
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 44b18c3da5f66e37dde57f55645a3c8f6a07651657e34dbd1d392315e44d21f8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `mediaType`:** The media type of the encoded bytes.

**Parameter `bytes`:** The array relinquished by the caller. The caller must not mutate it after this call.

## Returns

The artifact, or its metadata alone if the array exceeds the limit.
