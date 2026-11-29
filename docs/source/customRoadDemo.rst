.. _customRoadDemo:

Custom Road Demo
================

This guide provides a comprehensive step-by-step walkthrough on how to utilize the Runtime Road API to dynamically construct, register, and destroy traffic networks during gameplay.

Installation & Setup
--------------------

1. **Enable Scripting Define**: Open your project settings via **Project Settings -> Player -> Scripting Compile Symbols** and add the ``RUNTIME_ROAD`` directive. This symbol ensures all runtime simulation dependencies are included during compilation.

.. image:: /images/road/runtimeRoad/runtimeRoadInstall.png
   :alt: Runtime Road Installation Setup
   :align: center

2. **Architectural Note: Sample vs. Production Code**
   
   It is important to distinguish between demonstration samples and production-ready components:

   * **Production-Ready**: You should directly manipulate the low-level data structures (``RuntimeSegmentCustom``, ``TrafficNodeData``, ``PathData``) and the ``RuntimeRoadManagerCustom`` manager. These are pure data structures or ECS-compatible components fully intended for procedural run-time generation.
   * **Demonstration Only**: The classes ``RoadBase``, ``SplineRoad``, and ``IntersectionRoad`` are provided **strictly as samples**. They are intended to demonstrate how to extract data from Unity Splines and are not intended for use in production run-time environments.

   **Disclaimer**: The code examples in this guide are for **demonstration purposes only**. They are not fully functional for production use and do not include necessary error handling or performance optimizations. Please use them as a conceptual starting point to build your own robust implementation.

Generating Topology: Manual vs. Automated Utilities
---------------------------------------------------

When constructing road segments, you have two approaches depending on your pipeline:

* **Manual Graph Construction (Covered in this guide)**: You manually instantiate ``TrafficNodeData``, compute waypoint lists, and register individual ``PathData`` instances. This gives you full, low-level control over exact lane paths, custom curves, and complex track priorities.
* **Automated Generation Utility**: If you do not have pre-calculated path waypoints or custom node setups, you can use ``RuntimeGenerationUtils`` (covered in detail in the :ref:`Custom Runtime Segment Generation <customRuntimeSegment>` guide). Helper methods such as ``GenerateStraightSegment()`` and ``GenerateAutoCrossroad()`` automatically calculate lane offsets, Bezier turn curves, crosswalks, and pedestrian networks from high-level parameters.

Architecture Overview
---------------------

.. code-block:: text

   +-----------------------------------------------------------------------+
   |  1. DATA SOURCE & TOPOLOGY GENERATION (Your Code / Utilities)         |
   |                                                                       |
   |  [Custom Data / Splines / Grid]       [RuntimeGenerationPool]         |
   |       |                    |          (Optional zero-alloc pool)      |
   |       | Manual             | Auto                 |                   |
   |       v                    v                      v                   |
   |  Direct API     [RuntimeGenerationUtils] <--------+                   |
   |                 (Straight, AutoCrossroad, Cut, UTurn)                 |
   +-------------------------------|---------------------------------------+
                                   | populates
                                   v
   +-----------------------------------------------------------------------+
   |  2. PURE C# DATA MODEL (No MonoBehaviours)                            |
   |                                                                       |
   |  [RuntimeSegmentCustom]                                               |
   |     |-- Nodes            : List<TrafficNodeData> (boundary sides)     |
   |     |-- AllPaths         : List<PathData> (flat lane waypoints)       |
   |     |-- PedestrianNodes  : List<PedestrianNodeData> (sidewalks/xwalk) |
   |     +-- LightStateContainer (SharedLightStateContainer)               |
   |                                                                       |
   |  [Standalone PedestrianNodeData] (Optional: houses / custom routes)   |
   +-------------------------------|---------------------------------------+
                                   | AddSegments* / RemoveSegments
                                   | CreateCustomRuntimeNode (Pedestrian)*
                                   | RemoveCustomRuntimeNode (Pedestrian)*
                                   v
   +-----------------------------------------------------------------------+
   |  3. RUNTIME MANAGER [RuntimeRoadManagerCustom]                        |
   |                                                                       |
   |  [Worker Thread: ProcessSegmentsTask]                                 |
   |     - Auto-stitch boundary nodes (Spatial Hash, MergeNeighbour)       |
   |     - Convert paths & compute intersections (zero-GC buffer)          |
   |                               |                                       |
   |                               v                                       |
   |  [Main Thread: AddSegmentsInternal]                                   |
   |     - Batch-create ECS entities (Lights, Traffic & Pedestrian Nodes)  |
   |     - Link paths, crosswalks & SpatialHashGrid (runtimePedNodes)      |
   +-------------------------------|---------------------------------------+
                                   |
                                   v
   +-----------------------------------------------------------------------+
   |  4. DOTS / ECS SIMULATION WORLD                                       |
   |                                                                       |
   |  [PathGraphSystem]  [PathHashMap]  [Traffic / Pedestrian / Lights]    |
   +-----------------------------------------------------------------------+

