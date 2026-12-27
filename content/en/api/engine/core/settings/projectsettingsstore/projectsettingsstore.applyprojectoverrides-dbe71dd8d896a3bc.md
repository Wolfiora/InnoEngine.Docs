---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.dbe71dd8d896a3bc6eb9eb4708ff3027c9f0fa5058971a94c32698aab90e3ec6
symbol: engine:Inno.Core.Settings:M:Inno.Core.Settings.ProjectSettingsStore.ApplyProjectOverrides(System.Collections.Generic.IReadOnlyDictionary{Inno.Core.Settings.ProjectSettingID,Inno.Core.Serialization.ISerializable},System.Collections.Generic.IReadOnlySet{Inno.Core.Settings.ProjectSettingID},System.Collections.Generic.IReadOnlyList{Inno.Core.Settings.ProjectSettingRecord})
title: ProjectSettingsStore.ApplyProjectOverrides
kind: api
owners:
- Inno.Core.Settings
apiSurface: source-clr
sourceFingerprint: a3566b25b273739e72b792c2896fed1f5c6ccb53dcf70099bba5763ed117bd68
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `values`:** Setting values keyed by stable protocol identity.

**Parameter `resets`:** Setting identities whose project overrides are removed.

**Parameter `isolated`:** Complete replacement records validated by the authoring generation for types absent from this process.

## Returns

`true` when the native document changed.
