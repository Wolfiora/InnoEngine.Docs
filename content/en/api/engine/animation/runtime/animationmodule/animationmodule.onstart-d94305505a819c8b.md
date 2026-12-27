---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d94305505a819c8b922715e8f2a358fc2ff0853e9b6a50ce7aa04ace3f9bae00
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.OnStart(Inno.Runtime.Contracts.RuntimeContext)
title: AnimationModule.OnStart
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: ffb7508d1c967caddc948e406b8ab8666afbac3078254be0c7c28d51e289d206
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
