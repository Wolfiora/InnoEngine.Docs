---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1f3acbfc9891fd4302e39d0a4d37a5a91d9aad8acca5704e1bf2dd02f9121524
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractionRuntime.#ctor(Inno.Editor.Interactions.EditorContext,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Logging.LogRouter,System.Collections.Generic.IEnumerable{System.Object})
title: EditorInteractionRuntime.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: fc96cf039cc588cb4e641b12d1df3fdccb49671072af7215129b32161b1222b3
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
