---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.db15eb660c2c698f9718b214cd3c76e391ab3462059672aa6a88476f7dd640a0
symbol: scripting:Inno.Core.Serialization:M:InnoEngine.Serialization.SerializationRegistry.ReadDetachedProperties(System.ReadOnlySpan{System.Byte},System.Collections.Generic.IReadOnlyDictionary{System.String,System.Type},InnoEngine.Serialization.SerializationContext)
title: SerializationRegistry.ReadDetachedProperties
kind: api
owners:
- Inno.Core.Serialization
apiSurface: editor-script
sourceFingerprint: a27213d4a4db4010bcd6944ab115481ff0b60494e05e3fa604363d66bdc4619d
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `data`:** Property bytes produced by `M:InnoEngine.Serialization.SerializationRegistry.CapturePropertiesData(InnoEngine.Serialization.ISerializable,InnoEngine.Serialization.SerializationContext)`.

**Parameter `declarations`:** Trusted serialized keys and types in the caller's current reference scope. Unselected keys remain opaque.

**Parameter `context`:** Optional converter context supplied by the owning world.

## Returns

The selected values present in the snapshot.
