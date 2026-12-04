.. _editorRoadGeneration:

Editor Road Generation
======================

The ``RoadSceneUtils`` static class (namespace ``Spirit604.CityEditor.Utils``) provides several procedural road generation workflows in the Unity Editor depending on your input data. You can build individual :ref:`straight roads <editorRoadGen_straight>` (from centerline polylines, Unity Splines, or per-lane paths from third-party tools), create :ref:`intersections <editorRoadGen_intersections>` (from explicit node definitions or by connecting existing segments, traffic nodes, and splines), or generate a complete :ref:`multi-segment road network <editorRoadGen_multiSegment>` in a single call from a multi-spline container or raw path data. When assembling roads manually or integrating external road generators, follow the :ref:`connecting, registering, and baking workflow <editorRoadGen_postProcess>` to finalize the road graph for simulation.

.. tip::
   Need to generate roads dynamically at runtime instead? Check out the :ref:`Runtime Road <runtimeRoad>` documentation.

.. note::
   Methods without an explicit ``prefab`` parameter load the default ``RoadSegmentCreator`` prefab via ``AssetDatabase`` and are **Editor-only**. If you need to supply an explicit prefab, use the corresponding ``*WithPrefab`` overloads.

.. note::
   Spline-based overloads and ``CreateMultiSegment`` require the **Unity Splines** package.
   
.. tip::
   All Unity Spline generation workflows (straight roads, spline intersections, and multi-spline networks) can also be created directly from the **Unity Inspector** without writing code: select a ``RoadSegmentCreator``, set **Additional Settings** to **Unity Spline**, choose the required **Spline Type** (``Straight``, ``Intersection``, or ``Multi Spline Container``), assign your spline(s), and click **Create**.
   
.. _editorRoadGen_settings:

Core Data & Settings Classes
----------------------------

.. list-table::
   :header-rows: 1
   :widths: 26 74

   * - Class
     - Purpose & Key Fields
   * - ``BaseSettings``
     - Shared lane and crosswalk settings: ``LaneCount``, ``CustomLaneCount`` (forward/backward), ``LaneWidth``, ``DividerWidth``, ``IsOneWay``, ``IsEndOfOneWay``, ``Offset``, ``AddPedestrianNodes``, ``AddCrosswalk``, ``CrosswalkOffset``, ``CrosswalkShapeType``, ``CrosswalkWidth``, ``CrosswalkHeight``.
   * - ``StraightSegmentSettings``
     - Extends ``BaseSettings``. Adds ``StartOffset`` / ``EndOffset``, ``AutoStripWaypoints`` (``StripAngle``, ``StripDistance``), ``FilletCorners``, ``MinCornerRadius``, ``GenerateInnerTrafficSpawnNodes``, ``AddPedestrianAlongLine``, ``PedestrianNodeSpacing``, ``PedestrianRouteWidth``, ``SpeedLimit`` (km/h).
   * - ``SegmentSettings``
     - Extends ``BaseSettings``. Used for intersections and multi-segment networks. Adds ``ConnectCrosswalks``, ``PedestrianCornerLineInterval``, ``PedestrianCornerSpawnChance``, ``FilletCorners``, ``MinCornerRadius``.
   * - ``NodeSettings``
     - Represents one entry/exit ``TrafficNode`` side of a segment: ``Position``, ``Rotation``, per-node ``Settings`` (``BaseSettings``), and optional custom outgoing ``Paths`` (``List<PathData>``).
   * - ``PathData``
     - Defines a custom lane path inside a segment: ``Waypoints``, ``StartLaneIndex``, ``ConnectedLaneIndex``, ``ConnectedNodeIndex`` (leave ``-1`` to auto-detect), ``SpeedLimit`` (km/h in Editor, m/s at Runtime), ``Priority``, ``TrafficGroup``.
   * - ``MultiSplineSettings``
     - Controls automatic splitting and merging in ``CreateMultiSegment``: ``Resolution``, ``IntersectionOffset``, ``CheckOverlap``, ``OverlapRate``, ``IntersectionPointMergeDistance``, ``FindIntersectionPoints``, ``FindIntersectionInterval``, ``LengthenLine``.

