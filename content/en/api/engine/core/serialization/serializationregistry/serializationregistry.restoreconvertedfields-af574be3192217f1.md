---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.af574be3192217f12835416dc6d7a43787580fd4ffcc3fa2406ac376d9df8305
symbol: engine:Inno.Core.Serialization:M:Inno.Core.Serialization.SerializationRegistry.RestoreConvertedFields(System.Type,System.Collections.Generic.IEnumerable{System.String},System.Func{System.String,System.Type,System.Object})
title: SerializationRegistry.RestoreConvertedFields
kind: api
owners:
- Inno.Core.Serialization
apiSurface: source-clr
sourceFingerprint: dcc7aedbea472dfa0c01656dfc04a35f4cdb5fcea8b02d35cdbd29213e1f4759
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `type`:** Exact non-nullable value type from the current declaration.

**Parameter `names`:** Unique supplied names. Unknown and unused inputs are rejected.

**Parameter `read`:** Synchronous field decoder. The converter supplies the required type for each name.

## Returns

A complete candidate, or null when the declaration has no exact value-type converter.
