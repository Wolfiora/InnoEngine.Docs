---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8f4c27d02601478e5c488cd2c36fda43bef9025a8a4497e7a4ba2e93e35f9bb7
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetSourceStore.EditPropertiesAsync(System.Guid,System.Guid,System.Guid,Inno.Assets.Pipeline.ElementEditorProperty[],Inno.Assets.Pipeline.ElementEditorMode,Inno.Assets.Pipeline.AssetEditorInput,System.Threading.CancellationToken)
title: AssetSourceStore.EditPropertiesAsync
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 95cad1e62e8b03d85ee90907148e2620742ec2acd96a92dea1f38de567a0ff9a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** Inspected element identity.

**Parameter `typeID`:** Registered concrete type.

**Parameter `revision`:** Owner revision supplied by the caller.

**Parameter `fields`:** Detached field values and permissions.

**Parameter `mode`:** Scene mode captured with the fields.

**Parameter `input`:** Current control input.

**Parameter `cancellationToken`:** Retires a pending presentation.

## Returns

The neutral presentation and proposed field changes.
