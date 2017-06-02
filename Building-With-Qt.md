## Linux and macOS

Use -DENABLE_QT2 when calling CMake:
`cmake .. -DENABLE_QT2=true`

## Windows

Build the DolphinQt2 project in Visual Studio. See [[Building for Windows]]

## Notes

* Ensure that Qt5 is installed
* Using -DENABLE_LTO=true will break the Qt build