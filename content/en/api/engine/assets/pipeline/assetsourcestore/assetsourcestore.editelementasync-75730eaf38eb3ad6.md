---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.75730eaf38eb3ad670350a380378ffbd3235b43f3ff57d341ed4c33961502396
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetSourceStore.EditElementAsync(System.Guid,System.Guid,System.Guid,System.Byte[],System.Boolean,Inno.Assets.Pipeline.AssetEditorInput,System.String,System.Guid[],System.Threading.CancellationToken)
title: AssetSourceStore.EditElementAsync
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 56c5122516e6ed0d58e231716fa065a74083f738bd677af9e8f047948574a886
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** Persistent target identity.

**Parameter `typeID`:** Stable type of the detached element.

**Parameter `revision`:** Revision captured by the document owner.

**Parameter `data`:** Serialized properties of the current draft.

**Parameter `readOnly`:** Whether the target permits changes.

**Parameter `input`:** One control interaction.

**Parameter `section`:** Settings path or an empty string for a scene inspector.

**Parameter `siblings`:** Optional component type identities for the current scene object.

**Parameter `cancellationToken`:** Signals retirement of this view.

## Returns

The editor response against the supplied draft.
