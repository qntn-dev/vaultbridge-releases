# Vaultbridge for Windows

Vaultbridge puts your passwords from Keeper, 1Password and IT Glue in one place and fills them in for you in the browser. No more opening each vault separately or copying and pasting passwords.

## In the browser

Open a sign-in page and Vaultbridge shows the logins for that site right under the field. Click one and your username and password are filled in. If the login has a two-factor code, Vaultbridge fills that in at the next step. Logins with a passkey work too.

Sign in with a password Vaultbridge doesn't know yet and it asks whether to save it. Change a password on a site and it offers to update the one in your vault. Nothing is saved without your click.

From the extension you can also search all your vaults, add a new login with a generated password, and scan a two-factor QR code on the page.

## The app

The app shows all your vaults side by side, with folders, search and the details of each item. Copy a username, password or code, open the website, or edit an item. You can add more than one Keeper account.

Vaultbridge starts when you sign in to Windows and stays in the system tray, so the browser can always reach it. Lock it when you walk away.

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
