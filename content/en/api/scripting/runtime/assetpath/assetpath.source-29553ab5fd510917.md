---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.29553ab5fd5109172e6feeac0ec8f56dac2cb1f85ff8bf87f222d218d45e25d8
symbol: scripting:Inno.Assets:M:InnoEngine.Assets.AssetPath.Source(System.String,System.String)
title: AssetPath.Source
kind: api
owners:
- Inno.Assets
apiSurface: editor-script
sourceFingerprint: d40478dbbd2c2b4422dada30ea0fede3f71b7dbff4c564826a11c61261d414b1
apiScope: Runtime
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
