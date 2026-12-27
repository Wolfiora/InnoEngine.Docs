---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.63ea014c953f6efef5923a312cf3d674a8d9adcb542ae62309a8c663c8c69439
symbol: engine:Inno.UI.Runtime:M:Inno.UI.Runtime.UIDocumentResources.LoadDocument(Inno.UI.UIContextHandle,Inno.UI.UIDocumentSource,System.String,System.Collections.Generic.IReadOnlyList{Inno.UI.UIDocumentFontFace})
title: UIDocumentResources.LoadDocument
kind: api
owners:
- Inno.UI.Runtime
apiSurface: source-clr
sourceFingerprint: 0c5b2bc9869b926be082b64fa170be054b93b48b88950dbd8d2b87676d200fc1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The isolated context owned by the caller.

**Parameter `source`:** Canonical text and origin produced by the selected frontend.

**Parameter `implementationID`:** The exact backend required by the document.

**Parameter `fonts`:** Resolved font artifact identities for this source snapshot.

## Returns

A hidden document handle. Its artifact leases live until the document or its context closes.

## Exceptions

**Exception `T:System.NotSupportedException`:** The selected backend cannot load the document language.

**Exception `T:System.InvalidOperationException`:** The requested backend does not match this runtime.
