---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.feb0646ab01bbcacad2a544360a5643962273f4a05b479cd76e90841bdb08535
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.RenderTargetStore.GetOutputStatus(Inno.Rendering.RenderTexture,System.UInt64)
title: RenderTargetStore.GetOutputStatus
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: a9ebcbeb624d2f6379c63fc136c9b377e56e0ee0455933f5e777115115add32c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** Persistent output whose render work is being checked.

**Parameter `frameIndex`:** Exact recorded render frame, not the current collecting frame.

## Returns

The artifact resolution outcome for that frame, or null for an absent, stale or released frame. A ready result requires a recorded write to this target.
