---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5c70745785b1740f386bc3d69bd819e9dd239c52ab206358bd9c4d2cb953cd3d
symbol: engine:Inno.Runtime.Contracts:M:Inno.Runtime.Contracts.RuntimeContext.#ctor(Inno.Core.Events.EventDispatcher,Inno.Core.Diagnostics.DiagnosticHub,Inno.Core.Identity.IdentityAllocator,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Execution.LifetimeScope,System.Boolean,Inno.Runtime.Contracts.IRuntimeModules,Inno.Runtime.Contracts.IRuntimeServices,Inno.Runtime.Contracts.IRuntimeContent)
title: RuntimeContext.Constructor
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: source-clr
sourceFingerprint: 4c3663dc526368d862a53637bdb259773af87123543409236cc3d924fd9db94c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `events`:** The owner event dispatcher.

**Parameter `diagnostics`:** The shared diagnostic state owner.

**Parameter `identities`:** The isolated identity domain.

**Parameter `types`:** The active extension type catalog.

**Parameter `resources`:** The pipeline-owned construction lifetime.

**Parameter `isEditMode`:** Whether simulation belongs to an authoring session.

**Parameter `modules`:** The pipeline lookup during callbacks.

**Parameter `services`:** Services supplied by the composition root for this session.

**Parameter `content`:** The content deployment, when available.

## Exceptions

**Exception `T:System.ArgumentNullException`:** A required foundation service is null.
