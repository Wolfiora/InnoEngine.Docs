---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.af6f30c20ffb934aeea53f3950f7b35d7d03ba2a54b04f3fc77b1d3661150c40
symbol: engine:Inno.Core.Serialization:M:Inno.Core.Serialization.SerializationRegistry.CaptureConvertedFields(System.Type,System.Object)
title: SerializationRegistry.CaptureConvertedFields
kind: api
owners:
- Inno.Core.Serialization
apiSurface: source-clr
sourceFingerprint: 0c636a9800c55fcbde96a087b370ced1da2f6681bae37d2cb9ae3572b9334858
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `type`:** Current declared non-nullable type.

**Parameter `value`:** Current value, or null to describe the default value of an unpopulated declaration. The caller owns its generation and any referenced objects.

## Returns

Borrowed fields in converter order, or null for the ordinary metadata path. Consume synchronously and release all fields before retiring the owning generation.

## Remarks

Only flat sequences of named Write calls are supported. Their values may themselves be structured. Context-dependent data and anonymous storage nodes do not define a field contract.
