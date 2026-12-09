---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5ca53a359aee9ca915f145d10d2dec4e62e4d24f6e462569b6101d64b14f6ddb
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptAssemblyDefinitionAsset.#ctor(System.String,Inno.Scripting.Compiler.ScriptAssemblyScope,System.String[],System.String[],System.Boolean,System.Boolean,System.String[],System.String[],System.Boolean)
title: ScriptAssemblyDefinitionAsset.Constructor
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 46a5e2d04525f4fba4ba0983a2c1fa90e8a44a10afdb3bd77bf9b9c508bf84f4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assemblyName`:** Stable managed assembly name.

**Parameter `scope`:** Runtime or Editor API scope.

**Parameter `references`:** Referenced script assembly names.

**Parameter `defines`:** Preprocessor symbols.

**Parameter `nullable`:** Whether nullable reference analysis is enabled.

**Parameter `allowUnsafe`:** Whether unsafe source is permitted.

**Parameter `managedReferences`:** Managed DLL paths relative to the assembly definition's directory.

**Parameter `packageReferences`:** NuGet package IDs and exact versions written as `ID@Version`.

**Parameter `editorPresentation`:** Whether this Editor assembly requires the interactive presentation host.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown for an empty assembly name, an invalid dependency, or a Runtime presentation assembly.
