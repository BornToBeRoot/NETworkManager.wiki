# Convert svg to ico
`.\magick.exe convert -density 384 -background transparent .\NETworkManager.svg -define icon:auto-resize .\NETworkManager.ico`

# Convert svg to png
`.\magick.exe convert -density 256 -background transparent -resize 256x256 .\NETworkManager.svg .\NETworkManager_256.png`

`.\magick.exe convert -density 256 -background transparent -resize 128x128 .\NETworkManager.svg .\NETworkManager_128.png`

`.\magick.exe convert -density 256 -background transparent -resize 64x64 .\NETworkManager.svg .\NETworkManager_64.png`

`.\magick.exe convert -density 256 -background transparent -resize 48x48 .\NETworkManager.svg .\NETworkManager_48.png`

`.\magick.exe convert -density 256 -background transparent -resize 32x32 .\NETworkManager.svg .\NETworkManager_32.png`

`.\magick.exe convert -density 256 -background transparent -resize 16x16 .\NETworkManager.svg .\NETworkManager_16.png`

# Convert svg to png (country flags)
flags from https://github.com/lipis/flag-icon-css

`.\magick.exe convert -antialias -density 600 -background transparent -resize x48 en-US.svg en-US.png`
