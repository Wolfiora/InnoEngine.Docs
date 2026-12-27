---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ba259fb32cf3ddfc847bebc2a3237e61bca948342cbeac4feafa8e96b37f7f42
symbol: engine:Inno.Core.Serialization:M:Inno.Core.Serialization.SerializationRegistry.DecodePropertySnapshots(System.ReadOnlySpan{System.Byte})
title: SerializationRegistry.DecodePropertySnapshots
kind: api
owners:
- Inno.Core.Serialization
apiSurface: source-clr
sourceFingerprint: e386eb520d7873dc045cfe4bd8e9a25d8a87f00b9c4e6225e116d0328cc871f8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `data`:** A complete property snapshot captured by the serializer.

## Returns

Owned member bytes in capture order. The transport omits declared types, so each type is object.
