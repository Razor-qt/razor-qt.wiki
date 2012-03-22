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

## fvwm2
Works. Average testing. To avoid the panel being handled as a regular window, you can use this Style line in your fvwm configuration file (usually _~/.fvwm/config_):

    Style razor-panel !Title, !Borders, !Handles, Layer 2, FixedSize, NeverFocus

You might want to change the layer. In fvwm, regular programs use layer 4. Putting the panel in layer 2 (just as in the example above) you will be able to move windows over the panel. If you choose layer 6 instead, then most windows will remain behind the panel when you move them towards it.

## icewm
works basically.
Panel is duplicated by icewm's one (toplevel).

## Compiz
Works