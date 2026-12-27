---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-exporting
symbol: project:Inno.Editor.Exporting
title: Inno.Editor.Exporting
kind: project
owners:
- Inno.Editor.Exporting
sourceFingerprint: 70b35a12dee94a98ed8f0967a95ad8f84c890e96dd02fbc19c5360fa357df816
contracts: []
outdatedFor: d284daa47b49db71de7ad9cecb5e3ebc1da6a27da8f2bd3f2424833b8c4ad7ab

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Presentation-independent export service, operation-scoped progress, cancellation and retirement.
outdated: false
---
# Inno.Editor.Exporting

Presentation-independent export service, operation-scoped progress, cancellation and retirement.

Read the linked task or ownership explanation before using the exact API below.

## Export through one owned service

[Export a game or plugin](../../manual/editor/export.md) explains the File-menu workflow, Support Pack preparation, owner-thread Build start and failure/commit boundaries. EditorExportService and EditorExportProgress are public contracts. The private forms/actions are not alternate Build APIs.

The presentation owns the UI. The service owns its tasks, queued progress and cancellation through the existing Build pipeline/lifetime scope, without referencing the presentation, a panel or Hosting. Project Assets remains the authoring source; temporary export settings and output do not rewrite project settings or source assets.

## Observe the operation you can cancel

The progress snapshot contains operation ID, optional fraction, status, error, busy and cancellation state. Unknown totals display activity rather than a fabricated percentage. Late records cannot replace another operation, and Cancel(operationID) acts only on the current owner.

Shutdown cancels preparation/build and waits for their cleanup before disposing state. Completed preparation during shutdown cannot launch a new build. Precommit failures preserve old installed output; postcommit backup cleanup failures preserve the valid new product and report the residual path.

## Source boundary

[The source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/editor/features/Inno.Editor.Exporting/Inno.Editor.Exporting.csproj) defines the selected host declarations. Script projection and platform execution require their separate evidence.

## API reference

[Types and exact member contracts](../../api/engine/editor/exporting/index.md) preserve captured declarations and source XML.
