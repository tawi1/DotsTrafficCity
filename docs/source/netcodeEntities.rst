.. _netcode:

Netcode for Entities
====================

This integration provides multiplayer networking for **Pure DOTS** simulations powered by Unity Netcode for Entities. Traffic, pedestrians, and vehicle physics run natively in ECS worlds and are synchronized across clients via ghost snapshots.

.. note::
    This mode requires **DOTS Simulation** to be enabled in the general settings and DOTS entity types selected in the traffic settings. Hybrid Mono physics vehicles (``HybridEntityMonoPhysics``) are not supported.

* Install the `Netcode for Entities <https://docs.unity3d.com/Packages/com.unity.netcode@1.13/manual/index.html>`_ package.
* Add ``UNITY_NETCODE`` to **Scripting Define Symbols** (``Edit > Project Settings > Player > Script Compilation``).

  .. note::
      Only add ``UNITY_NETCODE`` when using **Netcode for Entities**. Do not add this define in **Netcode for GameObjects (NGO 3.0+)** projects, even if ``com.unity.netcode`` is installed automatically as a package dependency.

* Import the Netcode sample.
* Unpack the ``DotsCity/Packages/Upgrades/NetcodePrefabs`` package.
* In **Player Settings**, enable **Run In Background**.

  .. image:: /images/multiplayer/netcode1.png

* In the :ref:`Cull config <cullConfig>`, make sure **Multiplayer Calculate Distance** or **Multiplayer Camera View** mode is selected.
* Add a new GameObject to the SubScene with the ``NetcodeCullPointPrefab`` component and assign the ``NetcodeCullPoint`` prefab to it. The sample scene contains this prefab by default.
* From the Unity toolbar, select ``Window > Multiplayer > Play Mode Tools``. Make sure **Play Mode Type** is set to **Client & Server** when running a local simulation.
* Install the `Multiplayer Play Mode <https://docs.unity3d.com/Packages/com.unity.multiplayer.playmode@2.0/manual/index.html>`_ package to simulate multiple players locally **(optional)**.
* Open the **Netcode demo scene**.

  .. note::
      By default, only the **Netcode demo scene** sample works out of the box.

Netcode Sample
==============

The sample utilizes a custom initialization flow to automate the connection process between client and server.

* **ClientBootstrap** (``ClientBootstrap.cs``): Inherits from ``ClientServerBootstrap``. It automatically configures network settings, such as setting ``AutoConnectPort`` to **7979**, ensuring that the client and server worlds connect upon startup without manual intervention.

  .. note::
      **Netcode for Entities v7+:** ``ClientBootstrap`` is not used. Auto-connect settings, ports, and host world mode (**Single-World Host Mode** by default) are configured directly via the ``NetcodeConfig`` asset.

Connection Management (GoInGameSystem)
--------------------------------------

To start synchronized gameplay, the connection must be transitioned to the "In-Game" state.

* **GoInGameSystem**: Monitors established network connections.
* Once a ``NetworkId`` is assigned to a connection entity, it adds the ``NetworkStreamInGame`` component.
* **Ghost Synchronization**: This transition is critical; without it, Netcode will not transmit ghost snapshots (player entities, vehicles, or traffic) between the server and clients.

.. note::
    **Netcode for Entities v7+:** ``GoInGameSystem`` is not used. Connection state replication and transitioning connections to ``NetworkStreamInGame`` are handled automatically through the ``NetcodeConfig`` asset (**Automatic State Replication**).

Client Manager (PlayerClientSpawnListenerSystem)
------------------------------------------------

The **Client Manager** logic is encapsulated in ``PlayerClientSpawnListenerSystem``. It handles local initialization for the player once the server spawns the ghost.

* **Local Ownership**: Identifies the specific ``PlayerTag`` entity belonging to the local user by checking ``GhostOwnerIsLocal`` (and matching ``GhostOwner.NetworkId`` with the local connection).
* **Local Component Initialization**:
  * Adds the ``PlayerTagLocal`` marker to distinguish the local player from other network ghosts.
  * Initializes local-only interaction components: ``EnterVehicleData`` and ``CanEnterVehicleTag``.
* **OnPlayerSpawn Event**: Provides a C# event hook, which is the recommended place to attach a camera follow script or initialize local gameplay UI (HUD).

Player Spawning (Server-Side)
-----------------------------

Spawning is controlled by ``PlayerSpawnSystem`` on the server.

* **RPC Driven**: Starts when the server receives a ``PlayerReadyRpc`` from a client.
* **Spawn Points**: Uses ``SpawnIndexTracker`` and a buffer of ``SpawnPointElement`` to determine the player's starting position.
* **Ownership**: Assigns a ``GhostOwner`` component to the spawned prefab so the client has authority for movement prediction.

Player Interaction System (VehicleDetectionSystem)
--------------------------------------------------

``VehicleDetectionSystem`` handles how the local player detects nearby vehicles to enter:

