list of packages required for running and/or building Razor

## Runtime
* Qt4 (inluding QtDBus)
* X11
* libmagic (usually part of the "file" package)

## Build
* cmake
* git
* Qt4 devel support
* gcc/g++
* libmagic devel support
* Doxygen (optional)
* libpolkit-qt-1 development support if you want to build razor-policykit utility
* libstatgrab development support for panel's cpu-monitor plugin

### Removed after 0.4.0

* removed after 0.4.0: libudev - all is solved by DBUS
