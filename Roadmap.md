# Tools
* WLAN/WiFi networks
* SSH Console / like (Super-)Putty 
* Routing table
  * Show
  * Add/Delete?!
* PowerShell mit Tabs
* TFTP
* SNMP

# Bugs
* App crash on "Set Master Password" when Settings folder does not exists

# Improvements
* ARP Table - Add reload animation (async)
* ARP Table - Flag for special ips?!
* NETworkManager - Refresh F5
* HTTP Header - Add proxy
* Add context menu to apply/wake up
* Rename "Resolve Hostname" to "Reverse DNS lookup"
* Add watermark/hints in dialogs
* Ping add tabs
* IPScanner - Show offline clients?!
* Hotkey "Show window" won't work on autostart and hide window
* Check Buttons/ContextMenuItem if they need dots "..." (open dialog/new window)
* CredentialsManager/View - Add inactivity timer to enable edit/delete button.
* Remote Desktop - Connect with custom username/password (contextMenu)
* Remote Desktop - Settings for --> rdpClient.AdvancedSettings9.AuthenticationLevel = 2;           rdpClient.AdvancedSettings9.EnableCredSspSupport = true;
* CredentialDialog - OnEdit --> Show hint that password is empty

# Code improvements (no bugs/features)
* Profiles/Clients Deserialize() cleanup (return list unnecessary)
* RemoteDesktop manager 
* SettingsManager.Load() to constructor?!
* "Start PowerShell" --> own/reusable class


# Ideas
* Add/Delete IP-Addresses for a network interface...