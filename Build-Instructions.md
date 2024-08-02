To build these examples, use the **QtCreator** IDE.

# Build Source

Open the _coin3d-examples.pro_ QtCreator project. Select "**Build Project coin3d-examples**" from the "**Build**" menu.
An executable, **coin3d-examples**, will be created in xxx

# Execute Examples

To run the examples, simply use the Run button in QtCreator. You should see a red cone in a Qt window.

## Windows Platform Troubleshooting

This hint assumes you are using Qt 5.x built from source (see [Qt5.x Build Environment on Windows](https://github.com/magic-lantern-studio/mle-documentation/wiki/Qt5.x-Build-Environment-on-Windows)) and you've installed Coin v4.0 (see [Coin 4.0.0 Build Instructions for Windows](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Windows)).

Make sure the _C:\Coin3D\bin_ and _C:\Qt\Qt-5.15.14\qtbase\bin_ directories are in the **PATH** environment variable if the program can not find the DLL files.
