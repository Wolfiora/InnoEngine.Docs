---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.337b73f8aefcf3343eab16dc659ef9de2c6f8ea429a0896dfe5e91e3e4603b11
symbol: scripting:Inno.Editor.Settings:M:InnoEditor.Settings.ProjectSettingsEditor.CaptureEdit(System.Collections.Generic.IReadOnlyDictionary{InnoEngine.Settings.ProjectSettingID,InnoEngine.Serialization.ISerializable},System.Collections.Generic.IReadOnlySet{InnoEngine.Settings.ProjectSettingID},System.Guid,System.Int64)
title: ProjectSettingsEditor.CaptureEdit
kind: api
owners:
- Inno.Editor.Settings
apiSurface: editor-script
sourceFingerprint: 31d9e16c5220e0c56e1ce2916f802beb243e9e3bcac82cbedad912df36f2a6a3
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `values`:** Detached exact-type values keyed by protocol identity.

**Parameter `resets`:** Explicit override removals, or null for none.

**Parameter `expectedOwnerID`:** Owner identity captured before staging began.

**Parameter `expectedRevision`:** Effective revision captured before staging began; execution rejects intervening changes.

## Returns

A caller-owned argument for SettingsActionIDs.APPLY\_PROJECT.
