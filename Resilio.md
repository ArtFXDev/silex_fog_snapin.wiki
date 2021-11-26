# Resilio deployment

## How pack the .msi and .conf ?
To facilitate the deployment with fog, you can use the script "[attach-sync-conf-to-msi](https://github.com/ArtFXDev/silex_fog_snapin/blob/main/resilio/attach-sync-conf-to-msi.ps1)" with this command :
```powershell.exe -ExecutionPolicy Bypass -Noprofile ./attach-sync-conf-to-msi.ps1 -MSIPath .\Resilio-Connect-Agent_x64.msi -SyncConfPath .\sync.conf```

This will give you only one .msi, and you can deploy it with snapin fog.


## How to make a clean uninstall of resilio ?
We suppose you have deploy resilio with fog, in user system.

1. Download PsExec :
   - PsExec is in [PsTools](https://docs.microsoft.com/en-us/sysinternals/downloads/psexec)
   - Extract PsExec from the .zip and place it in C:/
2. Open a powershell as Administrator in C:/
3. Write: ``` .\PsExec.exe -i -s powershell.exe ``` to open a powershell as system
4. Launch the same .msi as install part, and you will have the choice to remove resilio:
    - When you uninstall resilio, some time he stop explorer.exe, so taskbar will disappear, to rerun explorer.exe, press ctrl+shift+escape and click on File->run task and write "explorer.exe", and taskbar will reappear 
5. When uninstall is complete you have to remove C:\ProgramData\resilio folder, this is very important because in this folder you have the agent id.
6. Done, you can reinstall resilio properly, with PsExec if you want to install it as system.
