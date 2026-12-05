---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c32dd92dde7b116bb6c63baf9cadb76c00287d4f1069ff042177cd102e1d0f26
symbol: scripting:Inno.Editor.Settings:M:InnoEditor.Settings.ProjectSettingsEditor.GetComposedDefault(InnoEditor.Settings.ProjectSettingEditor)
title: ProjectSettingsEditor.GetComposedDefault
kind: api
owners:
- Inno.Editor.Settings
apiSurface: editor-script
sourceFingerprint: 6988a40e6afdcf278e385f8aa0e03988417ddf9f6cb3af3e9d237c7cf7db352b
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `definition`:** The active presentation whose default is requested.

## Returns

An isolated composed default value.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `definition` is `null`.

**Exception `T:System.InvalidOperationException`:** Thrown when the runtime setting definition is unavailable.
