---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: project.inno-tooling-validation-tests
kind: project

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Tooling.Validation.Tests

# Authoring metadata. Edit these fields and the text below.
title: Validation planning and evidence tests
description: Verify affected-owner selection, validation profiles, native prerequisites and evidence identity.
---
# Validation planning and evidence tests

`Inno.Tooling.Validation.Tests` verifies how the planner selects affected owners, freezes inputs and decides which evidence still applies.

## Select owners and prerequisites

[Selection tests](https://github.com/Wolfiora/InnoEngine/blob/7eeefaf1c3fa432b2151f48c98f118f910f2b554/tests/tools/Inno.Tooling.Validation.Tests/ValidationSelectionTests.cs) check how build imports, presentation changes and test-executor changes reach their owners. [Native preparation tests](https://github.com/Wolfiora/InnoEngine/blob/7eeefaf1c3fa432b2151f48c98f118f910f2b554/tests/tools/Inno.Tooling.Validation.Tests/ValidationNativePreparationTests.cs) distinguish managed references from native prerequisites and require native test owners to include their product deployment.

## Reuse evidence

[Evidence identity tests](https://github.com/Wolfiora/InnoEngine/blob/7eeefaf1c3fa432b2151f48c98f118f910f2b554/tests/tools/Inno.Tooling.Validation.Tests/ValidationEvidenceIdentityTests.cs) change files selected by the SDK, including reference packs, external source and imported build files. Retaining a timestamp or file length must not hide changed contents. [Profile tests](https://github.com/Wolfiora/InnoEngine/blob/7eeefaf1c3fa432b2151f48c98f118f910f2b554/tests/tools/Inno.Tooling.Validation.Tests/ValidationProfileTests.cs) cover hosted allocations, scheduled-plan rebinding and explicit producer selection.

## Run and maintain

Use [the validation plan](../../validate-change.md) for affected engine changes. [Validation integration tests](inno-tooling-validation-integration-tests.md) cover running shards, reporting failed execution, reconciling host contracts and verifying completion. Keep assertions with the owner of the behavior they exercise.
