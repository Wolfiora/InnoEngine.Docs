---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7310bd52bd9466cd385f6bdce1d40a7863b559a383e9d33f8853cc28ec6b87f4
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanel.Detach(InnoEditor.Interactions.EditorContext)
title: EditorPanel.Detach
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 746ca12c630199eae02d90e8e324ecbc373c7e61235a6cd2fef63ab8b0e5ad9b
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the runtime being detached.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `context` is `null`.

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** Panel work is still active. The owner must retain the panel and its dependencies and retry detachment.

## Remarks

Also compensates partial attachment. Completed detachment is idempotent; a pending panel cannot draw.
