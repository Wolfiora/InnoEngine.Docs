---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a9e3b698b2bad458d411c232c737c17735b43dbaa1f1a6134b036b8844215e7d
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaPresentationProvider.CreateContext(Inno.Adapter.Presentation.PresentationBackendOptions)
title: AvaloniaPresentationProvider.CreateContext
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 2dcf2d80e5961f682cf886ecab4973390a83c8d61a920119c66ada84129079af
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `options`:** Externally owned platform and rendering resources, together with the requested presentation policy.

## Returns

A new context whose caller must dispose it before releasing the supplied resources. Providers must not return null.

## Exceptions

**Exception `T:System.NotSupportedException`:** The host resources or requested features are incompatible with this implementation.
