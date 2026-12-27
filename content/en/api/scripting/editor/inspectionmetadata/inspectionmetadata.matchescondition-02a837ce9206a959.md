---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.02a837ce9206a959d11c84f658fcd67c695a877c0adef607e55aa1253d013218
symbol: scripting:Inno.Editor.Inspection:M:InnoEditor.Inspection.InspectionMetadata.MatchesCondition(System.Object,System.String,InnoEditor.Annotations.InspectorCondition,System.Object)
title: InspectionMetadata.MatchesCondition
kind: api
owners:
- Inno.Editor.Inspection
apiSurface: editor-script
sourceFingerprint: dfd6b2b25e98ab2597e56221fd0e775fde9954073c218058c5b460aeb041964a
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** The borrowed inspected instance.

**Parameter `memberName`:** The exact sibling member name.

**Parameter `condition`:** The declared neutral comparison.

**Parameter `expected`:** The comparison operand, when required.

## Returns

Whether the condition holds for the current value.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The sibling member cannot be read.
