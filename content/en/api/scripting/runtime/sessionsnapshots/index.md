---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c2a69c004eda341e87dbff74c8d9bc71f8ff254c1167678da314398bb3a5e78f
symbol: scripting:Inno.Runtime:T:InnoEngine.Core.SessionSnapshots
title: SessionSnapshots
kind: api
owners:
- Inno.Runtime
apiSurface: editor-script
sourceFingerprint: 308fc3643ff3973bb26200f4f2a8ba827798ffcdff15ce34d363f52bfef86214
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Call synchronously within a live session execution scope on its owner thread. Each call pins the current converter generation until completion; returned bytes retain no plugin types. Keep decoded candidates within their plugin generation. Models contain values, collections and declared asset references, never live scene objects or components. Constructors, property accessors and custom converters must operate only on the candidate and must not apply state to the game. The caller applies a successfully decoded candidate explicitly. Storage owns atomic persistence of the returned bytes. Standard Editor and Player sessions supply asset resolution; a custom session must compose an asset reference resolver.
