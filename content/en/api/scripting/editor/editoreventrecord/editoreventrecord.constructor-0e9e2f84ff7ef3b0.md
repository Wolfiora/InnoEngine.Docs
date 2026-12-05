---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0e9e2f84ff7ef3b021ac96eedb77be3dea0f298bd26a608d2d44bb327e28fd9d
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorEventRecord.#ctor(System.Int64,System.String,System.DateTime,System.String,System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})
title: EditorEventRecord.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 873799030a80a83a4beb6fae385060cdcbd2780c9dd510b07b6cb21ef9816bf5
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `cursor`:** The monotonically increasing journal cursor.

**Parameter `kind`:** The event family, such as `F:InnoEditor.Interactions.EditorEventKinds.C_ACTION`.

**Parameter `utcTime`:** The UTC time the event was recorded.

**Parameter `name`:** The action, state or other subject the event reports.

**Parameter `status`:** The outcome or state reported by the event.

**Parameter `values`:** Additional named string values.
