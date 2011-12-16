This is an howto that explains the steps required to translate Razor-qt. 

QT provides a set of tool to internationalize an application. If you never used it, the [Qt Linguist Manual](http://developer.qt.nokia.com/doc/qt-4.7/linguist-translators.html) may be useful for you. Additional, each sub-project have a small script that makes the translation is really easy.

### Install the programs.
You need the _lupdate_ and _linguist_ programs. You can install they using your distro's package manager.

### Get sources.
You need the source tree. You can download the stable version of Razor-qt at http://razor-qt.org/install/razorqt-0.4.0.tar.bz2. Or latest development version at https://github.com/Razor-qt/razor-qt/tarball/master.

### Translate. 
**.ts files**

Each sub-project, have the **translation** directory. It contains the trnaslations files like **subproject_xx_YY.ts**. Where xx is the language and YY is the country code. You don't need to create the this file by hand, just run the **translate.sh** script. This script create a TS-file for your locale, and open it in the linguist program.

**.desktop files**

The project uses a number of .desktop files. This is a text file, like:
```
[Desktop Entry]
...
Name=Razor Configuration Center
Name[pl]=Panel sterowania Razor
...

Comment=Configure Razor-Qt modules
Comment[pl]=Wszystkie ustawienia Razor-Qt
...

GenericName=Razor Configuration
GenericName[pl]=Panel sterowania Razor
...
```
Just add a lines for your language.

### Testing 
If you want to test the translation you need to do some additional steps.
Generate .qm file:
```bash
lrelease razorpanel_clock_ru_RU.ts
```

Now you have the razorpanel\_clock\_ru\_RU.qm file, copy it into the application share directory. The path to it starts with _/usr/share/razor_ or _/usr/local/share/razor_, followed by the _sub-project name_ and possibly the _plugin name_. For example, directory for the panel clock plugin is _/usr/share/razor/razor-panel/clock/_.

Run the program and test translation.
```
razor-panel
```

_Note: I hope we will simplify this step in the next release._

### Publish
Please open the [issue](https://github.com/Razor-qt/razor-qt/issues?sort=created&direction=desc&state=open) or send your .ts file to the [Razor-qt group](http://groups.google.com/group/razor-qt). 
And get international fame :)