---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9f0cea621d98eeef1c727ecad6e279d340a933f067b7842fb2174817b305077e
symbol: engine:Inno.Editor.Diagnostics:M:Inno.Editor.Diagnostics.EditorLogSnapshot.#ctor(System.Int64,Inno.Editor.Diagnostics.EditorConsoleEntryKind,Inno.Core.Logging.LogLevel,System.String,System.String,System.String,System.DateTime,System.String,System.Int32,System.String,System.String)
title: EditorLogSnapshot.Constructor
kind: api
owners:
- Inno.Editor.Diagnostics
apiSurface: source-clr
sourceFingerprint: c56c0a64a8d78b2d74eba0206978f7abea72540e736c0b649bebaeb086ea0555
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
