An installer project is available for generating MSI packages for the Windows platform.

* **dwp_wix_package**: WIX project used to build MSI packages for Release and Debug build artifacts

# WIX Project for MSI Packages

This is the preferred way to build the MSI packages for the Digital Workprint libraries.

## Build dwp Release Package

Select the **Release** configuration in Visual Studio 2022 DWPAccess Solution. Build the package by right-clicking on the _dwp_wix_package_ Visual Studio 2022 project and selecting **Build**. The dwp Release library will be built and the artifacts will be placed into the MSI package.

The Release **dwp_wix_package.msi** file will be found in the _%MLE_HOME%\DigitalWorkprint\lib\win32\build\msvc17\mlmath_wix_package\bin\x64\Release\en-US_ directory.

### Install dwp Release Package

TBD

## Build dwp Debug Package

Select the **Debug** configuration in Visual Studio 2022 DWPAccess Solution. Build the package by right-clicking on the _dwp_wix_package_ Visual Studio 2022 project and selecting **Build**. The dwpd Debug library will be built and the artifacts will be placed into the MSI package.

The Debug **dwp_wix_package.msi** file will be found in the _%MLE_HOME%\DigitalWorkprint\lib\win32\build\msvc17\mlmath_wix_package\bin\x64\Debug\en-US_ directory.

### Install dwpd Debug Package

TBD