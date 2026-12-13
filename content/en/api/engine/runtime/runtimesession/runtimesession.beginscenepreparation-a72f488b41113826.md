---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a72f488b41113826c298b8337900b2b2efebecb8917589fd793b97109882b60c
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeSession.BeginScenePreparation
title: RuntimeSession.BeginScenePreparation
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 58e14d7639dc0f80974c96a1de4436666195adae268bb2c0ee8961b127b3a087
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

The preparation lease. Dispose it on the session owner before the first simulation frame.

## Remarks

Use with an empty world. The lease owns scene restoration until released. Do not edit or advance the world while preparing it. Discard the candidate session if preparation fails.
