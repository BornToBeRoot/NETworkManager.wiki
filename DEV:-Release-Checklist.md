1. Update resources via PowerShell scripts
  - Whois server
  - OUI data
  - Port data
2. Update language files from Transifex
  - Download files and replace in source
  - Adjust PercentComplete in LocalizationManager
3. Increment version number (project & setup)
4. Build portable, archive and msi-package
  - Add "IsPortable.settings" file to portable folder 
  - NETworkManager_2019.12.24_Portable.zip
  - NETworkManager_2019.12.24_Setup.msi
  - NETworkManager_2019.12.24_Archvi.zip
5. Draft release on GitHub
  - Changelog
  - Upload files
  - Checksum
6. Merge changelog
7. Update main README.md on GitHub
8. Update choco package
