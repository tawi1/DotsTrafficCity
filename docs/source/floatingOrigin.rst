.. _floatingOrigin:

Floating Origin
===============

Overview
--------

The Floating Origin system bypasses the floating-point precision limitations inherent in modern game engines like Unity. When a player moves far away from the world center ``(0, 0, 0)``—typically beyond 3–5 kilometers—the precision of standard ``float`` coordinates begins to degrade significantly. This results in noticeable visual artifacts, including vertex skinning jitter on animated meshes, rendering stutter, and physics instability.

This system resolves these issues by dynamically shifting the entire world back toward the origin whenever the player exceeds a configured threshold distance. The coordinate translation happens seamlessly within a single frame, combining Burst-compiled parallel ECS jobs with hybrid MonoBehaviour synchronization to ensure jitter-free rendering and physics stability on massive-scale maps.

Architecture & Execution Pipeline
---------------------------------

``FloatingOriginManager`` automatically creates and registers only the required ECS systems on ``Start()`` based on your city configuration (``DOTSSimulation``, ``HasPedestrian``, and ``Pedestrian Rigidbody``). All coordinate shifts execute in a strict single-frame sequence:

.. code-block:: text

   +-----------------------------------------------------------------------+
   |  1. TRIGGER (MonoBehaviour Update / Manual API)                       |
   |                                                                       |
   |  [FloatingOriginManager]                                              |
   |    - Tracks FloatingPlayerServiceBase.Player position vs Threshold    |
   |    - Initial spawn shift (if Set Spawn As Absolute Zero is enabled)   |
   |    - ExecuteWorldShift(offset) -> sets FloatingOriginOffset singleton |
   +-----------------------------------|-----------------------------------+
                                       | HasPendingOffset = true
                                       v
   +-----------------------------------------------------------------------+
   |  2. ECS WORLD SHIFT (LateInitGroup - Burst Parallel Jobs)             |
   |                                                                       |
   |  [DOTS Simulation]                  [Mono Simulation]                 |
   |   FloatingOriginEntitySystem         FloatingOriginEntityMonoSystem   |
   |    - Root LocalTransform/LTW          - Root LocalTransform/LTW       |
   |    - Traffic Path/Dest/Avoid          - Traffic Path/Dest/Avoid       |
   |    - Physics Interpolation            - MonoAdapterComponent          |
   |    - PathGraphSystem + WheelShift     - PathGraphSystem               |
   |                                                                       |
   |  [Pedestrians (if HasPedestrian)]                                     |
   |   FloatingOriginPedestrianEntitySystem (Dest, Collision, Nav/Avoid)   |
   +-----------------------------------|-----------------------------------+
                                       | Changed = true
                                       v
   +-----------------------------------------------------------------------+
   |  3. HYBRID & MONO SYNC (EarlyMonoSyncGroup)                           |
   |                                                                       |
   |  [OrderFirst] ApplyHybridTransformSystem / ApplyHybridRigidbody...    |
   |               (syncs hybrid pedestrian Transforms / Rigidbodies)      |
   |  [OrderLast]  FloatingOriginMonoSyncSystem (before CopyTransform...)  |
   |               -> calls ApplyShift(offset) on all FloatingServiceBase  |
   |                  (Player, Camera, Chunks, ArcadeVehicleManager, etc.) |
   |               -> clears FloatingOriginOffset                          |
   +-----------------------------------|-----------------------------------+
                                       | (DOTS Physics only)
                                       v
   +-----------------------------------------------------------------------+
   |  4. WHEEL CONTACT SYNC (RaycastGroup - after WheelContactSystem)      |
   |                                                                       |
   |  [WheelContactShiftSystem] shifts WheelContact.Point by pending shift |
   +-----------------------------------------------------------------------+

Shifted ECS Data
~~~~~~~~~~~~~~~~

When a shift is triggered, the built-in Burst jobs automatically translate all world-space simulation coordinates:

* **Root Transforms:** ``LocalTransform`` and ``LocalToWorld`` on all root entities (entities without a ``Parent`` component).
* **Traffic & Roads:** ``TrafficDestinationComponent``, ``TrafficPathComponent``, ``TrafficChangeLaneComponent``, ``TrafficCustomDestinationComponent``, ``TrafficAvoidanceComponent``, and all path nodes inside ``PathGraphSystem``.
* **Physics & Mono Adapters:** ``PhysicsGraphicalInterpolationBuffer`` (when ``UNITY_PHYSICS`` is defined) and ``WheelContact.Point`` in DOTS mode, or ``MonoAdapterComponent.Position`` in Mono simulation mode.
* **Pedestrians:** ``DestinationComponent``, ``CollisionComponent``, and (when obstacle avoidance is enabled) ``NavAgentSteeringComponent``, ``NavAgentComponent``, and ``PathPointAvoidanceElement`` buffers.

.. note::

   If your project uses custom ECS components that store world-space positions, create a system in ``LateInitGroup`` that reads the ``FloatingOriginOffset`` singleton when ``HasPendingOffset`` is ``true`` and applies ``Value`` to your components.

How To Use
----------

