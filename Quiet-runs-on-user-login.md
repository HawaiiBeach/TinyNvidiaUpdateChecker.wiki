So you want to check for new drivers everyday? This tutorial will show you how you set up a automatic, quiet check. The application will only spam you with prompts if there is new updates, otherwise run quietly and shutdown after.

1. Open up Run
2. Type `shell:startup`
3. Save the application somewhere, for example in `C:\Program Files\Nvidia`
4. Make a shortcut of the exe and save it in the startup folder
5. Open the properties for the shortcut and add the `--quiet` argument

### Powershell code for automation (Scoop)
Creates a task that checks for updates silently when the current user logs in.
Assumes scoop is installed to default path  `$env:USERPROFILE\scoop` e.g. `C:\Users\xxx\scoop`

```
$Action = New-ScheduledTaskAction -Execute "$env:USERPROFILE\scoop\apps\tinynvidiaupdatechecker\current\TinyNvidiaUpdateChecker.exe" -Argument "--quiet"
$Trigger = New-ScheduledTaskTrigger -AtLogOn -User "$env:username"
$Settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable -RunOnlyIfNetworkAvailable -Priority 7
Register-ScheduledTask -Action $Action -Trigger $Trigger -TaskName "TinyNvidiaUpdateChecker" -Description "Check Nvidia driver updates quietly" -Settings $Settings
```