---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.22626a6163d6e806b86d1f1e5b8ce348cb1f227707ab9d6c42dfa0d9b9b4e3b8
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.BeginExtensionReload
title: Renderer.BeginExtensionReload
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 399a893472bdfee7945e2b4add1050662368f34a1d7e972f3324eca5320d3a48
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

A transaction that preserves the active generation until its candidate is explicitly completed.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown during an open frame, during retirement, after a terminal generation failure, or while another rendering reload transaction is active.
