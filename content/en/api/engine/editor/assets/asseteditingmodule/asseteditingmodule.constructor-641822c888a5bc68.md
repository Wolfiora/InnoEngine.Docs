---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.641822c888a5bc68f9c7e1e582b10d64750bd7f9acdf2adee8786e75c0ea4829
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetEditingModule.#ctor(Inno.Editor.Interactions.IEditorInteractionHost,Inno.Assets.Pipeline.AssetPipeline,Inno.Plugins.Authoring.PluginEnvironment,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Logging.LogRouter)
title: AssetEditingModule.Constructor
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: f2dc05d51ffbee4b58db941c9f42518a6049b0285e3e60455e9616d417d7b6f2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `interactions`:** The active editor interaction entry point.

**Parameter `pipeline`:** The isolated authoring asset pipeline used by browser operations.

**Parameter `plugins`:** The active Plugin catalog that authoritatively identifies Plugin-owned source mounts.

**Parameter `types`:** The active type catalog used to build extension registry snapshots.

**Parameter `logs`:** The application log router used for Asset Browser operation diagnostics.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when any required service is `null`.
