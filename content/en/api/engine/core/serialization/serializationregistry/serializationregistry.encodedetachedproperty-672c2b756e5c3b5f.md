---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.672c2b756e5c3b5f8120ba0221922b584d6e6fa3d1a104c295496de7437ad904
symbol: engine:Inno.Core.Serialization:M:Inno.Core.Serialization.SerializationRegistry.EncodeDetachedProperty(System.String,System.Type,System.Object,Inno.Core.Serialization.SerializationContext)
title: SerializationRegistry.EncodeDetachedProperty
kind: api
owners:
- Inno.Core.Serialization
apiSurface: source-clr
sourceFingerprint: 438329a25a3bb16224060b1c2e565fe9be2acdecb2e14c8853ce77d12416260f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `name`:** Exact serialized member name.

**Parameter `type`:** Trusted type from the current declaration. The caller supplies any required reference scope.

**Parameter `value`:** Proposed value of the declared type.

**Parameter `context`:** Optional converter context supplied by the owning world.

## Returns

One encoded property suitable for property restore and history.
