### Run Post Setup Tasks

Execute post setup tasks such install **Chocolatey** packages or run **PowerShell** scripts.

You can execute 5 Post Setup Tasks 

More tasks are coming on the next release.

Parameters:

* Chocolatey Package: Install **Chocolatey** Package.
* PowerShell Script: Run **PowerShell** Script.

Notes:

* The machine is going to reboot automatically after this step is completed. 
* PowerShell Scripts must be Wrapped between <PSScript> and </PSScript>

### Example 1: Install Chocolatey

```
"Post Setup 1" : {
   "Chocolatey Package" : "adobereader"
}
```

### Example 2: Run a PowerShell Script to Configure AD on Windows 2012 server.  

```
"Post Setup 2" : {
   "PowerShell Script" : "<PSScript>Install-ADDSForest` 
   -CreateDnsDelegation:$false`
   -DatabasePath "F:\Windows\NTDS"`
   -DomainMode "Win2012R2"`
   -DomainName "kopicloud.loc"`
   -DomainNetbiosName "kopicloud"`
   -ForestMode "Win2012R2"`
   -InstallDns:$true`
   -LogPath "F:\Windows\NTDS"`
   -NoRebootOnCompletion:$false`
   -SysvolPath "F:\Windows\SYSVOL"`
   -Force:$true</PSScript>" 
}
```