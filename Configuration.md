Gnome-shell-pomodoro settings are stored in a JSON file in ~/.gnome_shell_pomodoro.json. Please start by copying the default configuration file [gnome_shell_pomodoro.json](https://github.com/codito/gnome-shell-pomodoro/blob/master/gnome_shell_pomodoro.json) to ~/.gnome_shell_pomodoro.json.

## File structure
Config file is a simple [JSON](http://en.wikipedia.org/wiki/JSON) file. Available set of options are organized as categories. For instance, *timer* category contains various options to tweak the duration of a pomodoro session or a pause.

In a category, each option is a simple Key-Value pair. 

## Available options
### Category: timer
* *pomodoro_duration* <int> : duration of a pomodoro in seconds
* *short_pause_duration* <int> : duration of a short pomodoro break in seconds
* *long_pause_duration* <int> : duration of a long pomodoro break in seconds

### Category: ui
* *key_toggle_timer* <string> : key sequence that can be used globally to toggle(start/stop) the state of pomodoro timer (note: this is available in "experimental" branch).

That was easy!