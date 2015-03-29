
# Dynamic Library for C/C++


The library, `usb_io_interface.dll`, is a reconstruction of the Windows API provided by the E-Bay merchants.
The interface .h file is `lib/usb_io_device.h`.

On Mac OS X the name of the library is `usb_io_interface.dylib`, on Linux - `libUsb_io_interface.so`.

??? Consider other names for the lib? "USB digital IO" is not distinctive.

Documentation for the library: `doc/Readme_usb_io_interface_lib.md`

# Bindings

 * Python (CPython) - using the CTYPES library
 * Lua - using the Alien library
 * .NET - using PInvoke (Consider: make a native .NET DLL using C++/CLI ?)
 * Java - ???

## How to build

