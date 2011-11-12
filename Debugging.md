Instructions are borrowed from [gnome-shell wiki](http://live.gnome.org/GnomeShell/Debugging) and modified for our needs.

## Step 1: Create a file <code>~/xenv.sh</code>
Add following code snippet into it.

        gnome_session=$(pgrep gnome-session)
        eval export $(sed 's/\o000/\n/g;' < /proc/$gnome_session/environ | grep DISPLAY)
        eval export $(sed 's/\o000/\n/g;' < /proc/$gnome_session/environ | grep XAUTHORITY)
        eval export $(sed 's/\o000/\n/g;' < /proc/$gnome_session/environ | grep DBUS_SESSION_BUS_ADDRESS)

## Step 2: Start gnome-shell outside gnome-session manager to capture debug info
Switch to a non-X11 console by pressing <code>Control + Alt + F2</code>. Login with your credentials. Note that you can return to X11 by pressing <code>Control + Alt + F7 or F8</code>. **F1 to F8** cycles through other terminals.

Source the *xenv.sh* file by running <code>. ~/xenv.sh</code>. It prepares your non-X11 console to run gnome-shell.

Now start gnome-shell in the terminal using <code>gnome-shell --replace</code>. And then move to the X11 session by <code>Control + Alt + F7 or F8</code>.

## Step 3: Capture debug info etc.
**gnome-shell** spews out tons of debug info on F2 terminal. Collate them into a text file and attach with bugs or email for more debugging. Multiple ways of copying the debug text - a) redirect error messages when you start gnome-shell, or b) if you use screen, you can copy buffer using <code>Control + b</code> followed by <code>Escape</code>. 

You can also use this technique to run your patched version of gnome-shell (compiled from source) :)