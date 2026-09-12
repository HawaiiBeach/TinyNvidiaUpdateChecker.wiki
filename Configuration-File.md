Configuration directory: `%localappdata%\TinyNvidiaUpdateChecker`

Cached GPU data and OS data files are cached here.

The configuration directory path can be overridden with the following arguments: `--config-override=<path>` or `--config-here`

## app.config

| Option | Allowed Values | Effect |
| ------ | ------------ | ------ |
| Check for Updates | `false`, `true` | enable or disable searching for client updates |
| Minimal install | `false`, `true` | enable or disable the minimal installer feature. It debloats the driver by allowing you to choose which components to install |
| Minimal install components | components separated by `,` | Default components to install, also acts as the "Last used" button |
| Use Experimental Metadata | `false`, `true` | Use experimental GPU metadata repo? This resolves issues related with eGPUs, and failed GPU identifications |
| Driver type | `grd` or `sd` | The driver release type. Either Game Ready Driver (GRD) or Studio Driver (SD). Not all GPUs have SD drivers |
| Custom 7-ZIP Library Path | `Absolute path` | Custom 7-ZIP library path |
| Custom WinRAR Library Path | `Absolute path` | Custom WinRAR library path |

## Cached data

These files are required to look up GPU Id, and OS Id for the NVIDIA API. They are cached for 60 days.