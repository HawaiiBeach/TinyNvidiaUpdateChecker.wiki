You've heard about it, but unsure about what it'll do? This tutorial will help you understand how it works, and how to correctly utilize it!

NVIDIA drivers come with telemetry and bloatware, but I've made it possible so that you can remove it from the installer, which requires WinRAR or 7-Zip in order to extract the self-extracting archive, which if used will only extract the core GPU drivers. (no Physics, HD Audio, Geforce Experience, 3D drivers, etc).

## 1. Download, perform a minimal extract and save the drivers (without installing)
1. Use TNUC to download the latest driver, but do not install it. Choose "Download Only" when prompted. If TNUC says you don't need to update, run it again with the `--force-dl` argument, which will force the update.

**Note:** if you don't have the minimal install feature enabled yet, you must do the following first:
1. Open `%localappdata%\Hawaii_Beach\TinyNvidiaUpdateChecker\app.config` with your text editor of choice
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

Now you should be clean from any 'bloatware' and bullshit that comes with the graphics drivers come with these days.