How to Use: Step-by-Step Graph Initialization
---------------------------------------------

Follow these steps sequentially to generate a functional road layout directly via code.

Step 1: Instantiating the Root Runtime Segment
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Every localized section of a road or an intersection must be encapsulated by a ``RuntimeSegmentCustom`` container. This tracking block manages the life cycle of its underlying paths, traffic nodes, and pedestrian nodes.

.. code-block:: csharp

   // Define the physical center point of the road area
   Vector3 segmentCenter = new Vector3(50f, 0f, 17.5f);
   RuntimeSegmentCustom customSegment = new RuntimeSegmentCustom(segmentCenter);

Step 2: Designing Traffic Control Nodes and Associated Paths
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* A ``TrafficNodeData`` represents a specific outer side (boundary) of a segment containing its own set of paths. The paths of this node enter the segment for the right lanes.
* **Straight Road**: Requires exactly **2 nodes** (an entry side and an exit side).
* **Intersection**: Requires **3 or more nodes** (one node for each approaching crossroad side).

Rather than manually adding nodes and paths directly into internal segment collections, always populate the ``TrafficNodeData`` first, prepare its outgoing ``PathData`` list, and then register them using the structured execution loop of ``AddNodeData``.

.. note::
   **Automated Alternative**: If you do not want to manually create and position every internal lane path and waypoint, use ``RuntimeGenerationUtils.GenerateStraightSegment()`` to automatically populate straight multi-lane roads.

.. important::
   **The Traffic Node Rotation Rule:**
   To align with the internal traffic navigation matrix, the rotation of an entry boundary node must look **backwards** (:ref:`oriented in the opposite direction <trafficNodeRotation>`) relative to the track's path direction. Exit nodes face the natural forward path direction.

.. code-block:: text

   Top-down view (right-hand traffic, node Forward points outward):

             [Straight Road]                       [Intersection]
                                  Shared Pos
   <- Fwd                Fwd ->   (50, 0, 35)   <- Fwd
   +--------------------------+        |        +-------------------+
   |   <-- backwardPath <--   |        v        |   <-- to exit <-- |
  [N0]                      [N1] ============ [N0]       ...
   |   --> forwardPath  -->   |                 |   --> turns  -->  |
   +--------------------------+                 +-------------------+
   entryNode                exitNode          southNode
   (Index 0)                (Index 1)         (Index 0)

   exitNode.Position == southNode.Position
   southNode.Rotation == exitNode.Rotation * Quaternion.Euler(0, 180, 0)

* ``entryNode`` (``N0``) and ``exitNode`` (``N1``) — boundary ``TrafficNodeData`` instances of the straight road; ``southNode`` (``N0``) — the connecting boundary node of the intersection at ``(50, 0, 35)``.
* ``Fwd`` — the node's forward orientation (``Rotation * Vector3.forward``), always pointing **outward** from its segment (opposite to the incoming traffic direction).
* ``forwardPath`` / ``backwardPath`` — right-hand entry paths owned by ``entryNode`` and ``exitNode`` respectively. Across the ``exitNode``–``southNode`` seam, ``forwardPath`` flows directly into ``southNode``'s paths, while opposing intersection paths exit into ``backwardPath``.

Setup the boundary structures dynamically based on your path direction. In this example, the straight road ends at ``(50f, 0f, 35f)``, which acts as the entry boundary for the next intersection segment:

