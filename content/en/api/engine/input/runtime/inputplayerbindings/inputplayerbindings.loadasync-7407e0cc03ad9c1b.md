---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7407e0cc03ad9c1bdfd329ca18037de035b1d5057677cf51ae93f6fdf02832a8
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputPlayerBindings.LoadAsync(Inno.Storage.IApplicationStorage,Inno.Core.Serialization.SerializationRegistry,Inno.Input.InputActionProfile,System.Action{System.String},System.Threading.CancellationToken)
title: InputPlayerBindings.LoadAsync
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: 6976bfac78aba164198a6867296ea69626c29ce2ee4930dbaccf8a16fe040b2b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `storage`:** The Player's application-specific storage.

**Parameter `serialization`:** The active Player serialization registry.

**Parameter `profile`:** The deployed persistent action profile.

**Parameter `reportStaleSlot`:** Receives a diagnostic for each override whose authored slot no longer exists.

**Parameter `cancellationToken`:** Cancels the storage operation.

## Returns

The merged profile, or the authored profile when there is no stored override.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The authored profile or a stored assignment is invalid.

**Exception `T:System.IO.InvalidDataException`:** The stored payload exceeds the override size limit.
