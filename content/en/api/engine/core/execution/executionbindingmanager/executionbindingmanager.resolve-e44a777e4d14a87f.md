---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e44a777e4d14a87ff6bd1a42a4d52211a3ebd385b8814acf199afa4097228c95
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.ExecutionBindingManager.Resolve``2
title: ExecutionBindingManager.Resolve
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: 0234a52d64811aa16a0cb1c1009bfd10601aaf56cdffbfbdd6529de27955b977
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TKey`:** The private key type of the declaring service.

**Type parameter `TValue`:** The service contract associated with this key.

## Returns

The active borrowed value.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The service is unavailable, mismatched or inaccessible on this thread.

**Exception `T:System.ObjectDisposedException`:** The owning session has retired.