.. code-block:: csharp

   Vector3 startPos = new Vector3(50f, 0f, 0f);
   Vector3 nextPos = new Vector3(50f, 0f, 5f); // Next waypoint to determine path direction
   Vector3 endPos = new Vector3(50f, 0f, 35f);  // Exact position where it connects to the intersection

   // Calculate the forward direction of the track path
   Vector3 pathDirection = Vector3.Normalize(nextPos - startPos);
   Vector3 laneOffset = Quaternion.LookRotation(pathDirection) * Vector3.right * 2.0f;

   // ==========================================
   // 1. CONSTRUCT ENTRY NODE AND ITS PATHS (Index 0)
   // ==========================================
   TrafficNodeData entryNode = new TrafficNodeData()
   {
       Position = startPos,
       Rotation = Quaternion.LookRotation(-pathDirection), // Facing backward
       LaneCount = 1,
       LaneWidth = 4.0f,
   };

   // Create Forward Path (Right side lane, from Entry Node 0 to Exit Node 1)
   PathData forwardPath = new PathData()
   {
       SourceLaneIndex = 0,
       ConnectedLaneIndex = 0,
       ConnectedNodeIndex = 1, // Targets local node index 1 (the exitNode)
   };
   forwardPath.SetSpeedLimitByKmh(60f);
   forwardPath.Waypoints.Add(startPos + laneOffset);
   forwardPath.Waypoints.Add(nextPos + laneOffset);
   forwardPath.Waypoints.Add(endPos + laneOffset);

   List<PathData> entryNodePaths = new List<PathData> { forwardPath };

   // Safe atomic processing and index generation through the root container
   customSegment.AddNodeData(entryNode, entryNodePaths, registerNode: true);


   // ==========================================
   // 2. CONSTRUCT EXIT NODE AND ITS PATHS (Index 1)
   // ==========================================
   TrafficNodeData exitNode = new TrafficNodeData()
   {
       Position = endPos,
       Rotation = Quaternion.LookRotation(pathDirection), // Facing forward
       LaneCount = 1,
       LaneWidth = 4.0f,
   };

   // Create Backward Path (Left side lane, from Exit Node 1 back to Entry Node 0)
   PathData backwardPath = new PathData()
   {
       SourceLaneIndex = 0,
       ConnectedLaneIndex = 0,
       ConnectedNodeIndex = 0, // Targets local node index 0 (the entryNode)
   };
   backwardPath.SetSpeedLimitByKmh(60f);
   backwardPath.Waypoints.Add(endPos - laneOffset);
   backwardPath.Waypoints.Add(nextPos - laneOffset);
   backwardPath.Waypoints.Add(startPos - laneOffset);

   List<PathData> exitNodePaths = new List<PathData> { backwardPath };

   // Complete registration for the straight road segment
   customSegment.AddNodeData(exitNode, exitNodePaths, registerNode: true);

Step 3: Designing Pedestrian Navigation Nodes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pedestrian simulation tracks are defined using sequences of coordinates. To add pedestrian paths or crosswalks to your segment, avoid manual node initialization. Instead, simply pass your list of ``Vector3`` positions directly into the ``AddPedestrianNodes`` API method.

* **Regular Sidewalks**: Pass a sequential list of positions representing sidewalk coordinates. The ``crosswalk`` optional parameter defaults to ``false``.
* **Pedestrian Crosswalks**: To construct a functioning crosswalk link representing opposite sides of the traffic lanes, you **must set the crosswalk parameter to true**.

.. important::
   **Automatic Crosswalk Stitching:**
   When a segment is compiled, the system **automatically stitches and links the outer end bounds of regular sidewalk tracks to the nearest crosswalk crossing nodes**, dynamically weaving them into a unified simulation mesh.

Here is an example of isolating this logic into clean, reusable helper methods:

.. code-block:: csharp

   // Method to build and register a standard sidewalk path from a list of positions
   public void AddSidewalkPath(RuntimeSegmentCustom segment, List<Vector3> positions)
   {
       // Forward the vector list directly to the segment API method (crosswalk is false by default)
       segment.AddPedestrianNodes(positions);
   }

   // Method to create a dedicated road crosswalk link from exactly 2 positions
   public void AddCrosswalkLink(RuntimeSegmentCustom segment, List<Vector3> crossingPoints)
   {
       // CRITICAL: For crosswalk generation, the crosswalk optional flag must be set to true
       segment.AddPedestrianNodes(crossingPoints, crosswalk: true);
   }

Procedural Example: Connecting a Straight Road to a 4-Way Intersection
-----------------------------------------------------------------------

This example demonstrates how to programmatically initialize a complex junction entity—a classic **4-Way X-Intersection**—where its southern boundary node seamlessly connects to the straight road created above by sharing the exact same position:

.. note::
   **Automated Intersection Generation**: Constructing all turn paths, curves, and connections for complex crossroads manually can be time-consuming. You can use ``RuntimeGenerationUtils.GenerateAutoCrossroad()`` to generate all inner straight/turn paths, crosswalks, and pedestrian links automatically from boundary node positions. See the :ref:`Custom Runtime Segment Generation <customRuntimeSegment>` documentation for full details.

