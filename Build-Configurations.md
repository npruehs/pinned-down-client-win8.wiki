Windows Store apps need to be linked with the dynamic version of the C runtime library, or the following error will occur during a release build:

error MSB8024: Using static version of the C++ runtime library is not supported.

Thus, for all libraries and executables, the flag /MD must be provided:

Configuration Properties > C/C++ > Code Generation > Runtime Library > Multi-threaded DLL (/MD)