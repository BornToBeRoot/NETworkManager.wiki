# Version 2020.1.0

## What's new?
- Discovery Protocol - Capture LLDP and/or CDP network packages and display informations like Port, Description, VLAN, etc. #196
- Web Console added #244
- Settings > Appearance 
  - Transparency feature removed. Remote Desktop, PowerShell, PuTTY and TigerVNC don't work while transparency is enabled. #220

## Improvements
- Network Interface > Bandwidth
  - Labels / values improved in the network usage section #235
  - ToolTip improved #219
- DNS Lookup
  - Error message now shows the ip address of the dns server #256 
- Command Line Parameter added
  - `--application:[Dashboard|IPScanner|etc.]` #237
- After restarting the application, the last view is displayed again #237
- Settings > Language
  - View improved #231
- Profiles
  - Rows (profiles) should now load faster (tested with ~5k profiles)
  - Search improved on slow systems with many profiles #227

## Bugfixes
- IP Scanner
  - Context menu redirect ro Ping Monitor #225 
  - Context menu icons are now correct #257
- Traceroute
  - Context menu redirect ro Ping Monitor #225  
  - Context menu icons are now correct #257
- Some bugs in the UI fixed (label, translation, placeholder, etc.) 

## Libraries
