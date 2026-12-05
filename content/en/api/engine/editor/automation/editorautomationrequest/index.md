---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8c3b32069b660217a8cf16d0e4109559c3dd79909e226fdd0d7f5ce865cbaa1e
symbol: engine:Inno.Editor.Automation:T:Inno.Editor.Automation.EditorAutomationRequest
title: EditorAutomationRequest
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: a3aa3a2e2fb631f75f7a77ad99a66063bab1be8796667b299289e169329fc377
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Protocol version two supports session-issued object addresses, actions, describe, query, execute, begin, commit, cancel, operation and batch. A session validates request identity before dispatch. Batch steps may refer only to earlier named action results. Arrays and JSON belong to the caller until the protocol copies them; do not mutate a request during dispatch.
