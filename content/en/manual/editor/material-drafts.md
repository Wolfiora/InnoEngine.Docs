---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: manual.editor.material-drafts
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Shaders
contracts:
  - project.inno-editor-shaders

# Authoring metadata. Edit these fields and the text below.
title: Edit a material source draft
description: Record detached material edits, preserve recovery and publish only
  through explicit saving.
---
# Edit a material source draft

Material authoring separates a draft from the Assets owner's canonical material and the published runtime value. The UI-free `MaterialDocuments` service manages edits and recovery; presentation controls and shader-node fields belong to the Avalonia presentation.

## Read and replace a detached value

Open the source by asset path and read a detached material by its persistent ID. Capture its draft revision before editing. Submit the candidate through `material/edit-draft`; a stale revision rejects the batch. A successful multi-document edit records one history change.

Continuous input uses a shared `EditorEditGesture`. Its merge key identifies one interaction; it does not save the source. Save, Revert and Close go through the common documents service so dirty state, recovery and neutral History agree.

## Keep presentation metadata separate

`ShaderParameterPresentation` describes Editor-only grouping, description, visibility and finite ranges. It uses Serialization, stable binding IDs and the owner's reference context. It does not change the runtime shader interface or existing parameter values.

## Preserve recovery on conflicts

Draft storage retains neutral bytes. Until an explicit save, it does not publish a replacement canonical asset. A source conflict retains the draft and diagnostic. Reopening recovers history by persistent ID; missing source/type information forms a recoverable barrier rather than discarding work.

Do not keep detached assets, types, preview instances or registries across callbacks. Shutdown clears the current generation's cache while preserving unsaved recovery. See [material runtime usage](../rendering/materials.md) and [MaterialDocuments contracts](../../architecture/projects/inno-editor-shaders.md).