.. note::
   **Intersection Paths Simplification:**
   In a production environment, **every approaching node inside an intersection must contain its own set of internal paths** mapping out all allowed directions (e.g., left turns, right turns, straight movement). To keep this demonstration clear and prevent cluttered code, we will only map out a single right-turn path for the South Node, while the remaining nodes will be registered with empty path lists.

.. code-block:: csharp

   public void CreateProceduralIntersection(RuntimeRoadManagerCustom roadManager)
   {
       // 1. Instantiate the root intersection runtime segment
       Vector3 intersectionCenter = new Vector3(50f, 0f, 50f);
       RuntimeSegmentCustom intersectionSegment = new RuntimeSegmentCustom(intersectionCenter);

       // Physical centers of the 4 approaching sides (nodes)
       // Note: southPos is identical to the endPos of the straight road segment!
       Vector3 southPos = new Vector3(50f, 0f, 35f); 
       Vector3 northPos = new Vector3(50f, 0f, 65f);
       Vector3 westPos  = new Vector3(35f, 0f, 50f);
       Vector3 eastPos  = new Vector3(65f, 0f, 50f);

       // Calculate path direction vectors entering toward the intersection center
       Vector3 dirFromSouth = Vector3.Normalize(intersectionCenter - southPos);
       Vector3 dirFromWest  = Vector3.Normalize(intersectionCenter - westPos);

       // ==========================================
       // SOUTH NODE DATA SETUP (Local Index 0)
       // ==========================================
       TrafficNodeData southNode = new TrafficNodeData() {
           Position = southPos, Rotation = Quaternion.LookRotation(-dirFromSouth),
           LaneCount = 1, LaneWidth = 4.0f
       };

       // Populate a RIGHT-TURN path (from South Side (0) to East Side (3))
       PathData southToEastPath = new PathData()
       {
           Priority = -1,           // Secondary crossing priority constraints
       };
       southToEastPath.SetSpeedLimitByKmh(30f);
       southToEastPath.Waypoints.Add(southPos);
       southToEastPath.Waypoints.Add(new Vector3(45f, 0f, 45f)); // Curve midpoint
       southToEastPath.Waypoints.Add(eastPos);

       List<PathData> southNodePaths = new List<PathData> { southToEastPath };
       intersectionSegment.AddNodeData(southNode, southNodePaths, registerNode: true);

       // ==========================================
       // REMAINING INTERSECTION NODES SETUP
       // ==========================================
       TrafficNodeData northNode = new TrafficNodeData() {
           Position = northPos, Rotation = Quaternion.LookRotation(dirFromSouth),
           LaneCount = 1, LaneWidth = 4.0f
       };
       intersectionSegment.AddNodeData(northNode, new List<PathData>(), registerNode: true); // Local Index 1

       TrafficNodeData westNode = new TrafficNodeData() {
           Position = westPos, Rotation = Quaternion.LookRotation(-dirFromWest),
           LaneCount = 1, LaneWidth = 4.0f
       };
       intersectionSegment.AddNodeData(westNode, new List<PathData>(), registerNode: true);  // Local Index 2

       TrafficNodeData eastNode = new TrafficNodeData() {
           Position = eastPos, Rotation = Quaternion.LookRotation(dirFromWest),
           LaneCount = 1, LaneWidth = 4.0f
       };
       intersectionSegment.AddNodeData(eastNode, new List<PathData>(), registerNode: true);  // Local Index 3

       // 2. Automatically generate traffic light signaling configuration for the intersection
       intersectionSegment.AddTrafficLights();

       // 3. Register the newly created intersection block into the runtime engine
       roadManager.AddSegmentsSync(new List<RuntimeSegmentCustom> { intersectionSegment });
   }

Step 4: Configuring Traffic Lights and Signaling Phases
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Before sending a segment to the manager, you must define its traffic light behavior if it acts as an intersection. You can configure signaling phases using one of the following approaches:

* **Automatic Generation**: Call the ``AddTrafficLights()`` method on your segment. The system will analyze angles and positions of the registered traffic nodes, then automatically assign valid synchronized ``LightIndex`` IDs across the boundaries.
* **Manual Setup**: Manually assign the ``LightIndex`` property on each ``TrafficNodeData`` instance to map specific boundaries to custom traffic light phase queues or external controllers.

.. note::
   If you want the intersection to act as an unregulated crossing governed entirely by path priorities without traffic signals, set the ``ForceDisableLight`` property to ``true``.

