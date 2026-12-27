---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.dd58cfcfeb13f939d1f66668858819c6ddd512ed6bdad9a31112a74ecbb93b6c
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.EditorTargetDeclarations.Declare``1(System.Type,System.Type,System.String,System.Int32)
title: EditorTargetDeclarations.Declare
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 59d2a380bbeb0aa7335a2f290b42ef42b2e28d898d74451384913f55e82e1c0e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TEditor`:** The contract required by the declaration.

## Parameters

**Parameter `provider`:** The type carrying the declaration.

**Parameter `target`:** The type being edited.

**Parameter `property`:** The property name for a drawer, or null for a whole object.

**Parameter `priority`:** The selection priority for editors that support ranked matches.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The provider or target is null.

**Exception `T:System.InvalidOperationException`:** The provider cannot implement the contract or another declaration already owns the same match.
