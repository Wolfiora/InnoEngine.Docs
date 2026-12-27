---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.422f5ec4ce4643e582306f1dbf4fedf75d28dd87db02449eb21c7945ff3d85a0
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputModule.RegisterActionProcessor(System.String,Inno.Input.Runtime.InputBindingProcessor)
title: InputModule.RegisterActionProcessor
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: c9f7aaddf9ac7812f023eae939e4234935682fbcc24ff2ae8ca0aa758314404f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The case-sensitive stable protocol ID used by authored bindings.

**Parameter `processor`:** The processor borrowed until lease disposal or session retirement.

## Returns

An owner-thread lease that unregisters the processor when disposed.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The ID is already registered, or the call is outside a mutable session boundary.
