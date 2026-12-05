---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a31bd4d2fcf682272ddc8295f21d9c44e058a1a249a98240657c5e1d2d769181
symbol: engine:Inno.Runtime:M:Inno.Runtime.EngineHost.CreateHostPipeline(System.Collections.Generic.IReadOnlyList{Inno.Runtime.Contracts.RuntimeSubsystemBinding})
title: EngineHost.CreateHostPipeline
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: bfb7b5f279e9e17379ec60875120c01a1d76fd4b44aa71fa1bb2b48b0c04a06c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `bindings`:** The complete host binding set; session-lifetime bindings are rejected.

## Returns

A pipeline owned by this EngineHost and borrowed by the application's Shell.

## Exceptions

**Exception `T:System.ObjectDisposedException`:** The engine host is disposed.
