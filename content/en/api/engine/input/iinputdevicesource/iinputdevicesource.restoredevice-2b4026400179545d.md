---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2b4026400179545d81a1ba2a6c42f3b1e5714dfe3a6b14282f5958ee00dea814
symbol: engine:Inno.Input:M:Inno.Input.IInputDeviceSource.RestoreDevice(System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,System.Double})
title: IInputDeviceSource.RestoreDevice
kind: api
owners:
- Inno.Input
apiSurface: source-clr
sourceFingerprint: 1d79f9dc5ffc1ba52f3d43b6392418c66a5859b295ff1e8bca99ab2ec48be99c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `typeID`:** A stable device protocol identifier.

**Parameter `controls`:** Detached initial control values. The source copies them before returning.

## Returns

A new session-local connection owned by the provider.
