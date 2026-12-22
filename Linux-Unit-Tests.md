The unit tests of **libdwp**, the Magic Lantern Digital Workprint library, and of the **DwpChecker** tool are in the "_DigitalWorkprint/test/linux/libDWP-test_" directory of [mle-core-dwp](https://github.com/magic-lantern-studio/mle-core-dwp). They use [Google Test](https://github.com/google/googletest) and run on the Linux platform.

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using Makefile.tests](#using-makefiletests)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
  * [Fuzzing the Workprint Reader](#fuzzing-the-workprint-reader)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The tests are built into a shared library, _libdwptest_, which the test runner, _exampleProgram_, loads together with Google Test and the Magic Lantern libraries. Each Google Test case is registered with ctest under its own name, so a failure names the case that failed and `ctest -R` selects cases. There are 1343 tests in a Release and in a Debug build: 1341 Google Test cases (many of them run once for each item, datatype or workprint they apply to) and 2 fuzz tests. In a Release build, 2 of them are skipped, because they check an assertion that only a Debug library has (`TreeTest.InsertBeforeAnItemThatIsNotADescendantViaAPhantomAsserts` and `NotifierTest.RemovingACallbackThatWasNotAddedAsserts`).

| Area | Tests | Source | What it checks |
|------|------:|--------|----------------|
| Items | 435 | _testItems.cxx_ | the Digital Workprint items: for each kind of item (`ItemTest` and `DefaultItemTest`), the keyword creates it, its arguments are read and written, it is the same item when it is built into memory, it writes and reads back the same workprint, a copy is independent, tags are kept, and a default item is written as its keyword; the item tree (order of top level items, an ActorDef with its headers and properties, the Scene, Group and Actor nesting, sibling links, finding ancestors by type, inserting and removing, copying with the children, deleting the root); older workprints still load, unknown items are kept, and an error in one item does not stop the next; reading a property reports a bad, a missing and an extra value |
| Datatypes | 352 | _testDatatypes.cxx_ | the datatypes of the property values: for each type, its identity and registration, the values it reads and writes (and reads back the same, the last of two reads is kept, and a copy through get and set), and the invalid values that it refuses; int, float and `MlVector3` arrays (elements, set and write, empty and large arrays, a comma directly after a number); that arrays and strings free their memory, also after a failed read or a missing comma; strings are copied; and enumerations (names read and written, a long list, no names) |
| Reading and writing workprints | 323 | _testRoundTrip.cxx_ | the whole workprints: the 33 workprints of the **corpus** (copies of the workprints of the other Magic Lantern repositories, in "_workprints/corpus_") are read, written and read again, the output is stable, the file, buffer and file pointer inputs and outputs agree, and a copy of each item writes the same text; the output is compared to the **golden** files in "_workprints/golden_"; the header (the magic line) is written once, can be left out or changed, and is needed to read; comments, Windows line endings and trailing text are handled; bad input (unknown items, a stray right parenthesis, an embedded NUL, a long keyword, a missing file) is reported and the rest is read or kept; the nesting depth is limited; and a workprint with an include that could not be read is never emptied when it is saved |
| Checker | 111 | _testChecker.cxx_ | `DwpChecker`: the rules (every Actor has an ActorDef, found by name, through a template chain and at any depth; a role binding is to a Set of the right type; every Stage has a Set and every Set a SetDef; the names of Groups are unique), the valid and invalid workprints in "_workprints/checker_", incomplete items, long names, cycles of templates, the flags of the target, and reusing, copying and freeing a checker. 41 of these run the **DwpChecker** command line tool: its exit status, its messages, its options and its usage |
| Base classes | 94 | _testBase.cxx_ | the classes that the items are built on: dictionaries, trees, containers, discriminators, finders, notifiers and the include item (reading, writing, copying and populating an included file, environment variables in its name, and the reporting of a file that includes itself or another file in a cycle) |
| Basic types | 14 | _testString.cxx_, _testInt.cxx_, _testFloat.cxx_, _testFloatArray.cxx_, _testMlVector2.cxx_, _testMlVector3.cxx_, _testMlVector4.cxx_ | the basic values that the workprint reads: strings, ints, floats, float arrays, and 2, 3 and 4 element vectors |
| Workprints | 6 | _testWorkprint.cxx_ | loading a workprint from a file and from a string, a missing file, resolving an include, finding a property that is missing, and writing a string |
| Fuzz findings | 6 | _testFuzzFindings.cxx_ | regression tests for the cases that the fuzzer found (a file item that cannot be opened, a bad number at the start of a value, a string that could not be read, an array property without a value, a byte with the high bit in a buffer, a keyword with a `%`) |
| Fuzz | 2 | _fuzz/_ | `fuzz-replay` runs every workprint of the test directory through the reader of the workprint, and `fuzz-mutate` runs 20000 mutations of them (with a fixed seed), both without a crash |

The tests find the test workprints by the full path of the source directory, so they can run from any directory.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| A C++17 compiler (GCC or Clang) and `make` | | building the tests (`build-essential` on Ubuntu) |
| CMake | 3.10 or greater | configuring the build, and ctest |
| Google Test | | the test framework (`libgtest-dev` on Ubuntu) |
| POSIX threads and `libdl` | | linked by the runner (part of the C library on Linux) |
| **libdwp**, **libmlmath** and **libmlutil**, and their headers | Release or Debug | the libraries under test, installed in "_$MLE\_ROOT/lib_" and "_$MLE\_ROOT/include_" |
| **DwpChecker** | optional | the tests of the command line tool, installed in "_$MLE\_ROOT/bin_" |
| clang | optional | only to build the fuzzer with libFuzzer (`-DDWPTEST_LIBFUZZER=ON`) |

On Ubuntu, install the tools and Google Test with:
~~~~
$ sudo apt-get install build-essential cmake libgtest-dev
~~~~

If Google Test is not packaged for your system, or is in a place that CMake does not search, build it from source and add its install directory to `CMAKE_PREFIX_PATH`. See [Setting up Google Test](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform#setting-up-google-test).

The environment variable **MLE_ROOT** names the directory where the libraries are installed. If it is not set, the build uses "_/opt/MagicLantern_". The build stops with an error if it cannot find _libdwp_, _libmlmath_ or _libmlutil_ (or their Debug versions, with the postfix `d`) in "_$MLE_ROOT/lib_". Build and install mle-core-util and mle-core-math first (see their [Unit Tests](https://github.com/magic-lantern-studio/mle-core-util/wiki/Unit-Tests) pages), and then libdwp, with the [CMake Build Instructions](CMake-Build-Instructions), in the build type that you want to test:
~~~~
$ cd $MLE_HOME/DigitalWorkprint/lib
$ cmake -Hlinux -Bdwp_debug -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cd dwp_debug && make && make install
~~~~

The _DwpChecker_ tool is built and installed with libdwp. If it is not in "_$MLE_ROOT/bin_", the configuration says so and the 41 tests of the tool are not built.

# Run the Tests Locally

The tests are built in a build directory of their own. The build type of the tests chooses the libraries that they are linked with: a Release build is linked with _libdwp_, _libmlmath_ and _libmlutil_, and a Debug build with the libraries with the postfix `d` (each falls back on the other if its own is not installed). Use the same build type for all of the libraries and the tests: the Debug build of the tests defines `MLE_DEBUG`, which changes the layout of some classes of libdwp.

## Using Makefile.tests

From "_$MLE_HOME/build/linux_", with the [Makefile.tests](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) of mle-core-env:
~~~~
$ make -f Makefile.tests libDWP-test          # build, in Release and Debug
$ make -f Makefile.tests libDWP-test_check    # build and run, in Release and Debug
$ make -f Makefile.tests libDWP-test_clobber  # remove the build folders
~~~~

Use the `_release` and `_debug` variants of a target (`libDWP-test_check_release`) to run only one of the builds. The build folders, "_libDWP-test\_release_" and "_libDWP-test\_debug_", are made in "_$MLE\_HOME/DigitalWorkprint/test/linux_".

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
$ cmake -S DigitalWorkprint/test/linux/libDWP-test -B build/libDWP-test \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/libDWP-test --parallel 4
$ ctest --test-dir build/libDWP-test --output-on-failure -j4
~~~~

Use `-DCMAKE_BUILD_TYPE=Release` for the Release libraries. The `-S` and `-B` options need CMake 3.13, and `ctest --test-dir` needs CMake 3.20 (in an older version, run `ctest` in the build directory). If Google Test is not installed in a standard place, add its directory to `CMAKE_PREFIX_PATH` (separate the directories with a semicolon).

A successful run ends with:
~~~~
100% tests passed, 0 tests failed out of 1343
~~~~

(In a Release build, ctest also lists the 2 skipped tests.) The run takes about 15 seconds (`-j4` runs four tests at a time).

## Running a Subset of the Tests

Each case is a ctest test, so select them by name, for example the tests of the checker rules, or of one datatype:
~~~~
$ cd build/libDWP-test
$ ctest -R CheckerRuleTest --output-on-failure
$ ctest -R "Datatypes/" -N          # list the tests without running them
$ ctest -R "^fuzz"                  # the fuzz tests
~~~~

Or run _exampleProgram_ with a Google Test filter. It must be able to find the libraries:
~~~~
$ LD_LIBRARY_PATH=$MLE_ROOT/lib ./exampleProgram --gtest_list_tests
$ LD_LIBRARY_PATH=$MLE_ROOT/lib ./exampleProgram --gtest_filter='HeaderTest.*'
~~~~

## Fuzzing the Workprint Reader

The fuzz target, _fuzzDwpInput_, feeds files to the reader of the workprint. By default it is built with a driver that replays the files that it is given (the `fuzz-replay` and `fuzz-mutate` tests). To fuzz with libFuzzer, configure with clang and `-DDWPTEST_LIBFUZZER=ON`, which builds _fuzzDwpInput_ with libFuzzer, AddressSanitizer and UndefinedBehaviorSanitizer (the ctest fuzz tests are then not registered). Build libdwp with the same sanitizers (`-fsanitize=address,undefined`) so that the fuzzer sees the errors in it. Then run the fuzzer, as the Fuzz workflow does, starting from the test workprints (new inputs go to the first directory, and a crash is written to "_crashes/_"):
~~~~
$ T=DigitalWorkprint/test/linux/libDWP-test
$ CC=clang CXX=clang++ cmake -S $T -B build/fuzz \
    -DCMAKE_BUILD_TYPE=Debug -DDWPTEST_LIBFUZZER=ON -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/fuzz --target fuzzDwpInput
$ mkdir -p corpus-new crashes
$ LSAN_OPTIONS=suppressions=$PWD/$T/fuzz/lsan.supp \
    build/fuzz/fuzzDwpInput corpus-new $T/workprints \
    -dict=$T/fuzz/dwp.dict -max_total_time=300 -artifact_prefix=crashes/ -timeout=20
~~~~

# Continuous Integration

Three workflows run these tests:

* [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/unit-tests-ubuntu-24.04.yml) runs after the [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/continuous-integration-ubuntu-24.04.yml) workflow succeeds, for the same commit (it can also be started by hand). It runs once for each of the Release and Debug builds: it installs `build-essential`, `cmake` and `libgtest-dev`, downloads the _libdwp_ that the build made (the artifact `mle-core-dwp-ubuntu-24.04-Release` or `-Debug`) into `MLE_ROOT`, builds the tests and runs ctest with `--output-on-failure --verbose`, as in [Using CMake](#using-cmake).
* [Sanitizers (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/sanitizers-ubuntu-24.04.yml) builds the library and the tests with AddressSanitizer and UndefinedBehaviorSanitizer, and runs the whole suite and the fuzz replay under them. A memory error, a leak or undefined behavior fails the job.
* [Fuzz (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/fuzz-ubuntu-24.04.yml) fuzzes the reader with libFuzzer, starting from the workprints of the test directory, each week or when started by hand. A crash fails the job and the input is uploaded.

See also [Continuous Integration](Continuous-Integration). On Windows, see [Windows Unit Tests](Windows-Unit-Tests).
