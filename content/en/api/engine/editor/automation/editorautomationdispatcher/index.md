---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.af830d03bfb4efa5486e8ba8f8390be207b53cbe02b4d77ff106d1d84f7ec97d
symbol: engine:Inno.Editor.Automation:T:Inno.Editor.Automation.EditorAutomationDispatcher
title: EditorAutomationDispatcher
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 45eb53e557b1cd8df956ce751139954ce9edef4697c6ab0ae113df5ea0bbd8a4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Construct, dispatch and dispose on one Editor owner thread. The transport owns session admission and duplicate-request handling before calling this dispatcher. Dispose cancels this client's unfinished edit; committed edits remain in History. No alternate editing implementations or object-reflection protocol is provided.
