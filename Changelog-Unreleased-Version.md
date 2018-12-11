# Version 1.8.2.0
**11.12.2018**

## What's new?
* Data can now be exported from the following features #150
  * IP Scanner (csv, xml, json)
  * Port Scanner (csv, xml, json)
  * Ping (csv, xml, json)
  * Traceroute (csv, xml, json)
  * DNS Lookup (csv, xml, json)
  * SNMP (csv, xml, json)
  * HTTP Headers (txt)
  * Whois (txt)
  * Subnet Calculator - Subnetting (csv, xml, json)
  * Lookup - OUI (csv, xml, json)
  * Lookup - Port (csv, xml, json)
  * Connections (csv, xml, json)
  * Listeners (csv, xml, json)
  * ARP Table (csv, xml, json)
* Network Interface - Config - Add IPv4 address added (allows adding an additional ip address to the network interface)
* Subnet Calculator - Supernet feature replaced with WideSubnet feature from IPNetwork. Currently works only with IPv4 #151
* SplashScreen added

## Improvements
* Ping - Sort columns removed
* Ping - Highlight timeout
* Whois - Scrollbar added to TextBox
* HTTP Headers - Scrollbar added to TextBox
* Profile - Added note on how to start a new credential file if you forgot your password
* Profiles - DataGrid rendering performance improved
* Profiles - Search - Delay added (DataGrid reloads less often)
* Profiles - Sort fixed
* Credentials - DataGrid rendering performance improved
* Credentials - Search - Delay added (DataGrid reloads less often)
* Credentials - Sort fixed
* Language files updated
* UI improved (Vertical text improved, borders added/revised, Add tab message is now clickable, Tabs design changed)

## Bugfixes
* IP Scanner - Sort columns fixed #155
* Ping - Ping was canceled, when the ip-address did not resolve a hostname
* Remote Desktop - Automatic adjustment of the screen resolution was broken
* Settings - Applications - icons fixed (Remote Desktop, PuTTY, TightVNC)
* Settings - Profiles - Edit disabled when multiple profiles are selected
* Settings - Credentials - Edit disabled when multiple credentials are selected

