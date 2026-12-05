---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3423dcc25c1e8b4107db5eec83ed9cd9f8a911ec5c4a28c2cacbfd2e8d4cbbd1
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.RenderRuntime.DrainPendingReadbacksForShutdown
title: RenderRuntime.DrainPendingReadbacksForShutdown
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 6f65aedc3f2590d9b1a5e03249f0b215f0b0aa4d7d8180c4b463daf4f1a236bc
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

This advances render-resource retirement only; it does not run render contributors or runtime updates. Call between frames while the runtime is active and before disposing its owners.
