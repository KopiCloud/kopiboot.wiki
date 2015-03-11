### Join the Machine to the Active Directory

Parameters:

* AD Domain Name: name of the Active Directory. 
* AD User": username with permissions to join the AD.
* AD Password: password of the AD User.

Notes: 

* The machine is going to reboot automatically after this step is completed.
* **AD Domain Name**, **AD User** and **AD Password** are stored in clear text. Encryption is coming on the next release (v1.1)

### Example:

```
"Active Directory" : {
   "AD Domain Name":"ctxdev.local",
   "AD User":"CitrixAdmin",
   "AD Password":"Passw0rd"
}
```