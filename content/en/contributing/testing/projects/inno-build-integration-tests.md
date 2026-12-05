---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: project.inno-build-integration-tests
kind: project

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Build.Integration.Tests

# Authoring metadata. Edit these fields and the text below.
title: SDK build integration tests
description: Follow these cases when changing compiler tool scope, binding tasks or development app hosts.
---
# SDK build integration tests

Follow these cases when changing compiler tool scope, binding tasks or development app hosts.

- [Project definition for `Inno.Build.Integration.Tests`](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/build/pipeline/Inno.Build.Integration.Tests/Inno.Build.Integration.Tests.csproj)
- [`CompilerToolBuildScopeTests` source](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/build/pipeline/Inno.Build.Integration.Tests/CompilerToolBuildScopeTests.cs)
- [Select checks for your engine change](../../validate-change.md)