.. code-block:: csharp

   // Approach A: Automatic calculation of signaling phases based on node positions
   customSegment.AddTrafficLights();

   // Approach B: Manual phase indexing per traffic node boundary
   // entryNode.LightIndex = 0;
   // exitNode.LightIndex = 1;

Step 5: Submitting the Segment to the System Manager
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Once the dataset within your ``RuntimeSegmentCustom`` instance is complete, invoke the synchronization pipeline of the system manager to build and inject Entity Component System (ECS) elements.

.. code-block:: csharp

   // Wrap your segment into an iterable list
   List<RuntimeSegmentCustom> segmentsToRegister = new List<RuntimeSegmentCustom> { customSegment };

   // Submit for instant integration
   roadManager.AddSegmentsSync(segmentsToRegister);

.. important::
   **Automatic Node Stitching & Merging:**
   When different road segments connect, their boundary ``TrafficNodeData`` points **automatically stitch and merge together if they share the exact same spatial position** (or fall within internal proximity thresholds). The manager dynamically calculates cross-segment linkages over these borders, discarding the need to create manual external stitching logic loops during procedural network generation.

How to Dynamically Remove Segments
----------------------------------

To tear down a road grid or clear memory blocks during runtime execution, pass the active segment handles back to the clean-up registry loop.

.. code-block:: csharp

   // Unlinks the graph data from spatial hashes and safely unloads running entity references
   runtimeRoadManagerCustom.RemoveSegments(segmentsToRemove);


API Reference
-------------

Core Runtime Structures
~~~~~~~~~~~~~~~~~~~~~~~

``RuntimeSegmentCustom``
  The primary structural tracking entity containing all physical lane nodes, walkway links, and traffic behaviors for a specific area. Refers directly to **RuntimeSegmentCustom.cs**.

  **Methods:**

  .. list-table::
     :widths: 35 25 40
     :header-rows: 1

     * - Method Name
       - Return Type / Signature
       - Description
     * - ``AddNodeData``
       - ``void (TrafficNodeData node, List<PathData> nodePaths, bool registerNode = true)``
       - Registers a traffic node and its associated paths into the segment, automatically assigning sequential internal path tracking IDs.
     * - ``AddPedestrianNodes``
       - ``void (List<Vector3> positions, bool crosswalk = false)``
       - Runtime API method to register pedestrian path networks directly from raw vector coordinate lists. Set ``crosswalk`` to ``true`` when creating specialized crossing routes.
     * - ``AddPedestrianCrosswalk``
       - ``(PedestrianNodeData, PedestrianNodeData) (List<Vector3> nodes, float width = 1f, float height = 2f, NodeShapeType crosswalkShapeType = NodeShapeType.Rectangle)``
       - Creates a dedicated pedestrian crosswalk pathway based on a provided list of coordinates (requires at least 2 points). Automatically links the generated nodes together and returns a tuple of the start and end nodes.
     * - ``AddTrafficLights``
       - ``void ()``
       - Analyzes registered node configurations and positions to automatically calculate and assign synchronized traffic light signaling phase indexes.

  **Properties & Fields:**

  .. list-table::
     :widths: 30 20 50
     :header-rows: 1

     * - Name
       - Type
       - Description
     * - ``CrossroadID``
       - ``int``
       - Internal uniquely allocated simulation ID for intersection registration.
     * - ``Position``
       - ``Vector3``
       - Center position of this localized road section grid.
     * - ``ForceDisableLight``
       - ``bool``
       - Forces the segment to operate without traffic lights, relying purely on path crossing priorities.
     * - ``Nodes``
       - ``List<TrafficNodeData>``
       - Grid collection of entry/exit traffic boundary sides.
     * - ``AllPaths``
       - ``List<PathData>``
       - Track vectors mapped out within this block.
     * - ``PedestrianNodes``
       - ``List<PedestrianNodeData>``
       - Localized navigation graph markers for civilian pedestrian simulation.

