# Vaultbridge for Windows

Vaultbridge is one password manager on top of the vaults you already use. It connects to Keeper, 1Password and IT Glue and brings them together in a single app and a single browser extension.

It's for people who work in several vaults at once, like an IT team with customer passwords in IT Glue and their own in Keeper. Instead of three apps and three browser extensions, you have one list and one search across all of them.

Your passwords stay in those vaults. A new or changed login goes straight into the vault you pick, so colleagues who use that vault see it too.

You can connect more than one Keeper account, and the app sits in the system tray so the extension always works.

## Installing

1. Download the newest version under Releases. Run the setup file, or unzip the zip and double-click `Installeer.cmd`. No administrator rights needed.
2. Start Vaultbridge from the Start menu and add your vaults. The app walks you through signing in.
3. Add the extension to Chrome or Edge: open `chrome://extensions` (Edge: `edge://extensions`), turn on Developer mode, click Load unpacked and pick `%LOCALAPPDATA%\Kluis\venster\pagina`.

Keeper needs 64-bit Python on your PC. If it's missing, the app tells you and links to the download.

The releases aren't signed yet, so Windows first shows "Windows protected your PC". Click More info, then Run anyway.

## Updates

The app tells you when there's a new version and installs it for you. Releases marked Pre-release are test versions. You install those by hand.

## Something not working?

The app usually says what's wrong and offers a button to fix it. If that doesn't help, open an issue here and add the lines from `%LOCALAPPDATA%\Kluis\Logs\dienst.log` around the time it went wrong. Remove usernames and addresses first.
