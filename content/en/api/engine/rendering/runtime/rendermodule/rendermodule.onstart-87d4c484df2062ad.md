---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.87d4c484df2062ad365ec17d78fab21df194d6d304a897732c7fd47e68370974
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.RenderModule.OnStart(Inno.Runtime.Contracts.RuntimeContext)
title: RenderModule.OnStart
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: f316d1f61889fe9bd1e13e9926da606ab2d700ccd650b936d4d4a98ad20d9ea0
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