``TrafficNodeData``
  A low-level metadata block mapping out lane parameters across segment boundaries (sides). Refers directly to **TrafficNodeData.cs**.

  **Properties & Fields:**

  .. list-table::
     :widths: 30 20 50
     :header-rows: 1

     * - Name
       - Type
       - Description
     * - ``Owner``
       - ``RuntimeSegmentCustom``
       - Reference to the parent runtime segment structure that holds this node.
     * - ``ConnectedExternalNode``
       - ``TrafficNodeData``
       - Reference to an adjacent segment's external node that this boundary node is stitched to.
     * - ``CrosswalkNodeLeft``
       - ``PedestrianNodeData``
       - Left-side boundary pedestrian node allocated for a crosswalk crossing.
     * - ``CrosswalkNodeRight``
       - ``PedestrianNodeData``
       - Right-side boundary pedestrian node allocated for a crosswalk crossing.
     * - ``NodeType``
       - ``TrafficNodeType``
       - Defines the structural node style constraint (e.g., Default, DestroyVehicle, etc.).
     * - ``Position``
       - ``Vector3``
       - Spatial world position coordinates of this segment boundary side.
     * - ``Rotation``
       - ``Quaternion``
       - Direction orientation tracker. Must look backwards on entry nodes.
     * - ``LaneCountData``
       - ``Vector2Int``
       - Configuration vector where ``X`` controls forward capacity (entry lanes) and ``Y`` controls backward lanes (exit lanes).
     * - ``LaneWidth``
       - ``float``
       - Sets space width requirements per vehicle (Default: 4.0).
     * - ``Offset``
       - ``float``
       - Side positioning offset shift value from standard path origin curves.
     * - ``DividerWidth``
       - ``float``
       - Physical center width separating left and right traffic lane rows.
     * - ``IsOneWay``
       - ``bool``
       - Toggles whether the route operates exclusively as a one-way path network.
     * - ``IsEndOfOneWay``
       - ``bool``
       - Designates if this node acts as the final terminal exit of a one-way road layout.
     * - ``AddPedestrianNodes``
       - ``bool``
       - Flag tracking whether regular sidewalk node structures should auto-generate here (Default: true).
     * - ``AddCrosswalk``
       - ``bool``
       - Toggles the auto-generation of pedestrian crosswalk markings across lanes (Default: true).
     * - ``CrosswalkOffset``
       - ``Vector3``
       - Positioning displacement adjustment for the crosswalk link.
     * - ``LightIndex``
       - ``int``
       - Identifies the traffic light group/phase assigned to this specific boundary node (Default: -1).
     * - ``ChanceToSpawn``
       - ``float``
       - Density probability weight influencing vehicle background generation loops.
     * - ``Weight``
       - ``float``
       - Relative path selection preference modifier for traffic routing AI calculations.
     * - ``CustomAchieveDistance``
       - ``float``
       - Custom stopping distance accuracy tolerance value for paths intersecting near this boundary.
     * - ``LocalNodeIndex``
       - ``int``
       - The index position assigned to this unique node within its parent segment.
     * - ``CrosswalkIndex``
       - ``int``
       - Internal sequence tracker for crosswalk entity instances.
     * - ``InverseCrosswalk``
       - ``bool``
       - Property to mirror or flip crosswalk vector alignment.
     * - ``MinLocalPathIndex``
       - ``int``
       - Flat bounding helper representing the lowest localized index slice assigned to this node's tracks.
     * - ``MaxLocalPathIndex``
       - ``int``
       - Flat bounding helper representing the upper localized index boundary assigned to this node's tracks.

``PathData``
  Low-level mathematical structure housing positions tracking real-time vehicle routes. Refers directly to **PathData.cs**.

  **Methods:**

  .. list-table::
     :widths: 35 25 40
     :header-rows: 1

     * - Method Name
       - Return Type / Signature
       - Description
     * - ``SetSpeedLimitByKmh``
       - ``void (float speedLimitKmh)``
       - Sets and scales target velocities appropriately to matching internal physics architectures (KM/H to M/S).

  **Properties & Fields:**

  .. list-table::
     :widths: 30 20 50
     :header-rows: 1

     * - Name
       - Type
       - Description
     * - ``Waypoints``
       - ``List<Vector3>``
       - Coordinate lists shaping out lane trajectories.
     * - ``GlobalPathIndex``
       - ``int``
       - A unique, absolute simulation path ID assigned automatically by the pipeline.
     * - ``SourceLaneIndex``
       - ``int``
       - The original source index track of the lane (if -1, it auto-detects based on layout).
     * - ``ConnectedLaneIndex``
       - ``int``
       - The target lane row index on the destination boundary side.
     * - ``ConnectedNodeIndex``
       - ``int``
       - Local index targeting the specific destination traffic node inside the segment.
     * - ``External``
       - ``bool``
       - Flag marking if this path forms a cross-boundary connection linking outward to a separate road segment.
     * - ``LocalPathIndex``
       - ``int``
       - The sequential sequence tracker assigned automatically by the parent runtime segment.
     * - ``SpeedLimit``
       - ``float``
       - Raw target maximum vehicle traversal speed limits tracked in meters per second (M/S).
     * - ``Priority``
       - ``int``
       - Crossing intersection priority ranking configuration (Higher values gain right-of-way).
     * - ``TrafficGroup``
       - ``TrafficGroupType``
       - Mask filter group determining types of vehicles permitted to traverse this path lane.

