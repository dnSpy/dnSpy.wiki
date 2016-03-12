The scripting plugin uses [Roslyn](https://github.com/dotnet/roslyn) and requires .NET Framework 4.6.

Currently only C# is supported. VB will be supported as soon as Roslyn brings back VB scripting.

`Ctrl+Alt+N` opens the `C# Interactive` tool window (or `View` -> `C# Interactive`).

Current limitations:

- No syntax highlighting
- No IntelliSense
- No interfaces exist to access the debugger, assembly editor etc

Global Type
-----------

[IScriptGlobals](https://github.com/0xd4d/dnSpy/blob/master/dnSpy.Contracts/Scripting/Roslyn/IScriptGlobals.cs). You can use all public methods and properties, eg. `Print()`.

Thread Safety
-------------

The script executes in a random worker thread. All methods and properties in the scripting namespace are thread safe, but methods and properties of other classes from dnSpy might not be thread safe. Use the global `UI()` methods to execute code in the UI thread.

Scripting Interfaces
--------------------

Your script can access any public classes that the plugins can use but some easier to use interfaces can be found in the [Scripting](https://github.com/0xd4d/dnSpy/tree/master/dnSpy.Contracts/Scripting) namespace.

It's a WIP.

To get a type, use the global `Resolve<T>()` method, where `T` is the interface you need.

Script Response File
--------------------

`CSharpInteractive.rsp` is read from the users `dnSpy` directory (`%AppData%\dnSpy`), or if it doesn't exist there, it's read from the dnSpy bin directory.

Examples
--------

```C#
PrintLine("Hello, World!")
```

Its behavior is very similar to Visual Studio's C# Interactive tool window, which has some examples [here](https://github.com/dotnet/roslyn/wiki/Interactive-Window), [here](https://github.com/dotnet/roslyn/wiki/C%23-Interactive-Walkthrough) and [here](https://www.youtube.com/watch?v=dQw4w9WgXcQ).

```C#
using dnSpy.Contracts.Scripting.Debugger;
var d = Resolve<IDebugger>();
d.CreateLoadModuleBreakpoint((bp, ctx) => {
	PrintLine("Loaded module: {0}", ctx.Module);
	return false;
});
d.Start(System.Reflection.Assembly.GetEntryAssembly().Location, "--multiple");
```

TODO: add some dnSpy examples

Debugging Your Script
---------------------

* Start dnSpy
* Debug a new instance of dnSpy and pass in the `--multiple` argument
* Make sure that the first dnSpy process doesn't ignore `Debugger.Break()` calls (see `Debugger` tab in the settings)
* Open the `C# Interactive` window in the second (debugged) dnSpy process
* Add a `Break();` call (or `System.Diagnostics.Debugger.Break();`) as the first statement, then paste in your code and press enter.
* The first dnSpy process should now break and show the `Break()` method

If you check the `Modules` window you'll see that a new in-memory assembly gets created and loaded each time a new script gets executed.
