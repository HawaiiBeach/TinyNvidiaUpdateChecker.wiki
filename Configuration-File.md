You may customize TNUC using the configuration file located at `%localappdata%\Hawaii_Beach\TinyNvidiaUpdateChecker\app.config`

In this directory you also have the cached GPU data and OS data files.

The location can be overriden, see the list of arguments on how to.

| Option | Allowed Values | Effect |
| ------ | ------------ | ------ |
| Check for Updates | `false`, `true` | enable or disable searching for client updates |
| Minimal install | `false`, `true` | enable or disable for the minimal installer |
| Download location | Numeric Country Code | prefix download location for the GPU driver |
| Driver type | `grd` or `sd` | choose between Game Ready Driver (GRD) and Studio Driver (SD). Not all GPUs have SD drivers |
| Custom 7-ZIP Libary Path | `Absolute path` | Custom 7-ZIP library path |
| Custom WinRAR Libary Path | `Absolute path` | Custom WinRAR library path |