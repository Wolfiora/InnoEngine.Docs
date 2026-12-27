---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.625b2b611883460d9ec62ec82a87785be6c0e513467f50a744a6c6ad67c6dad2
symbol: engine:Inno.Editor.Automation:M:Inno.Editor.Automation.EditorAutomationClient.ConnectAsync(Inno.Editor.Automation.EditorAutomationSession,System.Threading.CancellationToken)
title: EditorAutomationClient.ConnectAsync
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 476af821a025cf588232eed5fcb3c4492ac255f44b425cb12dcecdf9693469e5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** Explicit discovery record. Its project, process and startup identity must also match the live endpoint.

**Parameter `cancellationToken`:** Cancels connection or handshake and releases the partially opened transport.

## Returns

An owned connected client. The caller must dispose it when finished or disconnected.
