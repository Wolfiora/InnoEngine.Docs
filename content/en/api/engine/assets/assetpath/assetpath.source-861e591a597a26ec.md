---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.861e591a597a26ec931b5b12bcbdfd77335e00ba6d9846c2dc957cfb3d8110cd
symbol: engine:Inno.Assets:M:Inno.Assets.AssetPath.Source(System.String,System.String)
title: AssetPath.Source
kind: api
owners:
- Inno.Assets
apiSurface: source-clr
sourceFingerprint: 8b0b407e1b8c6b7b0fc898a6737161806cef9c153795231325191677bc2b5be5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `localPath`:** Source-relative path without an Assets prefix, drive, or traversal segments.

**Parameter `sourceFile`:** Canonical script location supplied by the compiler. Omit this argument at the call site.

## Returns

The supplied path in the calling script's source, independent of its subdirectory.

## Exceptions

**Exception `T:System.ArgumentException`:** The supplied path is rooted or contains traversal segments.

**Exception `T:System.InvalidOperationException`:** The compiler did not supply a canonical script location.
