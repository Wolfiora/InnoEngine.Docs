---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3cf91041f26d698fe7eab63833bc76eb8961864958ff78792ca7e11ad49a6eda
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorProductSession.CreateInteractionRuntime(System.Collections.Generic.IEnumerable{System.Object},System.Collections.Generic.IEnumerable{System.String})
title: EditorProductSession.CreateInteractionRuntime
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: 418d0bf4c87dd66e0d16926414044b676d375d744f37d0e6e97b959906d401e2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `presentationServices`:** The services owned by the presentation host and available to discovered extensions.

**Parameter `moduleIDs`:** Optional module IDs for a reduced host. Omit to discover all modules.

## Returns

The interaction runtime. The caller owns it and must dispose it before this product session.
