---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.582ec52d89ff9e60a4ccaf4ffb7f6a7864110f5203a6ade5961ca88627ffc46e
symbol: engine:Inno.Extensibility.Reload:M:Inno.Extensibility.Reload.GenerationCoordinator.TryEnsureReady(System.String)
title: GenerationCoordinator.TryEnsureReady
kind: api
owners:
- Inno.Extensibility.Reload
apiSurface: source-clr
sourceFingerprint: f89dbe6882b13964f4c33b1181691ba084d2ed9a37cc8a46cb1684da82130578
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `operation`:** The operation included in rejection diagnostics.

## Returns

False only for transient readers. A generation transition or failure still rejects admission.

## Exceptions

**Exception `T:System.InvalidOperationException`:** A generation transition, retirement or terminal failure blocks admission.
