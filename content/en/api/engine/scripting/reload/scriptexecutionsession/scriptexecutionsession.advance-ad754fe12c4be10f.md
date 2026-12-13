---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ad754fe12c4be10fdf16da6d2144f562d1661dde62aec596e055cb650b02bfeb
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionSession.Advance(System.Single,System.ReadOnlyMemory{System.Byte},System.Nullable{System.ValueTuple{System.Int32,System.Int32}})
title: ScriptExecutionSession.Advance
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: b041a83872ce89739a6473c13dbee1fe63c834af51e05651061c8502781eaac4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `deltaTime`:** Frame interval in seconds.

**Parameter `input`:** Bounded input for this frame only.

**Parameter `size`:** Requested Game View dimensions in pixels, or null for simulation only.

## Returns

The latest completed image, or null when no image is available.
