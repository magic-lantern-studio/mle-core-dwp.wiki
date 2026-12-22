[GitHub Actions](https://github.com/magic-lantern-studio/mle-core-dwp/actions) performs continuous integration for the **mle-core-dwp** project. The workflows are in the "_.github/workflows_" directory of the repository.

| Workflow | Runs on | When | What it does |
|----------|---------|------|--------------|
| [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/continuous-integration-ubuntu-24.04.yml) | Ubuntu 24.04 | a push to master | builds _libdwp_ and _DwpChecker_ in Release and Debug |
| [Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/continuous-integration-windows-msvc17.yml) | the latest Windows Server runner | a push to master | builds _DwpAccess.sln_ in Release and Debug, and the Release DLL |
| [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/unit-tests-ubuntu-24.04.yml) | Ubuntu 24.04 | after the Ubuntu build of master succeeds | runs the [Linux Unit Tests](Linux-Unit-Tests) |
| [Unit Tests (Windows 11)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/unit-tests-windows-11.yml) | Windows 11 on Arm, and Windows Server 2022 | after the Windows build of master succeeds | runs the [Windows Unit Tests](Windows-Unit-Tests) |
| [Sanitizers (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/sanitizers-ubuntu-24.04.yml) | Ubuntu 24.04 | after the Ubuntu build of master succeeds | runs the unit tests and the fuzz replay with AddressSanitizer and UndefinedBehaviorSanitizer |
| [Fuzz (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dwp/actions/workflows/fuzz-ubuntu-24.04.yml) | Ubuntu 24.04 | each week | fuzzes the workprint reader with libFuzzer |

Each workflow can also be started by hand, with **Run workflow** on its page.

The builds use the latest [mle-core-math](https://github.com/magic-lantern-studio/mle-core-math) artifacts of the same platform and configuration, which also hold [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util). A change to mle-core-util therefore reaches this project after mle-core-math has been built again.

# Download a Build

The build workflows keep what they build as artifacts. Each one holds the whole `MLE_ROOT` of the build, with the Digital Workprint, math and utility libraries and their header files.

| Artifact | Contents |
|----------|----------|
| `mle-core-dwp-ubuntu-24.04-Release`, `mle-core-dwp-ubuntu-24.04-Debug` | _libdwp_ for Ubuntu 24.04 |
| `mle-core-dwp-windows-Release` | _DWP.lib_, the Release DLL, _DWP.dll_, and _DWPChecker.exe_ |
| `mle-core-dwp-windows-Debug` | _DWPd.lib_ and the Debug build of _DWPChecker.exe_ |

Open a run of the build workflow and choose the artifact at the bottom of its page, or use the [GitHub CLI](https://cli.github.com). Both need you to be signed in to GitHub. For example, this downloads the latest one into the directory "_MagicLantern_":
~~~~
gh run download --repo magic-lantern-studio/mle-core-dwp --name mle-core-dwp-windows-Release --dir MagicLantern
~~~~

# AppVeyor [Deprecated]

AppVeyor performed continuous integration before GitHub Actions, and is no longer used. The history of its deployments can be found at https://ci.appveyor.com/project/WizzerWorks/mle-core-dwp.
