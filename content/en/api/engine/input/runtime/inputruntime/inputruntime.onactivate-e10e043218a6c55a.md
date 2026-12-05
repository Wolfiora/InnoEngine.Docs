---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e10e043218a6c55a3f66115b26aaa62a927481999de1df7672c57b1873af1807
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputRuntime.OnActivate
title: InputRuntime.OnActivate
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: 724cf1ca438ab53de2a860b309e6006eb73d1c81e0978f280dca7bd2f78da868
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The owner calls this hook once before the first frame. Frame-scoped services become available during their frame callbacks. A failing activation retains its partial resources for the usual retirement path.
