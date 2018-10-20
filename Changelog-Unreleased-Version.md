# Version 1.8.0.0
**date**

## What's new?
* Whois - Query the whois via port 43 to get domain informations
* TightVNC - Open multiple VNC sessions in tabs (similar to Remote Desktop or PuTTY)
* Settings/General - Hide some applications from the bar in the main window #133
* Network Interface - Configure - `ipconfig /release` and `ipconfig /renew` added
* DNS Lookup - Preset dns server, add/edit/delete custom dns servers, dns server can now selected in the view #130
* DNS Lookup - Profiles added #125
* HTTP Headers - Profiles added #124
* Whois - Profiles added
* PuTTY - Restart session (via ContextMenu in TabItem Header)

## Improvements

* Network Interface - Configure - Flushdns changed from `dnsapi.dll` to `ipconfig /flushdns`
* Remote Desktop/PuTTY - Connect / reconnect view improved

## Bugfixes
* The custom settings path is lost when updating to a newer version
* App crash fixed, when copying strings which are translated (e.g. ping status)
* App crash fixed, when copying strings (`Clipboard.SetText()` replaced with `Clipboard.SetDataObject()`)
* App crash fixed, when closing dragged out IPScanner and SNMP tab
* Network Interface view was selected after start