---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fb681ac4acae09b02462a630834ec6edf1dd564b6049d80fa20ac336f4d541ff
symbol: engine:Inno.Build.SupportPacks.Core:M:Inno.Build.SupportPacks.PlayerSupportPackFiles.CopyCompositionInputsAsync(Inno.Build.SupportPacks.PlayerSupportPackBuildContext,System.String,System.String,System.Collections.Generic.IReadOnlyList{System.String},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},System.Threading.CancellationToken)
title: PlayerSupportPackFiles.CopyCompositionInputsAsync
kind: api
owners:
- Inno.Build.SupportPacks.Core
apiSurface: source-clr
sourceFingerprint: 438c2ec602b567cd123a1990ca7dd6f35f006aeae8eb3c0707650c3a04b337af
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The selected checkout, SDK and preparation lifetime.

**Parameter `project`:** The Player project built in the preparation workspace.

**Parameter `playerDirectory`:** The isolated template input directory.

**Parameter `buildProperties`:** The MSBuild property arguments used by the Player build.

**Parameter `environment`:** Optional explicitly selected SDK environment.

**Parameter `cancellationToken`:** Cancels analyzer path evaluation and staging.

## Returns

Completion after staging the generators and the SDK selection.

## Exceptions

**Exception `T:System.IO.FileNotFoundException`:** A required built generator is absent.
