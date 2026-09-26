Want TNUC to check for new drivers every time you log in? This guide shows you how to set it up.

## Current method

1. Place TNUC in a folder where you will keep it
2. Start TNUC and wait for **update available dialog** to be shown (if no update is available, you must run TNUC with the `--force-dl` argument)
3. Open graphical configuration menu
4. Enable `Enable autorun`
5. Read the message and click `Yes`
6. Save changes

## Old method (prior to v1.28.0)

1. Open up Run
2. Type `shell:startup`
3. Download TNUC and save it somewhere
4. Make a shortcut of the exe and save it in the startup folder (right-click on it and choose shortcut)
5. Open the properties for the shortcut and add the `--quiet` argument
6. Choose running in minimized mode

Now TNUC will only notify you when an update is available

### Powershell code for automation (Scoop)
Creates a task that checks for updates silently when the current user logs in.
Assumes scoop is installed to default path  `$env:USERPROFILE\scoop` e.g. `C:\Users\xxx\scoop`

```
$Action = New-ScheduledTaskAction -Execute "$env:USERPROFILE\scoop\apps\tinynvidiaupdatechecker\current\TinyNvidiaUpdateChecker.exe" -Argument "--quiet"
$Trigger = New-ScheduledTaskTrigger -AtLogOn -User "$env:username"
$Settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable -RunOnlyIfNetworkAvailable -Priority 7
Register-ScheduledTask -Action $Action -Trigger $Trigger -TaskName "TinyNvidiaUpdateChecker" -Description "Check Nvidia driver updates quietly" -Settings $Settings
```