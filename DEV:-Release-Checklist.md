1. Update resources via PowerShell scripts
  - Whois server
  - OUI data
  - Port data
2. Update language files from Transifex
  - Download files and replace in source
  - Adjust PercentComplete in LocalizationManager
3. Increment version number (project & setup)
4. Build portable and msi-package
  - Add "IsPortable.settings" file to portable folder 
  - NETworkManager_v1.x.x.x_Portable.zip
  - NETworkManager_v1.x.x.x_Setup.msi
5. Draft release on GitHub
  - Changelog
  - Upload files
  - SHA256
6. Merge changelog
7. Update main README.md on GitHub
8. Update choco package
