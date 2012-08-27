# Change log

## git master (0.5.0 and +)

* new component: razor-lightdm-greeter for lightdm greeter on razorqt/qt4 based desktop
* new component: razor-notificationd. A tool to handle notifications over razor desktop
* new module razor-openssh-askpass helper
* new module razor-confupdate for update older config files
* new module razor-appeareance gui for suppor config theming
* new component featured the shorcut as now a service daemon into razorqt library

**Overall changes**

* razor-about was improved with system tech info embebed.
* Rework of dektop module and sesion configurator, now desktop icons and related plugins work in any qt4 build environment.
* License clarification. Including GPL and LGPL licences in tarball.
* Session files over different flavors of WM removed. Now razor-session handles a default windowmanager depend of what are instaled. Users can configured in razor-config module.
* Split config session window, due new session autostart changes, featuring better system tray support.
* more XDG standards implemented, also implements an autostart mechanish in freedesktop style.
* new implementation of config files, there's a new module that help to migrate olders config files

**Translations**

* Spanish (Venezuela). PICCORO.

**Panel**

* new panel plugin: cpu monitor applet
* new panel plugin: lm sensor applet
* new panel plugin: volume control applet that supports alsa or pulseaudio
* featured improve fonts settings
* featured auto size.

**Themes**

* implementens new way of handle sizes and layouts, fixed and refresh all themes

## New in Razor-qt 0.4.1

* New component: razor-policykit. A tool to integrate various policykit related tasks for razor session (run as different user etc.)
* new component: razor-power. A power management tool (end-user app).
* new component: razor-autosuspend. A tool to suspend/wake-up laptops on Lid events or power status events.

**Overall changes**

* License cleanup - conflicting parts have been rewritten from scratch
* XDG autostart and Razor-qt autostart feature improved
* New Ambiance theme. Thanks Jonian Guveli.
* many minor updates and improvements

**Translations**

* Czech. Thanks Pavel Fric.
* Slovak. Thanks helix84.
* Spanish. Thanks drencrom.
* Hungarian. Thanks Kristóf Kiszel.
* Chinese(simplified). Thanks librehat.
* German. Thanks Egon Ashrafinia.
* Italian. Thanks quiro91.
* Greek. Thanks iosifidis.

**Panel**

* panel can be horizontal or vertical now
* panel width and height can be configured
* clock: simple calendar implemented
* Hello World plugin for panel for potential new developers

**Session**

* Limit auto-repeat attempts when application crashes frequently

## New in Razor-qt 0.4
* New component: Razor-runner program, a tool for launching applications.
* New component: razor-config* tools
* New component: qtxdg a standalone library for XDG standards in Qt available for 3rd party applications.
* New component: Razor own menu (XDG standard)

**Overall changes**

* Global: many bugfixes and small improvements.
* Global: improved support for main menu.
* Global: improved translation support.
* Global: added Polish translation.

**Panel**

* Panel: configuration dialogs
* Panel: new "Removable media" plugin. Is a plugin for mounting and unmounting removable storages using udisks.
* Panel: new "screensaver/lock screen" plugin.
* Panel: new "show/restore desktop" plugin.
* Panel: drag'n'drop support for quicklaunch plugin.

**Session**

* Session: default applications and environment variables settings.



