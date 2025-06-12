The Magic Lantern Digital Workprint Libraries may be built using Visual Studio 2022.

These instructions build the Core DWP libraries for the Magic Lantern Studio SDK and tools.

# Dependencies

The following dependencies are required to build these libraries:

* [Environment Variables](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-using-Microsoft-Visual-Studio#environment-variables)

# Visual Studio Build Instructions

These instructions build the Digital Workprint libraries for the Magic Lantern Studio tools and Rehearsal Player. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc17\DWPAccess.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc15\DWPAccess.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc10\DWPAccess.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc8\DWPAccess.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc6\DWPAccess.dsw"_ (**Obsolete**) 
 
The library components that are built (using **DWP** project) for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DWPBase.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DWP Base library, Magic Lantern Studio (Release) 
_**DWPBased.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DWP Base library, Magic Lantern Studio (Debug) 
_**DWPType.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DWP Type library, Magic Lantern Studio (Release) 
_**DWPTyped.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DWP Type library, Magic Lantern Studio (Debug) 
_**DWPModel.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DWP Model library, Magic Lantern Studio (Release) 
_**DWPModeld.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DWP Model library, Magic Lantern Studio (Debug) 
_**DWP.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DWP SDK library, Magic Lantern Studio (Release) This library contains the DWPBase.lib, DWPType.lib, DWPModel.lib Release libraries 
_**DWPd.lib**_ | _"$MLE_ROOT\lib64\tools"_ |DWP SDK library, Magic Lantern Studio (Debug) This library contains the DWPBased.lib, DWPTyped.lib, DWPModeld.lib Debug libraries 

  
The library components that are built (using **DwpDso** project) for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DWP.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | DWP SDK library, Magic Lantern Studio (Release DLL)
_**DWP.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | DWP SDK library, Magic Lantern Studio (Release DLL Symbols) 
_**DWPd.dll**_ | _"$MLE_ROOT\bin64\rehearsal_ | DWP SDK library, Magic Lantern Studio (Debug DLL) 
_**DWPd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | DWP SDK library, Magic Lantern Studio (Debug DLL Symbols) 

  
The executable components that are built (using **DwpChecker** project) for the Magic Lantern SDK include 

Executable | Directory Location | Component 
---------- | ------------------ | ---------
_**DWPChecker.exe**_ | _"$MLE_ROOT\bin64"_ | DWP Validation tool, Magic Lantern Studio (Release) 

# MSBuild Build Instructions

TBD