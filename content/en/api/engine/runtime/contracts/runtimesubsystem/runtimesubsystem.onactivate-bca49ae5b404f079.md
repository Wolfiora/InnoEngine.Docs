---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bca49ae5b404f0790387af3cb954db4500e23b5514302b3151000b24f820e1c5
symbol: engine:Inno.Runtime.Contracts:M:Inno.Runtime.Contracts.RuntimeSubsystem.OnActivate
title: RuntimeSubsystem.OnActivate
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: source-clr
sourceFingerprint: 89e6020c96f9dd58b410ad02cb31dfc22ca1fd71e0340992c0ffadf68868fb70
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The owner calls this hook once before the first frame. Frame-scoped services become available during their frame callbacks. A failing activation retains its partial resources for the usual retirement path.
