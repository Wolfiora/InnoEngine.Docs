---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7960ac5b0987eacb8906f75ca81966756adc4b018c189c9ae69a8d527f7f3b8f
symbol: scripting:Inno.Build:M:InnoEditor.Build.BuildSettings.CreateDefault(System.String,System.String,InnoEditor.Build.BuildTargetID)
title: BuildSettings.CreateDefault
kind: api
owners:
- Inno.Build
apiSurface: editor-script
sourceFingerprint: 93f967cd6c4b23525ec75dd8a7a71559014f42e936bc0511d5a3a8f58fbaaeb8
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `projectName`:** The project directory name used for initial labels and output paths.

**Parameter `startupScene`:** The initial mount-qualified startup Scene, or an empty value when unavailable.

**Parameter `target`:** The host-appropriate initial build target.

## Returns

A newly owned build settings object.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `projectName` is empty or `target` is invalid.
