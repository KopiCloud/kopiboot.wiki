### Changes the local Windows Administrator account password. 

Parameters:

* New Admin Password

Notes:

* The machine is going to reboot automatically after this step is completed.
* **New Admin Password** is stored in clear text. Encryption is coming soon on the next release (v1.1) 

### Example:

```
"Administrator Account" : {
   "New Admin Password":"Passw0rd2014"
}
```