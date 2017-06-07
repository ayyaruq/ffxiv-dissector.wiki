## Overview

The easiest way to build the dissector on OSX is as an external plugin for Wireshark installed via homebrew. This page will detail how to build an external plugin, compile into Wireshark, and some information on debugging.


## Dependencies

You will need at least the following from Homebrew:
- cmake (3.8+)
- glib2
- libgcrypt

For a complete Wireshark build, you will also need:
- c-ares
- dbus
- geoip
- gnutls
- libsmi
- lua
- pkg-config
- qt5

The simplest way to install is as below, and then follow the information from the Wireshark post-install. If you are compiling the plugin into Wireshark itself, you only need the build dependencies.

```
$ brew install cmake glib2 gcrypt
$ brew install wireshark --with-headers --with lua --with-qt
```


## Compilation

To build a simple external plugin, you can just use CMake and make as normal, like so:

```
$ mkdir build && cd build
$ cmake ..
$ make
$ make install
```

This will install the plugin to `~/.wireshark/plugins/ffxiv.so`. To change the location, see the `CMakeLists.txt` file for the variable to set. Clang uses the C11 and C99 standards by default depending on which version of XCode you use. Wireshark however uses ANSI C, so you might get some warnings in the output. As long as there are no errors, this is fine to ignore.

### Full Wireshark Build

To compile into Wireshark itself, you will need a copy of the Wireshark 2.2.6 source tree extracted into a directory called `wireshark`, and then pull the FFXIV dissector into the plugins directory. This is untested but should work.

```
$ git clone https://github.com/wireshark/wireshark.git && cd wireshark
$ git checkout tags/wireshark-2.2.6
$ git clone https://github.com/ayyaruq/ffxiv-dissector.git plugins/ffxiv
$ git apply plugins/ffxiv/wireshark_2.2.6_plugin_build.patch
$ mkdir build && cd build
$ cmake ..
$ make
$ make install
```

You can also use the Wireshark src tarball or zip instead of a git clone. As mentioned, this is untested so please report any issues on the repository as necessary. It is recommended to use a standalone external build rather than a full Wireshark tree however.


## Debugging

For debugging with GDB or LLDB, pass `-DCMAKE_BUILD_TYPE=Debug` to CMake when building. You can then start, LLDB or GDB like so:

```
$ lldb -- tshark -r ../my_ffxiv_capture.pcap
$ gdb -q --args tshark -r ../my_ffxiv_capture.pcap
```

GDB works similarly. You will be running the debugger on TShark itself, but can set breakpoints on your FFXIV dissector methods of interest.
