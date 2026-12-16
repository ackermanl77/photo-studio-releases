# photo-studio-releases

Releases of Photo Studio: the Windows package (`.7z`), its SHA-256 and the update feed (`update.json`).

Download the newest version from [Releases](https://github.com/ackermanl77/photo-studio-releases/releases/latest): extract `PhotoStudio-<version>-Windows.7z` with 7-Zip and run `PhotoStudio.exe`. To check the download, compare its SHA-256 with the `.sha256` file:

```powershell
Get-FileHash .\PhotoStudio-<version>-Windows.7z -Algorithm SHA256
```

The app's update check reads `update.json` from the newest release here. Releases aren't signed with a trusted certificate, so Windows SmartScreen warns the first time the app runs.
