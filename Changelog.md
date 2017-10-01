# Version 1.2.0.0 (BETA)
**01.10.2017**

[NETworkManager_v1.2.0.0_BETA.zip](https://github.com/BornToBeRoot/NETworkManager/releases/download/v1.2.0.0_BETA/NETworkManager_v1.2.0.0_BETA.zip)

SHA256: `823D49F2EE0FD0C41AEE887E48729D724F722253D9EFBC7DB8AF19A4420D99B8`

### What's new? 
- NetworkInterface/Config - replaced wmiObject with netsh (not so faulty / admin rights are requested at runtime)
- Settings view in main window integrated
- DNS Lookup - statistics/informations added #45
- DNS Lookup - append domain suffix to hostname #47
- Traceroute - statistics/informations added #46
- Settings/Import - application restart is only required when application settiings have beeen overwritten
- Settings/Import - added option to `override` or `add` #49
- SubnetCalculator - IPv4-Splitter added #21
- Libary - MahApps.Metro updated to v1.6.0-aplha016
- Libary - MahApps.Metro.IconPacks updated to v1.9.1
- Libary - ControlzEx v3.0.2.4 added

### Bugfixes / improvements
- Resources - data format changed from txt to xml #50
- NetworkInterface - `template` renamed to `profile`
- WakeOnLAN - `template` renamed to `clients`
- Ping - added datetime to log #44
- DNS Lookup - application crash fixed, when custom dns server is empty
- Settings/Export - application crash fixed, when exporting empty settings #48
- NetworkInterface/Profiles - note added (if there are no profiles)
- About - added link to license for project and libaries (opens webbrowser)
- Project slogan added
- UI improved / strings & translation improved / code cleanup 

# Version 1.1.0.0 (BETA)
**24 Aug 2017**

[NETworkManager_1.1.0.0_BETA.zip](https://github.com/BornToBeRoot/NETworkManager/files/1246356/NETworkManager_1.1.0.0_BETA.zip)

SHA256: `0902288111B1117EAFD804CD91E0F044A374206D45495BBB5CE9EC161F92EC36`

### Whats new?
- DNS lookup / resolver added (A, AAAA, CNAME, PTR & more) - based on Heijden.DNS (DNS.NET Resolver) #37
- IPScanner - statistics/informations added #30
- PortScanner - statistics/informations added #31
- PortScanner - now several hosts can be scanned
- CommandLine - help added (--help) #39 #40
- CommandLine - reset settings (--reset-settings) #34

### Bugfixes / improvements
- Settings now get saved, when pc is shutting down #34
- Settings now get saved, when restart the application #33
- App crash when windows language is not "en-US" or "de-DE" fixed
- Dialogs/Messages improved 
- Transparency can be enabled under settings --> appearance (this won't work on all systems!)
- WakeOnLAN - default port added to settings #35
- Minor improvements...
- Code cleanup

# Version 1.0.0.0 (BETA)
**24 Jul 2017**

[NETworkManager_1.0.0.0_BETA1.zip](https://github.com/BornToBeRoot/NETworkManager/files/1168592/NETworkManager_1.0.0.0_BETA1.zip)

SHA256: `1A0EE1A5104DDA52A2871523A21410FD7C6124D1CFFF447BBB9FA0A86266A32B`