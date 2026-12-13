---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8f20fcc4c8ca070d4991f4b4e6900f730a782c1427fec607826cd8a46cfd5b54
symbol: engine:Inno.Runtime:T:Inno.Runtime.Random
title: Random
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 0b9ceeb7659ff658efa47d68a48997cbf85a3dc6068bbe22038bd81e61f1485d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Each session owns one deterministic stream seeded by `P:Inno.Runtime.RuntimeSessionOptions.randomSeed`, so the same seed and call order reproduce the same values on every platform. The stream belongs to the session's owner thread; jobs and other threads must receive values from it instead of calling this façade. Live session handoff preserves its position.
