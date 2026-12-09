---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d605531141665ca7c410756f701e061eb0f779848bc86e983fbe0ddbbe78069c
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorModule.Update(InnoEditor.Interactions.EditorContext)
title: EditorModule.Update
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: e2d07ce63189bd15d23eac2aab6b2f6783b434c24d52d89bf0f790849f9704f9
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context containing the current frame state.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `context` is `null`.

**Exception `T:System.ObjectDisposedException`:** Thrown after the module has been disposed.

**Exception `T:System.InvalidOperationException`:** Thrown when the module is not started.
