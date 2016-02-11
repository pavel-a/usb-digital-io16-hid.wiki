
## Device details

See file doc/usb_hid_digital_io_16.md in the sources.

## API functions

See file doc/Readme_usb_io_interface_lib.md in the sources.

## Dynamic Library for C/C++


The library, `usb_io_interface.dll`, is a reconstruction of the Windows API provided by the h/w manufacturer.
The interface .h file is `lib/usb_io_device.h`.

On Mac OS X the name of the library is `usb_io_interface.dylib`, on Linux - `libUsb_io_interface.so`.

??? Consider other names for the lib? "USB digital IO" is not distinctive.

Documentation on the library functions is the file `doc/Readme_usb_io_interface_lib.md` [here.](https://github.com/pavel-a/usb-digital-io16-hid/blob/master/doc/Readme_usb_io_interface_lib.md)

## Bindings

 * Python (CPython) - using the CTYPES library
 * Lua - using the Alien library
 * .NET - using PInvoke (Consider: make a native .NET DLL using C++/CLI ?)
 * Java - ???

## How to build

### Linux

`cd makemake && make `

_Required to build:_

libusb-devel package + standard C development package (gcc, make).

### Windows

Run Visual Studio and open the solution in windows-VS dir. 
Solution (.sln) and project files are specific for each supported VS version. Select desired configuration(s) and hit the Build button.

The minimal target platform for 32-bit build is WinXP, for 64-bit build: Windows 7

Besides of the library, the VS solution contains some tests and demo app.


_Required to build:_

One of following:

*  VS 2015 and its matching SDK
*  VS 2013 Community edition (Upd.4 or newer) and its matching SDK.
*  VS 2008 (or VC++ Express), with Windows Driver Kit (WDK) 7.1 or newer for Win7 (not Win8 or Win10!).


### Mac

_Required to build:_

Xcode 6.1 and IOKit frameworks

### Wrap up

The make-release-xxxx scripts copy build products to a "release" directory. The make-release scripts are per platform/environment, to copy files build in that environment. All these files can be combined in a single archive. Copying common files (docs, .h files, tests) is duplicated in each script (yep, that's bad).