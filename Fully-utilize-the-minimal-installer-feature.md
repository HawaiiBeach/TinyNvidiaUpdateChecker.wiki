<img src="https://raw.githubusercontent.com/ElPumpo/TinyNvidiaUpdateChecker/refs/heads/master/TNUC_minimal_install.png" alt="Minimall install feature showcase" title="Minimall install feature showcase" width="50%">

NVIDIA drivers comes with a lot of bloatware and spying telemetry that doesn't ask for your consent.

With TNUC you can remove all this garbage, see image above, and you can tailor the components.

For this to work, first make sure you have a supported library installed (WinRAR, 7-Zip or NanaZip).

It's recommended that if you've previously installed GeForce Experience, or NVIDIA App, or if you see weird NVIDIA processes in task manager, that you perform a full driver wipe using **Display Driver Uninstaller (DDU)**.

This will get rid of every driver, and all the spyware, all the bloatware. After the system is clean, only then install the 'clean' driver from TNUC.

## 1. Download, perform a minimal extract and save the drivers using TNUC (without installing)

Use TNUC to download the latest driver, but do not install it. Choose "Download Only" when prompted to update. If TNUC says you don't need to update, run it again with the `--force-dl` argument using a terminal (such as CMD), which will force the update prompt dialog.

**Important note:** if you don't have the minimal install feature enabled yet, enable it from the settings menu found in the **update prompt dialog**

Save the driver in a new folder in your desktop, we will install it later.

## 2. Fully uninstall current drivers
<img width="30%" alt="Display Driver Uninstaller (DDU)" title="Display Driver Uninstaller (DDU)" src="https://github.com/user-attachments/assets/64db9732-32c0-4800-a67c-008f2122947d" />


Display Driver Uninstaller (DDU) is a popular tool used to perform a deep clean of all existing GPU drivers.

1. Download [DDU here](https://www.guru3d.com/files-details/display-driver-uninstaller-download.html)
2. Extract the zip file `[Guru3D]-DDU.zip`
3. Run `DDU v.xxxx.exe`
4. Navigate to the extracted DDU folder `DDU v.xxxx`
5. Run `Display Driver Uninstaller.exe`
6. Acknowledge all warning messages by selecting `OK`. I know, they sound scary, but don't worry. This shouldn't cause a black screen. (Even if it does, you can just restart your PC and it will install default drivers)
7. Choose `GPU` as `Device type`, if needed (right side)
8. Choose `NVIDIA` as `Device`, if needed (right side)
9. Click on `Clean and do NOT restart`

## 3. Install new drivers

Go to the folder on your desktop where you saved the graphics drivers, and run `setup.exe`

**Important note:** Do NOT run the long-named driver file! That's the original driver file which will install all the bloatware and spyware)

## 4. Cleanup

You're done. You don't have to run DDU for each update using TNUC and minimal install, because the spyware and bloatware never get installed.
Delete all leftover driver downloads and Delete DDU.