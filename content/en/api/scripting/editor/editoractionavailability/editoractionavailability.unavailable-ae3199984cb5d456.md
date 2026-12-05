---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ae3199984cb5d456d84a38dfa364c0cdc38348325c8bfe459f3209d34680f1c3
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionAvailability.Unavailable(System.String)
title: EditorActionAvailability.Unavailable
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: a786cbf25d34387dad36ac288e781fa9d2c2d2ac4814dfd6748c0d606fa75b0a
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `reason`:** The concise refusal reason reported to presentation and automation clients.

## Returns

An Unavailable result carrying `reason`.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `reason` is empty.
