---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5590b7f6272f6d2d1537c3c50326f17c8909a915d0f13c878c406ec01a96c4b0
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputDeliveryFrame.Consume(System.Int32)
title: InputDeliveryFrame.Consume
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: 80fa37112f1d3ef157a9721c7701ebc5cec265eb6346d572000aeb98adb7cb17
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `index`:** The index into `P:Inno.Input.InputSnapshot.changes`.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The index does not identify a transition in this frame.

**Exception `T:System.ObjectDisposedException`:** The delivery callback already returned.
