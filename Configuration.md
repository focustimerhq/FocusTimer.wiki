Gnome-shell-pomodoro settings are stored in a JSON file in ~/.gnome_shell_pomodoro.json. Please start by copying the default configuration file [gnome_shell_pomodoro.json](https://github.com/codito/gnome-shell-pomodoro/blob/master/gnome_shell_pomodoro.json) to $XDG_CONFIG_HOME/gnome-shell-pomodoro/gnome_shell_pomodoro.json (usually ~/.config/gnome-shell-pomodoro/gnome_shell_pomodoro.json)

## File structure
Config file is a simple [JSON](http://en.wikipedia.org/wiki/JSON) file. Available set of options are organized as categories. For instance, *timer* category contains various options to tweak the duration of a pomodoro session or a pause.

In a category, each option is a simple Key-Value pair. 

## Available options
### Category: timer
* **pomodoro_duration** <int> : duration of a pomodoro in seconds. Default: _1500_
* **short_pause_duration** <int> : duration of a short pomodoro break in seconds. Default: _300_
* **long_pause_duration** <int> : duration of a long pomodoro break in seconds. Default: _900_

### Category: ui
* **show_messages** <bool> : if _true_ displays notification messages for pomodoro status changes (start, short break, long break). Default: _true_
* **show_elapsed_time** <bool> : if _false_ displays a countdown timer instead of elapsed time. Default: _true_
* **show_persistent_break_message** <bool>: if _true_ displays a message across the screen for break messages. Default: _false_
* **key_toggle_timer** <string> : key sequence that can be used globally to toggle(start/stop) the state of pomodoro timer
* **sound_command** <string> : runs the command after a break ends, can be used to play a sound. E.g. "aplay -q /usr/share/sounds/generic.wav".

That was easy!