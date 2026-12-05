---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.aba98588a85ed240572184b69a5501946bd2bdda4b359cb3eb4f9e95c37a7636
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeSubsystemPipeline.TryGetSubsystem``1(``0@)
title: RuntimeSubsystemPipeline.TryGetSubsystem
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: f73cb672aca7c2d245e07979a1183cc486f97a5e888c06886ed79d6cbd94f6b6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TFeature`:** The subsystem contract or concrete subsystem type that this composition may omit.

## Parameters

**Parameter `subsystem`:** The unique compatible subsystem, or `null` when none is active.

## Returns

`true` when exactly one compatible subsystem is active.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown when more than one compatible subsystem is active.

**Exception `T:System.ObjectDisposedException`:** Thrown after this pipeline has been disposed.
