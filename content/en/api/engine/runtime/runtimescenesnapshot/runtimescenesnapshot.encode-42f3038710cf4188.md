---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.42f3038710cf4188e51eab92e2d5c0b9371211f9b9b082924beb6cf36df07898
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeSceneSnapshot.Encode(System.Int32,System.Threading.CancellationToken)
title: RuntimeSceneSnapshot.Encode
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: b7bb09dde53da5f9992d35594905d75d594dd382f102db1bb851fbc0a208d90e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `maximumBytes`:** Maximum combined payload length.

**Parameter `cancellationToken`:** Cancels between scenes.

## Returns

Detached caller-owned payloads.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The encoded scene set exceeds the supplied budget.