.. _editorRoadGen_straight:

1. Straight Roads
-----------------

From Centerline Points
~~~~~~~~~~~~~~~~~~~~~~

Use ``CreateStraightSegment`` with a world-space centerline polyline. Waypoint stripping (``AutoStripWaypoints``) and corner smoothing (``FilletCorners``) are applied automatically before creating lanes.

.. code-block:: csharp

   using System.Collections.Generic;
   using UnityEngine;
   using Spirit604.CityEditor.Road;
   using Spirit604.CityEditor.Utils;

   var points = new List<Vector3>
   {
       new Vector3(0, 0, 0),
       new Vector3(0, 0, 40),
       new Vector3(35, 0, 60)
   };

   var settings = new RoadSceneUtils.StraightSegmentSettings
   {
       LaneCount = 2,
       LaneWidth = 3.8f,
       SpeedLimit = 60f,
       AutoStripWaypoints = true,
       FilletCorners = true,
       MinCornerRadius = 0f // 0 = auto-calculated from road and sidewalk width
   };

   RoadSegmentCreator road = RoadSceneUtils.CreateStraightSegment(
       points,
       settings,
       segmentName: "MainStreet");

From a Unity Spline
~~~~~~~~~~~~~~~~~~~

Sample a ``SplineContainer`` (full spline, knot index range, or normalized ``[startT, endT]`` range):

.. code-block:: csharp

   using UnityEngine.Splines;
   using Spirit604.CityEditor.Road;
   using Spirit604.CityEditor.Utils;

   var settings = new RoadSceneUtils.StraightSegmentSettings
   {
       LaneCount = 1,
       LaneWidth = 4f,
       FilletCorners = true
   };

   RoadSegmentCreator road = RoadSceneUtils.CreateStraightSegment(
       splineContainer,
       settings,
       resolution: 2f,
       segmentName: "SplineRoad");
	   
.. tip::
   You can also create this directly in the Inspector via ``RoadSegmentCreator`` (**Additional Settings → Unity Spline → Spline Type: Straight**).

From Custom Lane Paths (Third-Party Integrations)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When importing roads from an external road tool that already provides per-lane waypoints, build two ``NodeSettings`` (start and end) populated with ``PathData`` and pass them to ``CreateStraightSegment(List<NodeSettings>, StraightSegmentSettings)``:

.. important::
   Each ``NodeSettings.Rotation`` must point **outward, away from the segment** (its ``forward`` axis faces the opposite direction of the segment centerline, while outgoing lane paths enter the segment along ``-forward``). You can calculate this orientation directly from a centerline or lane waypoint list using ``RoadSceneUtils.GetNodeRotation(waypoints, lastNodeSpline: false)`` for the start node and ``lastNodeSpline: true`` for the end node.

.. code-block:: csharp

   var nodeList = new List<RoadSceneUtils.NodeSettings>
   {
       new()
       {
           Position = startPos,
           Rotation = startRot, // Forward points outward, away from the segment
           Settings = startBaseSettings,
           Paths = forwardLanePaths // List<RoadSceneUtils.PathData>
       },
       new()
       {
           Position = endPos,
           Rotation = endRot, // Forward points outward, away from the segment
           Settings = endBaseSettings,
           Paths = backwardLanePaths
       }
   };

   var settings = new RoadSceneUtils.StraightSegmentSettings
   {
       LaneCount = 2,
       LaneWidth = 3.8f,
       DividerWidth = dividerWidth,
       IsOneWay = false,
       GenerateInnerTrafficSpawnNodes = true,
       AddPedestrianAlongLine = true,
       FilletCorners = false // Keep exact source geometry when matching an external road mesh
   };

   RoadSegmentCreator road = RoadSceneUtils.CreateStraightSegment(
       nodeList,
       settings,
       segmentName: "ImportedRoad");

