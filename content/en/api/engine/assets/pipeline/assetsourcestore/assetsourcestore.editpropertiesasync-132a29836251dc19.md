---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.132a29836251dc196554f99f1aea07e60b2720f9da358a851d4b4c173e39ed6c
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetSourceStore.EditPropertiesAsync(System.Guid,System.Guid,System.Guid,Inno.Assets.Pipeline.ElementEditorProperty[],Inno.Assets.Pipeline.ElementEditorMode,Inno.Assets.Pipeline.AssetEditorInput,System.String,System.Threading.CancellationToken)
title: AssetSourceStore.EditPropertiesAsync
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: d3e245fdc69c78776f831714b677710234bcce9cc62daad6877dcf1ea420e9c3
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

**Parameter `property`:** Exact registered drawer name, or empty for an element inspector.

**Parameter `cancellationToken`:** Retires a pending presentation.

## Returns

The neutral presentation and proposed field changes.
