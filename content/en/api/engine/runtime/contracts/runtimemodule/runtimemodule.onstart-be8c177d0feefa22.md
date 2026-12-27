---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.be8c177d0feefa22585e55ae984c16caca872da0e41bae45a228320e558649b2
symbol: engine:Inno.Runtime.Contracts:M:Inno.Runtime.Contracts.RuntimeModule.OnStart(Inno.Runtime.Contracts.RuntimeContext)
title: RuntimeModule.OnStart
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: source-clr
sourceFingerprint: 47c2cf783c71a81a73d17c5a5cc6e3e599fb21eec4b1154c61ea37b79b53d7b4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The active module owner.

## Remarks

The owner calls this hook once before the first frame. Frame-scoped services become available during their frame callbacks. A failing activation retains its partial resources for the usual retirement path.