.. note::
   If all lane paths have matching waypoint counts, ``RoadSceneUtils`` derives the centerline and creates a ``CustomStraightRoad``. If waypoint counts differ between lanes (e.g., asymmetric curves or lane merges), it automatically falls back to a 2-node ``CustomSegment`` using your exact ``PathData``.

.. _editorRoadGen_intersections:

2. Intersections
----------------

From Node Definitions (Auto or Custom Paths)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Use ``CreateIntersection`` with a list of ``NodeSettings`` to generate any junction layout (T-junction, 4-way, Y-junction, etc.).

.. important::
   Each ``NodeSettings.Rotation`` must point **outward, away from the intersection center** (its ``forward`` axis faces away from the junction, while outgoing lane paths enter the intersection along ``-forward``). If your source node rotations face inward instead, set ``BaseSettings.InverseNodeRotation = true`` to automatically flip them by 180 degrees.

* Leave ``NodeSettings.Paths`` as ``null`` to auto-generate turning paths and traffic light groups.
* Populate ``NodeSettings.Paths`` with ``PathData`` entries to import exact lane connections from an external generator (set ``StartLaneIndex``, ``ConnectedLaneIndex``, or ``ConnectedNodeIndex`` to ``-1`` to auto-detect them from endpoint positions).

.. code-block:: csharp

   var nodeBaseSettings = new RoadSceneUtils.BaseSettings
   {
       LaneCount = 2,
       LaneWidth = 3.8f,
       AddCrosswalk = true
   };

   var nodes = new List<RoadSceneUtils.NodeSettings>
   {
       new(new Vector3(0, 0, -15), Quaternion.Euler(0, 180, 0), nodeBaseSettings), // Forward points outward (-Z)
       new(new Vector3(0, 0,  15), Quaternion.Euler(0, 0,   0), nodeBaseSettings), // Forward points outward (+Z)
       new(new Vector3(15, 0,  0), Quaternion.Euler(0, 90,  0), nodeBaseSettings)  // Forward points outward (+X)
   };

   var segmentSettings = new RoadSceneUtils.SegmentSettings
   {
       ConnectCrosswalks = true
   };

   RoadSegmentCreator intersection = RoadSceneUtils.CreateIntersection(
       nodes,
       segmentSettings,
       segmentName: "T_Intersection");

Connecting Existing Scene Segments, Nodes, or Splines
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When straight segments or splines already exist in the scene, ``RoadSceneUtils`` can locate the closest endpoints, generate the intersection, and merge the connecting nodes automatically:

.. code-block:: csharp

   var settings = new RoadSceneUtils.SegmentSettings(connectCrosswalks: true);

   // Connect existing straight road segments (auto-detects closest endpoints)
   RoadSegmentCreator crossroadA = RoadSceneUtils.CreateIntersection(
       new List<RoadSegmentCreator> { roadA, roadB, roadC },
       settings);

   // Connect explicit TrafficNode instances
   RoadSegmentCreator crossroadB = RoadSceneUtils.CreateIntersection(
       new List<TrafficNode> { nodeA, nodeB, nodeC },
       settings,
       autoMerge: true);

   // Connect multiple Unity SplineContainers at their closest endpoints
   RoadSegmentCreator crossroadC = RoadSceneUtils.CreateIntersection(
       new List<SplineContainer> { splineA, splineB, splineC },
       segmentSettings: settings);
	   
.. tip::
   Spline intersections can also be created directly in the Inspector via ``RoadSegmentCreator`` (**Additional Settings → Unity Spline → Spline Type: Intersection**).

.. _editorRoadGen_multiSegment:

3. Multi-Segment Road Networks
------------------------------

``CreateMultiSegment`` converts an entire spline container or collection of raw polylines into an interconnected road network in one call. It automatically:

