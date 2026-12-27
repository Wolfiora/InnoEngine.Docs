---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f0a6d478b1ec97d359477729b25db7758909c1e24cfd5b51c8bcdc2d879a03b7
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputModule.OnStart(Inno.Runtime.Contracts.RuntimeContext)
title: InputModule.OnStart
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: 3053ae4f307eee30415614d2d290b17d5d53136face3b8f538ddfe9aea055b6f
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
