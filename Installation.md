# Linux(Debian/Ubuntu) install
**Only for linux.**
## Requirement
You need to install [.NET Core 2.1 SDK](https://dotnet.microsoft.com/download/linux-package-manager/debian9/sdk-2.1.603)
## Download MiNET
With the git command:
<br>
`git clone https://github.com/Palente/MiNET.git`
## Configuration
The configuration is in the folder `MiNET.Console`
Look at [MiNET's Wiki (Configuration)](https://github.com/NiclasOlofsson/MiNET/wiki/Configuration)
## How to run the server?
go to the folder `MiNET.Console`<br> And do `dotnet run`<br>
If everything went as expected, you should see a similar output:<br>
```
Are you blessed with HW accelerated vectors? Yep!
Operations timed using the system's high-resolution performance counter.
  Timer frequency in ticks per second = 4101562
  Timer is accurate within 243 nanoseconds
 WARN [?] - No level.dat found at D:\Development\DOES NOT EXIST\level.dat. Creating empty.
 WARN [?] - No level.dat found at D:\Development\DOES NOT EXIST\level.dat. Creating empty.
 WARN [?] - No level.dat found at D:\Development\DOES NOT EXIST\level.dat. Creating empty.
MiNET running. Press <enter> to stop
```
Now Your server is running.
You have to change the folder of the world in config.