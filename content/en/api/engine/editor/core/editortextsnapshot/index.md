---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3e91fcbd84d49435744b9b7e84d49f4727857c1a0996c6bdc1f2a3d29c6785f8
symbol: engine:Inno.Editor.Core:T:Inno.Editor.Core.EditorTextSnapshot
title: EditorTextSnapshot
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: 9cbdace1c5d98a3b5a4ed19f993e684a7828b0532dcc04d9735dbe28c6eab806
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