``PedestrianNodeData``
  Localized navigation graph markers managing civilian simulation walking path blocks. Refers directly to **PedestrianNodeData.cs**.

  **Properties & Fields:**

  .. list-table::
     :widths: 30 20 50
     :header-rows: 1

     * - Name
       - Type
       - Description
     * - ``RuntimeID``
       - ``int``
       - Absolute unique tracker ID assigned dynamically by the manager at network initialization.
     * - ``Owner``
       - ``RuntimeSegmentCustom``
       - Link reference to the parent custom runtime segment containing this walker node.
     * - ``Previous``
       - ``PedestrianNodeData``
       - Link node reference back to the previous coordinate step along the current sidewalk chain.
     * - ``Next``
       - ``PedestrianNodeData``
       - Link node reference targeting the subsequent coordinate node step forward along the sidewalk chain.
     * - ``CustomConnectedNodes``
       - ``List<PedestrianNodeData>``
       - Connection matrix managing non-standard pathway logic links (e.g., doorways or side-alleys).
     * - ``Position``
       - ``Vector3``
       - Exact 3D world space coordinates locating this specific pedestrian junction marker.
     * - ``ConnectedNodeIndex``
       - ``int``
       - Structural connection index marker pointing towards neighboring target traffic nodes.
     * - ``LightIndex``
       - ``int``
       - Maps the node to a specific pedestrian crosswalk light signaling step phase (Default: -1).
     * - ``PedestrianNodeType``
       - ``PedestrianNodeType``
       - Defines behavioral mode attributes assigned to the node (e.g., Default, Crosswalk, etc.).
     * - ``NodeShapeType``
       - ``NodeShapeType``
       - Form shape layout style for target reaching mechanics (e.g., Circle, Square bounding).
     * - ``CanSpawnInView``
       - ``bool``
       - Toggles whether fresh pedestrian agents can spawn on this node inside active camera viewing fields.
     * - ``ChanceToSpawn``
       - ``float``
       - AI traffic density distribution weight configuration.
     * - ``Weight``
       - ``float``
       - Pathfinding cost weight modifier used during long-distance walking route calculations.
     * - ``CustomAchieveDistance``
       - ``float``
       - Specific reaching threshold overriding default proximity target arrival checks.
     * - ``Width``
       - ``float``
       - Area space sizing width parameter assigned to the pedestrian track node.
     * - ``Height``
       - ``float``
       - Area space sizing height parameter assigned to the pedestrian track node.
     * - ``HasMovementRandomOffset``
       - ``bool``
       - Enables chaotic walk variance drift distributions preventing pedestrians from walking in a single thin line.

Manager Interaction Methods
~~~~~~~~~~~~~~~~~~~~~~~~~~~

