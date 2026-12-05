---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b9eafc659f15a07d7ba47468a76ee5dabc1069de759b2c4e7afb2f2df0c5c4cf
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorShutdownParticipant.OnRetirementPending(System.Exception)
title: IEditorShutdownParticipant.OnRetirementPending
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: d1d33286cc15a43daaedc6cbb7ee96198b4c49092c8fbf12842ae7b706a721d7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `pendingRetirement`:** The retryable action-client retirement failure.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The pending retirement is null.

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** Owned work remains pending or could not be advanced.
