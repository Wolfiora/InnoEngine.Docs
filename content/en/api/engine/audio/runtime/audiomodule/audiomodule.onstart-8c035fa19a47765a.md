---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8c035fa19a47765aa6008345a4969d0f9fbce8ddc4d3c17566b14eadda528597
symbol: engine:Inno.Audio.Runtime:M:Inno.Audio.Runtime.AudioModule.OnStart(Inno.Runtime.Contracts.RuntimeContext)
title: AudioModule.OnStart
kind: api
owners:
- Inno.Audio.Runtime
apiSurface: source-clr
sourceFingerprint: 6af2e7ea23f883c6f5ca64a3921423aa74d034c7176926a79fab0a8c3f3bcfd3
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
