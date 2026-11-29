.. _runtimeTileDemo:

Runtime Tile Demo
=================

Sample scene showing how to create a tile-based city builder using pre-baked tile prefabs and runtime road generation.

.. note::

   This approach is based on **tile prefabs** (``RuntimeSegment`` GameObjects configured in the Unity Editor). If you want to generate and register roads purely from runtime data without using prefabs, see the :ref:`Custom Road Demo <customRoadDemo>` and :ref:`Custom Runtime Segment Generation <customRuntimeSegment>` guides instead.

Installation
------------

* Add the ``RUNTIME_ROAD`` scripting define symbol to ``Player Settings`` of the project.

	.. image:: /images/road/runtimeRoad/runtimeRoadInstall.png

* Open the ``RuntimeTileRoad Demo`` scene to get started.

Demo Controls
-------------

* **Desktop (TileGameInput + CameraMover):**

  * ``E`` — place or remove a tile (in ``TileMode``).
  * ``CapsLock`` — rotate the selected tile by 90°.
  * ``Esc`` — unselect the current tile or mode.
  * ``Left Mouse Button`` — select an entity and assign a destination (in ``TrafficPathMode`` / ``PedestrianPathMode``).
  * Move the cursor to the edges of the screen to pan the camera.

* **Mobile (TileGameMobileInput + TileGameMobileUI + CameraMobileMover):**

  * Drag on the screen to pan the camera.
  * Use the on-screen **Action**, **Rotate**, and **Unselect** buttons when a tile or remove mode is active.
  * ``CameraMoverSelector`` automatically switches between ``CameraMover`` and ``CameraMobileMover`` depending on the platform (or enable ``Force Mobile`` in the inspector to test in the Editor).

Tile Prefab
-----------

How To Create
~~~~~~~~~~~~~

Core Setup (Required)
^^^^^^^^^^^^^^^^^^^^^

#. Open your tile prefab.

	.. image:: /images/road/runtimeRoad/tileCreation1.png

#. Create an initial :ref:`Road segment <roadSegment>` in the ``Prefab Stage``.

	.. image:: /images/road/runtimeRoad/tileCreation2.png

#. Adjust :ref:`segment type <roadSegmentCreatorCustomSettings>`, :ref:`number of lanes <roadSegmentCreatorGeneralSettings>`, :ref:`lane width <roadSegmentCreatorGeneralSettings>`, and rotation to suit your tile.

	.. image:: /images/road/runtimeRoad/tileCreation3.png

#. :ref:`Traffic nodes <trafficNode>` and :ref:`Pedestrian nodes <pedestrianNode>` entrances/exits must overlap at the exact same positions across all segments so that adjacent tiles can connect seamlessly.

	.. figure:: /images/road/runtimeRoad/tileCreation3_1.png

      Source tiles example.

	.. figure:: /images/road/runtimeRoad/tileCreation3_2.png

      Example of overlap between traffic nodes and pedestrian nodes (traffic node arrows and blue pedestrian nodes should overlap precisely).

#. Add a ``RuntimeSegment`` component to the root object of the tile.

	.. image:: /images/road/runtimeRoad/tileCreation4.png

   * Enable ``Add On Awake`` if the segment is pre-placed in the scene and should register automatically on ``OnEnable()``.
   * Enable ``Auto Unregister On Disable`` if the segment should automatically call ``RemoveSegment()`` on ``OnDisable()`` (useful for toggling chunks or object pooling).
   * Optional: add ``NodeCaster`` to standalone ``PedestrianNode`` objects that should auto-connect to nearby pedestrian nodes at runtime (supported for single-crossroad tiles, not multi-crossroad chunks).

#. Whenever you modify the road segment, press **Bake** in ``RuntimeSegment`` to rebake paths, traffic lights, ``NodeOwnerComponent`` references, and pedestrian connections.

   .. tip::

      You can also rebake all prefabs in a preset at once using the **Bake All Prefabs** button in :ref:`Tile Preset <runtimeTilePreset>`, or call ``runtimeSegment.BakePrefab()`` from custom Editor scripts. ``RuntimeSegment.Validate()`` checks for missing or unbaked references and logs warnings to the Console.

