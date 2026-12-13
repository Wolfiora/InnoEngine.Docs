---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a9e47f21ae37b4be649a91d8411db6bf8a6f334d2bb8eb88010a485d81971128
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSupervisor.RetireSessionAsync(System.Guid)
title: ScriptExecutionSupervisor.RetireSessionAsync
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 14c847f08d99ee8edaa72ad0c801123388bfd45b7506a04e48b1aaa95fe60b14
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sessionID`:** The identity of the world to stop, including any candidate preparing a replacement.

## Returns

True when no slot remains for this world. False if a transition or frame is in progress.
