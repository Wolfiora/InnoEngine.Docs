---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1725874046a537baa2e05f8c4639a59c66194022f4c656c77a21a970d892cdd5
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.DrainPendingReadbacksForShutdown
title: Renderer.DrainPendingReadbacksForShutdown
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 26f46b46f880f07629ab69c7791324c42ca6947300655328d64b6efe02207780
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

This advances render-resource retirement only; it does not run render contributors or runtime updates. Call between frames while the runtime is active and before disposing its owners.
