# NuGet Package Management for VC projects.

WinUI3 projects uses NuGet packages. The default package manager in VS do not support relocate the local cache folder.
After we manually edit the local cache folder, it becomes impossible to migrate among different versions for the packages.

This little application solves these two issues.

1. Customize and unify NuGet packages cache location to be Solution based, rather than a folder related to each project file.
1. Migrate package version to be a unique among all VC projects.

![image](https://github.com/hereafter/nuget-pacman/assets/1483954/ee4216f9-edf7-431a-a94b-bd9093f0f213)

Especially if you have a lot of projects pulled from different git repos

## 1. The Problem

### Firstly, Create a C++ WinUI3 project, unload the main project.

![image](https://github.com/hereafter/nuget-pacman/assets/1483954/82e6f376-c042-4d7f-85bc-7e6ffb6b2dfd)

The nuget packages are imported with a relative path **"..\..\packages"**.
It is very hard to move the project around, and we need to update the relative path accordingly.

Not to mention each package have several references:
![image](https://github.com/hereafter/nuget-pacman/assets/1483954/248b613c-d89e-44da-9279-8ad374c672b9)

Ideally, we should be able to edit the path for each package with a single edit.
That is what this tool provides.

### Secondly, Suppose we have able to use a more agile path with relative to sln file

![image](https://github.com/hereafter/nuget-pacman/assets/1483954/09a592c7-b060-4860-9476-9311672d82fb)

Then we are going to use The NuGet panel to update some packages
![image](https://github.com/hereafter/nuget-pacman/assets/1483954/bf72ef53-5a4e-4c06-8bdb-d1b7a4f773dc)

for example Microsoft.WindowsAppSDK to 1.4.*

![image](https://github.com/hereafter/nuget-pacman/assets/1483954/38b828d8-ed6e-4af6-a62c-f9ab03d652f6)


We notice the NuGet manager added a duplicated entry in the project file with RELATIVE path :(

## 2. Nuget Pacman

### 2.1 Open a Solution

Click "open" button browse for a .sln file. or drag a solution file from Windows Explorer to the main window.

![open](https://github.com/hereafter/nuget-pacman/assets/1483954/9d7c05d5-c956-4a5b-8bad-7b8e69f234d9)

The upper part of the window displays a tree view of all Nuget Packages and its using projects as its children.

![image](https://github.com/hereafter/nuget-pacman/assets/1483954/de885137-4201-471d-9845-66e1c7b69982)

Select a package node, notice the bottom panel displays the package location, and its current version.

### 2.2 Update package location with EASE

![location](https://github.com/hereafter/nuget-pacman/assets/1483954/17e751bb-c5bf-4eb0-84bd-8520c3e2e0b3)

Change Location of a selected package to be "$(SolutionDir)packages\" and hit "Update"
notice the package locations are updated for each of its projects.


### 2.3 Update Package versions

Suppose we want to update the Microsoft.WindowsAppSDK from 1.3 to be 1.4

![image](https://github.com/hereafter/nuget-pacman/assets/1483954/63238691-f90d-451e-ad77-d0d3956b91b8)

Remember the target version, select the package of interest in the tree. and Put the new version "1.4.231008000"
hit "UPDATE" the nuget package reference should be updated.

