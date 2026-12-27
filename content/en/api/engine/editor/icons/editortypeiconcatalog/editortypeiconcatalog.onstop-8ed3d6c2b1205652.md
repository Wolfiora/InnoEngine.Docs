---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8ed3d6c2b120565243af07b12220af10da3d8223d37067975cf8265a085f4b67
symbol: engine:Inno.Editor.Icons:M:Inno.Editor.Icons.EditorTypeIconCatalog.OnStop(Inno.Editor.Interactions.EditorContext)
title: EditorTypeIconCatalog.OnStop
kind: api
owners:
- Inno.Editor.Icons
apiSurface: source-clr
sourceFingerprint: 3d08898698a5b53e9a08ad1ff69ac4ccf8525180383f733fe3d040a17e15259f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the runtime being stopped.

## Remarks

This includes partial startup compensation. Pending retirement must throw RetirementPendingException and preserve unfinished ownership; completed steps must be idempotent across retries.
