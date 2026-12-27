---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.af2162e6199f2a164296ac5351e1bd3587ff2877769c0adfd8e005d1c9d287a9
symbol: engine:Inno.Storage.Runtime:M:Inno.Storage.Runtime.StorageModule.OnStart(Inno.Runtime.Contracts.RuntimeContext)
title: StorageModule.OnStart
kind: api
owners:
- Inno.Storage.Runtime
apiSurface: source-clr
sourceFingerprint: 8251efae4d7217d3092f01a51663dd73fbace5bbf6f1c7453d74212ec5d43d87
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The owner calls this hook once before the first frame. Frame-scoped services become available during their frame callbacks. A failing activation retains its partial resources for the usual retirement path.

## Parameters

**Parameter `context`:** The active module owner.
