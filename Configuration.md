Configuration with Bepu in Stride should be done through the GameSettings Asset in your Stride `Asset view`  section.

![image](https://github.com/Nicogo1705/Stride.BepuPhysics/assets/73259914/9ea213a6-e505-4d22-84a2-3978c00966c0)

in the Game Settings press the plus icon and add `Bepu Settings`

![image](https://github.com/Nicogo1705/Stride.BepuPhysics/assets/73259914/b2490e71-1958-4566-a421-447629838715)

Now you are all set up to change the settings as you desire with Bepu physics and you can add as many simulations as your project needs.

![image](https://github.com/Nicogo1705/Stride.BepuPhysics/assets/73259914/ab9c6faa-d685-4efe-be37-6ee0959154d4)

## Settings

### Description

Settings represent an instance of Bepu physics, defining various configurations for a simulation. You can create multiple settings to set up different simulations within your Stride project. These settings allow editing simulation global parameters, enabling customization and fine-tuning of the physics environment to suit specific requirements.

### Properties

1. Time Warp
   - **Type:** float
   - **Description:** Allows you to choose the speed of the simulation.

2. Pose Gravity
   - **Type:** Vector3
   - **Description:** Represents general gravity. Note: Will change in the future.
   
3. Linear Damping
   - **Type:** float
   - **Description:** Controls linear damping. *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2) for more details.)*
   
4. Angular Damping
   - **Type:** float
   - **Description:** Controls angular damping. *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2) for more details.)*
   
5. Solve Iteration
   - **Type:** int
   - **Description:** Controls the number of iterations for the solver. *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2) for more details.)*
   
6. Solve Sub Step
   - **Type:** int
   - **Description:** Specifies the number of sub-steps for solving. *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2) for more details.)*
   
7. Parallel Spdate
   - **Type:** bool
   - **Description:** Allows updating Stride's entities' transform in parallel.
   
8. Simulation Fixed Step
   - **Type:** float
   - **Description:** Specifies the number of milliseconds per step to simulate.
   
9. Max Steps/Frame
   - **Type:** int
   - **Description:** Represents the maximum number of steps per frame to avoid a death loop. *(Refer to [Bepu Docs](https://github.com/bepu/bepuphysics2) for more details. Warning: You may lose real-time physics.)*
