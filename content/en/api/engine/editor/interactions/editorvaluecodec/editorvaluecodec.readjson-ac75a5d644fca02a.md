---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ac75a5d644fca02acc83db6033e106e24ea33f317fc1da8c03512de8d2fa77dc
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorValueCodec.ReadJson(System.String,System.Type,Inno.Core.Serialization.SerializationRegistry,Inno.Editor.Interactions.IEditorValueReferences)
title: EditorValueCodec.ReadJson
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: eb638891c9ae6feb8bf0f2cb57f787b0768f29c4dfc857c3050c037f5cf669c0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `json`:** Caller-owned JSON with at most 1,048,576 characters, 64 levels and 100,000 values.

**Parameter `type`:** Borrowed declared type supplied by the domain owner, never selected by a JSON type name.

**Parameter `serialization`:** The owning registry whose generation the caller pins across this synchronous operation.

**Parameter `references`:** Optional owner-specific identity resolver; identity values are rejected when it is absent.

## Returns

A detached data candidate that may borrow canonical references; null is allowed by nullable declarations.

## Remarks

Call on the domain owner thread. No value is assigned to a live target. Invalid data throws before publication; converter-owned shapes require their owner's explicit representation. Neither types nor resolvers are retained.
