---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.572a9d41dfe0bc25be4e8ad2d767848d9617e00de0d80c1145b081978091acbd
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionResult.Failure(Inno.Editor.Interactions.EditorActionStatus,System.String,Inno.Core.Diagnostics.Diagnostic)
title: EditorActionResult.Failure
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 966c83bb8edeb6dff71dfd429c4dff25d869fff066affa423cb93711a0023dfe
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `status`:** A status other than success or running.

**Parameter `message`:** The user-facing explanation.

**Parameter `diagnostic`:** Optional neutral detail shared with Diagnostics.

## Returns

An immutable failure result.

## Exceptions

**Exception `T:System.ArgumentException`:** The status describes success or the explanation is empty.
