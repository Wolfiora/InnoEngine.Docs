---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b62484e096c815f9009aa87947052185b7fddf8e218931ece78a6e229c4c50b1
symbol: engine:Inno.Build.Toolchains:M:Inno.Build.Toolchains.BackendPrebuiltArchive.ExtractAsync(System.String,System.String,System.String,System.String,System.Threading.CancellationToken)
title: BackendPrebuiltArchive.ExtractAsync
kind: api
owners:
- Inno.Build.Toolchains
apiSurface: source-clr
sourceFingerprint: bf8ac440f627ed0aa1b58039b4f8c6627c86a442b5ed5d25169972541eeb42d1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `archivePath`:** Downloaded or restored platform archive.

**Parameter `sha256`:** Expected archive digest from the authenticated release or candidate receipt.

**Parameter `target`:** Target selected by the consumer.

**Parameter `destination`:** An absent directory under a consumer-owned staging parent.

**Parameter `cancellationToken`:** Cancels extraction before publication.

## Returns

A task that completes after the verified directory is installed.
