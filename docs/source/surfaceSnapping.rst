.. _pedestrianSurfaceSnapping:

Surface Snapping
----------------

To keep pedestrians aligned with uneven terrain, slopes, or multi-level surfaces, use one of the following approaches:

NavMesh-Based Snapping
~~~~~~~~~~~~~~~~~~~~~~

Use a NavMesh-based avoidance mode to align pedestrians directly with the baked NavMesh surface:

* Ensure a valid `NavMeshSurface <https://docs.unity3d.com/Packages/com.unity.ai.navigation@1.1/manual/NavMeshSurface.html>`_ is baked in the scene.
* In :ref:`Pedestrian Settings <pedestrianSettingsConfig>`, set :ref:`Obstacle Avoidance Type <pedestrianObstacleAvoidanceType>` to one of the following modes:

  * :ref:`Crowd Avoidance NavMesh Raycast <pedestrianCrowdAvoidanceNavMeshRaycast>` — local avoidance with continuous Y-height snapping (can also be used purely for lightweight Y-surface snapping by disabling **Avoid Navmesh Obstacles** in :ref:`Crowd Avoidance Config <pedestrianCrowdAvoidanceConfig>`).
  * :ref:`Crowd Avoidance NavMesh Path <pedestrianCrowdAvoidanceNavMeshPath>` — full NavMesh pathfinding combined with crowd avoidance and Y-height snapping.
  * :ref:`Agents Navigation <pedestrianAgentsNavigation>` — advanced DOTS navigation on `NavMeshSurface` using the 3rd-party `Agents Navigation <https://assetstore.unity.com/packages/tools/behavior-ai/agents-navigation-239233>`_ plugin.

Physics-Based Snapping
~~~~~~~~~~~~~~~~~~~~~~

Alternatively, pedestrians can snap to surfaces using physics. In :ref:`Pedestrian Settings <pedestrianSettingsConfig>`, set :ref:`Entity Type <pedestrianEntityType>` to **Physics**, then configure according to your physics pipeline:

**Standard Unity Physics (MonoBehaviour):**

* Select a hybrid :ref:`Rig Type <rigType>` that includes a MonoBehaviour `Collider` and `Rigidbody` (e.g., :ref:`Hybrid Legacy <pedestrianHybridLegacy>`, :ref:`Hybrid Shape GPU <hybridShapeGpu>`, :ref:`Rukhanka Hybrid <rukhankaHybridSkin>`, or :ref:`Animatron Hybrid <animatronHybridSkin>`).
* Make sure the hybrid prefab has both a `Collider` and a `Rigidbody` component configured as follows:

  * **Use Gravity** is enabled.
  * **Is Kinematic** is disabled.
  * **Freeze Rotation** on the **X** and **Z** axes is enabled under **Constraints** so the pedestrian does not tip over sideways.

**Unity.Physics (DOTS):**

* Ensure :ref:`Entity Type <pedestrianEntityType>` is set to **Physics** (adds `PhysicsShape` / `PhysicsBody` components for `Unity.Physics`) and set :ref:`Collision Type <pedestrianCollisionType>` to **Physics**.