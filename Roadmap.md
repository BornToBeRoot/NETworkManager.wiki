# Ideas for Version 2

Requires Windows 10+

1. WiFi (Show / Analyze / Connect) --> Access to the Windows 10 API (AKA WinRT)
   * dotnet core 3 / .NET-Framework 4.8
2. Bandwidth / Donwload --> Timer
3. LLDP/CDP

3. Improve update --> nUpdate?

* Add Tags --> enable via checkbox in profile
* AirspacePanel is visible to user...
* Reqwite settings upgrade routine...
* Auto backup profiles
* Logging
* Dashboard - Make connection test IPv6 ready...
* Improve EventSystem --> RedirectData...

---


# Tools
* Routing table
  * Show
  * Add/Delete?!
* TFTP
* VPN
* Network shares

# Bugs
* Upgrade profiles when settings reset... 

# Improvements
* Passwords - Add strength indicator
* Profiles/Credentials note, at hint to Settings/Credentials
* ProfileSessions/Clients - Save and restore if a group is expanded
* PuTTY / Remote Desktop - Add indicator when tab is disconnected?!
* SNMP Add Trap/Inform
* SNMP Improve error message "error in response" (logon error/write access)
* SNMP - MIB Browser?!
* DNS Lookup - Improve statistics/additional informations like message size
* Credential - Add group/tags
* Subnet calculator - Subnetting - add statistics...
* Subnet calculator - Wide Subnet - Add IPv6 (https://github.com/lduchosal/ipnetwork/issues/33)
* Add proxy support... 


# Code improvements (no bugs/features)
* Interface/Inherit --> HostViewModel (OnClose(), OnViewVisible() ?)
* Rename some variables "selectedXXXResults" to "selectedXXXInfos"
* Profile default values --> GlobalStaticConfig


# Documentation
* Write documentation

# Ideas
* Log exceptions...