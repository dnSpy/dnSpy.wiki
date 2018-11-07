`dnSpy.exe` and `dnSpy-x86.exe` command line arguments

Usage
-----

```
dnSpy.exe [files and options] [-- files]
```

Arguments
---------

`--settings-file <filename>`
> Override name of settings file (dnSpy.xml)

`--multiple`
> Allow multiple dnSpy instances

`--dont-activate` / `--no-activate`
> Don't focus the dnSpy window

`-l <language>` / `--language <language>`
> Selects a language. Either human readable, eg. `C#` or a GUID, eg. `F5A318D4-4B2A-48D2-AE33-F4D2B1EFF4B0`

`-p <pid>` / `--pid <pid>`
> Attach to a process

`-pn <name>` / `--process-name <name>`
> Attach to a process. `<name>` supports wildcards.

`--culture <code>`
> Selects display language, eg. `--culture de`

`--new-tab`
> Shows the file or member in a new tab

`--select <member>`
> Selects the member. It must be located in one of the opened files. `member` can be a metadata token, eg. `--select 0x06001234` or an XML doc reference, eg. `--select T:System.Type`

`--search <text>`
> Searches for `text`

`--search-for <type>`
> Searches for `type`, one of `asm`, `assembly`, `mod`, `module`, `ns`, `namespace`, `t`, `type`, `f`, `field`, `m`, `method`, `p`, `prop`, `property`, `e`, `evt`, `event`, `pm`, `param`, `loc`, `local`, `pl`, `pmloc`, `pm-loc`, `paramlocal`, `param-local`, `ar`, `asmref`, `asm-ref`, `assembly-ref`, `mr`, `modref`, `mod-ref`, `module-ref`, `r`, `res`, `rsrc`, `resource`, `generic`, `non-generic`, `enum`, `if`, `iface`, `interface`, `cl`, `class`, `st`, `struct`, `del`, `delegate`, `member`, `any`, `lit`, `literal`, `const`, `constant`

`--search-in <where>`
> Searches in `where`, one of `a`, `all`, `all-files`, `sel`, `selected`, `selected-files`, `dir`, `folder`, `same-dir`, `same-folder`, `t`, `type`, `sel-type`, `selected-type`

`--theme <name>`
> Selects a theme. `name` is a theme name, eg. `dark` or a guid, eg. `61AA341E-281D-4154-985F-C81E9269034B`

`--dont-load-files` / `--no-load-files`
> Don't load any files when dnSpy starts

`--full-screen` / `--not-full-screen`
> Switches to full screen or back to normal window size

`--show-tool-window <info>`
> Shows / moves one or more tool windows. `info` is a comma-separated list of tool window guids with an optional tool window location after an exclamation point, eg. `5495EE9F-1EF2-45F3-A320-22A89BFDF731,30AD8A10-5C72-47FF-A30D-9E2FBE2852B4!bottom`. This shows the `Assembly Explorer` window and shows the `Memory 1` window or moves it to the bottom of the dnSpy window. The options can be `l`, `left`, `r`, `right`, `t`, `top`, `b`, `bottom`, `d`, `default`, `dh`, `default-horiz`, `default-horizontal`, `dv`, `default-vert`, `default-vertical`.

Window | GUID
------ | ----
Analyzer | 5827D693-A5DF-4D65-B1F8-ACF249508A96
Assembly Explorer | 5495EE9F-1EF2-45F3-A320-22A89BFDF731
Breakpoints | E5745D58-4DCB-4D92-B786-4E1635C86EED
C# Interactive | FFD1F456-DC69-46D7-8C96-858B36C57BC3
Call Stack | 0E53B79D-EC30-44B6-86A3-DFFCE364EB4A
Exception Settings | 82575354-AB18-408B-846B-AA585B7B2B4A
Locals | D799829F-CAE3-4F8F-AD81-1732ABC50636
Memory 1 | 30AD8A10-5C72-47FF-A30D-9E2FBE2852B4
Memory 2 | 30AD8A10-5C72-47FF-A30D-9E2FBE2852B5
Memory 3 | 30AD8A10-5C72-47FF-A30D-9E2FBE2852B6
Memory 4 | 30AD8A10-5C72-47FF-A30D-9E2FBE2852B7
Modules | 8C95EB2E-25F4-4D2F-A00D-A303754990DF
Output | 90A45E97-727E-4F31-8692-06E19218D99A
Search | 8E359BE0-C8CD-4CA7-B228-8C836219AF85
Threads | 3C01719C-B6B5-4261-9CD4-3EDCE1032E5C

