.. _changeLog:

Change Log
**********

[1.9.13] - 25-12-2026
---------------------

Added
~~~~~

* Added Netcode for Entities v7+ support.

Changed
~~~~~~~

* Improved ECS job dependency handling across traffic, pedestrian, hash map, and culling systems for better stability and thread safety.
* Improved the installation process.
* Removed license verification.

Fixed
~~~~~

* Fixed TrafficChangeLaneComponent TypeIndex mismatch when loading SubScenes in builds for Unity 6.7+.
* Fixed trailers not working properly in DOTS mode when physics culling is enabled.
* Fixed a potential InvalidOperationException in TrafficEmergencyAvoidanceSystem caused by a read-only ForcePhysicsLookup field.

[1.9.9] - 07-12-2026
--------------------

Added
~~~~~

* Added signed .unitypackage files to prevent import warnings during installation in Unity 6.6+.
* ArcadeVehicleController: added a steering speed parameter.
* ArcadeVehicleController: Added PerWheel and PerAxle transient anti-slip modes to fix idle yaw drift on uneven slopes, with fast-path optimizations for flat surfaces.
* Added Play Mode check for Main Scene / SubScene config synchronization mismatches.
* Added Entities 7.0+ (Unity 7 alpha 16+) support.

Changed
~~~~~~~

* Improved oncoming-lane overtaking logic.
* Improved editor road generation API.
* Improved audio synchronization for sound entity tracking and the custom audio listener.
* Temporarily disabled Zenject installation for Unity 7.

Fixed
~~~~~

* Fixed an issue where vehicles could select an incorrect target point when changing lanes (regression from v1.9.1).
* Fixed an issue where reverse movement didn’t work for vehicles with custom behavior.
* Added SoundListenerOffset to SoundLevelConfig for the custom audio listener that follows the player, preventing abrupt left/right stereo switching when close to a sound source.
* Fixed non-deterministic subscene baking in TrafficRoadDebuggerBaker caused by InstanceID usage.
* Fixed missing idle state for traffic.

[1.9.5] - 04-11-2026
--------------------

Added
~~~~~

* Added Unity 6.7 & Unity 7 support.
* Added Domain Reload Disabled support.
* Added preset caching to Car Prefab Creator.
* Added emergency vehicle system support.
* Added ability to overtake in oncoming/opposite lanes.
* Added random horn sounding while overtaking.
* Added the ability to override traffic vehicle priority at intersections.

Changed
~~~~~~~

* Renamed TransformRef to HybridTransformRef to prevent name collisions in Unity 7.
* Removed `Preinit` culling layer. Use the `CullStateEntityAuthoring` (or `CullStateConfigEntityAuthoring`) component to override culling layer distances instead.

Fixed
~~~~~

* Fixed sorting of intersecting paths relative to the current path.
* Fixed potential jittering for Mono vehicles on flat surface.
* Fixed missing scripting directives when using only hybrid Mono simulation packages.
* Fixed incorrect offsetting during creation for non-default scale vehicles.
* Fixed hybrid mono traffic jitter/stutter when switching from culled to active physics state.
* Fixed range attribute for SimpleVehicleController.

[1.9.0] - 06-09-2026
--------------------

Added
~~~~~

* Added TrafficCustomBehaviorAuthoring component to allow per-entity driving behavior customization during vehicle spawn.
* Added gear sound simulation for traffic vehicles.

[1.8.4] - 10-08-2026
--------------------

Added
~~~~~

* Added motorcycle & three-wheeler templates for the car prefab creator.

[1.8.3] - 09-08-2026
--------------------

Added
~~~~~

* Added truck with trailer support.
* Added compatibility to split long vehicles (e.g. buses) into multiple sub-entities for better obstacle detection at intersections.

Fixed
~~~~~

* Fixed navmesh obstacle loading for vehicles [1.8.1 regression fix].

[1.8.2] - 26-07-2026
--------------------

Changed
~~~~~~~

* Improved physics for the simple mono vehicle controller.

Fixed
~~~~~

* Fixed a rare issue where traffic cars unexpectedly reversed due to a gas input delay.
* Fixed a rare issue where traffic with a passive driving style performed unexpected reverse avoidance maneuvers.

[1.8.1] - 23-07-2026
--------------------

Added
~~~~~

* Added GameObjectRef entity component to reference a GameObject from an entity.

Changed
~~~~~~~

* TransformRef now uses TransformHandle for Unity 6.3+.
* Improved performance of entity synchronization between GameObjects and entities in Unity 6.3+.
* Improved performance of hybrid Mono traffic.
* Optimized the Arcade Vehicle Controller.
* Smoother transition from No physics to DOTS traffic vehicle mode after disabling physics culling.

[1.8.0] - 16-07-2026
--------------------

Release.