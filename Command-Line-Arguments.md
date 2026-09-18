Command line arguments can be used to alter the behaviour of TNUC.

| Argument   | Explanation | Notes |
| ---------- | ----------- | ----- |
| `--driver-path=<optional>` | install (and perform minimal install, if enabled) a local driver on the system. If file path is not provided, a dialog will open. Supports relative + absolute file paths | added in v1.26.0 |
| `--quiet` | run quietly in the background, and will only notify if an update is available |
| `--confirm-dl` | automatically download and install new driver (if available) quietly without any user interaction, use with `--quiet` |
| `--noprompt` | runs without prompting to exit |
| `--erase-config` | erase configuration file |
| `--debug` | enable debugging mode |
| `--force-dl` | (used for debugging) force the UI to show "Update Available", even if up to date |
| `--version` | outputs current application version |
| `--config-here` | use working directory as path to the config file |
| `--config-override=<path>` | override configuration file location with absolute file path |
| `--override-desktop` | override automatic desktop/notebook identification |
| `--override-notebook` | override automatic desktop/notebook identification |
| `--help` | show all commands |