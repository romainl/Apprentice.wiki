* [Introduction](#introduction)
* [Mac OS X](#mac-os-x)
* [X11](#x11)
* [Gnome](#gnome)
* [KDE](#kde)
* [Windows](#windows)

### Introduction

When run in a terminal emulator, either via a multiplexer or not, Vim is always limited by the capabilities of the emulator itself. Most emulators in use today are just as able of displaying millions of colors as GVim/MacVim but various good and bad reasons usually limit them to the 256 more or less standardized colors in [the xterm palette](https://upload.wikimedia.org/wikipedia/en/1/15/Xterm_256color_chart.svg). Moreover, those emulators generally don't like to brag about their color capabilities so they tend to present themselves to the programs they host as "color-challenged" by default.

But one thing is certain: given the right information, Vim *always* does the right thing.

It is pretty easy to get 256 colors in your terminal (and thus in Vim). And also relatively straightforward…

1. Configure your terminal emulator (or your shell if your terminal emulator doesn't give you that ability) so that the `$TERM` variable unequivocally tells Vim that it can use 256 colors.

   Valid values always contain the string `256color`:

        xterm-256color
        screen-256color

   and so on…

   The "optimal" value depends on your terminal emulator, though.

2. Optionally, configure your terminal multiplexer to use a proper `$TERM`.

   For tmux, add this line to `~/.tmux.conf`:

        set-option -g default-terminal "screen-256color"

   For screen, add the line below to `~/.screenrc`:

        term "screen-256color"

That's it.

No need to add anything to your `vimrc` or to start your terminal multiplexer with magical flags.

But software being software and platforms being platforms, the first step is done differently in *almost* every terminal emulator. Let's see how we can do it, emulator by emulator.

### Mac OS X

#### Terminal.app

Open the *Preferences* window, click on the *Settings* button, choose the *Advanced* tab and use the widget highlighted below to set your `TERM` to `xterm-256color`:

![Terminal](http://i.imgur.com/vgsDbdV.png)

#### iTerm.app

Open the *Preferences* window, click on the *Profiles* button, choose the *Terminal* tab and use the widget highlighted below to set your `TERM` to `xterm-256color`:

![iTerm](http://i.imgur.com/KhX38BE.png)

---

### X11

#### xterm

Add this line to `~/.Xresources` and do `$ xrdb ~/.Xresources`.

    xterm*termName: xterm-256color

#### URxvt

Add this line to `~/.Xresources` and do `$ xrdb ~/.Xresources`.

    URxvt*.termName: rxvt-unicode-256color

Note that you will need the `rxvt-unicode-256color` package (that's its name on Debian, YMMV).

#### ROXTerm

In the *Preferences* menu, choose *Edit Current Profile*, then *General* and add the line below to the `TERM environment variable` text field:

    xterm-256color

#### evilvte

I couldn't find a reliable way to set the default `TERM` beside hardcoding it in `~/.bashrc` (or similar file).

#### LXTerminal

I couldn't find a reliable way to set the default `TERM` beside hardcoding it in `~/.bashrc` (or similar file).

#### Termit

I couldn't find a reliable way to set the default `TERM` beside hardcoding it in `~/.bashrc` (or similar file).

#### Pangoterm

(todo)

### Gnome

This method works for Gnome terminal, Terminator, and XFCE4 terminal.

Add the following lines to `~/.bashrc` (or similar file):

    if [ $TERM == "xterm" ] ; then
        if [ -n $COLORTERM ] ; then
            if [ $COLORTERM = "gnome-terminal" -o $COLORTERM = "xfce-terminal" ] ; then
                TERM=xterm-256color
            if
        elif [ -n "$VTE_VERSION" ] ; then
            TERM=xterm-256color
        fi
    fi

### KDE

#### Konsole and Yakuake

In the *Settings* menu, choose the profile to edit, press the *Edit…* button and add these lines in the text field:

    TERM=xterm-256color
    COLORTERM=1

![Konsole](http://i.imgur.com/ex3OqyW.png)

### Windows

#### The Windows console

The Windows console doesn't support 256 colors.

#### Putty

WIP: in Putty settings:  Connection -> Data -> terminal-type string

#### mintty

(todo)