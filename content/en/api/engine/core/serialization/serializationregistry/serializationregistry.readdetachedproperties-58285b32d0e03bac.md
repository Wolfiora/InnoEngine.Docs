---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.58285b32d0e03bacde1c59af0513ac486918b6ffca38b865d5f6d92c7519dab3
symbol: engine:Inno.Core.Serialization:M:Inno.Core.Serialization.SerializationRegistry.ReadDetachedProperties(System.ReadOnlySpan{System.Byte},System.Collections.Generic.IReadOnlyDictionary{System.String,System.Type},Inno.Core.Serialization.SerializationContext)
title: SerializationRegistry.ReadDetachedProperties
kind: api
owners:
- Inno.Core.Serialization
apiSurface: source-clr
sourceFingerprint: 3031b944494ad3d8cbd3d93170241ecd0a5666674d6a88c29dd1d2e9dc3ab7e5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `data`:** Property bytes produced by `M:Inno.Core.Serialization.SerializationRegistry.CapturePropertiesData(Inno.Core.Serialization.ISerializable,Inno.Core.Serialization.SerializationContext)`.

**Parameter `declarations`:** Trusted serialized keys and types in the caller's current reference scope. Unselected keys remain opaque.

**Parameter `context`:** Optional converter context supplied by the owning world.

## Returns

The selected values present in the snapshot.
