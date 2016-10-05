# Download the Source Code

```sh
git clone https://github.com/0xd4d/dnSpy.git
cd dnSpy
git submodule update --init --recursive
```

Don't forget to run the `submodule` command again after pulling in the latest updates:

```sh
git pull
git submodule update --init --recursive
```

# Windows

Use VS2015 or later to build the solution. You can also use [Microsoft Build Tools 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx) and [Microsoft .NET Framework 4.6.2 Developer Pack](https://www.microsoft.com/en-us/download/details.aspx?id=53321) to build the solution.

# Linux / Mac

Only `dnSpy.Console` and the decompiler can be built on Linux / Mac.

```sh
xbuild "/p:Configuration=Release;p=SolutionDir=`pwd`" dnSpy/dnSpy.Console/dnSpy.Console.csproj
xbuild "/p:Configuration=Release;p=SolutionDir=`pwd`" Extensions/ILSpy.Decompiler/dnSpy.Decompiler.ILSpy.Core/dnSpy.Decompiler.ILSpy.Core.csproj
```

The binaries are in `./dnSpy/dnSpy/bin/Release`

```sh
./dnSpy/dnSpy/bin/Release/dnSpy.Console.exe
```

or

```sh
mono ./dnSpy/dnSpy/bin/Release/dnSpy.Console.exe
```