#. *(Optional)* Once the tile prefab is finalized and baked, you can duplicate it and remove the ``RoadSegmentCreator`` component from the copy to strip out unnecessary editor-only parameters and keep the runtime prefab lightweight. Keep the original prefab as an editable source in case you need to modify the road layout later.

Demo Placer Setup (Optional)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. note::

   The following steps are only required if you use the built-in ``RuntimeRoadTilePlacer`` demo scripts. Skip them if you are implementing your own placement solution.

#. Add a ``RuntimeRoadTile`` component to the root object of the tile.

	.. image:: /images/road/runtimeRoad/tileCreation5.png

#. Assign :ref:`Tile Settings <runtimeTileSettings>` to ``RuntimeRoadTile`` and configure ``Cell Size`` (default is ``1x1``).

	.. image:: /images/road/runtimeRoad/tileCreation6.png

#. Select ``Prefab Type`` according to the shape of the tile:

   * **Default** — stub tile that automatically transforms into any suitable road shape.
   * **Shape types** (``DeadEnd``, ``Straight``, ``Turn``, ``TCross``, ``Cross``) — standard road shapes used for automatic tile replacement.
   * **Custom1–Custom7** — custom-shaped prefabs.

	.. image:: /images/road/runtimeRoad/tileCreation7.png

#. Select ``Connection Flags`` if you want to use automatic tile replacement (currently supported for ``1x1`` tiles). White wire spheres in the scene indicate the active connection sides (``Left``/``Right`` along the X axis, ``Top``/``Bottom`` along the Z axis).

	.. figure:: /images/road/runtimeRoad/tileCreation8.png

	Connection example (spheres in the scene show connection directions).

#. Select ``Recalculation Type`` (bitmask flags can be combined) if you want to use automatic tile replacement:

   * **None** — the tile cannot be automatically changed under any circumstances (manual replacement only).
   * **Self** — the tile can replace itself when connections do not match.
   * **Other** — the tile can trigger replacement of neighboring tiles (if those neighbors have ``ByNeighbor`` enabled).
   * **ByNeighbor** — the tile can be replaced by a newly placed or removed neighbor.

	.. image:: /images/road/runtimeRoad/tileCreation9.png

#. Add a ``RuntimeRoadTileView`` component (or a custom implementation of ``RuntimeRoadTileViewBase``) and assign it to ``RuntimeRoadTile``. It stores references to ``MeshRenderer``/``MeshFilter`` components used for preview rendering, visibility toggling, and availability highlights.

	.. image:: /images/road/runtimeRoad/tileCreation10.png

	.. note::

      * The default ``PreviewService`` renders only the first mesh (``Meshes[0]``) from ``RuntimeRoadTileView``. If your tile consists of multiple separate meshes, combine them or implement a custom ``PreviewServiceBase``.
      * ``RuntimeRoadTileView`` and ``PreviewMesh`` modify the ``_BaseColor`` shader property (URP/HDRP), while ``GridSceneView`` modifies ``_Color`` on the remove-cell indicator. If your materials use different shader properties, override ``RuntimeRoadTileViewBase``, ``PreviewMeshBase``, or ``GridSceneViewBase``.

#. Assign the prefab to a :ref:`Tile Preset <runtimeTilePreset>` according to its ``Prefab Type``.

	.. image:: /images/road/runtimeRoad/tileCreation11.png

Preview Icon
~~~~~~~~~~~~

To generate and assign a ``Preview Icon`` for a tile prefab:

#. Select ``Spirit604/CityEditor/Window/Prefab Preview Saver`` from the toolbar menu.

	.. image:: /images/road/runtimeRoad/preview1.png

#. Drag and drop your tile prefabs into the list field.

	.. image:: /images/road/runtimeRoad/preview2.png

#. Adjust the camera position to frame the ``Preview Icon``.

	.. image:: /images/road/runtimeRoad/preview3.png

#. Press the **Create** button.
#. Register the generated sprite in :ref:`Tile Grid View Icon Data <runtimeTileIconData>` using the exact prefab ``GameObject`` name as the dictionary key.

How To Place & Remove
~~~~~~~~~~~~~~~~~~~~~

