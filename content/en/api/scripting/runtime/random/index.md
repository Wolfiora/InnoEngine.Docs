---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.639b1b493bc1654fa1a73a07c50fe8431fac3dfa3af978e2b686fd45bb31e3d3
symbol: scripting:Inno.Runtime:T:InnoEngine.Core.Random
title: Random
kind: api
owners:
- Inno.Runtime
apiSurface: editor-script
sourceFingerprint: 422e2b463e2d29cfb3588dffe14b9d30b36e81a560e5ed8a4bb356c66efea669
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Each session owns one deterministic stream seeded by `P:InnoEngine.Core.RuntimeSessionOptions.randomSeed`, so the same seed and call order reproduce the same values on every platform. The stream belongs to the session's owner thread; jobs and other threads must receive values from it instead of calling this façade. Live session handoff preserves its position.
