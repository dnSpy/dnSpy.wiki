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

Extensions can also check command line arguments if they export a `dnSpy.Contracts.App.IAppCommandLineArgsHandler` instance. Colons separate arguments from values, eg. `--some-option` or `--another-one:some-data`.
