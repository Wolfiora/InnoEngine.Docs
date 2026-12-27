---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.28d7557a0b6a49a4566ee2594d958a57a1a7dcfd530c8b79809275b024a7a7dd
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorExecutionWorkerLaunch.#ctor(System.Guid,System.Func{System.String,System.Diagnostics.ProcessStartInfo},System.Action{System.Guid,System.Int64,System.Diagnostics.Process,System.ReadOnlyMemory{System.Byte}},System.Action{System.Guid,System.Int64})
title: EditorExecutionWorkerLaunch.Constructor
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: b7216ab453555f594551aef324e78e9f4d021ab565d9b663c6fbb94d582eb151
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
