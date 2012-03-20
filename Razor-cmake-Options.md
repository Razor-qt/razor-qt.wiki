For some reasons you can build Razor-qt in your special way. It's not suggested but of course you can do it... you should know what you are doing ;)

## Override Autodetected

* _LIB_SUFFIX_ - you can specify value of _/usr/lib_ suffix manually (eg. _64_ for _/usr/lib64_). It uses compiler for autodetection.
* _RAZOR_ETC_XDG_DIRECTORY_ - specify where internal _QSettings_ should look for system-wide razor settings. It's usually _/etc/xdg_ but it can vary on some systems (eg. openSUSE uses _/etc/settings_). It uses _qmake_ for autodetection.
* _BUNDLE_XDG_UTILS_ - bundles xdg-open and xdg-mime. This is not needed if system xdg-utils are newer than 2012-03-02 - default Yes

## Options

* _ENABLE_POLICYKIT_ - Enable policykit integration - default ON
* _ENABLE_LIGHTDM_GREETER_ - Build lightdm greeter - default ON

### Panel Plugins

See content of razorqt-panel/CMakeLists.txt for current status.

* _CLOCK_PLUGIN_ - default Yes
* _DESKTOPSWITCH_PLUGIN_ - default Yes
* _QUICKLAUNCH_PLUGIN_ - default Yes
* _TRAY_PLUGIN_ - default Yes
* _MAINMENU_PLUGIN_ - default Yes
* _TASKBAR_PLUGIN_ - default Yes
* _SCREENSAVER_PLUGIN_ - default Yes
* _SHOWDESKTOP_PLUGIN_ - default Yes
* _MOUNT_PLUGIN_ - default Yes
* _HELLOWORLD_PLUGIN_ - default No
* _CPULOAD_PLUGIN_ - default Yes



## Switches

* _CMAKE_BUILD_TYPE_ - if you set it to _debug_ the Qt debugging outputs will be logged into ~/.config/razor/debug.log and into the stderr as well. Rest of sets disable this filesystem IO. Also qDebug is silented out.