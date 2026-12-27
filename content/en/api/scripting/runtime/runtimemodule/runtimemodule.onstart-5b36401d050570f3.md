---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5b36401d050570f34bb9427271141497090f6d2ebe16ffe7b346a26b298937ef
symbol: scripting:Inno.Runtime.Contracts:M:InnoEngine.Runtime.RuntimeModule.OnStart(InnoEngine.Runtime.RuntimeContext)
title: RuntimeModule.OnStart
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: editor-script
sourceFingerprint: bf460d47e9e02dd320d089c035b5c2caafade24d45f1e7feee2cd7f96aaa03a9
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The active module owner.

## Remarks

The owner calls this hook once before the first frame. Frame-scoped services become available during their frame callbacks. A failing activation retains its partial resources for the usual retirement path.
