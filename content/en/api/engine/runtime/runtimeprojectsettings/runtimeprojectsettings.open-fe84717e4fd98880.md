---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fe84717e4fd98880629dafddcb2e535093caac52160a3054396884fc3fe66324
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeProjectSettings.Open(Inno.Content.IRuntimeContentStore,Inno.Runtime.EngineHost,Inno.Core.Settings.ProjectID,Inno.Core.Serialization.SerializationContext,System.Collections.Generic.IReadOnlyList{Inno.Core.Settings.ProjectSettingsContributor})
title: RuntimeProjectSettings.Open
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 2e726fe12f15a754bc03d46839eaf4c2fea352cd0216b5051cbfeef0f172f0ed
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `content`:** The verified content store that contains the project document.

**Parameter `host`:** The runtime host that owns the active type and serialization generation.

**Parameter `defaultProjectID`:** The project namespace when the document does not override it.

**Parameter `context`:** The complete serialization context supplied by the runtime asset owner.

**Parameter `contributors`:** The dependency-ordered default settings contributions.

## Returns

A caller-owned settings store.
