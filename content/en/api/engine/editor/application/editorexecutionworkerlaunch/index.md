---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5ed699d4d270263175692ab311ee71da61ca6820512ce31504a79d848903f214
symbol: engine:Inno.Editor.Application:T:Inno.Editor.Application.EditorExecutionWorkerLaunch
title: EditorExecutionWorkerLaunch
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: b66f896476143744275e4d9771f66f77898b56d25f9f85973d04123a7f0d9135
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `productBuildID`:** The build identity used by both ends of the private connection.

**Parameter `createStartInfo`:** Creates fresh launch options for the opened project. The supervisor appends the worker role.

**Parameter `receivePresentation`:** Consumes platform presentation metadata from the authenticated worker. The process is borrowed during the callback.

**Parameter `retirePresentation`:** Releases pending platform presentation for a generation after its process exits.
