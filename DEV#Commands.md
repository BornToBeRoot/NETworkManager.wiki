# Cleanup projects

```PowerShell
  cd /path/to/Source
  Get-ChildItem -include bin,obj -Recurse | ForEach-Object ($_) { Remove-Item $_.FullName -Force -Recurse }
```

