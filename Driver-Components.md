| Folder | Description |
| :-- | :-- |
|`Display.Driver`|The graphics driver|
|`Display.Nview`|RTX Desktop Manager, lets you create custom desktop zones to snap windows and set profiles that organize apps on startup.<br>Only compatible with RTX and Quadro GPUs.|
|`Display.Optimus`|[NVIDIA Optimus](https://en.wikipedia.org/wiki/Nvidia_Optimus), extends laptop battery life by dynamically switching between the integrated and dedicated GPU depending on the task. Install it if you're on a notebook.|
|`Display.Update`|NVIDIA's driver update checker, notifies you when a new release is available. But you're using TNUC instead, right?|
|`FrameViewSDK`|Tools for capturing and analyzing real-time performance metrics in games and other graphics-intensive applications.|
|`GFExperience`|GeForce Experience, companion application for GeForce cards with various gaming features and tools.|
|`GFExperience.NvStreamSrv`|Live streaming library for ShadowPlay. Without it, you can only record to disk.|
|`HDAudio`|Drivers for sending audio over HDMI and DisplayPort.|
|`MSVCRT`|Microsoft C Runtimes 2017 & 2019. Some components require them, but they are not required for a minimal driver install.<br>Recommended if you just reinstalled Windows.|
|`nodejs`|Library required for GeForce Experience to function.|
|`NvAbHub`|Undocumented component, some other components require it.|
|`NvApp`|The NVIDIA App, an all-in-one control panel that replaces GeForce Experience and the classic Control Panel. Offers driver updates, display settings, ShadowPlay and game optimization. No login required.|
|`NvApp.MessageBus`|Messaging system the NVIDIA App uses to communicate with the driver backend and move data between processes.|
|`NvBackend`|Background service that runs alongside GeForce Experience and manages tasks related to it.|
|`NvCamera`|[NVIDIA Ansel](https://www.nvidia.com/en-us/geforce/geforce-experience/ansel/), in-game photography tool for capturing screenshots with customizable camera settings and effects in supported games.|
|`NvContainer`|Background service used by some components.|
|`NvCpl`|The legacy NVIDIA Control Panel (right-click on the desktop). Works on its own without other components.<br>Required for game profile support when the NVIDIA App is installed, otherwise you get an "unable to retrieve settings" error.|
|`NvDLISR`|NVIDIA NGX DLISR, AI-based image super resolution that upscales images 2×, 4× or 8×. Its exact use within the driver package remains unclear.|
|`NvModuleTracker`|Process and module monitoring driver.|
|`NVPCF`|NV Platform Controller, GPU power management for laptops (Dynamic Boost and configurable TDP). Required for all GeForce RTX 30-series laptop GPUs and newer, otherwise the GPU defaults to low-power mode.<br>Not needed on desktops.|
|`NvTelemetry`|Collects your data without consent and sends it to NVIDIA.|
|`NvVAD`|NVIDIA Virtual Audio driver, required for ShadowPlay to record audio.|
|`NvvHCI`|Shield Controller wired driver.|
|`NVWMI`|NVIDIA Enterprise Management Toolkit, lets IT administrators script administrative tasks such as configuring GPU settings and retrieving GPU information.<br>Can only be installed on workstation cards (Quadro, NVS).|
|`PhysX`|[PhysX](https://en.wikipedia.org/wiki/PhysX), physics engine for games and real-time simulations.<br>Outdated technology, not needed if you only play modern games.|
|`PPC`|USB-C driver for VirtualLink, an abandoned standard for connecting VR headsets.|
|`ShadowPlay`|Records gameplay using NVIDIA's NVENC encoder.|
|`ShieldWirelessController`|Shield Controller wireless driver.|
|`Update.Core`|Lets GeForce Experience update itself.|

On notebooks, TNUC automatically includes `NVPCF` and `PPC` when `Display.Driver` is selected.