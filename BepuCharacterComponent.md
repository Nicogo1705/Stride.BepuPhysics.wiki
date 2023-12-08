The BepuCharacterComponent gives the basics that are required to have a movable physics body that and move forward backwards and jump when on the ground.

![image](https://github.com/Nicogo1705/BepuPhysicIntegrationTest/assets/73259914/2eaa7261-d0ae-42c9-b6c1-c0cebdc4d959)

You can modify the following:
- Speed -> the speed a charcter can move on the X and Z axis
- JumpSpeed -> the power of the jump impulse
- CharacterBody -> the container with the general physics properties similar to any other physics object
- CharacterCapsule -> the physics body of the player (may rename later as it shouldnt matter if its a capsule or not)

hidden public properties:
- Orientation -> the rotation of the physics body
- Velocity -> the speed and direction the body should/will move
- TryJump -> if the character will try to jump next frame
- IsGrounded -> determines if the character is on the ground and is able to jump

private variables:
- _collisionEvents -> notifies the system of the collisions of the player, currently only used for checking IsGrounded