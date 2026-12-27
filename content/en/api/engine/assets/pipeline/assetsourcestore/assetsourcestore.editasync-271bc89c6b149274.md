---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.271bc89c6b1492740cfba7bdee273e6cc315ee71770b203ebd80c860bb97f574
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetSourceStore.EditAsync(System.Guid,System.Guid,System.Byte[],System.Boolean,Inno.Assets.Pipeline.AssetEditorInput,System.Threading.CancellationToken)
title: AssetSourceStore.EditAsync
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: dec004ed082757e7d4152a2b6c0bcfeb2fe951698926e10644f17aa7d43a0037
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** Persistent asset identity.

**Parameter `revision`:** Draft revision for optimistic concurrency.

**Parameter `data`:** Current unsaved native bytes.

**Parameter `readOnly`:** Whether the source is mounted read-only.

**Parameter `input`:** One control interaction.

**Parameter `cancellationToken`:** Stops the request if its view is retired.

## Returns

Visible controls and a proposed edit.
