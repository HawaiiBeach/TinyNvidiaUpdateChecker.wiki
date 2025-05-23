Configuration directory: `%localappdata%\Hawaii_Beach\TinyNvidiaUpdateChecker`

Cached GPU data and OS data files are cached here.

The configuration directory path can be overridden with the following arguments: `--config-override=<path>` or `--config-here`

## app.config

| Option | Allowed Values | Effect |
| ------ | ------------ | ------ |
| Check for Updates | `false`, `true` | enable or disable searching for client updates |
| Minimal install | `false`, `true` | enable or disable for the minimal installer |
| Minimal install components | list of components separated by `,` | List of the components to extract |
| Download location | Numeric Country Code | prefix download location for the GPU driver |
| Driver type | `grd` or `sd` | The driver release type. Either Game Ready Driver (GRD) or Studio Driver (SD). Not all GPUs have SD drivers |
| Custom 7-ZIP Library Path | `Absolute path` | Custom 7-ZIP library path |
| Custom WinRAR Library Path | `Absolute path` | Custom WinRAR library path |

## Cached data

These files are required to look up GPU Id, and OS Id for the NVIDIA API. They are cached for 60 days.