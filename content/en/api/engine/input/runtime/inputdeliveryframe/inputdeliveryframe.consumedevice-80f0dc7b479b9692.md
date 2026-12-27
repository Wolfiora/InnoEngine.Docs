---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.80f0dc7b479b9692364bb62d41e822f528866124f08b089c9488a7b47304daa2
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputDeliveryFrame.ConsumeDevice(System.Int32)
title: InputDeliveryFrame.ConsumeDevice
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: e296f728624174e310b067b454117cdd5b87e3177cdedf87f15837e4fffb715f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `index`:** The index into `P:Inno.Input.InputSnapshot.deviceChanges`.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The index does not identify a device transition in this frame.

**Exception `T:System.ObjectDisposedException`:** The delivery callback already returned.
