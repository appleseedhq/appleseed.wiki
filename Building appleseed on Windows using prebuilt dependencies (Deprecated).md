If you are using **Microsoft Visual Studio 2012 (internally version 11.0)**, it is much quicker to build appleseed using our prebuilt dependencies.

**Important:** you will still need working installations of Qt and Boost; see our guide [[Building appleseed on Windows]] for directions.

### Downloading and installing third party libraries

1. Locate the latest release of the dependency package in https://github.com/appleseedhq/appleseed-deps/releases.
2. Download **both** the binaries and the sources: ![](https://raw.github.com/appleseedhq/appleseed-wiki/master/images/deps-binaries-download.png)
3. Extract the **binaries** inside a `build\` directory in your appleseed source directory.
4. Extract the `3rdparty` directory (**not** its contents!) of the source archive into your appleseed source directory.

Your appleseed directory should look like that:

    <root>
        3rdparty
            alembic
            hdf5
            libpng
            openexr
            xerces-c
            zlib
        build
            win-vs110
                alembic
                hdf5
                libpng
                openexr
                xerces-c
                zlib
        resources
        sandbox
        scripts
        src

### Building Alembic

Our prebuilt Alembic binaries were compiled against Boost 1.54. Unless you are using exactly this version, you will need to rebuild Alembic. Follow the instructions from the section [Building Alembic](Building-appleseed-on-Windows#wiki-building-alembic) of the guide [[Building appleseed on Windows]].

### Building appleseed

Follow the instructions from the section [Building appleseed](https://github.com/appleseedhq/appleseed/wiki/Building-appleseed-on-Windows#wiki-building-appleseed) section of the guide [[Building appleseed on Windows]].

### Configuring the Visual Studio solution

Follow the instructions from the section [Configuring the Visual Studio solution](https://github.com/appleseedhq/appleseed/wiki/Building-appleseed-on-Windows#wiki-configuring-the-visual-studio-solution) of the guide [[Building appleseed on Windows]].