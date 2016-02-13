There are currently two example plugins, see [here](https://github.com/0xd4d/dnSpy/tree/master/Examples) or the source code.

MEF
---

[MEF](https://www.google.com/search?q=Managed+Extensibility+Framework) is used to load all plugins. Only basic knowledge of `MEF` is required.

Quick How-to
------------
1. Create a new project, and make sure the **assembly filename** ends with `.Plugin.dll`, eg. `MyAssembly.Plugin.dll`
2. Add plugin assembly references, see below
3. Add and export a `dnSpy.Contracts.Plugin.IPlugin` instance
4. Add your code
5. Compile and copy your plugin to the dnSpy bin directory
6. Read the [example plugins](https://github.com/0xd4d/dnSpy/tree/master/Examples) and their `README.md` files

Assembly References
-------------------

`dnSpy.Contracts`, `System.ComponentModel.Composition`, and optionally `dnSpy.Shared` and `dnlib`.

**DON'T** add a reference to `dnSpy.exe` or to any another plugin.
