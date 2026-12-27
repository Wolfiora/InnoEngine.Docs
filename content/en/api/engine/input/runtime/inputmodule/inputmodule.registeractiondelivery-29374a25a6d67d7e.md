---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.29374a25a6d67d7e62295aa2346c350a069421a81f78be0d7846b55cc5579ef6
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputModule.RegisterActionDelivery(System.Action{Inno.Input.Runtime.InputDeliveryFrame})
title: InputModule.RegisterActionDelivery
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: fca39fbbf8b57b8bb1358168ecf22a172c587aee702214ce7e1cb7fa2bb9db8f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `route`:** Receives the captured input before action evaluation. The host chooses delivery targets and may acknowledge events they consume. An exception aborts the runtime frame.

## Returns

An owner-thread lease that releases the callback. Dispose it before retiring any borrowed view or UI owner.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The session already has a delivery owner, or the call is outside a mutable session boundary.
