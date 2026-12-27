---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1ccc3de620ad18d006a7cee45530a211d21e4654ffd06a010a3597a8057d6491
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptRoleClient.#ctor(Inno.Scripting.Compiler.ScriptWorkerRole,System.String,System.Guid,System.String,System.Object)
title: ScriptRoleClient.Constructor
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: ef9dfc72ff1971a4df2bf0ae85d8c5754980c26b814198c3cd191f85f508561a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `role`:** The only capability available on this connection.

**Parameter `projectDirectory`:** The project root shared with the child.

**Parameter `sessionID`:** The unique lifetime of this project session.

**Parameter `entryAssembly`:** Optional absolute managed entry assembly for hosts composed separately from the calling executable.

**Parameter `admissionGroup`:** The optional reference identity shared by children that must be retained together.

## Exceptions

**Exception `T:System.ArgumentException`:** The role, root or session is invalid.
