
### Description

Colliders define the shapes and properties of physical objects within a Bepu physics simulation. They play a crucial role in determining how objects interact with each other and the environment. There are various types of colliders available, each suited for different scenarios:

1. **Box Collider**: Represents a rectangular prism-shaped collider, often used for simple objects like crates or buildings.
2. **Capsule Collider**: Combines a cylinder and two half-spheres, useful for character models or objects with cylindrical shapes.
3. **Convex Hull Collider**: Defines a collider based on the convex hull of a mesh, providing a simpler collision shape approximation for more complex geometries.
4. **Cylinder Collider**: Shapes objects as cylinders, suitable for entities like pipes or cylindrical objects.
5. **Sphere Collider**: Shapes objects as spheres, suitable for entities like balls or spherical objects.
6. **Triangle Collider**: Uses triangles from a mesh to create a collider, often used for terrain or ground collision.
  
⚠️ A **Mesh Container**: Allows for collision based on the exact geometry of a mesh, enabling precise collision detection for irregular shapes but it cannot be compounded with regular colliders (so no colliders in the same/childs nodes of a **MeshContainer**).

Each collider type has its advantages and is chosen based on the specific requirements of the objects you're simulating. They come with parameters that can be adjusted such as Height. Note that you can compound any colliders by adding more component. Colliders must be in the same or in the child entities of a **BodyContainer** or a **StaticContainer**.
If in a child entity, you can move, rotate & scale* it using Transform.

*Only ConvexHullCollider & MeshContainer can be scaled.

### Properties

1. Dimensional (Height, radius, ..)
   - **Type:** float
   - **Description:** Allows you to choose the size of the collider *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2).)*

2. Mass
   - **Type:** float
   - **Description:** Allows you to choose the mass of the collider volume *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2).)*

3. Others
   - **Description:** *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2) for more details on others properties.)*
