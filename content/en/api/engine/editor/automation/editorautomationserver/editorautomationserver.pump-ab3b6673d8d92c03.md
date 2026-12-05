---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ab3b6673d8d92c034bf09ef36103e9b858fe3257a4e6260d275069475782d7ac
symbol: engine:Inno.Editor.Automation:M:Inno.Editor.Automation.EditorAutomationServer.Pump(System.Int32)
title: EditorAutomationServer.Pump
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 83c75e3a66d79c7738ded8e3189fa19d04ce51239b576a307e479c4ac9b7244a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `maximumRequests`:** Positive owner-thread work budget for this pump.

## Returns

Number of messages handled. Repeated requests return their retained result without executing again.

## Remarks

A disconnected client whose retirement is still pending stays owned by its connection and is released on a later pump; other connections continue to be served.
