# Version x.x.x.x
**date**

## What's new?
* Profile Manager completely rewritten - You can now create one profil and select where it should appear. #92

ATTENTION: _This has the consequence that all profiles must be created again. However, the new profile manager can be expanded as required._

## Improvements
* DNS Lookup - Show only most common query types (A, AAAA, ANY, CNAME, MX, NS, PTR, SOA, LOC, TXT)
* PuTTY - Border of the PuTTY window removed
* First tab can now be dragged out 

## Bugfixes
* App crash fixed - When two or more tabs are dragged out into a new window and from this window a tab is dragged out, the application crashes, because the `InterTabController.Partition` (dragablz/TabablzControl) was not set.