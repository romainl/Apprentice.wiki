* [Introduction](#introduction)
* [Mac OS X](#mac-os-x)
* [X11](#x11)
* [Gnome](#gnome)
* [KDE](#kde)
* [Windows](#windows)

---

### Introduction

(later)

---

### Mac OS X

#### Terminal.app

Open the *Preferences* window and use the widget highlighted in the screenshot below to set your `TERM` to `xterm-256color`:

![Terminal](http://i.imgur.com/vgsDbdV.png)

#### iTerm.app

Open the *Preferences* window and use the widget highlighted in the screenshot below to set your `TERM` to `xterm-256color`:

![iTerm](http://i.imgur.com/KhX38BE.png)

---

### X11

#### xterm

Add this line to `~/.Xresources` and do `$ xrdb ~/.Xresources`.

    xterm*termName:     xterm-256color

#### URxvt

Add this line to `~/.Xresources` and do `$ xrdb ~/.Xresources`.

    URxvt*.termName:    rxvt-unicode-256color

#### evilvte

I couldn't find a reliable way to set the default `TERM`, either at compile-time or at run-time.

#### LXTerminal

I couldn't find a reliable way to set the default `TERM`, either at compile-time or at run-time.

#### Termit

I couldn't find a reliable way to set the default `TERM`, either at compile-time or at run-time.
---

### Gnome

This works for Gnome terminal, Terminator and probably other VTE-based terminal emulators.

Add the following lines to `~/.bashrc`:

        if [ $TERM == "xterm" ] ; then
            if [ $COLORTERM -a $COLORTERM = "gnome-terminal" ] ; then
                TERM=xterm-256color
            fi
        fi

---

### KDE

#### Konsole

Open the *Settings* window, press the highlighted *Edit…* button and add these lines:

    TERM=xterm-256color
    COLORTERM=1

![Konsole](http://i.imgur.com/ex3OqyW.png)

---

### Windows

(later)