1. Finds crossings between splines (including curved Bezier segments and closed loops) when ``FindIntersectionPoints`` is enabled.
2. Splits splines at intersections and merges close crossing points within ``IntersectionPointMergeDistance``.
3. Trims road approaches to avoid lane overlap (``CheckOverlap``, ``OverlapRate``, ``IntersectionOffset``).
4. Builds all straight segments and intersections and merges their connecting ``TrafficNode`` instances.

From a Multi-Spline Container
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: csharp

   var segmentSettings = new RoadSceneUtils.SegmentSettings
   {
       LaneCount = 2,
       LaneWidth = 3.8f,
       ConnectCrosswalks = true,
       FilletCorners = true
   };

   var multiSettings = new RoadSceneUtils.MultiSplineSettings
   {
       Resolution = 2f,
       IntersectionOffset = 1f,
       CheckOverlap = true,
       OverlapRate = 1.4f,
       FindIntersectionPoints = true,
       FindIntersectionInterval = 5f,
       IntersectionPointMergeDistance = 5f,
       LengthenLine = 4f
   };

   // Optional per-spline overrides (e.g., different lane count or one-way road)
   var overrides = new Dictionary<Spline, RoadSceneUtils.StraightSegmentSettings>();

   List<RoadSegmentCreator> segments = RoadSceneUtils.CreateMultiSegment(
       splineContainer,
       segmentSettings,
       multiSettings,
       parent: roadParent.transform,
       splineOverrideSettings: overrides);

.. tip::
   Multi-spline networks can also be generated directly in the Inspector via ``RoadSegmentCreator`` (**Additional Settings → Unity Spline → Spline Type: Multi Spline Container**), where all resolution, corner fillet, overlap, and intersection detection settings are exposed.
   
From Raw Path Data
~~~~~~~~~~~~~~~~~~

For external polyline sources (grids, GIS/OSM imports, procedural layouts), pass a list of ``RawPathData`` instead of constructing a ``SplineContainer`` manually:

.. code-block:: csharp

   var rawPaths = new List<RoadSceneUtils.RawPathData>
   {
       new(new List<Vector3> { new(-50, 0, 0), new(50, 0, 0) }),
       new(new List<Vector3> { new(0, 0, -50), new(0, 0, 50) })
   };

   List<RoadSegmentCreator> segments = RoadSceneUtils.CreateMultiSegment(
       rawPaths,
       new RoadSceneUtils.SegmentSettings { LaneCount = 1, LaneWidth = 4f, ConnectCrosswalks = true },
       new RoadSceneUtils.MultiSplineSettings { FindIntersectionPoints = true },
       parent: roadParent.transform);

.. _editorRoadGen_postProcess:

4. Connecting, Registering & Baking Generated Roads
---------------------------------------------------

When generating segments manually (for example, in a custom scene generator or third-party road integration), complete these steps so the generated road graph is connected and ready for simulation:

.. code-block:: csharp

   var roadParent = ObjectUtils.FindObjectOfType<RoadParent>();

   // 1. Register each created segment with RoadParent
   roadParent.AddCrossRoad(segment.trafficLightCrossroad);
   segment.trafficLightCrossroad.transform.SetParent(roadParent.transform, true);

   // 2. Merge adjacent TrafficNodes (road-to-road or intersection-to-road)
   TrafficNode intersectionNode = intersection.TryToGetNode(0);
   TrafficNode roadNode = road.TryToGetClosestNode(intersection.transform.position);
   intersectionNode.SetMerge(roadNode);

   // 3. Optional: strip redundant waypoints and generate inner spawn nodes
   road.StripNodes(maxAngle: 3f, minDistance: 20f, allowCustomSegment: true);
   road.GeneratePathInnerSpawnNodes();

   // 4. Optional: configure traffic lights (typically enabled for 3+ connections)
   intersection.trafficLightCrossroad.HasLights = intersection.TrafficNodeCount >= 3;

   // 5. Optional: generate U-turn paths on dead-end nodes
   RoadSceneUtils.CreateUTurnPaths(deadEndNode);

   // 6. Bake all path data once the entire network is created and merged
   roadParent.BakePathData();