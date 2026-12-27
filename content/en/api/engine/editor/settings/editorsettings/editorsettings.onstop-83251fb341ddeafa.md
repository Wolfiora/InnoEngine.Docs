---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.83251fb341ddeafa99db761f8bd0afc86fa35acb2d77cbc4421e0b5f6cda0085
symbol: engine:Inno.Editor.Settings:M:Inno.Editor.Settings.EditorSettings.OnStop(Inno.Editor.Interactions.EditorContext)
title: EditorSettings.OnStop
kind: api
owners:
- Inno.Editor.Settings
apiSurface: source-clr
sourceFingerprint: 74f0f4c634be8553b1f3b84be182dd055761a856be060aea337eb176cefe3d8f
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
