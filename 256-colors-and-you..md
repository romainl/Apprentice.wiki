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

Open the *Preferences* window, click on the *Settings* toolbar button and use the widget highlighted below in the  the *Advanced* tab to set your `TERM` to `xterm-256color`:

![Terminal](http://i.imgur.com/vgsDbdV.png)

#### iTerm.app

Open the *Preferences* window, click on *Profiles* in the toolbar and use the widget highlighted below in the  the *Terminal* tab to set your `TERM` to `xterm-256color`:

![iTerm](http://i.imgur.com/KhX38BE.png)

---

### X11

#### xterm

Add this line to `~/.Xresources` and do `$ xrdb ~/.Xresources`.

    xterm*termName:     xterm-256color

#### URxvt

Add this line to `~/.Xresources` and do `$ xrdb ~/.Xresources`.

    URxvt*.termName:    rxvt-unicode-256color

#### ROXTerm

In the *Preferences* menu, choose *Edit Current Profile*, then *General* and add the line below to the `TERM environment variable` text field:

    xterm-256color

#### evilvte

I couldn't find a reliable way to set the default `TERM` beside hardcoding it in `~/.bashrc` (or similar file).

#### LXTerminal

I couldn't find a reliable way to set the default `TERM` beside hardcoding it in `~/.bashrc` (or similar file).

#### Termit

I couldn't find a reliable way to set the default `TERM` beside hardcoding it in `~/.bashrc` (or similar file).

---

### Gnome

This method works for Gnome terminal and Terminator.

Add the following lines to `~/.bashrc` (or similar file):

        if [ $TERM == "xterm" ] ; then
            if [ $COLORTERM -a $COLORTERM = "gnome-terminal" ] ; then
                TERM=xterm-256color
            fi
        fi

---

### KDE

#### Konsole and Yakuake

In the *Settings* menu, choose the profile to edit, then press the highlighted *Edit…* button and add these lines:

    TERM=xterm-256color
    COLORTERM=1

![Konsole](http://i.imgur.com/ex3OqyW.png)

---

### Windows

#### Putty

WIP: in Putty settings:  Connection -> Data -> terminal-type string