---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cf5e4caa6a80413c9d4468a7ebb412cbeda525953afbd6ece6ddab33e7a41e07
symbol: scripting:Inno.Core.Serialization:M:InnoEngine.Serialization.SerializationRegistry.EncodeDetachedProperty(System.String,System.Type,System.Object,InnoEngine.Serialization.SerializationContext)
title: SerializationRegistry.EncodeDetachedProperty
kind: api
owners:
- Inno.Core.Serialization
apiSurface: editor-script
sourceFingerprint: 68551668b21a3ecc2298b6e17e48601faddc9155cebd8bf72f6afb9f5958e606
apiScope: Editor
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
