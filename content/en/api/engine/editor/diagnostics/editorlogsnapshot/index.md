---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e7d6e8b7a9eeb7f73f0bede63f2213fb0be50b7c4db0852ea2c9da1511ea09b6
symbol: engine:Inno.Editor.Diagnostics:T:Inno.Editor.Diagnostics.EditorLogSnapshot
title: EditorLogSnapshot
kind: api
owners:
- Inno.Editor.Diagnostics
apiSurface: source-clr
sourceFingerprint: 8ab2ee31cbafbec3cb3172e1a3290ebc07b814de1815fbed05faf94f2dafc57f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `sequence`:** The monotonically increasing cursor of the entry.

**Parameter `kind`:** Whether the entry is a log or a published diagnostic.

**Parameter `level`:** The severity of the entry.

**Parameter `source`:** The display name of the producing source.

**Parameter `code`:** The diagnostic code, or an empty string for logs.

**Parameter `message`:** The entry message.

**Parameter `time`:** The time the entry was received.

**Parameter `file`:** The source file, or an empty string.

**Parameter `line`:** The one-based source line, or zero.

**Parameter `stackTrace`:** The captured stack trace, or an empty string.

**Parameter `session`:** The producing log session.
