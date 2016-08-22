There are currently two example extensions, see [here](https://github.com/0xd4d/dnSpy/tree/master/Extensions/Examples) or the source code.

MEF
---

[MEF](https://www.google.com/search?q=Managed+Extensibility+Framework) is used to load all extensions. Only basic knowledge of `MEF` is required.

Quick How-to
------------
1. Create a new project, and make sure the **assembly filename** ends with `.x.dll`, eg. `MyAssembly.x.dll`
2. Add extension assembly references, see below
3. Add and export a `dnSpy.Contracts.Extension.IExtension` instance
4. Add your code
5. Compile and copy your extension to the dnSpy bin directory
6. Read the [example extensions](https://github.com/0xd4d/dnSpy/tree/master/Extensions/Examples) and their `README.md` files

Extension Folders
-----------------

Extensions are searched for in `<bindir>/`, `<bindir>/Extensions/` and `<bindir>/Extensions/<AnyName>/`

Assembly References
-------------------

`dnSpy.Contracts.DnSpy`, `dnSpy.Contracts.Logic`, `System.ComponentModel.Composition`, and `dnlib` if needed.

**DON'T** add a reference to `dnSpy.exe` or to any other extension.

Extension Config File
---------------------

dnSpy will look for a file called `<extension-filename>.xml` (eg. `MyAssembly.x.dll.xml`) and parse it if found. It can be used to prevent a extension from loading if an older .NET Framework version is installed.

Example file:

```XML
<extension>
	<os-version>6.1.0.0</os-version>
	<framework-version>4.0.30319.42000</framework-version>
	<version>2.0.0.0</version>
</extension>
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