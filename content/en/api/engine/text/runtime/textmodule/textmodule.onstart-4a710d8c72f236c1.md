---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4a710d8c72f236c1c931e37750b7f2ec6db721cdfc4e214b0edb232616d47b2c
symbol: engine:Inno.Text.Runtime:M:Inno.Text.Runtime.TextModule.OnStart(Inno.Runtime.Contracts.RuntimeContext)
title: TextModule.OnStart
kind: api
owners:
- Inno.Text.Runtime
apiSurface: source-clr
sourceFingerprint: 55d632850a06e86d4ef1736289f6b2c3699071c4ed1fd48785370bf8b52c4ab5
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
