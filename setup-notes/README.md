# PC Setup Notes

## Spicetify (Spotify customization)
Spotify auto-updates break Spicetify. Working block on Windows: deny write permission
on `%LOCALAPPDATA%\Spotify\Update` with icacls, plus a winget pin:
`winget pin add --id Spotify.Spotify --blocking`
Undo the folder lock: `icacls "$env:LOCALAPPDATA\Spotify\Update" /remove:d USER`

## Morphe (patched YouTube, Android)
Morphe Desktop patches YouTube APKs on PC; the patched app needs MicroG on the phone
for sign-in. Patch your own APK from a trusted source, never download pre-patched APKs
from random sites. Install order on phone: MicroG first, then patched YouTube.

## Winget update everything (PowerShell 7)
Restore point first, pin Spotify, then:
`winget upgrade --all --include-unknown --accept-package-agreements --accept-source-agreements`
User-scope packages (e.g. Claude Code) must be upgraded from a non-admin shell.
