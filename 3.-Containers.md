### Description

Containers serve as representations or links within Bepu physics for managing specific types of entities:

- **BodyContainer**: This container can contains in the same node or in childs nodes somes colliders provided in the "Colliders" section, representing physical bodies in the simulation.
- **StaticContainer**: Similar to the BodyContainer but represents static objects in the simulation.
- **BodyMeshContainer**: Specifically used for perfect mesh colliders in conjunction with the appropriate mesh collider, representing physical bodies.
- **StaticMeshContainer**: Like the MeshBodyContainer, this is used for perfect mesh colliders but represents static objects in the simulation.

These containers play a vital role in organizing and defining the properties and behaviors of entities within the Bepu physics simulation environment.

### Properties

1. SimulationIndex
- **Description:** Allow you to choose in which simulation the object is.
- **Type:** Integer

2. Spring frequency
- **Description:** Determines the oscillation rate or stiffness of a spring constraint.
- **Type:** Float
- **Range:** Positive values; higher values result in a stiffer spring.

3. Spring damping ratio
- **Description:** Controls the rate at which oscillations in a spring constraint decrease over time, affecting its responsiveness and stability.
- **Type:** Float
- **Range:** Values between 0 and 1; higher values dampen oscillations more quickly.

4. Friction coefficient
- **Description:** Specifies the resistance to motion between two colliding objects, affecting how much they slide against each other.
- **Type:** Float
- **Range:** Non-negative values; higher values increase friction.

5. Maximum recovery velocity
- **Description:** Sets the maximum speed at which objects can recover from penetration due to collisions or constraints.
- **Type:** Float
- **Range:** Positive values; higher values allow faster recovery from interpenetration.

6. Collider group mask
The collision mask system allows precise control over collision interactions between different groups of objects within the simulation.

- **Type:** Byte
- **Algorithm:**
  - `bool CollisionOccur => (com == a.colliderGroupMask || com == b.colliderGroupMask) && com != 0;`
  - `com` is the comparison value obtained from the bitwise comparison of collision masks of two colliding objects.
  - Collision occurs if the `com` value matches either collider's group mask and is not equal to zero.
- **Truth Table:**
  
| Collision Group Masks | 255 | 1 | 3 | 5 | 0 |
|-----------------------|-----|---|---|---|---|
| 255                   | 255 | 1 | 3 | 5 | 0!|
| 1                     | 1   | 1 | 1 | 1 | 0!|
| 3                     | 3   | 1 | 3 | 1!| 0!|
| 5                     | 5   | 1 | 1!| 5 | 0!|
| 0                     | 0!  | 0!| 0!| 0!| 0!|
