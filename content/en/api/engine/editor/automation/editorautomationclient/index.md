---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6a58d718ccebc08dfdce39ef63aa620958e9ec18fde9080c1ee7f5380f6ca765
symbol: engine:Inno.Editor.Automation:T:Inno.Editor.Automation.EditorAutomationClient
title: EditorAutomationClient
kind: api
owners:
- Inno.Editor.Automation
apiSurface: source-clr
sourceFingerprint: 169b8244c19b170e199a959b7ac7b382ed61c8dce7c365c31828bff0495575ce
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Requests are serialized on the connection. Transport failure after sending has an unknown outcome; reconnect and query the original request identity instead of creating another mutation automatically. Disposing or canceling an in-flight exchange disconnects this client and cancels its unfinished edit on the Editor thread.
