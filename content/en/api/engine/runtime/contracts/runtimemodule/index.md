---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e1d00693db0e90835ff6ea586145dbbc5df3f7e9fdb67795f33bc8fee809a34a
symbol: engine:Inno.Runtime.Contracts:T:Inno.Runtime.Contracts.RuntimeModule
title: RuntimeModule
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: source-clr
sourceFingerprint: 0f6730b58a7b49adac6b68681dee43fa825d67789205e1ee73fbc567a631f616
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Session modules require a public parameterless constructor. Resolve dependencies during OnStart and retain them only through OnStop. The owner discards stopped instances and starts replacements with a new context. Unsubscribe from events, stop background work and release resources acquired by the module in OnStop.
