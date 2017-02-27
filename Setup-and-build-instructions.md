## What you’ll need
* [Python 2.7+](https://www.python.org/downloads/)
* [Git](https://git-scm.com/downloads)
* [pyyaml](http://pyyaml.org/)
* [CMake 3.4.3+](https://cmake.org/download/) [*]
* [Emscripten 1.3.5](http://kripken.github.io/emscripten-site/docs/getting_started/downloads.html) is required to build for HTML5 [*]
* [Android SDK](https://developer.android.com/sdk/index.html) is required to build for Android [*]

_[\*] indicates that a requirement can also be automatically installed by a setup script, see **Configuring your environment with setup script** for details._

## Getting the Dreemchest source
1. Make sure that git command line tool is installed.
2. Go into the directory where you want to checkout the source into and execute the following in your terminal/shell:

```bash
git clone https://github.com/dmsovetov/Dreemchest.git
cd Dreemchest
```

## Configuring your environment with setup script
_Make sure that Python interpretter is added to your environment path variable._

Go into the directory where you the source resides and execute the following in your terminal/shell:
```bash
python setup.py
```
Then restart your terminal/shell. This script will download the following prerequisites: CMake, Android SDK, Emscripten SDK.
Android and Emscripten SDK installation can be skipped as follows:
```bash
python setup.py --no-android --no-emscripten
```

## Manually configuring your environment
Dreemchest command line tool requires the following environment variables to be set:

* `DREEMCHEST_HOME` should point to a root source directory
* `DREEMCHEST_CMAKE_BIN` should point to a CMake bin directory (where the cmake executable resides)

Optionaly, these two variables should be set to build for Android and/or HTML5:

* `DREEMCHEST_ANDROID` should point to an Android SDK home directory
* `DREEMCHEST_EMSCRIPTEN` should point to an $EMSCRIPTEN/emscripten/<version> directory

Make sure to put the `DREEMCHEST_HOME` variable to your PATH to be able to invoke the Dreemchest command line tool.

## Bootstrapping your working copy
The last one thing left is to build third party libraries and generate Xcode or Visual Studio project. This is done automatically by a Dreemchest command line tool, just run this command in your terminal/shell:
```bash
dreemchest bootstrap
```
All prebuilt third party libraries are located in $DREEMCHEST_HOME/Build/Dependencies/<platform> directory.
This command will also build and install engine binaries to $DREEMCHEST_HOME/Build.

_Note: you can skip engine build process with the `--no-build` option_