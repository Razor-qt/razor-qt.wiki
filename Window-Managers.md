List of tested window managers

## Openbox
Fully functional, most used, most tested.
For now "The Official WM of Razor-qt".

## KWin (KDE4)
Fully functional.
KWin is currently in the process of being ported to have less KDE dependencies and become a more suitable WM for a Qt-only desktop. See https://groups.google.com/forum/?fromgroups#!topic/razor-qt/6VCUlJspUfc

## WindowMaker
works; minimal testing.
Razor components (desktop, panel) have own icons in the dock.

## Enlightenment 16
works; minimal testing
razor-panel is painted over some w16 widgets
razor-appswitcher collides (but it's fine, it should be disabled by default anyway)

## fvwm2 (is it really modern WM?)
works basically.
panel has window decoration and it can be moved as a regular window.

## icewm
works basically.
Panel is duplicated by icewm's one (toplevel).

## Compiz
Works