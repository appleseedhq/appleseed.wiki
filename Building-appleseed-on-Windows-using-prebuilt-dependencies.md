If you are using **Visual Studio 2012**, it is much quicker to build appleseed using our prebuilt dependencies.

You will still need working installations of Qt and Boost; see our guide [[Building appleseed on Windows]] for directions.

### Building Qt

See the [Building Qt](https://github.com/appleseedhq/appleseed/wiki/Building-appleseed-on-Windows#wiki-building-qt-48-or-later) of the guide [[Building appleseed on Windows]].

### Building Boost C++ Libraries

See [Building Boost C++ Libraries](https://github.com/appleseedhq/appleseed/wiki/Building-appleseed-on-Windows#wiki-building-boost-c-libraries-1470-or-later) of the guide [[Building appleseed on Windows]].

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

### Building appleseed

See [Building appleseed](https://github.com/appleseedhq/appleseed/wiki/Building-appleseed-on-Windows#wiki-building-appleseed) of the guide [[Building appleseed on Windows]].

### Configuring the Visual Studio solution

See [Configuring the Visual Studio solution](https://github.com/appleseedhq/appleseed/wiki/Building-appleseed-on-Windows#wiki-configuring-the-visual-studio-solution) of the guide [[Building appleseed on Windows]].