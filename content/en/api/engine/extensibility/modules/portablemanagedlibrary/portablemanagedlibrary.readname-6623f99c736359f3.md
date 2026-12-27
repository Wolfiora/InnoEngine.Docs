---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6623f99c736359f3151d8557ed2d6cef36e24f65cd121bb2dfcbdbecbc9d4a95
symbol: engine:Inno.Extensibility.Modules:M:Inno.Extensibility.Modules.PortableManagedLibrary.ReadName(System.Reflection.PortableExecutable.PEReader,System.String,System.String)
title: PortableManagedLibrary.ReadName
kind: api
owners:
- Inno.Extensibility.Modules
apiSurface: source-clr
sourceFingerprint: d8c5d9ecbda86f8de5c618a665f5f81f94154c8384cca918e34c26741e209703
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `reader`:** An open reader for the library image.

**Parameter `path`:** The library path used in diagnostics.

**Parameter `fileStem`:** The filename without its extension, resolved by the source owner.

## Returns

The library's managed simple name.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The image is not a portable IL library or has a mismatched name.
