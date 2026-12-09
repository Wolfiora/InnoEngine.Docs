---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cfb3ef939737350a29e731ebd4ad7c3843b61134c9350841c183d943364cf47b
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorEventRecord
title: EditorEventRecord
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: a6ca6e8c22271bfa7366037d0b435706da1d58624ba2037971a40730ef02187b
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `cursor`:** The monotonically increasing journal cursor.

**Parameter `kind`:** The event family, such as `F:InnoEditor.Interactions.EditorEventKinds.ACTION`.

**Parameter `utcTime`:** The UTC time the event was recorded.

**Parameter `name`:** The action, state or other subject the event reports.

**Parameter `status`:** The outcome or state reported by the event.

**Parameter `values`:** Additional named string values.
