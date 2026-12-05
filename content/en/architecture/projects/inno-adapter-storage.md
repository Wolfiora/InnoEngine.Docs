---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-adapter-storage
symbol: project:Inno.Adapter.Storage
title: Inno.Adapter.Storage
kind: project
owners:
- Inno.Adapter.Storage
sourceFingerprint: a002239a87e3c0ad308e1452a56b839788596a1b1410154373e22ca72f42d993
contracts: []
outdatedFor: 5de959ce6b1f73ff42363ee3b3fb0e077bb1c8eed6885b753a2099b19123fff6

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Select application storage through explicit provider registrations and logical scopes.
outdated: false
---
# Inno.Adapter.Storage

This project defines the storage adapter family without choosing filesystem paths. Composition supplies providers; `IStorageBackendFactory` resolves a selected backend and logical `StorageScope` into a caller-owned `IApplicationStorage`.

## Registration model

`StorageBackendID` is an open ordinal string identity without whitespace. The default struct is unassigned. Built-in `fileSystem` and `browser` IDs support standard composition; third-party providers do not need a new enum member or a central branch.

`StorageBackendProvider` is an immutable registration descriptor with a protected construction boundary and a `CreateStorage` extension point. It does not scan assemblies. If another extension mechanism discovers source types, that mechanism owns its attributes and discovery protocol.

`StorageBackendCatalog` captures the supplied registration set. Null providers, duplicate IDs and invalid registrations fail at construction. `supportedBackends` supports capability preflight. Creation resolves an exact ID, rejects an unregistered backend and rejects a provider's null result. `AdapterSelection.Validate` can preflight the domain catalogs before initializing windows or devices.

## Ownership and scope contract

The composition owner retains provider resources and delegates; the catalog does not take ownership of them. Each returned service belongs to its caller, typically the runtime subsystem that tracks its asynchronous work.

Providers receive a logical namespace. Their host configuration selects the physical location or platform store. Scripts continue to use keys and `IApplicationStorage`, never a physical root or the filesystem implementation type. Unknown backends, invalid scopes and initialization failures remain explicit composition/startup failures.

## Implementations and tasks

The [filesystem provider](../../backends/projects/inno-adapter-storage-filesystem.md) requires an explicit absolute host root. Browser storage is a separate platform implementation with its own environment requirements. Registration is not evidence that either environment has been executed or certified.

Read [save and load application data](../../manual/storage/save-data.md) for service consumption and [runtime storage ownership](inno-storage-runtime.md) before transferring a backend.

Use `TransientApplicationStorage` when the session needs an isolated store that it can discard on disposal. Supply file storage when a later session must recover the saved value.

## API reference

The exact reference describes IDs, provider extension points, catalog validation and factory contracts.

[Browse storage adapter types](../../api/engine/adapter/storage/index.md).