``RuntimeRoadManagerCustom``
  The main runtime engine manager coordinating initialization, stitching, lifecycle tracking, and destruction of entities within the ECS world. Refers directly to **RuntimeRoadManagerCustom.cs**.

  **Properties & Events:**

  .. list-table::
     :widths: 30 25 45
     :header-rows: 1

     * - Name
       - Type
       - Description
     * - ``Instance``
       - ``static RuntimeRoadManagerCustom``
       - Global singleton reference to the active manager instance in the scene.
     * - ``InProgress``
       - ``bool``
       - Returns ``true`` if an asynchronous segment processing batch is currently executing. Check before calling ``AddSegments`` or ``AddSegmentsSync``.
     * - ``MergeNeighbour``
       - ``bool``
       - Controls whether overlapping boundary nodes of adjacent segments merge into shared ECS entities (Default: ``true``).
     * - ``OnComplete``
       - ``event Action``
       - Invoked after a segment registration batch finishes processing and graph integration completes.
     * - ``OnAdded``
       - ``event Action<List<RuntimeSegmentCustom>>``
       - Invoked with the list of newly registered segments once they have been added to the ECS world.
     * - ``OnRemoved``
       - ``event Action<List<RuntimeSegmentCustom>>``
       - Invoked with the list of removed segments after their graph data and entities have been cleaned up.

  **Public Methods:**

  .. list-table::
     :widths: 30 30 40
     :header-rows: 1

     * - Method Name
       - Signature / Return Type
       - Description
     * - ``AddSegmentsSync``
       - ``void (List<RuntimeSegmentCustom> segments)``
       - Blocks execution flow temporarily while constructing and stitching entities instantly within the simulation grid. Use this for immediate runtime map generation or small updates.
     * - ``AddSegments``
       - ``void (List<RuntimeSegmentCustom> segments)``
       - Starts a background asynchronous initialization routine for the submitted list. Highly recommended for vast chunks or heavily threaded procedural environments to prevent frame rate drops.
     * - ``AddSegmentsBatched``
       - ``void (List<RuntimeSegmentCustom> segments, Action<List<RuntimeSegmentCustom>> onResult = null, int addSegmentPerIteration = 20)``
       - Spawns a Coroutine task that incrementally initializes a fixed batch of segments (``addSegmentPerIteration``) per frame, triggering an optional callback (``onResult``) when done.
     * - ``AddSegmentsBatchedAsync``
       - ``Task (List<RuntimeSegmentCustom> segments, Action<List<RuntimeSegmentCustom>> onResult = null, int addSegmentPerIteration = 20)``
       - A fully async/await compatible batched wrapper task that completes when all requested segments have been incrementally processed and loaded into the active world state.
     * - ``RemoveSegments``
       - ``void (List<RuntimeSegmentCustom> segments)``
       - Immediately removes and cleans up the specified list of road segments. Clears spatial hash index positions, removes tracking data from neighbor nodes, and unloads live simulation entities safely.
     * - ``CreateCustomRuntimeNode``
       - ``PedestrianNodeData (Vector3 position)``
       - Creates and registers a standalone pedestrian node (e.g., building entrance) at the specified world position not bound to a road segment. **Note:** Requires ``runtimePedestrianNodes`` enabled in the Inspector.
     * - ``CreateCustomRuntimeNode``
       - ``void (PedestrianNodeData nodeData)``
       - Registers an existing standalone ``PedestrianNodeData`` instance into the ECS world and spatial hash grid. **Note:** Requires ``runtimePedestrianNodes`` enabled in the Inspector.
     * - ``CreateCustomRuntimeNodes``
       - ``void (List<PedestrianNodeData> nodeDatas)``
       - Batch-registers a list of standalone pedestrian nodes into the ECS world and spatial hash grid. **Note:** Requires ``runtimePedestrianNodes`` enabled in the Inspector.
     * - ``RemoveCustomRuntimeNode``
       - ``void (PedestrianNodeData runtimeNode)``
       - Removes a single standalone pedestrian node from the spatial hash grid, cleans up all its C# and ECS connections with neighboring nodes, and destroys its entity.
     * - ``RemoveCustomRuntimeNodes``
       - ``void (List<PedestrianNodeData> nodesToRemove)``
       - Removes multiple standalone pedestrian nodes at once, cleaning up spatial hash entries, cross-references on surviving neighbors, and destroying their ECS entities.
     * - ``AddCustomNodeConnection``
       - ``void (PedestrianNodeData nodeA, PedestrianNodeData nodeB)``
       - Creates a bidirectional link between two pedestrian nodes via ``CustomConnectedNodes`` and updates their ECS connection buffers.
     * - ``RemoveCustomNodeConnection``
       - ``bool (PedestrianNodeData nodeA, PedestrianNodeData nodeB)``
       - Removes the bidirectional custom connection between two pedestrian nodes on both the C# and ECS sides. Returns ``true`` if the connection existed.
     * - ``LinkRuntimeToRoadSystem``
       - ``void (PedestrianNodeData runtimeNode)`` / ``void (PedestrianNodeData runtimeNode, float maxDistance)``
       - Automatically connects a standalone pedestrian node to the 1 or 2 closest road pedestrian nodes within ``autoConnectRadius`` (or ``maxDistance``).
     * - ``FindNodesInRadiusNonAlloc``
       - ``void (Vector3 position, float radius, List<PedestrianNodeData> results)``
       - Queries the internal pedestrian spatial hash grid without GC allocations and fills ``results`` with all nodes within ``radius``.
     * - ``GetPedestrianNodeEntity``
       - ``Entity (PedestrianNodeData pedestrianNodeData)``
       - Returns the ECS ``Entity`` associated with the specified ``PedestrianNodeData``, or ``Entity.Null`` if not found.
     * - ``GetTrafficNodeEntity``
       - ``Entity (TrafficNodeData node, int laneIndex, bool external = false)``
       - Returns the ECS ``Entity`` for a specific lane of a ``TrafficNodeData`` (``external = false`` for forward/right lanes, ``true`` for opposite/left lanes).