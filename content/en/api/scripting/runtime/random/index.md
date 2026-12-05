---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.639b1b493bc1654fa1a73a07c50fe8431fac3dfa3af978e2b686fd45bb31e3d3
symbol: scripting:Inno.Runtime:T:InnoEngine.Core.Random
title: Random
kind: api
owners:
- Inno.Runtime
apiSurface: editor-script
sourceFingerprint: 34ad9ea11aab0b10fcef1dc88cb68d1d561c7b72652ab39001471b05cd6efcbc
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Each session owns one deterministic stream seeded by `P:InnoEngine.Core.RuntimeSessionOptions.randomSeed`, so the same seed and call order reproduce the same values on every platform. The stream belongs to the session's owner thread; jobs and other threads must receive values from it instead of calling this façade. The state is never persisted.
