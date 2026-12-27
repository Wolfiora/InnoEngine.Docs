---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9b0ec7264d6933f3064fcae355846a06643cd65b3d482c2f237f5c30d1a95f63
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptRoleClient.DisposeAsync
title: ScriptRoleClient.DisposeAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: d8f0292e49a1a767e93958b9a0b6f6ce96fecb2aede15f858b0478dedf7e5579
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

Completion after Jobs confirms exit and the client releases its connection.

## Exceptions

**Exception `T:System.TimeoutException`:** Jobs could not confirm exit within its shutdown budget. The client retains the worker for a retry.
