### Description

Constraints define relationships or rules that govern how entities interact within the simulation. They establish connections between bodies, dictating their movement or behavior based on specific criteria or physical laws.

Some common types of constraints in BepuPhysicsV2 include:

- **BallSocketConstraint**: Restricts two entities to a fixed distance, allowing rotation around the connecting point.
- **DistanceLimitConstraint**: Constrains entities within a certain distance range, restricting their movement beyond defined limits.
- **HingeConstraint**: Permits rotation around a single axis, simulating a hinge-like movement between entities.
- **AngularMotorConstraint**: Applies rotational force to enforce desired angular motion between entities.
- **TwistMotorConstraint**: Controls twisting motion between entities, allowing controlled rotation around a specific axis.

These constraints play a crucial role in simulating realistic interactions and behaviors between entities within the physics environment, enabling the creation of complex and accurate simulations.

### Properties

1. Bodies
   - **Type:** List<BodyContainerComponent>
   - **Description:** Allows you to choose wich bodies to apply the constraint on. *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2) for more details on how many entities for each constraints.)*
   - **WARNING:** settings a non-valid number of entities result in bepu memory corruption & crash.
2. Others
   - **Description:** *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2) for more details on others properties.)*
