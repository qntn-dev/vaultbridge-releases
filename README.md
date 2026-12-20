# Vaultbridge for Windows

Vaultbridge fills in logins in Chrome and Edge from your Keeper vault. It has two parts: a Windows app that talks to Keeper, and a browser extension that asks the app for a login when you open a sign-in page. The extension can't read the vault itself. It only gets what the app hands it.

## Installing

Download the newest version under Releases.

If it's a setup file (`Vaultbridge-x.y.z-setup.exe`), run it. If it's a zip (`Kluis-x.y.z-win-x64.zip`), unzip it and double-click `Installeer.cmd`. You don't need administrator rights for either.

Then start Vaultbridge from the Start menu and add the extension to your browser:

1. Open `chrome://extensions` (in Edge: `edge://extensions`) and turn on Developer mode.
2. Click Load unpacked and pick the folder `%LOCALAPPDATA%\Kluis\venster\pagina`.

The app reaches your vault through Keeper Commander, which needs 64-bit Python. On a PC with an ARM processor, install the x64 version of Python.

## Windows warning

The releases aren't signed with a code-signing certificate yet, so the first time you run one Windows says "Windows protected your PC". Click More info, then Run anyway. You'll get this once for every new release.

## Updates

When a new version comes out, the app offers it to you. Releases marked Pre-release are test versions and don't show up there. Install those by hand as described above.

## Problems

Open an issue on this repository. It helps to include the log lines from around the time it went wrong, with usernames and addresses removed. The log is at `%LOCALAPPDATA%\Kluis\Logs\dienst.log`. Paste that path into the address bar of File Explorer to open it.
