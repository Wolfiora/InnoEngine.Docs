---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c3c07090e7caf1f6c5bcee364bcc390d7da9709432b322b55e8e3bb2f8d798c7
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionAvailability.Refused(Inno.Editor.Interactions.EditorActionStatus,System.String)
title: EditorActionAvailability.Refused
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 229b24284e04a7dc874184abe0748e2fededcafffe65e876470f739fedf1defa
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
