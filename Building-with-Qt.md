# Linux and OS X
Use -DENABLE_QT2 when calling cmake:  
cmake .. -DENABLE_QT2=true

# Windows
Not supported, waiting on a PR to be merged.

# Notes
*    Ensure that Qt5 is installed
*    Using -DENABLE_LTO=true will break the Qt build