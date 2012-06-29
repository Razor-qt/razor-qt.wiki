# Change log

## git master (0.4.2 or 0.5.0)

* new component: razor-lightdm-greeter
* new panel plugin: cpu monitor
* more XDG standards implemented
* new component: razor-notificationd. A tool to handle notifications over razor desktop
* new component: razor-openssh-askpass
* new panel plugin: lm sensor applet
* new module ssh-askpass helper
* featured the shorcut as now a service daemon into razorqt library

**Overall changes**

* License clarification. Including GPL and LGPL licences in tarball.
* Session files over different flavors of WM removed. Now razor-session handles a default windowmanager depend of what are instaled. Users can configured in razor-config module.
* Split config session window, due new session autostart changes, featuring better system tray support.

**Translations**

* Spanish. Updated and improved for Venezuelan and complete at 100%. Thanks PICCORO Lenz McKAY

**Panel**

* featured improve fonts settings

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



