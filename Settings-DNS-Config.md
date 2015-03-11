### Configure DNS Settings. 

Parameters:

* Use DHCP for DNS: Valid options: True (DHCP) / False (Fixed DNS Servers)
* Preferred DNS Server: valid IP v4 IP Address
* Alternate DNS Server: valid IP v4 IP Address (optional)

### Example:

```
"DNS Config" : {
   "Use DHCP for DNS":"False",
   "Preferred DNS Server":"192.168.0.133",
   "Alternate DNS Server":"192.168.0.30"
}
```
