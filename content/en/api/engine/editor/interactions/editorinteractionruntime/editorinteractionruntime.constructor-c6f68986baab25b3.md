---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c6f68986baab25b3516bf1aa73a1032bca13cedc32f56233afe746b0b7fd6346
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractionRuntime.#ctor(Inno.Editor.Interactions.EditorContext,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Logging.LogRouter)
title: EditorInteractionRuntime.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: a2bdad6f2c7b7b457a3c60f700ee4dec6822d02e086272e424f317e56c7e7bd4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The passive editor context shared with the presentation backend.

**Parameter `types`:** The type catalog that owns editor extension generations.

**Parameter `logs`:** The host-owned logging router used by editor infrastructure.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `context` or `logs` is `null`.
