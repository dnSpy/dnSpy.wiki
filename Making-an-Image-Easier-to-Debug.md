
When attaching to a random .NET process, it's most likely already optimized. This will make the debugging experience much worse because the debugger can't read all locals or evaluate expressions or call methods. If possible, you should always let the dnSpy debugger start the process.

If you must attach to the process, Microsoft recommends [creating an INI file](https://docs.microsoft.com/dotnet/framework/debug-trace-profile/making-an-image-easier-to-debug).

This doesn't appear to do anything when I tested it.

The best way to make debugging easier is to edit the assembly attributes. Select the assembly in Assembly Explorer. If it's a release build, you'll probably see something like this:

```C#
[assembly: Debuggable(DebuggableAttribute.DebuggingModes.IgnoreSymbolStoreSequencePoints)]
```

and if it's a debug build, you should see something like this:

```C#
[assembly: Debuggable(DebuggableAttribute.DebuggingModes.Default | DebuggableAttribute.DebuggingModes.DisableOptimizations | DebuggableAttribute.DebuggingModes.IgnoreSymbolStoreSequencePoints | DebuggableAttribute.DebuggingModes.EnableEditAndContinue)]
```

Terminate the application that has loaded the DLL. Right click -> `Edit Assembly Attributes (C#)` and change the attributes so it looks like a debug build. Save the module. Reload all assemblies (`File` -> `Reload All Assemblies`) to make sure dnSpy uses the new image you saved (metadata tokens could be different). Then start the process and attach to it. You need to do this to every assembly you want to debug without a problem.

Setting environment variables `COMPLUS_ZapDisable` to `1` and `COMPlus_ReadyToRun` to `0` can also be used to [disable loading native images](https://blogs.msdn.microsoft.com/sburke/2008/01/29/how-to-disable-optimizations-when-debugging-reference-source/).

NOTE: Make sure you edit the correct assembly. Some programs copy the assembly to a temporary location and load it and don't use the original location. To get the correct path, attach to the process with dnSpy and check the Modules window. You should see the DLLs full path.

NOTE: If the assembly is in the GAC, you will need to run NGEN.exe again. You should also create a new MVID when saving the assembly (right-click the module (not the assembly) -> Edit Module -> change the MVID)