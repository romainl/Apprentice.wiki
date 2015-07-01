* [Introduction](#introduction)
* [Mac OS X](#mac-os-x)
* [X11](#x11)
* [Gnome](#gnome)
* [KDE](#kde)
* [Windows](#windows)

### Introduction

When run in a terminal emulator, either via a multiplexer or not, Vim is always limited by the capabilities of the emulator itself. Most emulators in use today are just as able of displaying millions of colors as GVim/MacVim but various good and bad reasons usually limit them to the 256 more or less standardized colors in [the xterm palette](https://upload.wikimedia.org/wikipedia/en/1/15/Xterm_256color_chart.svg). Moreover, those emulators generally don't like to brag about their colors so they tend to present themselves to the programs they host as "color-challenged".

Colorscheme authors have always felt frustrated by such harsh limitations and found GUI Vim and its millions of colors a lot more attractive. Of course, the point of the exercise is not to display every color on the screen at the same time but to be able to pick colors in a much wider palette and thus attain a relative creative freedom.

Terminal emulators capable of displaying 256 colors offer a helpful compromise but, judging by all the issues I've seen since I started with Vim, "256 colors" is not that easy to get. Or is it?

Well… it is actually very easy to get 256 colors in your terminal (and thus in Vim). The process is straightforward and only requires you edit one or two files. Nothing more.

1. Configure your terminal emulator (or if there's no way to do that, your shell) so that it prints back the same string to every program asking about its `$TERM`. The most classic value is:

    xterm-256color

but it could be:

    screen-256color

2. (optional) Configure your terminal multiplexer to use a proper `TERM`.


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