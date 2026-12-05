---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9cd081664277fff18aa4a1f9a7325ea9fc8db19e0035c36c17e00e498b7003c4
symbol: engine:Inno.Extensibility.Types:M:Inno.Extensibility.Types.TypeCacheSnapshot.CaptureActivationFailure(System.Type,System.String,System.Exception)
title: TypeCacheSnapshot.CaptureActivationFailure
kind: api
owners:
- Inno.Extensibility.Types
apiSurface: source-clr
sourceFingerprint: f125e7fea3a53a331267738c2d68e21b3f21663386ce1b874399a9ee53206817
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `type`:** The failing extension type in this snapshot.

**Parameter `operation`:** A short description of the failed operation.

**Parameter `cause`:** The original transient exception; never store the returned exception beyond retirement.

## Returns

An exception carrying neutral identities of the owning candidate module and its types.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The type does not belong to this snapshot.

## Remarks

Use during registry preparation or activation. Copy failure metadata and exception text for lasting diagnostics.
