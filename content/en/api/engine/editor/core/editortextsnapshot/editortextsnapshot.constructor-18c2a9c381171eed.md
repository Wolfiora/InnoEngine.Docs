---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.18c2a9c381171eedf151890c26080c7f1a31e55e198c3d4c788b0f980814e88f
symbol: engine:Inno.Editor.Core:M:Inno.Editor.Core.EditorTextSnapshot.#ctor(System.Guid,System.Guid,System.String,System.String,System.String,System.Boolean,System.Boolean,System.String)
title: EditorTextSnapshot.Constructor
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: 11ad5ba16ea5c941cf3587f668fa6ba9c30b37eccef7b0db6aa49f2d4602de63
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
