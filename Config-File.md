Creating a Configuration File
=============================

In the root of your Visual Studio project create a JSON file and name it:

```
ILMergeConfig.json
````

Copy and paste bellow content into the JSON file and tweak the properties as needed. 
This is the same as the default configuration used by ILMerge.MSBuild.Task.

```json
{
  "General": {
    "OutputFile": null,
    "TargetPlatform": null,
    "KeyFile": null,
    "AlternativeILMergePath": null,
    "InputAssemblies": []
  },
  "Advanced": {
    "AllowDuplicateType": null,
    "AllowMultipleAssemblyLevelAttributes": false,
    "AllowWildCards": false,
    "AllowZeroPeKind": false,
    "AttributeFile": null,
    "Closed": false,
    "CopyAttributes": false,
    "DebugInfo": true,
    "DelaySign": false,
    "ExcludeFile": "",
    "FileAlignment": 512,
    "Internalize": false,
    "Log": false,
    "LogFile": null,
    "PublicKeyTokens": true,
    "SearchDirectories": [],
    "TargetKind": null,
    "UnionMerge": false,
    "Version": null,
    "XmlDocumentation": false
  }
}
```

Escaping Content
----------------

Since this is a JSON file make sure you escape characters according to JSON specification specially when entering paths where "\" should be replaced with "\\". For example:

Original Path | Escaped Path
--- | ---
C:\MyFolder\MyLib.dll | C:\MyFolder\MyLib.dll

You can have a look at the JSON specification or use only string escape tools such as [JavaScript String Escape @ freeformatter.com](http://www.freeformatter.com/javascript-escape.html#ad-output)

Using Variables
---------------

Following variables are supported in the configuration file:

| Variable | Sample Value
|---|---|
| $(ProjectDir) | D:\Development\MyPluginSolution\MyPluginProject\
| $(ProjectFileName) | MyPluginProject.csproj
| $(ProjectPath) | D:\Development\MyPluginSolution\MyPluginProject\MyPluginProject.csproj
| $(SolutionDir) |  D:\Development\MyPluginSolution\
| $(SolutionPath) |  D:\Development\MyPluginSolution\MyPluginSolution.sln
| $(TargetDir) | D:\Development\MyPluginSolution\MyPluginProject\bin\Debug\
| $(TargetPath) | D:\Development\MyPluginSolution\MyPluginProject\bin\Debug\MyPluginProject.dll
| $(TargetFileName) | MyPluginProject.dll

In this example a variable is use to specify assemblies in the target directory (usually Release or Debug):

```json
{
  "General": {
    "InputAssemblies": [
      "$(TargetDir)Dependency1.dll",
      "$(TargetDir)Dependency2.dll"
    ]
  }
}
```

Properties
----------

The following properties can be used to change ILMerge.MSBuild.Task behavior:

Property | description
--- | ---
AlternativeILMergePath | A custom location for ILMerge.exe in case it not in one of the expected folders.
OutputFile | A custom location for the merged assembly. Default is: $(TargetDir)ILMerge$(TargetFileName)

All other properties are ILMerge.exe properties.

ILMerge Properties and Documentation
------------------------------------

For documentation, download and Install ILMerge from Microsoft's website.
Open the installation folder (usually C:\Program Files (x86)\Microsoft\ILMerge) and look for the document file.
Each property is very well documented by Microsoft.