---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4bedb5704e8bbb142bc76d00f33d70cd9b0739620d71151163b1331a955f139f
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorTextLanguages.Analyze(Inno.Editor.Interactions.IEditorInteractionHost,Inno.Editor.Core.EditorTextSnapshot,System.Threading.CancellationToken)
title: EditorTextLanguages.Analyze
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 5bfdb4995f6d529260b79e295f3bd7a344cf78f71e9d914de929bfd95b3a209a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `interactions`:** The workspace that owns the active provider generation.

**Parameter `snapshot`:** The detached source revision.

**Parameter `cancellationToken`:** A token that cancels analysis.

## Returns

The detached analysis, or null when the active provider does not supply synchronous analysis.