* **Proximity Detection**: Using settings from ``VehicleDetectionConfig`` (baked via ``VehicleDetectionAuthoring``), the client performs local physics raycasts to find nearby vehicles that have ``VehicleInputReader`` and no current driver in ``VehicleOwner``.
* **State Management**:
  * When an available vehicle is in range, ``CanEnterVehicleTag`` is enabled.
  * The target vehicle entity is stored in ``EnterVehicleData``.
  * This local state is used to display "Press [E] to Enter" UI prompts.

.. note::
    After a player enters a traffic vehicle, ``EnterVehicleServerSystem`` updates the vehicle collider's ``BelongsTo`` filter to ``RaycastFilter`` from ``TrafficRaycastConfig``. Make sure ``VehicleLayer`` in ``VehicleDetectionAuthoring`` overlaps with ``RaycastFilter`` so players can detect and re-enter the vehicle later.

Vehicle Entry Flow
------------------

Vehicle entry follows a **Request-Response** pattern to maintain server authority while keeping client controls responsive:

1. **Local Action**: When the player presses the interaction key, the client sends an ``EnterVehicleRequest`` RPC to the server.
2. **Server Processing**: ``EnterVehicleServerSystem`` verifies that the target vehicle entity exists, removes ``TrafficTag`` to disable traffic AI, enables ``TrafficCustomRaycastTargetTag`` and ``TrafficObstacleTag``, switches the collider filter to ``RaycastConfig.RaycastFilter``, and applies player vehicle physics settings.
3. **Ghost Ownership Transfer**: The server assigns ``VehicleOwner`` and updates the vehicle's ``GhostOwner`` to match the player's ``NetworkId``. This enables **predicted movement** while driving, reducing input lag.
4. **Client Synchronization**: ``PlayerCarClientListenerSystem`` detects the change in ``PlayerInCarTag`` and:
   * Updates local tags (``PlayerVehicleTag``).
   * Synchronizes visual states (hiding the player model or parenting it to the seat).

Visual & Physical Parenting (NetcodeInteractUtils)
--------------------------------------------------

``NetcodeInteractUtils`` handles the physical and visual transition between walking and driving:

* **Hierarchy**: Parents the player entity to the vehicle entity.
* **Smoothing**: Disables ``PhysicsGraphicalSmoothing`` on the player while inside a car to prevent visual lag where the character trails behind a fast-moving vehicle.
* **Collision Layers**: Temporarily moves the player to a "No Physics" world index so the character's collider does not interfere with the vehicle's physics body.

Manual Control & Input Routing
------------------------------

Once the local player is initialized and vehicle entry is processed, input routing switches between walking and driving:

* **Walking Mode**: ``PlayerControllerSystem`` reads ``PlayerInput`` and directly modifies ``PhysicsVelocity``.
* **Driving Mode**:
  * ``PlayerInCarTag`` is enabled.
  * ``PlayerCarInputSystem`` updates the player's ``PlayerInput``.
  * The server-side ``ServerSyncPlayerVehicleInputSystem`` reads input from the driver (Player entity) and copies it to the vehicle's ``VehicleInputReader``.
* **Authority**: Routing driving inputs through the same networked player input component keeps prediction and server authority consistent.

Input Flow
----------

This diagram illustrates how user keystrokes travel from local hardware to the physics simulation on the server.

.. code-block:: text

    [ Hardware Input ]
           |
           v
    [ Unity Input System ] -> Reads Action Map ("Player")
           |
           v
    [ PlayerCarInputSystem ] -> Updates local 'PlayerInput' component
           |
           v
    [ Client Prediction ] -> Immediate local movement (PhysicsVelocity)
           |
           v
    [ Ghost Snapshot ] --(Network)--> [ Server Simulation ]
                                             |
                                             +-- Walking: PlayerControllerSystem
                                             |
                                             +-- Driving: ServerSyncPlayerVehicleInputSystem
                                                           (Copies Input to VehicleInputReader)
                                             |
                                             v
                                      [ Physics World ]

Interaction Flow
----------------

The vehicle entry process utilizes a request-response pattern to maintain server authority over entity ownership.

.. code-block:: text

    1. [ Detection ] : VehicleDetectionSystem raycasts nearby vehicles via 'VehicleDetectionConfig'.
    2. [ UI Prompt ] : 'CanEnterVehicleTag' enables "Press E" interaction.
    3. [ Request ]   : Client sends 'EnterVehicleRequest' RPC to the Server.
    4. [ Processing ]: EnterVehicleServerSystem disables traffic AI and switches collider filter.
    5. [ Authority ] : Server updates 'GhostOwner' of the vehicle to Player's NetworkId.
    6. [ Parenting ] : 'NetcodeInteractUtils' attaches Player to Vehicle hierarchy.
    7. [ Sync ]      : Server sends Snapshot -> All clients hide player visuals.