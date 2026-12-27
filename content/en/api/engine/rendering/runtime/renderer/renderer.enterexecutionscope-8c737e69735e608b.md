---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8c737e69735e608b9cf52a2db44309283af6be2bb5da1adb310ee6bf04f04d93
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.EnterExecutionScope
title: Renderer.EnterExecutionScope
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: bce233fc6c12df22ff01834062405e7aec20dba9010febeacb623abbd29e317c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

A strict last-in-first-out execution scope owned by the caller.

## Exceptions

**Exception `T:System.ObjectDisposedException`:** Thrown when this rendering runtime has been disposed.

**Exception `T:System.InvalidOperationException`:** Retirement has started or generation cleanup has faulted the owner.
