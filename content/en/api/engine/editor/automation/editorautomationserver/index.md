---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8d880b3c6937a1e9ddacc063f854abfcec1be44ea84c61ef9a6c011f3c3ed954
symbol: engine:Inno.Editor.Automation:T:Inno.Editor.Automation.EditorAutomationServer
title: EditorAutomationServer
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 728c4116ff8271cde0dc7ca22345690977ba11fdd55decaae8b01ddb16293997
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Transport workers handle only neutral messages. Construct, Pump and Dispose on the Editor owner thread. Stop admission and retire this server before scene/query/action services. A pending retirement retains ownership for a later Dispose retry; it does not permit unloading services underneath active work.
