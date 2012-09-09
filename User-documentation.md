This document is a sandbox for the _RazorQt User Documentation_. Remember, it's work in progress and anything can be changed because RazorQt is under heavy development as well. Anyway, **you can help too**.

***
## Set RazorQt as a Default Session for Login

### OpenSUSE

Set the default value in the `/etc/sysconfig/displaymanager` using _YaST_ (module _Sysconfig Editor_) or with a plaintext editor.

    DEFAULT_WM="razor-session"

***
## LightDM Greeter Setup

LightDM is new [Display Manager](http://en.wikipedia.org/wiki/X_display_manager_%28program_type%29) (DM) which seems to be widely adopted across distributions. It is not required to use LightDM at all RazorQt will work out of the box from 

Update or insert in(to) your `/etc/lightdm/lightdm.conf` this line:

    greeter-session=lightdm-razor-greeter

### OpenSUSE Specific Notes

To enable LightDM as a DM instead of kdm/gdm/xdm set appropriate value in the `DISPLAYMANAGER` variable with _YaST_ for it (module _Sysconfig Editor_) or edit `/etc/sysconfig/displaymanager` manually.

    DISPLAYMANAGER="lightdm"

Then restart the `rcxdm` service (or your computer).

***
## OpenSSH Askpass Setup

`razor-openssh-askpass` is a helper application to handle SSH requests for username/password in the nice GUI environment. This module is not mandatory for common desktop usage but it's highly important for system administrators and/or developers. That's the reason why is the integration in RazorQt disabled by default.

At first you need to let know the system you want to use GUI. It's usually done by using the `SSH_ASKPASS` system environment variable. In our case it will be:

   SSH_ASKPASS=razor-openssh-askpass

The best solution is to  
* run the `razor-config-session`
* add new item into the _Environment (Advanced)_: `SSH_ASKPASS=razor-openssh-askpass`

**Warning:** Of course it's possible to set `SSH_ASKPASS` in for example `~/.profile` but you can make SSH unusable when you use the same account remotely from e.g. another SSH session! That's the reason why we recomend to use `SSH_ASKPASS` only in the `razor-session`.

If you want to register your keys on session startup add new item to _Autostart_ tab of the `razor-config-session`. For example:

    name: ssh-add
    command: ssh-add
    wait for system tray: false

Then just logout/login/enjoy

***
## Razor Appswitcher Setup

Most [Window Managers](http://en.wikipedia.org/wiki/Window_manager) (WM) use own implementation of famous _Alt+TAB_ shortcut to switch opened windows or applications. You will need to setup it manually if it is not available in WM of your choice or if you want to use RazorQt own solution.

Open `razor-config-session` tab _Autostart_ and enable the _Razor Autostart/Application Switcher_.

**Warning:** You will need to disable WM native application switcher if it's in use.

***
## Custom Power Control

The preferred method for power control (shutdown, suspend, etc.) is through ConsoleKit/UPower - this will give all the functionality out-of-the-box.

However, some distributions (specifically older or enterprisey ones) might lack these components, resulting in inability to perform any action other than logout.

Razor-qt 0.5.0 adds a way to set a custom command for each action. To do that, create a file `~/.config/razor/power.conf` (for a local user) or the global Razor configuration in `/etc` (the exact location varies - see "System Configuration" in "About Razor"), and set any of the following keys: `shutdownCommand`, `rebootCommand`, `hibernateCommand`, `suspendCommand` and `logoutCommand`. Restarting the session might be required for the changes to take effect.

Example:
```
[General]
shutdownCommand=sudo /sbin/shutdown -h now
rebootCommand=sudo /sbin/shutdown -r now
suspendCommand=sudo /usr/sbin/hibernate-ram
```

Note that the set commands will override the default action.