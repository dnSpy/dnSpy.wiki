### 1. Choose "Debug" -> "Debug a CoreCLR assembly"
![First step](http://i.imgur.com/Dk26OgZ.png)

***

### 2. Run your command line tool and execute `dotnet --info` and copy the base path of the dotnet installation
![dotnet --info](http://i.imgur.com/6tO7e23.png)

***

### 3. You need `shared\Microsoft.NETCore.App\{version}` folder. Copy full path and go to the `dnSpy`.

Input path of the `corehost.exe` and `dbgshim.dll` to the inputs. 
For example `C:\Program Files\dotnet\shared\Microsoft.NETCore.App\1.1.2\corehost.exe`

![dotnet --info](http://i.imgur.com/WZNbAjO.png)

***
### 4. It works