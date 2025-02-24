I've created some Powershell cmdlets to make my life a little bit easier. I decided to release them for you.

# Modules used
Here you can find links to modules that are in this repository.

## Utils
This module defines standalone cmdlets that are not part of any specific collection or module.

### Contents
- **[Build-MinecraftJavaPack](Build-MinecraftJavaPack):**  
  This cmdlet lets you to to build a resource pack or data pack for _Minecraft: Java Edition_.
- **[Start-PythonWebserver](Start-PythonWebserver):**  
  This cmdlet lets you to host a simple web server using Python's built-in HTTP server.
- **[Publish-SteamWorkshopItem](Publish-SteamWorkshopItem):**  
  This cmdlet lets you to upload a Steam Workshop item.

# Installation
These modules have to be installed and imported in PowerShell.

## Install on Windows
Depending on if you use the default Windows Powershell shipped with Windows or the new standalone version of PowerShell, copy the contents of the `Modules` directory of this repository in one of the following directories:

- Windows Powershell
```
$HOME\Documents\WindowsPowershell\Modules\
```

- PowerShell v7.0+ (Standalone)
```
$HOME\Documents\PowerShell\Modules\
```

## Install on Linux/MacOS
Unix-like systems use a different directory for Powershell user modules:
```
$HOME/.local/share/powershell/Modules/
```

## Import
After you install the modules, register them using the following Powershell
commands for each module:
```
PS > Import-Module Utils
```

# Conclusion
I hope you'll find these cmdlets really helpful. They're designed primarily
for Windows users, but Linux users should be able to use them as well.

If any issues arise, please let me know in the Issues section. Thank you.