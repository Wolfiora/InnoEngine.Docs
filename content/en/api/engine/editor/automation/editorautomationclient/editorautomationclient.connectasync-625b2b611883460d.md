---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.625b2b611883460d9ec62ec82a87785be6c0e513467f50a744a6c6ad67c6dad2
symbol: engine:Inno.Editor.Automation:M:Inno.Editor.Automation.EditorAutomationClient.ConnectAsync(Inno.Editor.Automation.EditorAutomationSession,System.Threading.CancellationToken)
title: EditorAutomationClient.ConnectAsync
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 3899339da2856ffe5854998070103724f367f545ccdac187419ef8cb0b5d806a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** Explicit discovery record, whose session-qualified pipe name is validated before connecting.

**Parameter `cancellationToken`:** Cancels connection or handshake and releases the partially opened transport.

## Returns

An owned connected client. The caller must dispose it when finished or disconnected.
