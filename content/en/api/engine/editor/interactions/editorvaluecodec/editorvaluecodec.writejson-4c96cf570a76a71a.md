---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4c96cf570a76a71a5bf9ad4adf45593d52db9ada53cfd85ba1b7bf9af1a0c0c2
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorValueCodec.WriteJson(System.Object,System.Type,Inno.Core.Serialization.SerializationRegistry,Inno.Editor.Interactions.IEditorValueReferences)
title: EditorValueCodec.WriteJson
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 6067202a9f293d2b95e9c88d09e40054b3823bcf31604bf08fee035154b7448a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `value`:** Borrowed current value, including null when permitted by its declaration.

**Parameter `type`:** Exact current value declaration supplied by the domain owner.

**Parameter `serialization`:** The owning registry, pinned by the caller for the duration of capture.

**Parameter `references`:** Optional domain reference representation. Identity objects require it and are never traversed as data.

## Returns

Immutable JSON of at most 1,048,576 characters, 64 nesting levels and 100,000 values.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The value is incompatible, cyclic or exceeds capture limits.

**Exception `T:System.NotSupportedException`:** A converter owns the value shape or reference representation is unavailable.
