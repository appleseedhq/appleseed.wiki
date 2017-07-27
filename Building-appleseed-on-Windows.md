## Prerequisites

### Tools

The following tools are required to build appleseed and the third-party libraries it relies on:

* [Git](https://git-scm.com/). Git is required to retrieve the source code from GitHub. On Windows, we recommend [Git Extensions](https://gitextensions.github.io/), [SourceTree](https://www.sourcetreeapp.com/) or [GitKraken](https://www.gitkraken.com/).

* [Microsoft Visual Studio](https://www.visualstudio.com/) 2013 or later. The free Visual Studio Community is fully supported. It may or may not work with earlier versions or with the Express edition of Visual Studio. Unless stated explicitly, the instructions below assume Visual Studio 2013 (internally version 12.0): if you are using another version of Visual Studio, you will need to adapt the instructions accordingly.

* [CMake](https://cmake.org/) 2.8.12 or later. Some people reported that they were successful in building appleseed with slightly older versions. It may or may not work. Version 2.8.12 is the earliest we officially support.

* [Python](https://www.python.org/) 2.x. Python is required by LLVM's build system. Python is also required to build appleseed.python and appleseed.studio. We currently only support the Python 2.x series, version 2.7 or later (it may or may not work with earlier versions). **We do not support Python 3.x at this time**. Make sure to use a 64-bit version of Python if you are building appleseed in 64-bit mode.

**Important:** Make sure both Python and Git are in your PATH.

### Libraries

The following libraries are also required:

* [Boost C++ Libraries](http://www.boost.org/) 1.55 or later. Boost 1.55 is the version used in the [CY2015 and CY2016 VFX Reference Platforms](http://www.vfxplatform.com/), while Boost 1.61 is the version used in the CY2017 VFX Reference Platform. You can download Boost from the [Boost Version History](http://www.boost.org/users/history/).

* [Qt](https://www.qt.io/) 4.8.x. **We do not support Qt 5.x at this time**. You can download the latest Qt 4.8.x from the [Qt Downloads archive](https://download.qt.io/official_releases/qt/4.8/).

**There are a few patches you may need to apply, depending on the libraries and compiler versions:**

* If you are using Boost 1.55 and Visual Studio 2013, you will need to [[patch Boost|Patching Boost 1.55 for Visual Studio 2013]] to make it compile, to work around a bug in Visual Studio 2013's runtime library, to fix a bug in Boost and to make recent versions of OpenImageIO and OpenShadingLanguage compile.

* If you are using Boost 1.55 and Visual Studio 2015, in addition to the patches above (Boost 1.55 + Visual Studio 2013), you will need to add support for Visual Studio 2015 to Boost with [[this patch|Patching Boost 1.55 for Visual Studio 2015]].

* If you are using Boost 1.61 and Visual Studio 2013, you will need to [[patch Boost|Patching Boost 1.61 for Visual Studio 2013]] to work around a bug in Visual Studio 2013's runtime library.

* Qt 4.8.6 does not compile out of the box with Visual Studio 2013. You will need to first apply the patch described in [[Making Qt 4.8.6 compile with Visual Studio 2013]].

* Qt 4.8.7 does not compile out of the box with Visual Studio 2015. You will need to first apply the patch described in [[Making Qt 4.8.7 compile with Visual Studio 2015]].

To build Boost, open a Visual Studio **x64 Native Tools** Command Prompt in Boost's root directory and type:
```
bootstrap.bat
b2 address-model=64 toolset=msvc-12.0
```

To build Qt, open a Visual Studio **x64 Native Tools** Command Prompt in Qt's root directory and type:
```
configure -platform win32-msvc2013 -opensource
nmake
```

For full instructions on how to build Boost and Qt, please refer to the library's respective documentation.

### Disk Space

Finally, you will need a lot of free disk space on your machine. Space requirements are as follow:

* If you choose to build appleseed-deps from source:

  | Component      | Required Disk Space (*) |
  | -------------- | ----------------------- |
  | Boost 1.55     | 3.4 GB                  |
  | Qt 4.8         | 4.1 GB                  |
  | appleseed-deps | 18.1 GB                 |
  | appleseed      | 10.9 GB                 |
  | **Total**      | **36.5 GB**             |

* If you choose to use a prebuilt appleseed-deps package:

  | Component      | Required Disk Space (*) |
  | -------------- | ----------------------- |
  | Boost 1.55     | 3.4 GB                  |
  | Qt 4.8         | 4.1 GB                  |
  | appleseed-deps | 4.5 GB                  |
  | appleseed      | 10.9 GB                 |
  | **Total**      | **22.9 GB**             |

(*) Total maximum disk space, including source code, Git repository when applicable, intermediate build files and binaries for all build configurations.

## Alternative 1: Using Prebuilt Third-Party Libraries

1. Download the latest version of the prebuilt third-party libraries package from the [Releases](https://github.com/appleseedhq/appleseed-deps/releases) page.

2. Create an `appleseed-deps\` directory in the location of your choice, and extract the zip file inside it. The `appleseed-deps\` directory should now contain a single directory called `stage\` with a `vc12\` subdirectory inside it (depending on which package you downloaded).

## Alternative 2: Building Third-Party Libraries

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

## Building appleseed

1. Clone the appleseed repository on your machine:
   ```
   git clone git://github.com/appleseedhq/appleseed.git
   ```
   This will place everything inside an `appleseed\` directory.

2. Open a Visual Studio **x64 Native Tools** Command Prompt and navigate to the `appleseed\` directory.

3. Type:
   ```
   mkdir build
   cd build
   cmake -G "Visual Studio 12 Win64"
          -DWITH_DISNEY_MATERIAL=ON
          -DBOOST_ROOT=C:\path\to\boost
          -DQT_QMAKE_EXECUTABLE=C:\path\to\qt\bin\qmake.exe
          -DPYTHON_INCLUDE_DIR=C:\path\to\python\include
          -DPYTHON_LIBRARY=C:\path\to\python27.lib
          -DAPPLESEED_DEPS_STAGE_DIR=C:\path\to\appleseed-deps\stage\vc12
          ..
   ```

4. Open the solution file `build\appleseed.sln`.

5. Go to *Build* and select *Rebuild Solution*.

## Configuring the appleseed Visual Studio Solution

In order to run the various appleseed tools from within the Visual Studio solution, some things need to be adjusted.

1. Select the projects of all the executable programs (at the time of writing: `animatecamera`, `appleseed.cli`, `appleseed.studio`, `convertmeshfile`, `dumpmetadata`, `makefluffy` and `projecttool`) in the Solution Explorer.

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