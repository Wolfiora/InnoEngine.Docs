---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b615dbb285e7e767f60a13599178cf508ef6d05b277c152f7c525af72b79064a
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModule.OnStop(Inno.Editor.Interactions.EditorContext)
title: EditorModule.OnStop
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 9f05d5a4bbf232eebd4c98ebc713c1dd7b1dc365d9b0b6fca044e831a78c22d7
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
