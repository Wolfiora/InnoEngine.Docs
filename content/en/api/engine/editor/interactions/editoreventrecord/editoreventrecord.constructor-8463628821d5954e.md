---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8463628821d5954ed2ebfdaa77a118ee676c775b076e446b5e9b6d3bd42954cd
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorEventRecord.#ctor(System.Int64,System.String,System.DateTime,System.String,System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})
title: EditorEventRecord.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: da7e4ad23042af392d832f87580e550dee444bbe8f01edac03a08191a9c895d5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `cursor`:** The monotonically increasing journal cursor.

**Parameter `kind`:** The event family, such as `F:Inno.Editor.Interactions.EditorEventKinds.ACTION`.

**Parameter `utcTime`:** The UTC time the event was recorded.

**Parameter `name`:** The action, state or other subject the event reports.

**Parameter `status`:** The outcome or state reported by the event.

**Parameter `values`:** Additional named string values.
