# How to build Razor-qt

# Any distribution

Please check [Dependencies](http://github.com/Razor-qt/razor-qt/wiki/Dependencies) and [External Dependencies](http://github.com/Razor-qt/razor-qt/wiki/External-dependencies) and use your distribution packages accordingly.

# Debian Unstable (Sid)

In order to build razor-qt (0.4.1) you need these packages to be installed:

* cmake
* libmagic-dev
* libpolkit-qt-1-dev
* libpolkit-agent-1-dev
* doxygen (optional)
* libxcursor-dev
* libxcomposite-dev
* libxdamage-dev

So you might run:

```
apt-get install cmake libmagic-dev libpolkit-qt-1-dev \
libpolkit-agent-1-dev libxcursor-dev libxcomposite-dev \
libxdamage-dev doxigen
```

to install these packages or use your prefered package manager.