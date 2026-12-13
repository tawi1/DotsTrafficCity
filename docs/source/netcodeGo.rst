.. _netcodeGo:

Netcode for GameObjects
=======================

This page covers the Netcode for GameObjects (NGO) integration setup, configuration, and architectural details for the Mono Networking framework in DOTS City Sample.

Installation & Setup
--------------------

#. Import the Netcode sample.
#. Install the `Netcode for GameObjects <https://docs.unity3d.com/Packages/com.unity.netcode.gameobjects@2.13/manual/index.html>`_ package.
#. Add the ``CUSTOM_NETWORK`` scripting define in **Project Settings > Player > Scripting Define Symbols**.
#. Unpack the ``DotsCity/Packages/Upgrades/NetcodeGOPrefabs`` package.
#. In the :ref:`Cull Config <cullConfig>`, set the calculation mode to **Multiplayer Calculate Distance** or **Multiplayer Camera View**.
#. Drag & drop ``NGOPrefabRoot`` into the scene. In that root, on the ``PrefabRootResolve`` component, click the **Resolve Refs** button (for new scenes).
#. In the ``CityEntryPoint`` object on the scene, uncheck the ``Auto Bootstrap`` option in the ``SceneBootstrap`` component (for new scenes).
#. Install the `Multiplayer Play Mode <https://docs.unity3d.com/Packages/com.unity.multiplayer.playmode@2.0/manual/index.html>`_ package to simulate multiple players locally *(optional)*.
#. Open the ``NGODemo`` scene to test the sample implementation.

   .. note::
      By default, only the ``NGODemo`` sample works out of the box with Netcode for GameObjects without extra setup.

.. tip::
   By default, the base vehicle prefab does not include a ``NetworkRigidbody`` component because it has no ``Rigidbody`` attached. For improved vehicle synchronization, manually add ``NetworkRigidbody`` to each vehicle prefab that uses a ``Rigidbody`` (with **Use Rigid Body For Motion** and **Auto Update Kinematic State** enabled).

Architecture & Component Breakdown
----------------------------------

The Netcode for GameObjects (NGO) integration in DOTS City Sample provides a network transport layer, object wrappers, and efficient serialization wrappers for traffic, pedestrians, and traffic lights.

Components are categorized into player-level prefabs, vehicle-level prefabs, and global/scene services.

1. Player Components (Player Prefab Level)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

These components are attached directly to the Player prefab and manage local ownership, input processing, and client interactions:

* **NgoPlayerMovementAdapter:** Controls movement activation and input handling, enabling local simulation exclusively for the owning client.
* **NgoPlayerRpcTransport:** Transmits vehicle enter/exit ServerRPCs and ClientRPCs, bridging client interactions with ``PlayerNetworkInteractionBridge``.
* **NgoPlayerSpawnNotifier:** Handles player lifecycle events, registers spawned instances in ``PlayerRegistry``, and notifies local spawners upon client initialization.

2. Vehicle Components (Vehicle Prefab Level)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

These components are attached directly to synchronized Vehicle prefabs to manage network ownership, synchronization variables, and driver inputs:

* **NgoNetworkVehicleObserver:** Synchronizes unique vehicle IDs via ``NetworkVariable<int>`` and triggers client-side vehicle spawn/despawn hooks in ``NgoVehicleNetworkSync``.
* **NgoVehicleInputSyncAdapter:** Synchronizes vehicle control inputs (throttle, steering, handbrake) from owner clients to the server via ServerRPCs and distributes them using ``NetworkVariable``.

3. Global & Scene Services
~~~~~~~~~~~~~~~~~~~~~~~~~~

* **NgoProviderSO:** ScriptableObject provider (``NetworkProviderSO``) that initializes the NGO network stack, registers all message types in ``UniversalNetworkService``, and creates ``PedestrianBroadcaster``.
* **NgoPlayerSpawnerSO:** ScriptableObject spawner that handles server-side instantiation and NGO ``NetworkObject`` spawning with client ownership assignment.
* **NgoTransport:** Implements ``INetworkTransport`` using NGO's ``CustomMessagingManager``. Handles server/client session lifecycle, message sending (``Reliable`` / ``Unreliable``), and event callbacks.
* **NgoMessageRegistry:** Static registry that links internal network messages (traffic batches, pedestrian spawns, traffic light states, etc.) with their respective NGO serialization wrappers.
* **NgoIdentityWrapper & NgoBehaviourWrapper:** Generic Mono/NGO adapters for ``NetworkObject`` and ``NetworkBehaviour`` components, conforming them to internal ``INetworkIdentity`` and ``INetworkBehaviour`` interfaces.
* **NgoVehicleNetworkSync:** Central scene/system manager that synchronizes vehicle ownership and state between NGO and the DOTS/Mono hybrid traffic system. Manages driver assignment, physics toggling, ownership changes, and enables/disables ``NetworkTransform`` components upon entering/exiting vehicles.
* **NgoCullPointAdapter:** Attached to camera/cull point GameObjects. Acts as a network bridge for ``CullPointCore``, streaming client camera position and view projection matrix to the server ECS via ``SubmitCullPointServerRpc``.

Data Payloads & Custom Serialization
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To minimize GC allocations and optimize bandwidth, custom serialization wrappers implementing ``INetworkSerializable`` are used:

* **Vehicles:** ``NgoTrafficBatchBroadcast``, ``VehicleSpawnDataWrapper``, and ``VehicleDespawnDataWrapper``. Uses ``NgoVehicleSnapshotSerializers`` with pre-allocated static read buffers.
* **Traffic Lights:** ``NgoTrafficLightBroadcast`` serializes traffic light states using reusable array buffers.
* **Pedestrians:** Wrappers including ``PedestrianSpawnBroadcastWrapper``, ``PedestrianTransformBroadcastWrapper``, ``PedestrianStateBroadcastWrapper``, ``PedestrianRagdollBroadcastWrapper``, and initial state sync wrappers.
* **Player Signals:** ``NgoPlayerReadySignalWrapper`` for synchronization of player readiness signals.