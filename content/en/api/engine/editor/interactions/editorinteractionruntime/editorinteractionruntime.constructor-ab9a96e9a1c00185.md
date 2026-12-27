---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ab9a96e9a1c00185732ca13afaca38c195abb9fa6de62815dda02b31de46e7a2
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInteractionRuntime.#ctor(Inno.Editor.Interactions.EditorContext,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Logging.LogRouter,System.Collections.Generic.IEnumerable{System.Object},System.Func{System.IDisposable},System.Collections.Generic.IEnumerable{System.String})
title: EditorInteractionRuntime.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 11e4ecc1356e8e32584391213f2a49757463fe121aef489a80521117543c3292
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

**Parameter `hostServices`:** Stable host-owned services that modules resolve through `P:Inno.Editor.Interactions.EditorContext.services` and other editor extension constructors may request by assignable contract. Services implementing `T:Inno.Editor.Interactions.IEditorShutdownParticipant` advance their own retirement after a client barrier.

**Parameter `enterExecution`:** Opens the owning product session for synchronous callbacks. Standalone catalogs may omit a session.

**Parameter `moduleIDs`:** Optional module IDs for a reduced host. Omit to discover all modules.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `context` or `hostServices` is `null`.
