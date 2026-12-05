---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: project.inno-build-tests
kind: project

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Build.Tests

# Authoring metadata. Edit these fields and the text below.
title: Build profile validation and persistence tests
description: Verify portable build profile values and the persistence of valid profiles.
---
# Build profile validation and persistence tests

`Inno.Build.Tests` covers the build profile and its store in the `domain` validation layer. The fixture creates an engine host with the metadata and serialization services required by the profile store, and owns a temporary project directory.

## Profile validation

The suite rejects persistent-data paths outside portable application folders and product names that are invalid on a supported target. It verifies that a valid profile survives a save and reload, an invalid replacement preserves the committed document, and corrupt current-format content fails to load. See [BuildProfileTests](https://github.com/Wolfiora/InnoEngine/blob/04bce4783d15b698e81136b2e6ba48edb239e0fc/tests/build/pipeline/Inno.Build.Tests/BuildProfileTests.cs).

## Related integration tests

Use [build integration tests](inno-build-integration-tests.md) for SDK restore, deployment and publication. [Binding integration tests](inno-build-bindings-integration-tests.md) cover generation and selection, and [product profile integration tests](inno-build-productprofiles-integration-tests.md) cover product configuration. Use the [validation plan](../../validate-change.md) to select the owners affected by a change.