* If you are using your own placement logic, instantiate the prefab and call ``PlaceSegment()`` / ``RemoveSegment()`` on ``RuntimeSegment``:

  .. code-block:: csharp

     [SerializeField] private RuntimeSegment runtimeSegmentPrefab;

     private RuntimeSegment Place(Vector3 position, Quaternion rotation)
     {
         var runtimeSegment = Instantiate(runtimeSegmentPrefab, position, rotation);
         runtimeSegment.PlaceSegment();
         return runtimeSegment;
     }

     private void Remove(RuntimeSegment runtimeSegment)
     {
         runtimeSegment.RemoveSegment();
         Destroy(runtimeSegment.gameObject);
     }

* For toggling pre-placed road chunks without destroying them, simply call ``PlaceSegment()`` / ``RemoveSegment()`` when activating or deactivating the chunk mesh (see ``RuntimeRoadChunkTile`` for an example), or use ``Add On Awake`` and ``Auto Unregister On Disable`` on ``RuntimeSegment``.
* Make sure ``RuntimeRoadManager`` is present in the scene.

Useful ``RuntimeRoadManager`` API members for custom workflows:

* ``OnSegmentAdded`` / ``OnSegmentRemoved`` — events invoked when a ``RuntimeSegment`` is registered or removed.
* ``ClearGraph(bool includeTraffic = false)`` — clears the runtime road graph and optionally destroys active traffic and pedestrians.
* ``RegenerateGraphAsync(Action regenerateSceneAction, bool autoRegisterSegments = true, Action onComplete = null)`` — disables simulation, clears the graph, invokes your scene regeneration callback, re-registers segments, and resumes spawning.
* ``DisableSimulation()`` / ``ResumeSimulation()`` — pauses or resumes traffic and pedestrian spawners.
* ``ForceTrafficSpawn()`` / ``ForceTrafficSpawnAsync()`` — triggers an immediate or asynchronous initial spawn of traffic and pedestrians.

Navigation & Path Selection Modes
---------------------------------

In addition to tile building (``TileMode``), the demo includes interactive custom pathfinding modes for traffic (``TrafficPathMode``) and pedestrians (``PedestrianPathMode``). When road segments are added or removed at runtime, ``RuntimeRoadManager`` automatically calls ``RecalculateAllTargets()`` on active custom path services to update routes.

* ``TrafficPathSelector`` — selects traffic entities and supports both ``Node`` and ``CustomPoint`` destination types (automatically registers ``PathHashMapSystem`` when ``CustomPoint`` is selected).
* ``PedestrianPathSelector`` — selects pedestrian entities and supports ``Node`` destinations.
* **Surface detection** — ``PathSelectorBase`` supports ``FlatPlane`` (horizontal plane at ``Y = 0``) or physics ``Raycast`` (filtered by ``Surface Mask``).
* **Visual feedback:**

  * ``EntityPathLineDrawer`` (inherits ``EntityPathDrawerBase``) — draws the calculated route preview using a ``LineRenderer`` (turns red if no path is found).
  * ``BoundingRendererService`` (inherits ``BoundingRendererServiceBase``) — instantiates a ``BoundingRendererBase`` prefab around tracked entities (built-in implementations: ``BoundingBoxRenderer`` using ``BoundsComponent`` for vehicles, and ``CircleLineRenderer`` for circular indicators with a **Setup Circle** inspector button). Bounds are colored by path status: **Green** (selected), **Blue** (``OnTheWay``), **Magenta** (``Found``), **Yellow** (``WaitingForPath`` / ``Complete``), **Red** (``NotFound`` / ``TargetNotExist``).

* **Manual start** — when ``Auto Start On Found`` is disabled in :ref:`Selector Settings <runtimeSelectorSettings>`, ``SceneEntityControlService`` displays a UI start button once a path is found to call ``StartPath()``.

ScriptableObject Assets
-----------------------

.. _runtimeTileSettings:

Tile Settings
~~~~~~~~~~~~~

Contains the grid cell size (``Tile Size``, default ``10f``).

**How To Create:** In the Project window, right-click and select ``Create -> Spirit604/RuntimeDemo/Tile Settings``.

	.. image:: /images/road/runtimeRoad/tileSettings1.png

**Used By:** ``RuntimeRoadTile``, ``GridBoundsBase``, ``TileGrid``.

.. _runtimeTileGameSettings:

Tile Game Settings
~~~~~~~~~~~~~~~~~~

