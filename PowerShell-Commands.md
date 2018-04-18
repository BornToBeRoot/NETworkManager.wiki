# Documentation

Rename files .PNG to .png

`Get-ChildItem | ForEach-Object { Rename-Item -Path $_.FullName -NewName "$($_.Name).png" }`