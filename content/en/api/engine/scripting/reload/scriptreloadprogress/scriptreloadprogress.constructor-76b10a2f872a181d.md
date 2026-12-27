---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.76b10a2f872a181d515e1303ac16a80f66dc04e9711248e5e9dae6a2ad843f0f
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptReloadProgress.#ctor(System.Int64,System.Single,System.String,System.Boolean,System.Boolean,System.Boolean)
title: ScriptReloadProgress.Constructor
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 4f5ca7c6be9f9ad2ea46cadec1df65480538e05cf26489115b84e63c2cef4ed3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `operationID`:** The host-local reload request sequence; zero precedes the first request.

**Parameter `fraction`:** The fraction through compilation and activation.

**Parameter `stage`:** The actual stage or terminal diagnostic.

**Parameter `cancellationRequested`:** Whether cancellation has been requested and still requires owned work to drain.

**Parameter `canCancel`:** Whether this exact operation currently admits cancellation.

**Parameter `isApplying`:** Whether the host is preparing or publishing a replacement generation.
