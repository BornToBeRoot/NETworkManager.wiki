# Version 1.9.0.0
**date**

## What's new?
* Network Interface - Bandwidth meter added
* PowerShell with tabs and profiles added
* TightVNC replaced with TigerVNC #175
* Port Scanner - Now accepts ranges as input für hosts (like `192.168.178.0 - 192.168.178.100` or `example.com/24`)
* Profiles - Default settings can be overridden for following features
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
* PuTTY/TigerVNC - Window integration improved / application no longer freezes when waiting for the process
* Connections - Stop refresh when view is not visible
* Listeners - Stop refresh when view is not visible
* ARP Table - Stop refresh when view is not visible

## Bugfixes
* PuTTY/TigerVNC - Fixed an overflow exception when a connection error occurred
* Profiles - The initially selected profile could not be edited
* Fix DPI issues with RDP, PuTTY, TightVNC and PowerShell
* Fix DataGrid sort #156

## Other
* Language files updated
* Third party libraries updated
  * IPNetwork2
  * Newtonsoft.Json
  * Lextm.SharpSnmpLi
* Third party libraries added
  * LiveCharts
  * LiveCharts.Wpf

