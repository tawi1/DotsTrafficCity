.. _pedestrianPhysicsInteraction:

Physics Interaction
-------------------

If pedestrians need to physically interact with external objects (such as bullets, projectiles, raycasts, triggers, or explosions), set :ref:`Entity Type <pedestrianEntityType>` to **Physics** in :ref:`Pedestrian Settings <pedestrianSettingsConfig>`, then choose the approach that matches your project's physics pipeline:

Standard Unity Physics (MonoBehaviour)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For standard `UnityEngine.Physics` raycasts, triggers, and projectile colliders:

* In :ref:`Pedestrian Settings <pedestrianSettingsConfig>`, set :ref:`Entity Type <pedestrianEntityType>` to **Physics**.
* Choose a hybrid :ref:`Rig Type <rigType>` that provides a MonoBehaviour collider and `Rigidbody`:

  * :ref:`Hybrid Legacy <pedestrianHybridLegacy>`
  * :ref:`Hybrid Shape GPU <hybridShapeGpu>`
  * :ref:`Rukhanka Hybrid <rukhankaHybridSkin>`
  * :ref:`Animatron Hybrid <animatronHybridSkin>`

* Make sure the hybrid prefab's `Rigidbody` has **Is Kinematic** disabled so it can respond to physical forces and impulses directly during the simulation.
* If you also need to access the underlying DOTS entity (e.g., to apply damage or trigger a :ref:`Ragdoll <pedestrianRagdoll>`), retrieve it via ``IHybridEntityRef`` (see :ref:`Hybrid Mono Entity Selection <pedestrianEntitySelection>`).

Impulse Example (MonoBehaviour)
"""""""""""""""""""""""""""""""

.. code-block:: csharp

    public class PedestrianImpulseExample : MonoBehaviour
    {
        [SerializeField] private float impulseForce = 10f;

        public void ApplyImpulse(Collider hitCollider, Vector3 hitDirection)
        {
            var rb = hitCollider.GetComponent<Rigidbody>();

            if (rb == null) return;

            rb.AddForce(hitDirection.normalized * impulseForce, ForceMode.Impulse);
        }
    }

Unity.Physics (DOTS)
~~~~~~~~~~~~~~~~~~~~

For pure DOTS physics queries, raycasts, and collision events:

* In :ref:`Pedestrian Settings <pedestrianSettingsConfig>`, set :ref:`Entity Type <pedestrianEntityType>` to **Physics** so pedestrian entities include `PhysicsShape` and `PhysicsBody` components.
* Set :ref:`Collision Type <pedestrianCollisionType>` to **Physics**.
* Process hits, raycasts, or collision events directly in DOTS systems using `Unity.Physics`.

Impulse Example (Unity.Physics)
"""""""""""""""""""""""""""""""

.. code-block:: csharp

    // Requires: Unity.Entities, Unity.Mathematics, Unity.Physics, Unity.Physics.Extensions

    public static void ApplyDotsImpulse(Entity entity, float3 impulse)
    {
        var entityManager = World.DefaultGameObjectInjectionWorld.EntityManager;

        if (!entityManager.Exists(entity) ||
            !entityManager.HasComponent<PhysicsVelocity>(entity) ||
            !entityManager.HasComponent<PhysicsMass>(entity))
        {
            return;
        }

        var velocity = entityManager.GetComponentData<PhysicsVelocity>(entity);
        var mass = entityManager.GetComponentData<PhysicsMass>(entity);

        velocity.ApplyLinearImpulse(in mass, impulse);

        entityManager.SetComponentData(entity, velocity);
    }