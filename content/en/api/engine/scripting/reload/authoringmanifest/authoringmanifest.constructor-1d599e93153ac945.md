---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1d599e93153ac9452b8e2b9372672c4d979329ac14c27cec9a58fb371f387788
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.AuthoringManifest.#ctor(System.Int64,System.Collections.Generic.IReadOnlyList{Inno.Scripting.Api.AuthoringCommand},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Api.AuthoringImporter},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Reload.AuthoringType},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Api.AuthoringPanel},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Api.AuthoringLanguage},System.Collections.Generic.IReadOnlyList{System.String},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Api.AuthoringInspector},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Reload.AuthoringModule},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Api.AuthoringAction},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Api.AuthoringTextQuery},System.Collections.Generic.IReadOnlyList{Inno.Assets.Pipeline.AuthoringContributor},System.Collections.Generic.IReadOnlyList{Inno.Assets.Pipeline.AuthoringDataType},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Api.AuthoringSetting},System.Collections.Generic.IReadOnlyList{Inno.Assets.Pipeline.AuthoringAssetTemplate})
title: AuthoringManifest.Constructor
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 98b97d169b74f64b8c946522b168fb4c244757a781a423723e13970ee9c95177
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `revision`:** The candidate generation used to reject stale commands.

**Parameter `commands`:** Action descriptions available to the workbench.

**Parameter `importers`:** Import declarations routed through the asset pipeline.

**Parameter `types`:** Stable type and property declarations without runtime assembly references.

**Parameter `panels`:** Host-rendered panel declarations.

**Parameter `languages`:** Text completion services.

**Parameter `historyKinds`:** History protocols supported by the worker.

**Parameter `inspectors`:** Host-rendered property captions by stable target identity.

**Parameter `modules`:** Project feature configuration declarations and verified plugin ownership.

**Parameter `actions`:** Targetless commands with their presentation and input requirements.

**Parameter `queries`:** Read-only text query declarations.

**Parameter `contributors`:** Child producers dispatched alongside parent import.

**Parameter `dataTypes`:** Native source creation templates.

**Parameter `settings`:** Editor settings backed by the host document.

**Parameter `templates`:** Asset creation declarations and source defaults captured by this worker.
