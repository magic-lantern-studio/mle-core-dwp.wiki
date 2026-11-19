The _**libdwp**_ Magic Lantern Digital Workprint Library may now be built using CMake.

>[!Note]
> This is now the preferred way to build _libdwp_. The autoconf process will soon be deprecated (TBD).

# Dependencies

* CMake version 3.10 or greater

# Run CMake

To generate a build environment with UNIX Makefiles do the following:

~~~~~
cd $MLE_HOME/DigitalWorkprint/lib
cmake -Hlinux -Bdwp_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**. You may also wish to use a -B <path-to-build> that is more informative (i.e. -Bdwp_debug).

## Eclipse IDE Support

Project files for the Eclipse IDE can be generated using cmake. Replace the above -G option with **-G "Eclipse CDT4 - Unix Makefiles"**. For example

~~~~~
cmake -Hlinux -Bdwp_release -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will generate _.project_ and _.cproject_ files for the Eclipse IDE. To use, import the Eclipse project now located in the _dwp_release_ directory. If successful you should see the following project in the "Project Explorer":

TBD - insert image here

# Build libdwp

Build the Magic Lantern Runtime library, **libdwp.so**:

~~~~~~
cd dwp_release
make
~~~~~~

# Install libdwp

To install the library, header files and documentation, do the following:

~~~~~
make install
~~~~~

The library will be installed in _$MLE_ROOT/lib_. The header files will be installed in the _$MLE_ROOT/include/mle_ directory. HTML pages are populated in the _$MLE_ROOT/doc/core/html_ directory. The manual pages are installed into _$MLE_ROOT/doc/core/man_.

# Resources

* [How to configure a C/C++ project with Eclipse and CMake](https://jvgomez.github.io/pages/how-to-configure-a-cc-project-with-eclipse-and-cmake.html)