## Prerequisites

### Tools

The following tools are required to build appleseed and the third-party libraries it relies on:

* [Git](https://git-scm.com/). Git is required to retrieve the source code from GitHub. On Windows, we recommend [Git Extensions](https://gitextensions.github.io/), [SourceTree](https://www.sourcetreeapp.com/) or [GitKraken](https://www.gitkraken.com/).

* [Microsoft Visual Studio](https://www.visualstudio.com/) 2012, 2013, 2015 or 2017. The free Visual Studio Community is fully supported. It may or may not work with earlier or newer versions or with the Express edition of Visual Studio. **Unless stated explicitly, the instructions below assume Visual Studio 2013 (internally version 12.0): if you are using another version of Visual Studio, you will need to adapt the instructions accordingly.**

* [CMake](https://cmake.org/) 2.8.12 or later. Some people reported that they were successful in building appleseed with slightly older versions. It may or may not work. Version 2.8.12 is the earliest we officially support.  If you are using Boost 1.66 or above, you will need AT LEAST CMake 3.12.  If you use an older version, the Boost 1.66 libraries may not be found by the compiler and your appleseed build will fail.

* [Python](https://www.python.org/) Python is required by LLVM's build system. Python is also required to build appleseed.python and appleseed.studio.  Make sure to use a 64-bit version of Python if you are building appleseed in 64-bit mode.  appleseed.studio currently supports Python 2.7.  The appleseed.python bindings support 2.7 and, optionally, 3.x

**Important:**

- Make sure both Python and Git are in your PATH.
- By "command prompt" we really mean Windows' Command Prompt (`cmd.exe`), not PowerShell! Moreover all commands below requires that you type them in a **x64 Native Tools Command Prompt**, i.e. a command prompt with Visual Studio's environment variables loaded.

### Disk Space

You will need a lot of free disk space on your machine; **50 GB** is a safe upper bound if you plan to build Boost, Qt and the other third-party dependencies yourself.

### Primary Third-Party Libraries

#### Boost

appleseed requires [Boost C++ Libraries](http://www.boost.org/) 1.55 or later. Boost 1.55 is the version used in the CY2015 and CY2016 [VFX Reference Platforms](http://www.vfxplatform.com/) and the oldest version appleseed supports, while Boost 1.61 and 1.66 are used in CY2017 and CY2019, respectively. **We recommend using Boost 1.55** for now, as the precompiled dependencies are done with this version.  If you are building your own dependencies, we recommend **Boost 1.66** as this version does not require the patching steps below to compile with VS2013, 2015 or 2017. You can download a particular version of Boost from the [Boost Version History](http://www.boost.org/users/history/).

**There are a few patches you may need to apply, depending on the libraries and compiler versions:**

* If you are using **Boost 1.55** and **Visual Studio 2013** or **Visual Studio 2015**, you will need to [[patch Boost|Patching Boost 1.55 for Visual Studio 2013]] to make it compile, to work around a bug in Visual Studio 2013's runtime library, to fix a bug in Boost and to make recent versions of OpenImageIO and OpenShadingLanguage compile.

* If you are using **Boost 1.55** and **Visual Studio 2015**, in addition to the patches above, you will need to add support for Visual Studio 2015 to Boost with [[this patch|Patching Boost 1.55 for Visual Studio 2015]].

* If you are using **Boost 1.55** and **Visual Studio 2017**, in addition to the patches listed above, you will also need to apply [[this patch|Patching Boost 1.55 for Visual Studio 2017]].

* If you are using **Boost 1.61** and **Visual Studio 2013**, you will need to [[patch Boost|Patching Boost 1.61 for Visual Studio 2013]] to work around a bug in Visual Studio 2013's runtime library.

* If you are using **Boost 1.66** and a newer revision of **Visual Studio 2017** you may see a warning stating that 'Boost.Config is older than your compiler version'.  This warning is harmless, however if you want to keep it from being displayed, you can follow [[these instructions|Removing compiler warning from Boost 1.66]].

##### Building Boost with Python 2.7 support only

To build Boost, open a Visual Studio **x64 Native Tools** Command Prompt in Boost's root directory and type:
```
bootstrap.bat
```

If If you are using **Boost 1.55** and **Visual Studio 2015** or **Visual Studio 2017** you will need to make some modifications to the `project-config.jam` file for the next step to work. Open the file and add the following line:
```
using msvc : 14 ;
```
for VS 2015 or
```
using msvc : 14.1 ;
```
for VS 2017.

Next, enter the following command to build Boost:
```
b2 address-model=64 toolset=msvc-12.0
```
(Replace `msvc-12.0` by `msvc-11.0` for VS 2012, `msvc-14.0` for VS 2015, or `msvc-14.1` for VS 2017.)

##### Building Boost with Python 3 support

Python 3 support for Boost and appleseed.python is needed only if you are using or developing for the blenderseed plugin. Compiling this library correctly requires some additional steps:
- Make sure when you do your initial Boost compile (following the steps above) that **only** Python 2.7 is in your system PATH.  It doesn't matter how many versions of Python you have installed, just make sure no other versions are in PATH.
- Compile Boost using the steps above.
- Go into your Boost folder and **delete the `bin.v2` folder**. This is essential for the next steps to work properly.
- Remove Python 2.7 from your system PATH and add whatever version of Python 3 you want to use. Make sure this is the **only** version in PATH.
- Re-compile Boost with the following command (`--with-python` causes only Boost.Python to be built):
  ```
  b2 address-model=64 toolset=msvc-12.0 --with-python
  ```
  (Replace `msvc-12.0` by `msvc-11.0` for VS 2012, `msvc-14.0` for VS 2015, or `msvc-14.1` for VS 2017.)
  
  This will re-compile Boost Python for version 3 only.

If you do not follow these steps exactly, the resulting Boost Python libraries may not link correctly during your appleseed build.

#### Qt

appleseed requires [Qt](https://www.qt.io/) 4.8.x. **We do not support Qt 5.x at this time**. You can download the latest Qt 4.8.x from the [Qt Downloads archive](https://download.qt.io/archive/qt/).

**There are a few patches you may need to apply, depending on the libraries and compiler versions:**

* Qt 4.8.6 does not compile out of the box with Visual Studio 2013. You will need to first apply the patch described in [[Making Qt 4.8.6 compile with Visual Studio 2013]].

* Qt 4.8.7 does not compile out of the box with Visual Studio 2015. You will need to first apply the patch described in [[Making Qt 4.8.7 compile with Visual Studio 2015]].

To build Qt, open a Visual Studio **x64 Native Tools** Command Prompt in Qt's root directory and type:
```
configure -platform win32-msvc2013 -opensource
nmake
```

(Replace `win32-msvc2013` by `win32-msvc2012` for VS 2012 or `win32-msvc2015` for VS 2015.)

Notes:

* You will need Perl to build Qt.
* `sh.exe` must not be in your PATH.
* Qt 4.8.x will not build with the VS 2017 toolset.  Instead you can use 'win32-msvc2015' to compile with the 2015 toolset even when using the 2017 command line.

If you encounter any issue when building Qt, please refer to the [official Qt build instructions](http://doc.qt.io/qt-4.8/install-win.html).

### Secondary Third-Party Libraries

#### Alternative 1: Using Prebuilt Third-Party Libraries

We provide prebuild third-party libraries for Visual Studio 2012, 2013 and 2015. This is the easiest, quickest of the two alternatives.

1. Download the latest version of the prebuilt third-party libraries package from the [Releases](https://github.com/appleseedhq/appleseed-deps/releases) page.

   **Make sure to use prebuilt binaries that match your Boost version. At the time of writing, all prebuilt binaries are based on Boost 1.55 so you will need this exact version.**

2. Create an `appleseed-deps\` directory in the location of your choice, and extract the zip file inside it. The `appleseed-deps\` directory should now contain a single directory called `stage\` with a `vc12\` subdirectory inside it (depending on which package you downloaded).

#### Alternative 2: Building Third-Party Libraries

If you want to use a compiler other than the ones for which we provide prebuilt third-party libraries (or a different Boost version), you will need to build the third-party libraries yourself.

1. Clone this repository on your machine:
   ```
   git clone git://github.com/appleseedhq/appleseed-deps.git
   ```
   This will place everything inside an `appleseed-deps\` directory.

2. Open a Visual Studio **x64 Native Tools** Command Prompt and navigate to the `appleseed-deps\` directory.

3. Type:
   ```
   BuildAll.bat "Visual Studio 12 2013 Win64" C:\path\to\boost C:\path\to\qt\bin\qmake.exe C:\path\to\python\include C:\path\to\python27.lib
   ```
   (Replace `"Visual Studio 12 2013 Win64"` by `"Visual Studio 11 2012 Win64"` `"Visual Studio 14 2015 Win64"` or `"Visual Studio 15 2017 Win64"` based on the compiler version you are using.)

## Building appleseed

1. Clone the appleseed repository on your machine:
   ```
   git clone git://github.com/appleseedhq/appleseed.git
   ```
   This will place everything inside an `appleseed\` directory.

2. Open a Visual Studio **x64 Native Tools** Command Prompt and navigate to the `appleseed\` directory.

3. Type (make sure to replace the placeholder paths):
   ```
   mkdir build
   cd build
   cmake -G "Visual Studio 12 2013 Win64" -DWITH_EMBREE=ON -DWITH_DISNEY_MATERIAL=ON -DBOOST_ROOT=C:\path\to\boost -DQT_QMAKE_EXECUTABLE=C:\path\to\qt\bin\qmake.exe -DPYTHON_INCLUDE_DIR=C:\path\to\python\include -DPYTHON_LIBRARY=C:\path\to\python27.lib -DAPPLESEED_DEPS_STAGE_DIR=C:\path\to\appleseed-deps\stage\vc12 ..
   ```
   (Replace `"Visual Studio 12 2013 Win64"` by `"Visual Studio 11 2012 Win64"` `"Visual Studio 14 2015 Win64"` or `"Visual Studio 15 2017 Win64"` based on the compiler version you are using.)

   **Building appleseed.python with support for Python 3:** If you are interested in building appleseed.python with support for version 3, add the following lines to the cmake command:
   ```
   -DWITH_PYTHON3_BINDINGS=ON -DPYTHON3_INCLUDE_DIR=path\to\Python35\include -DPYTHON3_LIBRARY=path\to\Python35\libs\python35.lib -DBOOST_PYTHON3_LIBRARY=path\to\boost\stage\lib\libboost_python3-XXX.lib
   ```
   The Python 3 Boost libraries will usually begin with "libboost_python3" and then a number of suffixes depending on the compiler used. At this point you will need to explicitly link either the release or debug library (the version that contains `-gd-` in the filename) depending on the appleseed build type.

4. Open the solution file `build\appleseed.sln`.

5. Select the configuration to build:
   - **Debug** is a configuration suitable for debugging: all compiler optimizations are disabled and many correctness checks are performed. appleseed will run extremely slowly (a 50x slowdown compared to optimized builds is not unusual).
   - **Release** is a configuration suitable for efficient rendering during development. Most optimizations are enabled and correctness checks are disabled.
   - **Ship** is the configuration used to build shippable binaries: all optimizations are enabled, including expensive ones.
   - **Profile** is a configuration suitable for profiling (e.g. with [Intel® VTune™ Amplifier](https://software.intel.com/en-us/intel-vtune-amplifier-xe)). All optimizations are enabled. It's basically the Ship build with debug symbols.

6. Go to *Build* and select *Rebuild Solution*. If you are updating an existing build, you should choose *Build Solution* instead.

## Configuring the appleseed Visual Studio Solution

In order to run the various appleseed tools from within the Visual Studio solution, some things need to be adjusted.

1. Select the projects of all the executable programs (at the time of writing: `animatecamera`, `appleseed.cli`, `appleseed.studio`, `convertmeshfile`, `denoiser`, `dumpmetadata`, `makefluffy` and `projecttool`) in the Solution Explorer.

2. Right-click on one of them, and select *Properties*.

3. Select *All Configurations*.

4. In *Configuration Properties* -> *Debugging*:
   - Set *Command* to
     ```
     $(SolutionDir)..\sandbox\bin\$(PlatformToolset)\$(Configuration)\$(TargetFileName)
     ```

   - Set *Working Directory* to
     ```
     $(SolutionDir)..\sandbox\
     ```

   - Set *Environment* to
     ```
     PATH=<path-to-qt-lib-directory>;C:\path\to\python
     PYTHONHOME=C:\path\to\python
     ```
     in order for the Qt and Python DLLs to be found when starting appleseed.studio from Visual Studio.

   You should end up with something like this:
   
   [![Configuring the Visual Studio solution](https://raw.github.com/appleseedhq/appleseed-wiki/master/images/vs-solution-configuration1.png)](https://raw.github.com/appleseedhq/appleseed-wiki/master/images/vs-solution-configuration1.png)

   [![Configuring the Visual Studio solution](https://raw.github.com/appleseedhq/appleseed-wiki/master/images/vs-solution-configuration2.png)](https://raw.github.com/appleseedhq/appleseed-wiki/master/images/vs-solution-configuration2.png)

5. Click OK to close the *Property Pages* window.

6. Right-click on the `appleseed.studio` project in the Solution Explorer and select *Set as StartUp Project*.

7. Press F5 to start appleseed.studio.