`--hide-tool-window <info>`
> Hides tool window(s), see `--show-tool-window` for more information.

`--settings` / `--settings:guid`
> Shows the options dialog box. `guid` is optional and can be one of the following values:

GUID | Name
---- | ----
66b8e553-3961-4b0d-8948-f399fa78a809 | Environment
776184ed-10f6-466c-8b66-716936c29a5a | Environment / General
915f7258-1441-4f80-9db2-6df6948c2e09 | Environment / Font
e380fc93-bacb-4125-8af1-adfaea4d1307 | Decompiler
8929ce8e-7e2c-4701-a8ba-42f70363872c | Decompiler / C# / Visual Basic (ILSpy)
0f8fbd3f-01da-4af0-9316-b7b5c8901a74 | Decompiler / IL (ILSpy)
8d2bc2fb-5ca4-4907-84c7-f4f705327ac8 | Debugger
defbc59f-8fb1-4dc1-8067-b006be07b6da | Text Viewer
f00e1fac-5e93-4ad4-b25e-54e2b94868b8 | Text Viewer / General
b9ba3033-d082-472f-a65d-3525554b2759 | Text Viewer / Scroll Bars
d8b1c942-4094-4132-878f-5ffae59ff9fd | Text Viewer / Tabs
6f00676c-2ab2-434e-9a44-d1d329d5ca4b | Text Viewer / Advanced
e1ba254b-c5ea-4305-801a-9336bdfa33fb | Code Editor
a5170115-ec2c-495e-bbac-0a67e311caf6 | Code Editor / C#
a5170115-ec2c-495e-bbac-0a67e311caf7 | Code Editor / C# / General
a5170115-ec2c-495e-bbac-0a67e311caf8 | Code Editor / C# / Scroll Bars
a5170115-ec2c-495e-bbac-0a67e311caf9 | Code Editor / C# / Tabs
a5170115-ec2c-495e-bbac-0a67e311cafa | Code Editor / C# / Advanced
a863ffda-2ad2-4db4-b5d4-b2363f3d450f | Code Editor / Visual Basic
a863ffda-2ad2-4db4-b5d4-b2363f3d4510 | Code Editor / Visual Basic / General
a863ffda-2ad2-4db4-b5d4-b2363f3d4511 | Code Editor / Visual Basic / Scroll Bars
a863ffda-2ad2-4db4-b5d4-b2363f3d4512 | Code Editor / Visual Basic / Tabs
a863ffda-2ad2-4db4-b5d4-b2363f3d4513 | Code Editor / Visual Basic / Advanced
6af674bc-0ab4-4a0c-9f41-6f83ed992dab | REPL
4a391b5a-8a9f-485e-9e48-76feead0176b | REPL / C#
4a391b5a-8a9f-485e-9e48-76feead0176c | REPL / C# / General
4a391b5a-8a9f-485e-9e48-76feead0176d | REPL / C# / Scroll Bars
4a391b5a-8a9f-485e-9e48-76feead0176e | REPL / C# / Tabs
4a391b5a-8a9f-485e-9e48-76feead0176f | REPL / C# / Advanced
26fad694-0964-476c-aa73-7ee94fbaffa3 | Output Window
fb352b1b-a310-480e-b0d6-c3f78caa2b32 | Output Window / General
3b1b04b9-e284-4a3b-8946-f8cada302c08 | Output Window / Scroll Bars
2f191061-e9e0-48db-8673-e9500e6a811a | Output Window / Tabs
e1f8e0a8-5f5a-42e4-b845-4e3885e09d69 | Output Window / Advanced
f8b8da74-9318-4bee-b50a-1139147d3c82 | Assembly Explorer
4bead407-839f-489b-a874-2b3325776366 | Hex Editor
a36f0a79-e8d0-44c5-8f22-a50b28f6117e | Background Image
df5d8216-35d9-4e25-8bdf-817d4ca90c17 | BAML Decompiler

Extensions can also check command line arguments if they export a `dnSpy.Contracts.App.IAppCommandLineArgsHandler` instance. Colons separate arguments from values, eg. `--some-option` or `--another-one:some-data`.
