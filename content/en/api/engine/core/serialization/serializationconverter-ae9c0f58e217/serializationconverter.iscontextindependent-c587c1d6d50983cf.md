---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c587c1d6d50983cf8aa03c7442c2cc908fd94de0747d69955784df39fb7f824e
symbol: engine:Inno.Core.Serialization:P:Inno.Core.Serialization.Converters.SerializationConverter`1.isContextIndependent
title: SerializationConverter<T>.isContextIndependent
kind: api
owners:
- Inno.Core.Serialization
apiSurface: source-clr
sourceFingerprint: d7927d7bcad0084e4d86c56cfc6846136d1a0d8b95c0f73249a54586b0a7eaf5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Only immutable value types may opt in. Writing must be deterministic, depend exclusively on the supplied value and have no side effects. Context lookups, callbacks and reference resolution require the default false. A nested converter that has not opted in still prevents reuse.
