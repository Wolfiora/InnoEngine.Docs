---
uid: api.directory.engine.animation
title: "Animation"
kind: landing
owners: []
---

# Animation

Find types in this project category. Each type links to its exact declarations and member contracts.

## Categories

| Category | Purpose |
| --- | --- |
| [Assets](assets/index.md) | Import and export validated structured animation sources through shared serialization. |
| [Runtime](runtime/index.md) | Session playback, deterministic target-local blending, marker dispatch and binding generations. |

## Types

| Type | Purpose |
| --- | --- |
| [Animation](animation/index.md) | Provides script-friendly animation control through the current runtime context. |
| [AnimationAsset](animationasset/index.md) | Owns the motions, parameters and state graph of one engine animation document. |
| [AnimationBezierCurve](animationbeziercurve/index.md) | Maps normalized segment time to interpolation progress using two cubic B&#233;zier control points. The endpoints are (0, 0) and (1, 1). |
| [AnimationBindingID](animationbindingid/index.md) | Identifies one backend-neutral value destination inside an animation binding scope. |
| [AnimationBindingProvider](animationbindingprovider/index.md) | Applies one declared binding protocol on the owner thread; implementations never run in native callbacks. |
| [AnimationBindingProviderAttribute](animationbindingproviderattribute/index.md) | Declares a stable, automatically discovered animation destination protocol. |
| [AnimationBlendChild](animationblendchild/index.md) | Identifies the motion evaluated at one blend tree threshold. |
| [AnimationBlendTree](animationblendtree/index.md) | Maps one floating-point parameter to neighboring motion samples. |
| [AnimationClipAsset](animationclipasset/index.md) | Represents one imported backend-neutral collection of tracks and event markers. |
| [AnimationClock](animationclock/index.md) | Selects the session clock used to advance an animation playback. |
| [AnimationCondition](animationcondition/index.md) | Tests one Boolean animation parameter during transition evaluation. |
| [AnimationControllerPlayback](animationcontrollerplayback/index.md) | Holds one controller instance&#39;s transient state and evaluates one ordered transition per step. |
| [AnimationControllerStatus](animationcontrollerstatus/index.md) | Reports the current state, playback time, and active transition for previews and diagnostics. |
| [AnimationEventMarker](animationeventmarker/index.md) | Stores one stable event marker embedded in an animation clip. |
| [AnimationExecutionContext](animationexecutioncontext/index.md) | Binds one animation service to the current asynchronous execution context. |
| [AnimationExtensionKey](animationextensionkey/index.md) | Identifies a held extension value for an authored frame. |
| [AnimationExtensionSegment](animationextensionsegment/index.md) | Describes the adjacent authored keys and progress for a provider-owned track. |
| [AnimationExtensionTrack](animationextensiontrack/index.md) | Stores discrete animation values independently of the extension that interprets them. |
| [AnimationExtensionValue](animationextensionvalue/index.md) | Stores a detached extension value and its direct asset dependencies. |
| [AnimationKeyframe](animationkeyframe/index.md) | Stores one timestamped value inside an animation track. |
| [AnimationMarkerEvent](animationmarkerevent/index.md) | Publishes a stable marker reached by one animation playback on the main runtime thread. |
| [AnimationMotion](animationmotion/index.md) | Defines one embedded motion with property tracks and discrete extension tracks. |
| [AnimationParameter](animationparameter/index.md) | Defines an input to animation transitions or blend trees. |
| [AnimationPlaybackAllocator](animationplaybackallocator/index.md) | Owns opaque playback identity encoding without requiring a runtime to inherit a fake service base. |
| [AnimationPlaybackHandle](animationplaybackhandle/index.md) | Identifies one generation-checked animation playback owned by a runtime service. |
| [AnimationPlaybackProjection](animationplaybackprojection/index.md) | A detached read of controller playback. Unlike a checkpoint, it cannot restore or advance playback. |
| [AnimationPlaybackSnapshot](animationplaybacksnapshot/index.md) | Detached playback state for a single controller. Restoring it requires the same controller definition, state, transition and parameter identities. It holds no references to the source instance. |
| [AnimationPlaybackState](animationplaybackstate/index.md) | Describes the observable lifecycle of one animation playback. |
| [AnimationPlayOptions](animationplayoptions/index.md) | Stores immutable options used to begin one animation playback. |
| [AnimationSample](animationsample/index.md) | Stores one final numeric value or provider-owned segment emitted for a stable binding identifier. |
| [AnimationSampling](animationsampling/index.md) | Provides backend-neutral interpolation and weighted composition used by animation runtimes. |
| [AnimationState](animationstate/index.md) | Describes one node in the animation state graph. |
| [AnimationTarget](animationtarget/index.md) | Identifies a transient animation destination without retaining the destination object. |
| [AnimationTrack](animationtrack/index.md) | Stores one ordered value track targeting a stable binding. |
| [AnimationTransition](animationtransition/index.md) | Defines a transition between animation states. |
| [AnimationValue](animationvalue/index.md) | Stores one backend-neutral scalar, vector, or quaternion animation value. |
| [AnimationValueKind](animationvaluekind/index.md) | Describes the number and interpretation of components in an animation value. |
| [IAnimationBindingSink](ianimationbindingsink/index.md) | Receives final backend-neutral samples after runtime blending has completed. |
| [IAnimationExtensionTransition](ianimationextensiontransition/index.md) | Applies provider-defined transitions between extension keys. |
| [IAnimationPlaybackParameters](ianimationplaybackparameters/index.md) | Exposes the current parameter values held by one Animation playback instance. |
| [IAnimationService](ianimationservice/index.md) | Defines backend-neutral animation playback and control for one isolated runtime session. |

