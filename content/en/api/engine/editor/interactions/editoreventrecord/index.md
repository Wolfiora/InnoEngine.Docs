---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.603bed84331cbae174cb690b845c22004190bbe0f716c7159da01216fb989391
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorEventRecord
title: EditorEventRecord
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 9bbb85dfe09b45179dbe46d1d4fe9bf8be51ba7ab7b35da4e072621a189742a4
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
