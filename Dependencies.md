# Dependencies for Razor-qt 0.4.1
List of packages required for running and/or building Razor 0.4.1

## Required
### Runtime
* Qt 4.6 or above (inluding QtDBus)
* X11:
 * libX11
 * libXcomposite
 * libXcursor
 * libXdamage
 * libXfixes
 * libXrender
* libmagic (usually part of the "file" package)
* zlib

### Build
* cmake (>=2.8)
* gcc/g++
* Qt4 devel (>=4.6)
* libmagic devel support
* zlib devel support

## Optional
### Runtime
* upower (shut down, reboot, suspend, etc.)
* udisks (panel's removable media plugin)
* polkit-qt (razor-policykit utility)
* xscreensaver or any other screen locker supported by xdg-screensaver

### Build
* Doxygen (API documentation)
* libpolkit-qt-1 (>=0.99) development support (to build razor-policykit utility)
* libstatgrab (panel's cpu-monitor plugin)

# New in Git master (post 0.4.1)
## Optional
* LightDM with Qt4 support (for LightDM greeter)
* lm_sensors (>=3.1.0) development support for panel's sensor-monitor plugin 
* panel plugin Sensors : a binary lm_sensors and chip configured module loaded.
* libstatgrab development support for panel's cpu-monitor plugin
* alsa devel (for razor volume icon) or pulseaudio

# Removed after 0.4.0
* removed after 0.4.0: libudev - all is solved by DBUS
