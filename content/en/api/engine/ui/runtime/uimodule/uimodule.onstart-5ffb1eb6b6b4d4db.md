---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5ffb1eb6b6b4d4db881fbdf94c8d3978749d0921a1c4e6c21b17eb42312e2438
symbol: engine:Inno.UI.Runtime:M:Inno.UI.Runtime.UIModule.OnStart(Inno.Runtime.Contracts.RuntimeContext)
title: UIModule.OnStart
kind: api
owners:
- Inno.UI.Runtime
apiSurface: source-clr
sourceFingerprint: 3bfac2bc490585020ee503b49c0f3941ec78cfa0be4cc0b768dc26f444ee6ecb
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
