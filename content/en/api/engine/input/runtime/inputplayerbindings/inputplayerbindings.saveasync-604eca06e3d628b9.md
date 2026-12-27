---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.604eca06e3d628b9af91ef85bb0636648ed1d0f465e302b7448550116ba1e1c3
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputPlayerBindings.SaveAsync(Inno.Storage.IApplicationStorage,Inno.Core.Serialization.SerializationRegistry,Inno.Input.InputActionProfile,System.Collections.Generic.IReadOnlyList{Inno.Input.Runtime.InputPlayerBindings.Assignment},System.Threading.CancellationToken)
title: InputPlayerBindings.SaveAsync
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: 804ba2cad97850de8ee16787e6713c6cf5f5990a7f017dd2d1862a8b6e46140d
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

**Parameter `assignments`:** Unique assignments to existing slots. Pass an empty collection to clear overrides.

**Parameter `cancellationToken`:** Cancels the storage operation.

## Returns

A task that completes when the replacement is committed.

## Exceptions

**Exception `T:System.InvalidOperationException`:** An assignment is malformed, duplicate, or refers to a missing slot.

**Exception `T:System.IO.InvalidDataException`:** The encoded assignments exceed the override limit.
