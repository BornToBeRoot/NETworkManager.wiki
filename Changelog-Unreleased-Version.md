# Version x.x.x.x
**date**

## What's new?
* Profile Manager completely rewritten - You can now create one profil and select where it should appear. #92

**ATTENTION: _This has the consequence that all profiles must be created again. However, the new profile manager is more comfortable and hosts can be shared among the different tools!_**
* Language file es-ES (Spanish) added. Thanks to @MS-PC for the PR!
* Language files are now in resx format (previously xaml). Transifex is now used for the translation. Application must be restarted after changing the language. #131
* Ping - Hostname is now resolved when an IP address is entered #105

## Improvements
* DNS Lookup - Show only most common query types (A, AAAA, ANY, CNAME, MX, NS, PTR, SOA, LOC, TXT)
* Remote Desktop - AirSpace fixer added, interface improved when dialog is open
* Remote Desktop - Show hint if transparency is enabled
* Remote Desktop/Settings - Enable / disable Windows key combinations in remote session (default=enabled)
* PuTTY - Border of the PuTTY window removed
* PuTTY - AirSpace fixer added, interface improved when dialog is open
* PuTTY - Show hint if transparency is enabled
* PuTTY/Settings - PuTTY.exe can be dragged into the textbox to set the file path
* SNMP/Settings - Timeout is now specified in seconds (previously ms)
* Settings/Profiles - Double click or F2 to edit, DEL to delete
* Settings/Credentials - Double click or F2 to edit, DEL to delete
* Settings/Appearance - Minimum transparency set to 25
* Settings/Import - Backup file can be dragged into the textbox to set the file path
* Settings/Settings - Folder can be dragged into the textbox to set the settings location
* Settings - Reset settings if file is corrupt or incompatible with current version
* Profile - Multiple profiles can be deleted at once
* Groups - ComboBox with existing groups added to edit dialog
* Credentials - Multiple credentials can be deleted at once
* Application/Tool Title is hidden by default (can be enabled in settings/window)
* StatusBar removed, update notification will appear next to the documentation icon in the window title
* First tab can now be dragged out 
* Dragged out tabs now supports transparency (if enabled in Settings/Appearance)
* Nuget packages updated - MahApps.Metro 1.6.5, MahApps.Metro.IconPacks 2.3.0, Octokit 0.30.0, SourceLink.Create.GitHub 2.8.3 (dependency Octokit), AirspaceFixer 1.0.5

## Bugfixes
* App crash fixed - When two or more tabs are dragged out into a new window and from this window a tab is dragged out, the application crashes, because the `InterTabController.Partition` (dragablz/TabablzControl) was not set.