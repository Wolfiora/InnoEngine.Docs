---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b43280756a338c6cb13a79e12694862ed596b537841a8bd688692cdcf7adf312
symbol: scripting:Inno.Core.Serialization:P:InnoEngine.Serialization.SerializationConverter`1.isContextIndependent
title: SerializationConverter<T>.isContextIndependent
kind: api
owners:
- Inno.Core.Serialization
apiSurface: editor-script
sourceFingerprint: f1ecd2ccffa9d62bf3a17ca6a8987dc225b1f2f4a89a700ae28c750883298d31
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Only immutable value types may opt in. Writing must be deterministic, depend exclusively on the supplied value and have no side effects. Context lookups, callbacks and reference resolution require the default false. A nested converter that has not opted in still prevents reuse.
