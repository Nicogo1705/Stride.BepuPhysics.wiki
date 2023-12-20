If you want to use the Bepu physics integration with a simple pnuget reference its easy!

## Visual Studio Guide
first create your project, then open visual studio with your project.

![image](https://github.com/Nicogo1705/Stride.BepuPhysics/assets/73259914/f1786786-3b85-4239-a66e-85af889a99aa)

in Visual Studio right click on you project and select `Manage Nuget Packages`

![image](https://github.com/Nicogo1705/Stride.BepuPhysics/assets/73259914/7bf43777-eeea-489b-8e0c-38a772a6ea2c)

finally search for `Stride.BepuPhysics` in the Browse tab of the nuget manager, select the package, and press install

![image](https://github.com/Nicogo1705/Stride.BepuPhysics/assets/73259914/0f0ab431-97cd-4d90-b6ba-108cdba05fe1)

You are now good to go to use the package and forget about the old Physics system. 

## Command Line
1. Open your terminal, make sure you have the .NET SDK installed (in this case .NET 8)
2. Go to your project directory `cd project-location` 
3. enter `dotnet add package Stride.BepuPhysics --version 0.9.0` and you're done!

![image](https://github.com/Nicogo1705/Stride.BepuPhysics/assets/73259914/af8e7330-3fd3-4c4a-a743-8d5a71526ea5)

## conclusion

As long as you dont make any new references to the previous Stride colliders, they wont interfere at all and wont use any performance, almost as if it didnt exist.