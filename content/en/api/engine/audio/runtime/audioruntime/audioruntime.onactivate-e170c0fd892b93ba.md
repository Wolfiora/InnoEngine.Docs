---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e170c0fd892b93ba813cbcc87096b5bd46d2da0c64ae57ee93aba28cfbe66196
symbol: engine:Inno.Audio.Runtime:M:Inno.Audio.Runtime.AudioRuntime.OnActivate
title: AudioRuntime.OnActivate
kind: api
owners:
- Inno.Audio.Runtime
apiSurface: source-clr
sourceFingerprint: 8be3b30691f9de2d4e6e1731ca4e818e2c7073a17502090d4afb4b0224dd7ffe
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The owner calls this hook once before the first frame. Frame-scoped services become available during their frame callbacks. A failing activation retains its partial resources for the usual retirement path.
