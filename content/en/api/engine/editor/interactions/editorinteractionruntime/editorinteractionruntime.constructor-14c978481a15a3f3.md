---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.14c978481a15a3f3e3b5e7366d35db2d3f9ba50bf1eab0aa255b0e294f2a494b
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractionRuntime.#ctor(Inno.Editor.Core.EditorContext,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Logging.LogRouter,System.Collections.Generic.IEnumerable{System.Object})
title: EditorInteractionRuntime.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 63a090d41ad7494e9b58b962309d9e49148db2987aedf478b5d6243a34d4d834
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

**Parameter `hostServices`:** Stable host-owned services that editor extension constructors may request by assignable contract. Services implementing `T:Inno.Editor.Interactions.IEditorShutdownParticipant` advance their own retirement after a client barrier.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `context` or `hostServices` is `null`.
