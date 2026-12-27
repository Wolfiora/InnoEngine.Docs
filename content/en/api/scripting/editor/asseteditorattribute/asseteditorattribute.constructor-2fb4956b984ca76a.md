---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2fb4956b984ca76a364b6df44efd8be160da01e81c77403ecdf0fdea6a5e0b10
symbol: scripting:Inno.Assets.Pipeline:M:InnoEditor.Assets.AssetEditorAttribute.#ctor(System.Type,System.Boolean,System.Int32)
title: AssetEditorAttribute.Constructor
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: editor-script
sourceFingerprint: b81f070c93bf5dec3c7ada286d071e6413f3f1599b0d2be2843835bdbd487c1b
apiScope: Editor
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
