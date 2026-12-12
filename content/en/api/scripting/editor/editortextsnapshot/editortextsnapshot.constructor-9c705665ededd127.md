---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9c705665ededd1278047f641c3a6b645fd72d24f175ff75214d71f9a92887a3d
symbol: scripting:Inno.Editor.Core:M:InnoEditor.Core.EditorTextSnapshot.#ctor(System.Guid,System.Guid,System.String,System.String,System.String,System.Boolean,System.Boolean,System.String)
title: EditorTextSnapshot.Constructor
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: c20e29e538dde336082520ba30ffabee2beb4572c6f388565bf15538e6a36c0c
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `documentID`:** The identity assigned by the shared Editor document service.

**Parameter `revision`:** The revision checked before a replacement is accepted by its document owner.

**Parameter `languageID`:** The stable identifier used to select the language provider, not its display name. An empty or unregistered identifier selects plain text.

**Parameter `assetPath`:** The authoritative mounted path of the source.

**Parameter `text`:** The current draft contents.

**Parameter `isReadOnly`:** Whether this source prevents edits.

**Parameter `isDirty`:** Whether the draft differs from its saved baseline.

**Parameter `message`:** An outstanding document error or conflict, or an empty string.
