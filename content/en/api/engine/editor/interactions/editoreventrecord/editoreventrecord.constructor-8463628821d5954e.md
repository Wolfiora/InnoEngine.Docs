---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8463628821d5954ed2ebfdaa77a118ee676c775b076e446b5e9b6d3bd42954cd
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorEventRecord.#ctor(System.Int64,System.String,System.DateTime,System.String,System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})
title: EditorEventRecord.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: b8a16677288cf72b9bd19452cee7245fa3cec5c2ee59adbc3046c01858ecc3e6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `cursor`:** The monotonically increasing journal cursor.

**Parameter `kind`:** The event family, such as `F:Inno.Editor.Interactions.EditorEventKinds.C_ACTION`.

**Parameter `utcTime`:** The UTC time the event was recorded.

**Parameter `name`:** The action, state or other subject the event reports.

**Parameter `status`:** The outcome or state reported by the event.

**Parameter `values`:** Additional named string values.
