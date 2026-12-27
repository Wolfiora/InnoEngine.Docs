---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9769c699a0739eca1b330bc5bb4d61c44d12bdcd128c1c11635cf84a783fa2c6
symbol: engine:Inno.Build.Products.Standard:M:Inno.Build.Products.Standard.StandardNativeComponents.CreateStaticPlayer(System.Func{System.String,Inno.Build.Toolchains.NativeComponentBuildOptions},System.Func{System.String,System.String,System.String,System.String})
title: StandardNativeComponents.CreateStaticPlayer
kind: api
owners:
- Inno.Build.Products.Standard
apiSurface: source-clr
sourceFingerprint: 02f00ee22b6043ca0cebfdfd54e13be81f7843ae556dbc0cf2be0f443cf1a982
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `options`:** The platform-owned configuration for each named component.

**Parameter `layout`:** The platform-owned destination of each component output, or null to exclude it.

## Returns

A Player closure with static recipes and no unused standalone producers.
