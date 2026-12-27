---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.inno.scripting.reload.4347b096f0fa86c8
symbol: engine:Inno.Scripting.Reload:T:Inno.Scripting.Reload.ScriptReloadProgress
title: ScriptReloadProgress
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 44c06c70fa581c977c9f4a9682bb122bddd53132c59cb892a093d518cba7e922
contracts:
- project.inno-scripting-reload

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
aliases: []
---

## Parameters

**Parameter `operationID`:** The host-local reload request sequence; zero precedes the first request.

**Parameter `fraction`:** The fraction through compilation and activation.

**Parameter `stage`:** The actual stage or terminal diagnostic.

**Parameter `cancellationRequested`:** Whether cancellation has been requested and still requires owned work to drain.

**Parameter `canCancel`:** Whether this exact operation currently admits cancellation.

**Parameter `isApplying`:** Whether the host is preparing or publishing a replacement generation.
