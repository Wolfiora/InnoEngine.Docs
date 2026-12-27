---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e7c713084eebcb5f474af5f76f046b16701c30c1eb6470106439075373fe76a4
symbol: engine:Inno.Core.Serialization:M:Inno.Core.Serialization.SerializationSnapshot.ToArray(System.Int32,System.Action{Inno.Core.Serialization.SerializationSnapshotProjection})
title: SerializationSnapshot.ToArray
kind: api
owners:
- Inno.Core.Serialization
apiSurface: source-clr
sourceFingerprint: 860c80f17c268c7e964c8f02fd47ba5632e9c1b7f066c71f5c6052cf0776e594
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `maximumBytes`:** Maximum encoded payload size.

**Parameter `project`:** Projects detached scalar values synchronously during encoding.

## Returns

A new caller-owned byte array.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The projection does not match the source shape or exceeds the byte budget.
