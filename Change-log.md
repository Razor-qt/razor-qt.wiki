# Change log

## New in Razor-qt 0.4.1 (git master)

* New component: razor-policykit. A tool to integrate various policykit related tasks for razor session (run as different user etc.)
* new component: razor-power. A power management tool (end-user app).
* new component: razor-autosuspend. A tool to suspend/wake-up laptops on Lid events or power status events.

**Release Notes**

* desktop plugins needs to be reset manually due changes in the desktop module. Or just remove ~/.razor/desktop.conf and reconfigure again. We will implement version to version switch later.

**Overall changes**

* License cleanup - most of conflicting parts have been rewritten from scratch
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

**Panel**

* panel can be horizontal or vertical now
* panel width and height can be configured
* clock: simple calendar implemented
* Hello World plugin for panel for potential new developers

**Session**

* Limit auto-repeat attempts when application crashes frequently

**Desktop**

* Option to use different wallpapers and widgets for each virtual desktop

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



