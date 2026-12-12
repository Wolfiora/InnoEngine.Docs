---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b43aeac8a65095b80825eff94923d13d406f0b099b870e468fb9596c14c741e9
symbol: scripting:Inno.Editor.Core:M:InnoEditor.Core.IEditorTextSemanticLanguage.OpenAsync(InnoEditor.Core.EditorTextSnapshot,System.Threading.CancellationToken)
title: IEditorTextSemanticLanguage.OpenAsync
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: 085dfec86d34f5d27b20a9e99ec4ff1981d5ad9eafc0cac7335ea1e9fa59de37
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `snapshot`:** The source revision to analyze without saving.

**Parameter `cancellationToken`:** A token that cancels preparation of this revision.

## Returns

The semantic revision, or null when project context is not available.
