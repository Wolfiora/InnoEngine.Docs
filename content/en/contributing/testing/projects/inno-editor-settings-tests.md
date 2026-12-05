---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-settings-tests
symbol: project:Inno.Editor.Settings.Tests
title: Inno.Editor.Settings.Tests
kind: project
owners:
- Inno.Editor.Settings.Tests
sourceFingerprint: 403a71ed44c1cd2c36f03df1ee95d52e772288b3c02eef16ebe62a95206e0859
contracts: []
outdatedFor: 5d6561be86b5324005299b5398ca16f9dbc2cfbd1e3ad3463bfdf0eb47401e39

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Verify Console module discovery, persistent Editor settings, shared history and failure events.
outdated: false
---
# Inno.Editor.Settings.Tests

`Inno.Editor.Settings.Tests` owns Editor settings behavior.

## Behavior covered

`EditorSettingsTests` retains actual Console module discovery, persistent settings, shared history and failure-event assertions. A metadata-only fake would not verify the same behavior.

[ActionCaptureRejectsStaleValuesAndCancellationRestoresTheOwner](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/tests/editor/framework/Inno.Editor.Settings.Tests/EditorSettingsTests.cs) is a source entry point for this suite.

## Environment and execution

Inspect [the actual plan](../../validate-change.md) for the dependencies this owner selects. Fixtures own their directories and modules. No production visibility or script surface is widened for these tests.

[Browse the pinned settings owner](https://github.com/Wolfiora/InnoEngine/tree/baed28a5cf8aa268df22d254c314f3ec86a8eb2f/tests/composition/editor/framework/Inno.Editor.Settings.Tests).
