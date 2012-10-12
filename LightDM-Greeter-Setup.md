LightDM is new [Display Manager](http://en.wikipedia.org/wiki/X_display_manager_%28program_type%29) (DM) which seems to be widely adopted across distributions. It is not required to use LightDM at all Razor-qt will work out of the box from 

Update or insert in(to) your `/etc/lightdm/lightdm.conf` this line:

    greeter-session=lightdm-razor-greeter

### OpenSUSE Specific Notes

To enable LightDM as a DM instead of kdm/gdm/xdm set appropriate value in the `DISPLAYMANAGER` variable with _YaST_ for it (module _Sysconfig Editor_) or edit `/etc/sysconfig/displaymanager` manually.

    DISPLAYMANAGER="lightdm"

Then restart the `rcxdm` service (or your computer).