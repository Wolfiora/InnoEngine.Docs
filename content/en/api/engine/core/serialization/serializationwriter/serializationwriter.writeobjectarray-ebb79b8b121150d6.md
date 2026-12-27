---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ebb79b8b121150d697d410ff02841d9b24e60f99b7e5ec4894b741cd98647577
symbol: engine:Inno.Core.Serialization:M:Inno.Core.Serialization.SerializationWriter.WriteObjectArray``1(System.String,System.Collections.Generic.IEnumerable{``0},System.Action{Inno.Core.Serialization.SerializationWriter,``0},System.Func{``0,Inno.Core.Serialization.SerializationCaptureKeyBuilder,System.Boolean},System.Func{System.Int32,``0,Inno.Core.Serialization.SerializationSnapshot})
title: SerializationWriter.WriteObjectArray
kind: api
owners:
- Inno.Core.Serialization
apiSurface: source-clr
sourceFingerprint: ff260721525066f2d718588345d3898938e35cf7c83d264bf8a702d0fdb73899
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TValue`:** The source element type.

## Parameters

**Parameter `name`:** The unique root member name.

**Parameter `values`:** Elements in serialization order.

**Parameter `writeElement`:** Writes a row when no proof matches.

**Parameter `captureKey`:** Certifies row inputs for reuse, or null to disable all reuse.

**Parameter `unchangedFrom`:** Optional proof for a root array element at the given index. Return its exact baseline only if every input, including layout, ownership and contextual values, still matches. Otherwise return null. The writer checks root and converter identity and requires a previously certified element key.

## Remarks

Use only during synchronous capture. Never retain callbacks, source objects or key builders in the snapshot.
