---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2b6bfcfb249d6c5a02c22cba49dd84e44cccea4adff0c5db633d81bd5077fff7
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.SetSelection(System.Collections.Generic.IEnumerable{Inno.Core.Identity.IdentityObject},Inno.Core.Identity.IdentityObject)
title: IEditorInteractionHost.SetSelection
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: a41066a1916566f0a32bedec8d1df312e170466167b65c6c558fa9408fa4236f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targets`:** Registered objects resolved for the current callback.

**Parameter `anchor`:** The range anchor, or null to use the first selected target.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The target collection or one member is null.

**Exception `T:System.InvalidOperationException`:** A target has no live identity registration.
