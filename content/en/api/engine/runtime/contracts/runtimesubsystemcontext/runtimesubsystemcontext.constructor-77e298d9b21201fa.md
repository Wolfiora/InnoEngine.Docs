---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.77e298d9b21201fa0e4cd0ea29016cf135e65c1870ec4949850ef3455f211a45
symbol: engine:Inno.Runtime.Contracts:M:Inno.Runtime.Contracts.RuntimeSubsystemContext.#ctor(Inno.Core.Events.EventDispatcher,Inno.Core.Diagnostics.DiagnosticHub,Inno.Core.Identity.IdentityAllocator,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Execution.LifetimeScope,Inno.Runtime.Contracts.RuntimeSubsystemLifetime,System.Boolean)
title: RuntimeSubsystemContext.Constructor
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: source-clr
sourceFingerprint: 564c5fc840d50decc0572f18edf072d2f8126d896d2c8bcac805382ff68f7259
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

**Parameter `lifetime`:** The scope in which created subsystems will live.

**Parameter `isEditMode`:** Whether simulation belongs to an authoring session.

## Exceptions

**Exception `T:System.ArgumentNullException`:** A required foundation service is null.
