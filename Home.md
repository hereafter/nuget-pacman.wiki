NuGet Package Management for VC projects.

WinUI3 projects uses NuGet packages. The default package manager in VS do not support relocate the local cache folder.
After we manually edit the local cache folder, it becomes impossible to migrate among different versions for the packages.

This little application solves these two issues.

1. Customize and unify NuGet packages cache location to be Solution based, rather than a folder related to each project file.
1. Migrate package version to be a unique among all VC projects.

