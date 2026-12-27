---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7956e65f141a326a8a941f3304e48a7d86b1978d0d42a86632c1a0964366b799
symbol: engine:Inno.UI.Runtime:T:Inno.UI.Runtime.UICompositionAdapter
title: UICompositionAdapter
kind: api
owners:
- Inno.UI.Runtime
apiSurface: source-clr
sourceFingerprint: 3fc9233519ff79a59620468a66703e9b667381f2fd8dfd85be3b56b48c3e2a2e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Each adapter instance owns one stable view binding and monotonic version counter. On disposal it closes its surface (when owned) and emits a single terminal `T:Inno.UI.Runtime.UICompositionRetirement` releasing all remaining meshes and textures. Failed submissions do not advance the published version.
