---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ae91d429decf94268e47ddaf2a27ecc5ef370c88d85df04d99cd0213f31fd1ca
symbol: scripting:Inno.Assets.Pipeline:M:InnoEditor.Assets.IAssetChildWriter.Add``1(System.Guid,``0,InnoEditor.Assets.AssetChildPresentation,System.ReadOnlyMemory{System.Byte},InnoEditor.Assets.AssetDeploymentScope)
title: IAssetChildWriter.Add
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: editor-script
sourceFingerprint: 4e2b5bce509a28a07fad64b4c4ce0cadeb506422f1c76cfac270c1848bde88f2
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TAsset`:** The assignable child asset type. The concrete asset type must have a stable type identity.

## Parameters

**Parameter `localID`:** The persistent producer-local identity. Preserve this value across renames and reordering.

**Parameter `asset`:** The completed child object. The producer transfers ownership and must not mutate it after adding it.

**Parameter `presentation`:** The label and optional icon for editor presentation.

**Parameter `runtimePayload`:** The optional immutable payload read by the child at runtime.

**Parameter `deploymentScope`:** The child's deployment scope, further constrained by the parent source scope.
