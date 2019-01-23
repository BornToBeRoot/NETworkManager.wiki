# Version 1.9.0.0
**date**
* PowerShell with tabs and profiles added

## What's new?
* Port Scanner - Now accepts ranges as input für hosts (like `192.168.178.0 - 192.168.178.100` or `example.com/24`)

## Improvements
* Port Scanner - Threads can now be adjusted
  * Concurrent hosts
  * Concurrent ports per hosts
* PuTTY settings added
  * Default username
  * Default additional command line

## Bugfixes
* Fix DPI issues with RDP, PuTTY, TightVNC and PowerShell
* Fix DataGrid sort #156

## Other
* third party libraries updated
  * IPNetwork2
  * Newtonsoft.Json
  * Lextm.SharpSnmpLib

