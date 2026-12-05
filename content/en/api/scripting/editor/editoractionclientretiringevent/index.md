---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.baa8ee5ce014257ec5a7cd0490e06c08e92052c0038463924bd7c497a68f7cab
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorActionClientRetiringEvent
title: EditorActionClientRetiringEvent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: d3d6da5fc14ef15ae6ac9570cdc8d2ecac76ef535272fece13e944972119c464
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Published after unfinished history rolls back and before the client is forgotten. Feature owners must release their activities, must not consume this notification, and may report pending retirement to retain ownership for a retry. Handlers must be idempotent because retries repeat the notification.
