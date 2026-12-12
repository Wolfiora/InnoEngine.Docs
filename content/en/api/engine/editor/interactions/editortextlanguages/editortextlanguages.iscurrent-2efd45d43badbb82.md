---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2efd45d43badbb82fc7740370a1b3874d65427ce7112123f07210fc9528905fd
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorTextLanguages.IsCurrent(Inno.Editor.Interactions.IEditorInteractionHost,Inno.Editor.Core.EditorTextSnapshot,Inno.Editor.Core.EditorTextSnapshot,Inno.Editor.Core.IEditorTextLanguageProvider,System.Int64)
title: EditorTextLanguages.IsCurrent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: a9d1a28cb907cd907130d4d8106621f29bd2d891d1415766ff51f3524e551e37
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `interactions`:** The workspace that owns the active provider generation.

**Parameter `current`:** The current document snapshot, or null when no document is active.

**Parameter `requested`:** The source snapshot from which the query started.

**Parameter `provider`:** The provider that started the query.

**Parameter `inputRevision`:** The provider's external input revision when the query started.

## Returns

True only if the source revision and the registered provider inputs still match.