* Import the **Floating Origin** sample via the **Package Initialization** window before proceeding.
* These steps apply to the demo scene only. To integrate with your own character and camera, replace ``SampleFloatingPlayerService`` and ``SampleCameraHandlerService`` with custom implementations of ``FloatingPlayerServiceBase`` and ``FloatingServiceBase``.
* Open the ``Demo mono`` scene.
* Disable road streaming in the :ref:`Road Streaming Config <roadStreamingConfig>`.
* Disable **Traffic Public Support** in the :ref:`General Settings <generalSettingsConfig>`.
* Configure the Cinemachine camera according to the settings shown below (set **Rotation Control** to **Hard Look At**, and in the **Cinemachine Follow** component, set **Binding Mode** to **World Space**).

  .. note::

     ``SampleCameraHandlerService`` requires the **Cinemachine v3+** package to shift the camera and update ``CameraData`` for camera culling (the ``CINEMACHINE_V3`` define is enabled automatically when the package is installed).
	 
  .. image:: /images/road/floatingOrigin/floatingOrigin1.png

  .. image:: /images/road/floatingOrigin/floatingOrigin2.png

* Drag and drop the ``FloatingOriginManager`` sample prefab into the scene.

  .. image:: /images/road/floatingOrigin/floatingOrigin3.png

* Set **Threshold** to ``10`` for testing purposes (in production scenarios, set this value between ``200`` and ``1000``).
* In the Inspector, open the ``FloatingOriginManager`` component context menu and select **Reset** to auto-bind references and child services.

  .. image:: /images/road/floatingOrigin/floatingOrigin4.png

* Open the child object named ``Chunk``, which contains ``FloatingOriginChunkService``, and assign the scene parent transforms that need to be shifted with the world.

  .. image:: /images/road/floatingOrigin/floatingOrigin5.png

* Launch the scene.

FloatingOriginManager Configuration
-----------------------------------

Inspector Properties
~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 28 20 52
   :header-rows: 1

   * - Property
     - Default
     - Description
   * - ``Threshold``
     - ``1000f``
     - Distance (in meters) from the local origin ``(0, 0, 0)`` before triggering a world shift back to center.
   * - ``Set Spawn As Absolute Zero``
     - ``true``
     - Shifts the initial player spawn X/Z position to ``(0, Y, 0)`` on startup, translating the rest of the world accordingly while preserving ground elevation.
   * - ``Pedestrian Rigidbody``
     - ``false``
     - Enable if hybrid pedestrians use ``Rigidbody`` components. Uses ``ApplyHybridRigidbodyTransformSystem`` to temporarily disable ``RigidbodyInterpolation`` during shifts and avoid teleportation glitches.
   * - ``City Settings Initializer``
     - Scene ref
     - Reference to ``CitySettingsInitializerBase`` used to detect ``DOTSSimulation`` and ``HasPedestrian`` modes at startup.
   * - ``Floating Player Service Base``
     - Scene ref
     - Implementation of ``FloatingPlayerServiceBase`` providing the active player ``GameObject`` and spawn event.
   * - ``Services``
     - Child list
     - List of ``FloatingServiceBase`` components shifted synchronously alongside the ECS world (auto-populated from child objects on **Reset**).

Manual Shifting API
~~~~~~~~~~~~~~~~~~~

You can trigger a world shift manually from code at any time via the singleton instance:

.. code-block:: csharp

   FloatingOriginManager.Instance.ExecuteWorldShift(new Vector3(-1000f, 0f, -1000f));

Built-in & Custom Services
--------------------------

All MonoBehaviour objects that must move with the world (player, camera, static geometry, particles, custom vehicles) are handled through subclasses of ``FloatingServiceBase``.

Built-in Services
~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 32 68
   :header-rows: 1

   * - Service
     - Responsibility
   * - ``FloatingOriginChunkService``
     - Shifts a list of assigned parent ``Transform`` objects (world geometry, props, road chunks).
   * - ``FloatingOriginVehicleManager``
     - Calls ``ArcadeVehicleManager.ShiftAllVehicles(offset)`` for Mono arcade traffic vehicles.
   * - ``SampleFloatingPlayerService``
     - Sample ``FloatingPlayerServiceBase`` using ``PlayerActorTracker``; temporarily disables ``CharacterController`` during ``ApplyShift()`` so Unity does not override the new position.
   * - ``SampleCameraHandlerService``
     - Sample camera service for Cinemachine v3+ (enabled automatically via ``CINEMACHINE_V3`` when the package is installed); shifts ``CinemachineCamera`` via ``ForceCameraPosition()`` and updates the ``CameraData`` ECS singleton when camera culling is active.

Creating Custom Services
~~~~~~~~~~~~~~~~~~~~~~~~

To support your own player controller, camera rig, or scene systems (such as particle systems or trails), inherit from ``FloatingServiceBase`` (or ``FloatingPlayerServiceBase`` for the player) and add the component to ``FloatingOriginManager.Services``.

.. note::

   A custom ``FloatingPlayerServiceBase`` must be assigned to the ``Floating Player Service Base`` field **and** included in the ``Services`` list (automatically handled if it is a child of ``FloatingOriginManager`` when running **Reset**), so the manager both tracks and shifts the player object.

.. code-block:: csharp

   using Spirit604.DotsCity.FloatingOrigin;
   using System.Collections;
   using UnityEngine;

   public class CustomFloatingPlayerService : FloatingPlayerServiceBase
   {
       [SerializeField] private GameObject playerObject;

       public override GameObject Player => playerObject;

       private IEnumerator Start()
       {
           // Wait one frame so FloatingOriginManager.Start() subscribes to OnPlayerSpawned
           // (or call RaiseSpawnEvent from your own player spawn callback)
           yield return null;
           RaiseSpawnEvent(playerObject);
       }

       public override void ApplyShift(Vector3 offset)
       {
           // Disable CharacterController or Rigidbody interpolation if needed
           playerObject.transform.position += offset;
       }
   }

Known Issues
------------

* **Pedestrian Ragdoll Shifting:** Active pedestrian ragdolls do not transition properly during coordinate shifts. This issue will be addressed in future updates.