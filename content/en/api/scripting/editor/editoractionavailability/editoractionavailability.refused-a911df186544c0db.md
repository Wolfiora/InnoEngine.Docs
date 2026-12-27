---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a911df186544c0db48638e8c5c854c599dd237da4c939d20d3463b5eec5c30f4
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionAvailability.Refused(InnoEditor.Interactions.EditorActionStatus,System.String)
title: EditorActionAvailability.Refused
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 97018b0be770fee6ba117fabb7035bcec27accaa3d5a4606d49469c9ab340116
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `status`:** A status other than Succeeded or Running.

**Parameter `reason`:** The reason that the action cannot execute.

## Returns

An availability that refuses execution with the supplied status and reason.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The status is not a refusal.

**Exception `T:System.ArgumentException`:** The reason is blank.