Contains placement and auto-recalculation rules used by ``RuntimeRoadTilePlacer``:

* ``Collision Tile Type`` — behavior when placing over an occupied cell (``Replace`` or ``Forbid``).
* ``Auto Recalc Neighbors`` — automatically recalculates neighboring tiles when a new tile is placed.
* ``Auto Recalc After Destroy`` — automatically recalculates neighboring tiles when a tile is removed.
* ``Show Preview Tile`` — displays a preview mesh for the replacement tile when a suitable match is found.
* ``Show Recalculated Neighbor Preview Tile`` — displays previews for neighboring tiles that will be replaced.

**How To Create:** In the Project window, right-click and select ``Create -> Spirit604/RuntimeDemo/Tile Game Settings``.

.. _runtimeTilePreset:

Tile Preset
~~~~~~~~~~~

Stores tile prefabs grouped by ``Prefab Type``. Each ``Prefab Type`` can contain multiple visual ``Variants`` that users can switch between in the UI. Includes a **Bake All Prefabs** button in the inspector to batch-bake all assigned prefabs.

**How To Create:** In the Project window, right-click and select ``Create -> Spirit604/RuntimeDemo/Tile Prefab Data Container``.

	.. image:: /images/road/runtimeRoad/tilePreset1.png

**How To Assign:**

#. Select ``TileFactory`` in the scene.

	.. image:: /images/road/runtimeRoad/tilePreset2.png

#. Add one or more presets to the ``Tile Prefab Data Containers`` list on ``TileFactory``. Each container in the list is represented as a separate page in the UI.

	.. image:: /images/road/runtimeRoad/tilePreset3.png

.. _runtimeTileIconData:

Tile Grid View Icon Data
~~~~~~~~~~~~~~~~~~~~~~~~

Maps prefab ``GameObject`` names (``string``) to UI preview sprites (``Sprite``) used by ``TileGridView`` for tile buttons and variant popups.

**How To Create:** In the Project window, right-click and select ``Create -> Spirit604/RuntimeDemo/TileGridViewIconData``.

.. _runtimeSelectorSettings:

Selector Settings
~~~~~~~~~~~~~~~~~

Configures entity selection and custom path behavior for ``PathSelectorBase`` and ``SceneEntityControlService``:

* ``Idle On Select`` — pauses the entity while it is selected.
* ``Show Path Preview`` — displays the route preview line via ``EntityPathDrawerBase``.
* ``Continue Random On Unselect`` — resumes normal random traffic/pedestrian navigation after unselecting if no active path is assigned.
* ``Auto Start On Found`` — immediately starts moving along the found path (if disabled, waits for a manual ``StartPath()`` call).
* ``Entity Selection Radius`` — click selection radius around entities (default ``2f``).
* ``Path Complete Action`` — behavior upon reaching the destination (``WaitForNew``, ``ContinueRandom``, or ``Custom``).

**How To Create:** In the Project window, right-click and select ``Create -> Spirit604/RuntimeDemo/Selector Settings``.

.. _runtimetileroad-demo-structure:

Structure
---------

Architecture
~~~~~~~~~~~~

.. code-block:: text

   +-----------------------------------------------------------------------+
   |  DEMO LAYER (Orchestration & UI) - Optional / Replaceable             |
   |                                                                       |
   |  [TileGameUIBase] --------+                                           |
   |                           v                                           |
   |  [TileGameInputBase] --> [TileGameManager]                            |
   +-------------------------------|---------------------------|-----------+
                                   |                           |
                    TileMode       v             PathModes     v
   +-------------------------------------------+  +------------------------+
   | PLACEMENT LAYER - Optional / Replaceable  |  | NAVIGATION (Optional)  |
   |                                           |  |                        |
   | [RuntimeRoadTilePlacer]                   |  | [PathSelectorBase]     |
   |  |-- TileGameSettings (SO)                |  |  |-- SelectorSettings  |
   |  |-- TileFactoryBase (pages & variants)   |  |  |-- EntityPathDrawer  |
   |  |-- TileGridBase    (cell -> segment)    |  |  |-- BoundingRenderer  |
   |  |-- GridBoundsBase  (map limits)         |  |  +-- CustomPathService |
   |  |-- GridSceneViewBase                    |  +------------|-----------+
   |  +-- PreviewServiceBase                   |               |
   +-------------------|-----------------------+               |
                       | PlaceSegment() / RemoveSegment()      | Recalc
                       v                                       | Targets
   +-----------------------------------------------------------|-----------+
   |  CORE RUNTIME ROAD - Required                             |           |
   |                                                           |           |
   |  [RuntimeRoadTile / RuntimeSegment]                       |           |
   |     | AddSegment() / RemoveSegment()                      |           |
   |     v                                                     |           |
   |  [RuntimeRoadManager] <-----------------------------------+           |
   |     |                                                                 |
   |     v                                                                 |
   |  [DOTS Road Graph (Traffic & Pedestrians)]                            |
   +-----------------------------------------------------------------------+

