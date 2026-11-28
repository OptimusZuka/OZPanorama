**OZPanorama {VERSION}** - support the project.

### New
- **"Support OZPanorama"** button in the side panel: opens the author's [Ko-fi](https://ko-fi.com/optimuszuka) page in your browser. OZPanorama stays free; donating is optional and needs no account. The app never handles payments: everything happens on Ko-fi.

Also in 0.1.9 and 0.1.8: update notice (can be turned off), two monitors in ETS2, ATS and MSFS 2024, game artwork, Le Mans Ultimate tested. See [known limitations](https://github.com/OptimusZuka/OZPanorama/blob/main/docs/LIMITATIONS.md).

### Downloads
- **OZPanorama_Setup_{VERSION}.exe** - installer (English, Português, Español, Français), for your user only, no administrator rights. Uninstalling never deletes the backups in `Documents\OZPanorama\backups`.
- **OZPanorama-{VERSION}.zip** - portable version.

Both are **not digitally signed yet**: SmartScreen may show "Windows protected your PC" > "More info" > "Run anyway". Only do it if the SHA-256 below matches.

### Verify the files (SHA-256)
```
{SHA256SUMS}
```
In PowerShell: `Get-FileHash .\OZPanorama_Setup_{VERSION}.exe -Algorithm SHA256` - the value must match the one above.

Tested on the author's rig only. Use **Report a problem** in the app.
