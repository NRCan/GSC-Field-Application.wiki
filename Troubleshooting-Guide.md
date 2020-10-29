# User reported a lack of "Run with Powershell" when right-clicking on the .ps1 file

## Solution
1. Start a command prompt window by clicking on the Windows Start button and typing 'cmd'.

2. Inside the command prompt window, navigate to the folder containing the install file.

> _cd C:\Users\<user name>\Downloads\GSCFieldApp_1.0.0.0_x64_Debug_Test\GSCFieldApp_1.0.0.0_x64_Debug_Test_

3. Install by calling PowerShell with some special arguments

> _Powershell.exe -executionpolicy remotesigned -File "Install.ps1"_

[Back to Home Page](https://github.com/NRCan/GSC-Field-Application/wiki)