Scene Hierarchy
~~~~~~~~~~~~~~~

	.. image:: /images/road/runtimeRoad/structure1.png

#. **Camera** — sample camera of the Tile demo **[optional]**.
#. **TileGameUI** — sample UI manager (tile grid, pages, variant popups, remove mode, and game mode switching), used by ``TileGameManager``. Includes ``TileGameMobileUI`` for touch controls **[optional, can be replaced by an implementation of TileGameUIBase]**.
#. **CullPoint** — :ref:`Cull point <cullPointInfo>` of the scene **[required]**.
#. **CameraFollowObject** — follow and aim point of the ``Camera``, controlled by ``CameraMover`` / ``CameraMobileMover`` **[optional]**.
#. **CameraMover** — controls movement of the ``Camera`` aim point (``CameraMoverSelector`` switches between ``CameraMover`` on desktop and ``CameraMobileMover`` on mobile) **[optional]**.
#. **MapBounds** — ``CameraMapBounds`` limiting the movement of ``CameraFollowObject``, used by ``CameraMover`` / ``CameraMobileMover`` **[optional]**.
#. **Input** — user input handler for the tile demo (``TileGameInput`` for desktop, ``TileGameMobileInput`` for mobile), used by ``TileGameManager`` **[optional, can be replaced by an implementation of TileGameInputBase]**.
#. **TileGameManager** — main sample manager that orchestrates UI, input, game modes (``TileMode``, ``TrafficPathMode``, ``PedestrianPathMode``), and placement logic. Supports pre-placed ``Initial Scene Tiles`` (use the **FindInitialObjects** button in the inspector to auto-collect them) and optional prefab validation on startup (``Validate Factory At Start``) **[required, only if you are using RuntimeTileRoad demo scripts]**.
#. **RuntimeRoadTilePlacer** — manager responsible for grid snapping, placement, removal, previews, and neighbor recalculation (configured via ``TileGameSettings``) **[required, only if you are using RuntimeTileRoad demo scripts]**.

   * **TileGrid** — map of tiles currently placed in the scene **[optional, can be replaced by an implementation of TileGridBase]**.
   * **GridSceneView** — grid and remove-cell visualization in the scene **[optional, can be replaced by an implementation of GridSceneViewBase]**.
   * **PreviewService** — renders a preview of a tile (and recalculated neighbors) before placement **[optional, can be replaced by an implementation of PreviewServiceBase]**.

#. **RuntimeRoadManager** — core manager that converts ``RuntimeSegment`` roads into the entity road graph **[required]**.
#. **GridBounds** — limits the map cells available for tile placement, used by ``RuntimeRoadTilePlacer`` **[optional, can be replaced by an implementation of GridBoundsBase]**.
#. **TileFactory** — factory storing ``Tile Presets`` (pages and variants), used by ``TileGameManager`` and ``RuntimeRoadTilePlacer`` **[optional, can be replaced by an implementation of TileFactoryBase]**.
#. **Tiles** — parent transform for spawned tiles, used by ``RuntimeRoadTilePlacer`` **[optional]**.
#. **Plane** — visual ground plane of the scene (cursor raycasting uses a mathematical horizontal plane at ``Y = 0``) **[optional]**.

.. note::

   Optional navigation components (``TrafficPathSelector``, ``PedestrianPathSelector``, ``EntityCustomPathServiceBase``, ``EntityPathLineDrawer``, ``BoundingRendererService``, and ``SceneEntityControlService``) are only needed if you use ``TrafficPathMode`` or ``PedestrianPathMode``.