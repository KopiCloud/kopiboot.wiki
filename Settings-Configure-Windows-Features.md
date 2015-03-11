### Configure Windows Features: Add, Remove and Configure Windows Components.

Parameters:

* Install Feature: Install a **Windows Feature**.
* Uninstall Feature: Uninstall a **Windows Feature**.
* Windows Firewall State: Change the **Windows Firewall** State. Options: Enable or Disable
* IE ESC State: Change the **Internet Explorer Enhanced Security Configuration** State. Options: Enable or Disable.
* Remote Desktop State: Change the **Remote Desktop State** State. Options: Enable or Disable.
* Chocolatey State: Install (Enable) or Uninstall (Disable) **Chocolatey**.

Notes:

* The machine is going to reboot automatically after this step is completed.

### Example:

```
"Configure Windows Features" : {
   "Install Feature":"GPMC",
   "Install Feature":"AS-NET-FRAMEWORK",
   "Install Feature":"RDS-RD-SERVER",
   "Install Feature":"Desktop-Experience",
   "Windows Firewall State":"Disable",
   "IE ESC State":"Disable",
   "Remote Desktop State":"Enable",
   "Chocolatey State":"Enable"
}
```
