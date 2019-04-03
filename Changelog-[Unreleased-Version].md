# Version 1.10.0.0
**date**

## What's new?
- Dashboard added
  - Check current network connection (local, gateway, public ip)
- IP-Scanner
  - You have to re-enter the IP range in the profile due to a change in the profile manager

## Improvements
- Network Interface 
  - Detect if network (status/address) has changed and update informations #165
  - Detect which internet protocols (IPv4 and/or IPv6) are available #181
  - "IPv4 protocol available" [false] --> hide "IPv4 address", "Subnetmask", "IPv4-Default-Gateway" #181
  - "DHCP enabled" [false]--> hide "DHCP server", "DHCP lease obtained", "DHCP lease expires" #181
  - IPv6 protocol available [false] --> hide "Link-local IPv6 address", "IPv6 address", "IPv6-Default-Gateway" #181
  - Button added "Network connections..." (Control Panel > Network and Internet > Network Connections) #169
  - Show note if no network adapter is enabled on all tabs
- Profile
  - Add " - Copy" to the name when copy a profile
-Settings
  - Language Official/Community note added

## Bugfixes
- General
  - Duplicate application icons fixed
  - Don't accept enter key in view behind if dialog is open #122
- Network Interface
  - App crash if internet protocol IPv4 is disabled fixed #181
  - Possible NullReferenceException fixed
- PuTTY 
  - Setting "Serial Line" will be saved now #179
  - Restart session fixed #180

## Other
- Libary updates
  - SharpSNMP
  - IPNetwork2
