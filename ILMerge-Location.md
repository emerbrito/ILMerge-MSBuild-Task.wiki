Installing ILMerge
------------------

Even though it is no required, it is strongly recommended that you install the ILMerge package before installing ILMerge.MSBuild.Task.

Installing it from Nuget:

```
Install-Package ilmerge 
```

Location for ILMerge.exe
------------------------

When ILMerge.MSBuild.Task is running it will try to locate the ILMerge executable in the following directories:

1. Same location as the ILMerge.MSBuild.Task.dll.
2. At the target directory.
3. At the solution directory.

When looking into locations 1 and 2, it will look at the root directory and a "Tools" directory under the root.
As for location 3 (Solution), it will look for a "Packages" folder and try to locate the corresponding ILMerge folder (created by Nuget Package Manager). If more than one is found it will retrieve the latest.

Running ILMerge.MSBuild.Task Without ILMerge Package
----------------------------------------------------

Even though very unlikely it is still possible.
It this case you have to specify the ILMerge.exe location in the task configuration file.
See the configuration file documentation for more details.
