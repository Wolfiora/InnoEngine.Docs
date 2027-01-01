---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.62cbb596c0a7249d195ba2966666a67f641a014aa67742e777afdd4de3b968c6
symbol: scripting:Inno.Core.Serialization:M:InnoEngine.Serialization.SerializationRegistry.RestoreConvertedFields(System.Type,System.Collections.Generic.IEnumerable{System.String},System.Func{System.String,System.Type,System.Object})
title: SerializationRegistry.RestoreConvertedFields
kind: api
owners:
- Inno.Core.Serialization
apiSurface: editor-script
sourceFingerprint: 5d767c258b34174b52c8cebe926ea5671f80288b31d514d7976e38120c7ae4f6
apiScope: Editor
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
