You've heared about it, but unsure about what it'll do? This tutorial will help you understand how it works, and how to correctly utlize it!

NVIDIA drivers come with telemetry, but I've done it possible so that you can remove it from the installer, which requries WinRAR or 7-Zip in order to extract the self-extracting archive, which if used will only extract the core GPU drivers. (no Physics, HD Audio, Geforce Experience, 3D drivers, etc).

## 1. Download the drivers and make the minimal installer
1. Use TinyNvidiaUpdateChecker to download the latest driver, if you already run the latest you must run the application with the `--force-dl` argument which will force a prompt telling you that you're outdated.

**Note:** if you don't have the minimal install feature enabled yet, you must do the following first:
1. Navigate to `%localappdata%\Hawaii_Beach\TinyNvidiaUpdateChecker`
2. Open `app.config` with your text editor of choice
3. Set the value of `Minimal install` to `true`
4. Save your changes

## 2. Fully uninstall current drivers
![DDU preview](https://i.imgur.com/PbBuvo6.png)
1. Download [Display Driver Uninstaller](https://www.guru3d.com/files-details/display-driver-uninstaller-download.html)
2. Extract the software
3. Run it, and ignore the warning message
4. Select `NVIDIA` to the right, if needed
5. Press on the button that says `Clean and do NOT restart`

## 3. Install new drivers
1. Go to the folder where you saved the graphics drivers, and run `setup.exe` (do NOT run the long-named driver file!)

Now you should be clean from any 'bloatware' and bullshit that comes with the graphics drivers come with these days. If you're using a laptop then you should not use this feature as it doesn't install Optimus (which switches from the IGP to the GPU when running games)