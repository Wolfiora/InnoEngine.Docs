---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b2ab35edb53c1f75503be2868c5afbad9f9311806887fdfcf2718d2eeb8db378
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetEditorAttribute.#ctor(System.Type,System.Boolean,System.Int32)
title: AssetEditorAttribute.Constructor
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 59d519ad3f2970eef01e84b402bb4eb5fa10906debacbfa6734caee3c9d451c4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assetType`:** The imported asset type handled by the editor.

**Parameter `useForChildren`:** Whether the editor may also handle assignable derived asset types.

**Parameter `priority`:** The tie-breaking priority after exactness and inheritance distance.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `assetType` is `null`.
