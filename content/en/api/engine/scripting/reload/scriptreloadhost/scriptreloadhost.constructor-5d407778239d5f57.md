---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5d407778239d5f572c94a8b00f370db9d955bd4996334e487986221e9ec6035a
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptReloadHost.#ctor(Inno.Scripting.Reload.ScriptReloadOptions,Inno.Scripting.Compiler.ScriptCompiler,Inno.Assets.Pipeline.AssetPipeline,Inno.Plugins.Authoring.PluginEnvironment,Inno.Extensibility.Modules.ModuleHost,Inno.Scripting.Reload.IScriptReloadCoordinator,Inno.Core.Diagnostics.DiagnosticHub,Inno.Scripting.Reload.ScriptAuthoringSession)
title: ScriptReloadHost.Constructor
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: cdfb48f4faefa587f10d501db0602592385b48da0c8620deb9ef4be3c1f14622
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `options`:** The automatic compilation, debounce, and long-running warning policy.

**Parameter `compiler`:** The compiler that produces immutable candidate script generations.

**Parameter `assets`:** The authoring asset pipeline that supplies committed source artifacts.

**Parameter `plugins`:** The Plugin environment that owns active and candidate source generations.

**Parameter `modules`:** The module host that atomically activates compiled assemblies.

**Parameter `reloads`:** The host-owned coordinator that commits dependent state together with script generations.

**Parameter `diagnostics`:** The host-owned diagnostic hub. This reload host owns and retires its activation reporter.

**Parameter `authoring`:** The worker session owned by this reload host.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when any required dependency is null.

**Exception `T:System.ArgumentOutOfRangeException`:** Thrown when the configured debounce duration is negative.
