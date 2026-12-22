The unit tests of **DWP.lib**, the Magic Lantern Digital Workprint library, and of the **DWPChecker** tool are in the "_DigitalWorkprint\test\win32\libDWP-test_" directory of [mle-core-dwp](https://github.com/magic-lantern-studio/mle-core-dwp). They use [Google Test](https://github.com/google/googletest) and run on 64-bit Windows 11. For the Linux platform, see [Linux Unit Tests](Linux-Unit-Tests).

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The tests are those of the [Linux Unit Tests](Linux-Unit-Tests): the Windows build compiles the sources in "_DigitalWorkprint\test\linux\libDWP-test_", so a change to one of them affects both platforms. See the [table on that page](Linux-Unit-Tests#what-is-tested) for what each area checks. The Windows directory holds the CMake build and, in "_compat_", the replacements for the POSIX functions that the tests use.

The tests are linked with the static libraries, _DWP.lib_, _DWPModel.lib_, _DWPType.lib_, _DWPBase.lib_, _mlmath.lib_ and _mlutil.lib_ (in a Debug build, the libraries with the postfix `d`). The DLL builds of the libraries are not tested.

The Google Test cases are compiled into one program, _exampleProgram.exe_, and each is registered with ctest under its own name, so a failure names the case that failed and `ctest -R` selects cases. There are 1343 tests: 1341 Google Test cases and 2 fuzz tests, `fuzz-replay` and `fuzz-mutate`, which are run by _fuzzDwpInput.exe_.

A Debug build runs all of them. A Release build skips 12: the tests that look for memory leaks, and the tests that check an assertion that only a Debug library has.

The two fuzz tests run with only the Windows system directory on the `PATH`. The reader of the workprint looks up an unknown item keyword as the name of a DLL, so a mutated workprint could otherwise load a DLL of an installed Magic Lantern.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| Visual Studio, with the _Desktop development with C++_ workload | 2022 or greater | building the libraries and the tests |
| CMake | 3.22 or greater | configuring the build, and ctest |
| Git and an internet connection | | CMake downloads Google Test 1.17.0 when it configures the build |
| [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util) and [mle-core-math](https://github.com/magic-lantern-studio/mle-core-math) | Release or Debug | their libraries and header files, installed in "_%MLE\_ROOT%_" |
| **DWP.lib** | Release or Debug | the library under test, installed in "_%MLE\_ROOT%\lib64\tools_" |
| **DWPChecker.exe** | optional | the tests of the command line tool, installed in "_%MLE\_ROOT%\bin64_" |

You do not need to install Google Test.

The environment variable **MLE_ROOT** names the directory where the libraries are installed. The build stops with an error if it cannot find _DWP.lib_ or _DWPd.lib_ in "_%MLE_ROOT%\lib64\tools_". Install mle-core-util and mle-core-math first, then build libdwp in the configuration that you want to test, with the [Windows Build Instructions](Windows-Build-Instructions). From a _Developer PowerShell for VS 2022_, with `MLE_HOME` set to the directory of the repository:
~~~~
> msbuild DigitalWorkprint\lib\win32\build\msvc17\DwpAccess.sln /p:Configuration=Debug /p:Platform=x64
~~~~

Use `Release` in place of `Debug` for the Release libraries. The build installs the libraries and their header files into `MLE_ROOT`, over the ones that are there.

If _DWPChecker.exe_ is not in "_%MLE_ROOT%\bin64_", the configuration says so and the 41 tests of the tool are not built.

# Run the Tests Locally

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
> cmake -S DigitalWorkprint/test/win32/libDWP-test -B build/libDWP-test -A x64
> cmake --build build/libDWP-test --config Debug --parallel 4
> ctest --test-dir build/libDWP-test -C Debug --output-on-failure -j4
~~~~

Use `Release` in place of `Debug` for the Release libraries. Both can use the same build directory. The build directory must be on the same drive as the sources, because libdwp does not open a path such as "_C:\dir\file.dwp_", and so the tests give it paths without the drive letter.

A successful run ends with:
~~~~
100% tests passed, 0 tests failed out of 1343
~~~~

(In a Release build, ctest also lists the 12 skipped tests.) A Debug run takes about a minute, and a Release run about half a minute (`-j4` runs four tests at a time).

After you rebuild or reinstall the libraries, delete the build directory of the tests before building them again, so that the test programs are linked with the new libraries.

## Running a Subset of the Tests

Each case is a ctest test, so select them by name, for example the tests of the checker rules, or of one datatype:
~~~~
> cd build\libDWP-test
> ctest -C Debug -R CheckerRuleTest --output-on-failure
> ctest -C Debug -R "Datatypes/" -N     # list the tests without running them
> ctest -C Debug -R "^fuzz"             # the fuzz tests
~~~~

Or run _exampleProgram.exe_ with a Google Test filter:
~~~~
> .\Debug\exampleProgram.exe --gtest_list_tests
> .\Debug\exampleProgram.exe --gtest_filter='HeaderTest.*'
~~~~

# Continuous Integration

The [Unit Tests (Windows 11)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/unit-tests-windows-11.yml) workflow runs the tests after the [Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/continuous-integration-windows-msvc17.yml) workflow succeeds on the master branch, for the same commit (it can also be started by hand). It downloads the libraries that the build made (the artifacts `mle-core-dwp-windows-Debug` and `mle-core-dwp-windows-Release`) into `MLE_ROOT`, builds the tests and runs ctest, as in [Using CMake](#using-cmake). See also [Continuous Integration](Continuous-Integration).

It tests both Debug and Release on two GitHub runners:

| Runner | System | How the x64 tests run |
|--------|--------|-----------------------|
| `windows-11-arm` | Windows 11 on Arm | emulated by Windows |
| `windows-2022` | Windows Server 2022 | natively |

The standard Windows 11 runners of GitHub are Arm only, so the tests also run natively on Windows Server 2022.
