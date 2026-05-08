<p align="center">
  <img src="assets/logo.svg" alt="Open Spotify in Browser for Windows logo" width="240">
</p>

# Open Spotify in Browser for Windows

Open Spotify links in your web browser instead of the Spotify desktop app on Windows.

This project provides a small Windows Registry file that registers the `spotify:` protocol for the current user. When Windows receives a Spotify URI such as `spotify:track:...`, `spotify:album:...`, `spotify:artist:...`, or `spotify:playlist:...`, the handler rewrites it into an `https://open.spotify.com/...` URL and opens it in the selected browser.

The included registry file uses Microsoft Edge by default. Chrome and Firefox command variants are included as commented lines inside the file.

## Installation

1. Download `spotify_browser.reg` from the latest release.
2. Double-click the file.
3. Accept the Windows Registry Editor prompts.
4. Open any `spotify:` link. It should launch in the browser as an `open.spotify.com` URL.

The registry entry is written under `HKEY_CURRENT_USER`, so it is scoped to the current Windows user.

## Browser Selection

Microsoft Edge is active by default:

```reg
C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe
```

To use Chrome or Firefox instead, edit `spotify_browser.reg` before installing it:

1. Comment out the active Edge command line.
2. Uncomment the Chrome or Firefox command line.
3. Make sure the browser path matches your local installation.
4. Save the file and run it again.

## Supported Spotify URI Types

- `spotify:track:<id>`
- `spotify:album:<id>`
- `spotify:artist:<id>`
- `spotify:playlist:<id>`

## Uninstall

Remove the custom protocol handler from the current user registry hive:

```powershell
reg delete "HKCU\Software\Classes\spotify" /f
```

## Notes

This project is not affiliated with Spotify. Spotify is a trademark of its respective owner.
