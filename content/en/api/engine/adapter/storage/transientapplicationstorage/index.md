---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2ad5b35714e3630355ac793a2f11358594a20660dd2fc7553496960232a1b7c5
symbol: engine:Inno.Adapter.Storage:T:Inno.Adapter.Storage.TransientApplicationStorage
title: TransientApplicationStorage
kind: api
owners:
- Inno.Adapter.Storage
apiSurface: source-clr
sourceFingerprint: e9e393d04340f2074a37bf884bf1e12746f6446456ceaf85d46326c69e167399
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

No operation reads or writes persistent storage. Operations are thread-safe and complete synchronously; values are copied at the boundary. Disposal clears all values and rejects subsequent access. Products explicitly select this adapter for temporary sessions such as isolated previews.
