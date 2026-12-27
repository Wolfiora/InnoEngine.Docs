---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-core-tests
symbol: project:Inno.Editor.Core.Tests
title: Inno.Editor.Core.Tests
kind: project
owners:
- Inno.Editor.Core.Tests
sourceFingerprint: 0d734129aecf80ee47921c672d74841bd03baffa5c3af9e4596b36758dd0d12f
contracts: []
outdatedFor: 2f3ce88c34be98a607de25fe1ee8347ca1d8b8d0e67a576149fcda1727b0035d

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Verify canvas projection, Workbench lifetimes, asset history and Console discovery.
outdated: false
---
# Inno.Editor.Core.Tests

`Inno.Editor.Core.Tests` owns Editor runtime behavior: actions, menus, shortcuts, selection, History, panel and modal lifecycle, property drawers, statistics and layout initialization. Domain graph/history/navigation suites remain independent of these native preparation dependencies.

## Behavior covered

Editor runtime fixtures exercise discovery, commands, selection, panel retirement, failure compensation and state restoration. Graph documents belong to [Editor graph tests](inno-editor-graph-tests.md), asset history to [Editor feature tests](inno-editor-features-tests.md) and settings to [Editor settings tests](inno-editor-settings-tests.md).

[MissingProjectDocumentReceivesOnlyTheStandardLayout](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/editor/framework/Inno.Editor.Core.Tests/EditorLayoutInitializationTests.cs) is a source entry point for this suite.

## Environment and execution

The project declares the contract layer but consumes the development product's native inputs. Inspect [the actual plan](../../validate-change.md) rather than interpreting a layer label as proof of native independence. Test filtering cannot remove a build dependency.

Class-level scheduling remains serial.

Fixtures own their directories, modules and presentation sessions. Keep release ordering, pending retirement and failed compensation assertions. No production visibility or script surface is widened for these tests.

[Browse the pinned presentation owner](https://github.com/Wolfiora/InnoEngine/tree/04bce4783d15b698e81136b2e6ba48edb239e0fc/tests/editor/framework/Inno.Editor.Core.Tests), or start with [adding a panel](../../../extending/editor-panels.md) to understand its user-facing lifecycle.
