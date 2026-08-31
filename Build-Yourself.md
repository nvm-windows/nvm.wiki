> [!CAUTION]
> These instructions are are for legacy v1 editions. See [NVM for Windows v2 Build from Source](https://docs.nvm-windows.com/install/source) docs for updated instructions.

If you want to build nvm for Windows yourself, user @Adam13531 has provided some instructions:

1. Download this GitHub repo, e.g. as a zip from here.
1. Download Go if you don't already have it.
1. Navigate to the root of the nvm-windows-master directory. This is the project root.
1. Open `nvm.iss` and set ProjectRoot to the directory from above.
1. Open CMD and navigate to the project root.
1. Type `build`.
1. Run the installer in `\dist<version>\nvm-setup.exe`