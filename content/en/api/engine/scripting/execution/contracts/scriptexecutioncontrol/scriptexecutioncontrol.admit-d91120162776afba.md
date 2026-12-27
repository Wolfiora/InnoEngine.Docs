---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d91120162776afba7fe1a596b07febcc6b8f5a73107fdccf23c0389564dd2d4c
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionControl.Admit(System.ReadOnlyMemory{System.Byte})
title: ScriptExecutionControl.Admit
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 20759b6debe58c42da7c65408bb29ce072baca84d475854aa974c5e3cc097fc8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `message`:** The control frame received from the Editor.

## Returns

The validated operation and borrowed input for its first frame.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The message is malformed, stale or duplicated.
