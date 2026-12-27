---
uid: api.directory.engine.ui.runtime
title: "Runtime"
kind: landing
owners: []
---

# Runtime

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [IUICompositionAdmission](iuicompositionadmission/index.md) | Consumes UI-neutral screen-space composition submissions after world color and before present. |
| [UICompositionAdapter](uicompositionadapter/index.md) | Adapts one T:Inno.UI.Runtime.UIRenderSurface frame stream into versioned submissions for an T:Inno.UI.Runtime.IUICompositionAdmission. |
| [UICompositionRetirement](uicompositionretirement/index.md) | Describes deterministic retirement of one UI composition stream and all remaining owned resources. |
| [UICompositionSubmission](uicompositionsubmission/index.md) | Describes one UI-neutral composition submission targeting a post-world-color, pre-present render stage. |
| [UIDocumentResources](uidocumentresources/index.md) | Owns one UI backend and keeps font artifacts alive until its documents or contexts retire. |
| [UIModule](uimodule/index.md) | Owns retained UI contexts, imported font leases, and current-frame input for one runtime session. |
| [UIRenderSurface](uirendersurface/index.md) | Owns one screen-space UI context and its neutral frame stream for one view. |

