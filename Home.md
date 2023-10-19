# NuGet Package Management for VC projects.

WinUI3 projects uses NuGet packages. The default package manager in VS do not support relocate the local cache folder.
After we manually edit the local cache folder, it becomes impossible to migrate among different versions for the packages.

This little application solves these two issues.

1. Customize and unify NuGet packages cache location to be Solution based, rather than a folder related to each project file.
1. Migrate package version to be a unique among all VC projects.

## The Problem

Create a C++ WinUI3 project, unload the main project.

![image](https://github.com/hereafter/nuget-pacman/assets/1483954/82e6f376-c042-4d7f-85bc-7e6ffb6b2dfd)

The nuget packages are imported with a relative path **"..\..\packages"**.
It is very hard to move the project around, and we need to update the relative path accordingly.

Not to mention each package have several references:
![image](https://github.com/hereafter/nuget-pacman/assets/1483954/248b613c-d89e-44da-9279-8ad374c672b9)

