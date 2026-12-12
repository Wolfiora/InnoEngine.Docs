---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.112e3b3bb41f0616c4b626a79f27ae1766dfe4014babde7b6ad7841c44ff1ea1
symbol: scripting:Inno.Editor.Core:T:InnoEditor.Core.EditorTextSnapshot
title: EditorTextSnapshot
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: 0b7beb8f6608eab61d2e093c2ce75645e3799149f47986dee29c09175a3ed5a5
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
