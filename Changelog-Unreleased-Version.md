# Version 1.9.0.0
**date**

## What's new?
* Network Interface - Bandwidth meter added
* PowerShell with tabs and profiles added
* Port Scanner - Now accepts ranges as input für hosts (like `192.168.178.0 - 192.168.178.100` or `example.com/24`)
* Profiles - Overwrite default settings for host
  * Remote Desktop
  * PowerShell 
  * PuTTY
  * TightVNC
  * WakeOnLAN

## Improvements
* Profile - Hostnames can now be resolved to IPv4 addresses
* Port Scanner - Threads can now be adjusted
  * Concurrent hosts
  * Concurrent ports per hosts
* PuTTY settings added
  * Default username
  * Default additional command line
* Connections - Stop refresh when view is not visible
* Listeners - Stop refresh when view is not visible
* ARP Table - Stop refresh when view is not visible

## Bugfixes
* Profiles - The initially selected profile could not be edited
* Fix DPI issues with RDP, PuTTY, TightVNC and PowerShell
* Fix DataGrid sort #156

## Other
* third party libraries updated
  * IPNetwork2
  * Newtonsoft.Json
  * Lextm.SharpSnmpLib

