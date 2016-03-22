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

Plugin Folders
--------------

Plugins are searched for in `<bindir>/`, `<bindir>/Plugins/` and `<bindir>/Plugins/<AnyName>/`

Assembly References
-------------------

`dnSpy.Contracts`, `System.ComponentModel.Composition`, and optionally `dnSpy.Shared` and `dnlib`.

**DON'T** add a reference to `dnSpy.exe` or to any other plugin.

Plugin Config File
------------------

dnSpy will look for a file called `<plugin-filename>.xml` (eg. `MyAssembly.Plugin.dll.xml`) and parse it if found. It can be used to prevent a plugin from loading if an older .NET Framework version is installed.

Example file:

```XML
<plugin>
	<os-version>6.1.0.0</os-version>
	<framework-version>4.0.30319.42000</framework-version>
	<version>2.0.0.0</version>
</plugin>
```

> &lt;os-version&gt;6.1.0.0&lt;/os-version&gt;

Default value: any version

Compared against `System.Environment.OSVersion.Version`. Windows versions: https://en.wikipedia.org/wiki/List_of_Microsoft_Windows_versions

> &lt;framework-version&gt;4.0.30319.42000&lt;/framework-version&gt;

Default value: any version

Compared against `System.Environment.Version`. Framework versions: http://stackoverflow.com/a/12972517 , eg. `4.0.30319.42000` if .NET Framework 4.6 or later is required.

> &lt;version&gt;2.0.0.0&lt;/version&gt;

Default value: any version

Compared against dnSpy's `AssemblyVersion` attribute value.