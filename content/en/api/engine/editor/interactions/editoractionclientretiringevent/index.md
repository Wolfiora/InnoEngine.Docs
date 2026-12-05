---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.42cc539d0c0bbbf21c722258029d2b3811953459f329cb91f6f4bf6942d4cf20
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorActionClientRetiringEvent
title: EditorActionClientRetiringEvent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 45a84abbc773657e4727ce06b315e7a922f025a2b11b545822e5c749ac519e7a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Published after unfinished history rolls back and before the client is forgotten. Feature owners must release their activities, must not consume this notification, and may report pending retirement to retain ownership for a retry. Handlers must be idempotent because retries repeat the notification.
