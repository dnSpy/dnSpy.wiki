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

Images
------

An extension can use any image already included with dnSpy by referencing `dnSpy.Contracts.Images.DsImages` or for menu items, `dnSpy.Contracts.Images.DsImagesAttribute`.

You can also add your own images. Create an `Images` folder and add your `.png` and `.xaml` files to it and make sure they're added as `Resource` (`png` files) or `Page` (`xaml` files) (check properties -> `Build Action`). `png` files are assumed to be 16x16 images unless you add the size to the filename, eg. `MyImage.32.32.png` is a 32x32 `png` image. If you want to override the default behavior, implement `dnSpy.Contracts.Images.IImageSourceInfoProvider` and MEF export an instance.

When referencing images in attributes (eg. menu item handlers), you should use the name of the image without the size and image folder, eg. `"MyImage"`. dnSpy will look for it in your assembly using the resource path `Images/MyImage.png` (or `Images/MyImage.16.16.png` or `Images/MyImage.xaml`). If the image is in another assembly, use `"img:assemblyName,ImageName"`. `assemblyName` is just the name of the assembly without public key token, version etc.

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